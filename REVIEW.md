# 项目审查：OpenSquilla mobile（基于上游 v0.5.8）

审查范围：本仓库自有代码（Kotlin + Python shim + 构建配置 + 模板补丁），
不评审上游 `opensquilla` 包本身（那是 405 个提交/1641 个文件的第三方代码，
只评审「移植层」如何与它组合）。

代码量：`MainActivity.kt` 598 行、`GatewayService.kt` 334 行、
`opensquilla_android.py` 123 行、`app/build.gradle` ~100 行；无任何测试。

---

## 结论摘要

| 级别 | 数量 | 代表问题 |
|---|---|---|
| P0 正确性 | 2 | 网关进程死掉后无人重启；路由权重缺失会让整轮对话失败（本轮已修） |
| P1 健壮性/体验 | 4 | 启动无失败态、首启连弹三个系统对话框、日志无轮转、桥接暴露面偏宽 |
| P2 可维护性 | 5 | 无测试/无 CI、APK 入 git、版本号手工维护、同步靠人肉、Activity 职责过多 |
| P3 界面 | 3 | 桌面优先布局未真正移动化、滚动条残留、留白/字号失配 |

总体：**作为个人移植项目是能跑通的**（手机上 2.5 分钟出包、APK 143MB、
网关 4 秒起来），但「进程生命周期」和「发布流程」两块是按 demo 标准写的，
一旦要长期跟进上游，成本会持续上升。下面按优先级给具体位置和改法。

---

## P0-1 网关进程死亡后无人重启

**证据**
- `MainActivity.kt:204-217`：Python 启动放在裸 `Thread{}` 里，异常只
  `printStackTrace()`，UI 无从得知。
- `MainActivity.kt:228-236`：`waitPort(90s)` 超时后**静默返回**，照样
  `loadUrl`，用户看到的是 WebView 的连接错误页。
- `GatewayService.kt:75-81`：`ensureGatewayServing()` 只探测端口，注释明说
  “must NOT call Python.start()”，`onStartCommand` 同样什么都不做。
- `GatewayService.kt:59`：返回 `START_STICKY`。系统杀进程后会重建 Service，
  但端口是关闭的、没有任何代码去拉起源码 —— 应用回到前台就是死界面。

**影响**：后台被厂商冻结/杀进程（这正是本项目最在意的场景）之后，恢复能力为零。

**建议**：把「启动网关」收敛成一个 `GatewaySupervisor`（单例）：
探测端口 → 需要时 `Python.start` + `serve()`（带重试与退避）→ 失败时把
最后 50 行 `py_stderr.log` 回传给 UI 显示原生错误卡片。
`GatewayService.onStartCommand` 也调用同一个 supervisor。

---

## P0-2 路由权重缺失导致整轮失败（本轮已修）

**证据**：设备日志
`LightGBMModelError → engine.pipeline: apply_squilla_router step_failed →
engine.runtime: turn_runner.failed`；权重按移植惯例是 LFS 指针
（`squilla_router/models/.../*.onnx` 等 133 字节），而
`engine/steps/squilla_router.py:2049` 无条件走 `apply_model_router`。

**修法**（已提交）：`apply_squilla_router` 捕获异常，当
`require_router_runtime` 为 False（Android 默认）时降级到启发式路由并告警；
显式设成 True 的用户仍然拿到原始异常。

**遗留**：`gateway/static/dist` 里的 `webui-artifact-manifest.json` 校验、
`install_telemetry` 等旁路，在降级场景下也该有「Android 事实」的说明，
目前靠 README 承担。

---

## P1-1 启动过程没有失败态

`showLoadingOverlay` 只会在成功后 `visibility = GONE`；没有任何分支会在
「90 秒还没起来」时告诉用户为什么。建议加载页加：已等待秒数、日志尾巴、
「重试」按钮（重试=调用 supervisor）。

## P1-2 首次启动连弹三个对话框

`ensureStoragePermissions`（MANAGE_EXTERNAL_STORAGE）→
`ensureBatteryExemption` → `ensureBackgroundKeepAliveHint` 依次弹出，每组都是
「去设置/暂不」。对新用户是一次三重拦截，而且「所有文件访问」对大多数用法
并不必要（网关完全可以在 app 私有目录工作）。

建议：合并成一张 onboarding 卡片（三项可勾选），默认只要求通知权限；
存储权限改成「需要时再要」（用户点工作区/附件时触发）。

## P1-3 日志无轮转

`opensquilla_android.py:88-92`：`faulthandler.dump_traceback_later(40, repeat=True)`
会把全线程栈每 40 秒追加进 `py_stderr.log`，长期后台运行会持续膨胀
（本机 208 行/一次会话，跑几天就是几十 MB）。建议：仅在检测到卡死时 dump，
或写入大小上限 + 滚动。

## P1-4 JS 桥暴露面

`MainActivity.kt` 的 `addJavascriptInterface(ShellBridge(), "OpenSquillaShell")`
对**该 WebView 里加载的任何页面**可见。而 `shouldOverrideUrlLoading` 只校验
host 是 `127.0.0.1`/`localhost`，**不校验端口** —— 0.5.8 会另起一个随机端口的
artifact preview 服务，一旦那个地址被加载进同一个 WebView，页面里的任意脚本
都能调用桥方法。

当前桥只有「改窗口配色」，危害低；但这是个通用开口。建议：回调里校验
`webView.url` 的 origin 是否等于 `http://127.0.0.1:18790`，或改用
`WebMessagePort`/`addWebMessageListener`（可限定 origin）。

---

## P2 可维护性

1. **无测试、无 CI**。至少该有：`assembleDebug` 的 CI 构建、
   以及一条「启动后 `/api/sessions` 返回 200」的冒烟脚本（本次是我手动跑的）。
2. **APK 入 git**（`releases/OpenSquilla-mobile-debug.apk`，96MB）。每次发版
   都往 git 历史里塞一个百 MB 二进制。建议只发 GitHub Release，仓库里放
   校验和 + 下载链接。
3. **版本号手工维护**：`versionName '0.5.8'` 硬编码、`versionCode` 用时间戳。
   建议 `versionName = "0.5.8-mobile.N"`，`versionCode` 由 CI 递增。
4. **签名不可复现**：debug keystore 只存在于构建机，换机后老用户无法覆盖升级
   （本次就因为这个被迫 `uninstall -k`，并确认数据没保住）。建议生成一个
   release keystore 入 CI secret，或用 `signingConfigs` + 固定 keystore 文件。
5. **上游同步靠人肉**：README 写得很细，但没有脚本。建议
   `scripts/sync-upstream.sh <version>`：下载 release wheel → 替换包 →
   删 `__pycache__` → 跑权重占位 → 重新应用 3 个补丁 → 打印 diff 摘要。

## P3 界面（「很怪」的具体来源）

界面本身是上游的桌面优先设计，我们只在 `gateway/templates/index.html` 里加了
一层 `android-mobile-overlay-fix`。从设备截图看，仍有这些不协调：

1. **留白比例失衡**：落地页内容垂直居中在很高的视口里，建议区与输入框之间
   空出 ~40% 屏幕；手机上的观感应该更「上紧下松」。
2. **残留横向滚动条**：聊天页输入框上方有一条灰条（横向滚动条/滚动阴影），
   因为某处子元素宽度超过视口而 `overflow-x` 没有真正裁掉。
3. **输入框占位字过大**：「分配任务或提出任何问题」按标题字号渲染，看起来像
   区块标题而不是 placeholder。
4. 时间戳与「复制/编辑」按钮挤在一行、字号偏小，触控目标偏窄。

这些都能用同一层注入 CSS 修（比改上游 minified bundle 稳），但需要一轮
「改—看图—再改」的循环；建议先把 1、2 两条做掉，其余按你的实际观感再调。

---

## 建议路线图

1. **本周**：P0-1 supervisor（进程自愈 + 失败态）+ P3-1/2 的 CSS 两条。
2. **下一步**：P1-2 首启合并、P1-3 日志轮转、P2-4 固定签名。
3. **长期**：P2-1 CI 冒烟、P2-5 同步脚本，让「跟上游」从半天变成一条命令。

> 说明：本报告的问题都对应到本仓库具体文件/行；P0-2 已在本轮修复，
> 其余未改动代码，留待你确认优先级。
