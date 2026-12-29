# 📱 移动端与模拟器自动化套件 (Mobile & Emulator Suite)

[![Plugin Version](https://img.shields.io/badge/version-0.57.1-blue.svg)](manifest.json)
[![Group](https://img.shields.io/badge/group-Mobile-green.svg)](#)
[![Platforms](https://img.shields.io/badge/platform-Android%20%7C%20iOS-brightgreen.svg)](#)
[![License](https://img.shields.io/badge/license-Freeware-brightgreen.svg)](#)
[![Discord](https://img.shields.io/discord/832082456727257118?label=Discord&logo=discord&logoColor=white&color=5865F2)](https://discord.gg/g5Fh3FtfGx)

官方高性能原生移动端与多引擎模拟器自动化套件。专为 Android 物理真机、主流安卓模拟器（网易 MuMu、雷电、夜神、逍遥、Google AVD）以及 Apple iOS 模拟器设计。开箱即用，提供 Direct TCP 极速协议直连 (<10ms)、UI 布局树转储与元素定位、中文与 Emoji 剪贴板键入、坐标百分比自适应、设备自愈排障、极速截图、手势仿真、应用生命周期管理与隐私权限自动授予等全套商业级自动化能力。

---

## 📖 简介 (Overview)

`xy_mobile` 提供移动端原生跨平台控制能力：
- **极速 Direct TCP 协议客户端**：原生 Rust `TcpStream` 直连 PC ADB Server (`127.0.0.1:5037`)，免去操作系统进程派生开销，单次动作响应延迟压缩至 **< 10ms**。
- **UI 布局树与元素查找点击**：支持导出界面 UI 控件树 XML（`MobileDumpUI`），支持基于文本、控件 ID 或无障碍描述查找节点，智能计算 Bounds 矩形中心点并点击（`MobileTapElement`）。
- **多引擎全景兼容与别名寻址**：开箱即用支持 Android 真实设备、Google AVD 模拟器及主流桌面模拟器（MuMu 16384/7555、雷电 5555/5557、夜神 62001、逍遥 21503），`device` 字段支持直接填 `"MuMu"`、`"雷电"`、`"夜神"` 等别名模糊寻址。
- **分辨率自适应与百分比坐标**：触控动作（`MobileTap` / `MobileSwipe`）支持绝对像素点（如 `500, 800`）、百分比（如 `50%, 80%`）与归一化小数（如 `0.5, 0.8`），结合 `wm size` 自动换算。
- **剪贴板与中文/Unicode 支持**：完美支持中文、Emoji 及长文本注入（`MobileInput`），提供独立系统剪贴板读写（`MobileClipboard`）。
- **iOS 模拟器原生支持**：支持电源开关（`SimctlPower`）、URL Scheme 深层调起（`SimctlOpenUrl`）、相册资源注入（`SimctlAddMedia`）及自动化授予系统相机/相册/定位隐私权限（`SimctlPermission`）。

---

## ✨ 核心特性 (Features)

- **极速 Socket 协议通信**：无需频繁创建 `adb.exe` OS 子进程，指令延迟低于 10ms，且带 CLI 平滑自动降级保底。
- **智能模拟器自愈探测**：内置已知模拟器端口健康巡检机制，连接异常或设备脱机时支持一键 `repair_mode` 守护自愈。
- **百分比与分辨率解耦**：一套脚本跨不同屏幕比例与分辨率的真机/模拟器复用。
- **全生命周期 App 管理**：支持安装包部署与卸载、冷启动强制杀后台（`stop_first`）及第三方应用过滤清单提取。
- **iOS 自动化权限辅助**：免手动确认系统授权弹框，直接静默下发授予相机、相册、地理位置与通知等隐私权限。

---

## 🛠️ 动作指令全景速查 (Action Catalog)

| 动作标识 (Tag) | 功能名称 | 平台 | 描述 | 输出类型 |
| :--- | :--- | :--- | :--- | :--- |
| `MobileDevices` | 获取移动设备与模拟器列表 | Android / iOS | 自动扫描并列出真机、桌面模拟器及 iOS 模拟器，支持连接与自愈 | `string` |
| `MobileTap` | 屏幕点击与长按 | Android / iOS | 坐标或百分比单次/多次点击与 `press_duration_ms` 原位长按 | `string` |
| `MobileTapElement` | 点击 UI 元素 | Android / iOS | 基于 `quick-xml` 匹配 Android/iOS(WDA) 控件文本/包含文本/ID/描述/正则并点击，支持超时等待与随机抖动 | `string` |
| `MobileFindElement` | 查找 UI 元素与提取文本 | Android / iOS | 按包含文本/精确文本/ID/描述/正则查找 Android/iOS 控件并提取文本与中心坐标（未找到不中断） | `string` |
| `MobileWaitElement` | 等待 UI 元素出现或消失 | Android / iOS | 带超时轮询等待指定控件出现或消失，适配页面跳转与弹窗同步 | `string` |
| `MobileVisualTap` | 视觉识别并点击文字 | Android / iOS | 一步完成零落盘截屏、本地 OCR 找字、图像像素到真机逻辑坐标自动等比换算并点击（适配 iOS `@3x`/HID 投屏与 Flutter） | `string` |
| `MobilePreflightCheck` | 真机环境一键体检 | Android / iOS | 非破坏性检测 Android ADB / iOS WDA / iOS HID 连通性、中文输入法、投屏抓帧与电量并给出修复指引（带面板工具条） | `string` |
| `MobilePoolManage` | 管理移动设备池 | Android / iOS | 跨端多机矩阵设备池管理：自动扫描同步、业务标签分组、批量健康巡检、连续失败熔断隔离与一键恢复（带面板工具条） | `string` |
| `MobilePoolAcquire` | 申请设备池空闲手机 | Android / iOS | 按平台与标签从设备池原子租用空闲健康真机（LRU 公平调度 + TTL 防死锁 + 可选实时探活），主返回值直接输出设备地址 | `string` |
| `MobilePoolRelease` | 归还设备池手机 | Android / iOS | 释放租约并按 `success` / `failed` / `quarantine` 驱动连续失败熔断与自动冷却隔离 | `string` |
| `MobileEvidenceBundle` | 真机现场取证打包 | Android / iOS | 一键打包异常或审计现场（截图 PNG、UI XML、可选 OCR 文本、真机健康体检与设备池快照）供 7×24h 排障与风控回溯 | `string` |
| `MobileDumpUI` | 导出 UI 布局树 | Android / iOS | 转储 Android uiautomator XML 或 iOS WDA XCUITest XML 布局树 | `string` |
| `MobileSwipe` | 滑动与拖拽 | Android / iOS | 坐标或百分比手势滑动与长按拖拽，支持防风控随机偏移与时长抖动 | `string` |
| `MobileInput` | 文本输入 | Android / iOS | 真机安全文本输入：Android 优先 ADBKeyboard Base64，iOS WDA 原生 `/wda/keys` 中文与多行输入 | `string` |
| `MobileClipboard` | 剪贴板操作 | Android / iOS | 读写 Android / iOS(WDA) 系统剪贴板文本内容（带严格失败校验） | `string` |
| `MobileOrientation` | 屏幕方向切换 | Android / iOS | 切换或锁定 Android / iOS(WDA) 屏幕显示方向（横屏/竖屏/自动旋转） | `string` |
| `MobileDeviceGuard` | 真机长驻守护与自愈 | Android / iOS | 7×24h 巡检：ADB/WDA 断线自愈重连、安全亮屏解锁、前台 App 防闪退拉起与电池监控 | `string` |
| `MobileNotifications` | 监听系统通知栏消息 | Android | 低功耗读取安卓通知栏，支持按包名（如闲鱼）、关键字正则与时间戳水位增量拉取 | `string` |
| `MobileTransferFile` | 移动端文件传输 | Android | 在电脑本地与移动设备存储目录之间双向传输文件或文件夹 | `string` |
| `MobileScreenCap` | 屏幕截图 | Android / iOS | 极速截屏并输出原生 `Image` 领域对象至 `last_image` 供 OCR 零落盘消费，同时保留 Base64 变量 | `Image` |
| `MobileStartApp` | 启动应用 | Android / iOS | 根据 Package Name 或 Bundle ID 启动应用，支持先杀后台 | `string` |
| `MobileStopApp` | 停止应用 | Android / iOS | 强制终止正在运行的移动应用程序进程 | `string` |
| `MobileInstall` | 安装应用 | Android / iOS | 向设备安装本地 APK 或 iOS .app 应用包 | `string` |
| `MobileUninstall` | 卸载应用 | Android / iOS | 彻底移除指定包名对应的应用及数据 | `string` |
| `MobilePackages` | 获取已安装应用清单 | Android | 查询已安装应用包名列表，支持仅保留第三方应用过滤 | `string` |
| `AdbShell` | 执行 Shell 指令 | Android | 在设备中执行命令并捕获回显输出 | `string` |
| `AdbKey` | 发送系统按键 | Android | 发送物理/虚拟按键（返回、桌面主屏、多任务列表、电源等） | `string` |
| `AdbPush` | 推送文件到设备 | Android | 将本地文件/文件夹上传至设备存储目录 | `string` |
| `AdbPull` | 从设备拉取文件 | Android | 从设备内部存储将指定文件/日志拉取下载到本地 | `string` |
| `AdbForward` | 端口映射转发 | Android | 在宿主机端口与设备/模拟器端口间建立 TCP 数据传输管道 | `string` |
| `AdbConnect` | 网络调试连接 | Android | 通过 IP:Port 建立 TCP/IP 调试连接（支持各大模拟器多开） | `string` |
| `AdbRestartServer` | 重启服务与自愈 | Android | 重启本地连接服务，解决端口冲突与设备脱机问题 | `string` |
| `SimctlPower` | iOS 模拟器电源控制 | iOS | 唤醒启动或关闭休眠指定的 Apple iOS 模拟器实例 | `string` |
| `SimctlBoot` | 唤醒 iOS 模拟器 | iOS | 启动并唤醒指定的 Apple iOS 模拟器实例 | `string` |
| `SimctlShutdown` | 关闭 iOS 模拟器 | iOS | 关闭并休眠运行中的 iOS 模拟器 | `string` |
| `SimctlOpenUrl` | 调起 URL Scheme / 网页 | iOS | 在 iOS 模拟器中通过 Safari 打开网址或调起应用深度链接 | `string` |
| `SimctlPermission` | 自动授予隐私权限 | iOS | 自动授予或撤销目标 App 相机/相册/定位等隐私权限 | `string` |
| `SimctlAddMedia` | 相册注入媒体 | iOS | 将本地图片/视频直接注入到 iOS 模拟器系统相册中 | `string` |

---

## 📚 详细参数说明与使用参考 (Detailed Reference)

### 1. 设备发现与环境自愈 (Device Discovery & Health)

#### `MobileDevices` - 获取设备列表
- **输入参数：**
  | 参数名 (Field) | 显示名称 | 类型 | 默认值 | 预设推荐值 | 说明 |
  | :--- | :--- | :--- | :--- | :--- | :--- |
  | `auto_connect` | 自动扫描并连接模拟器端口 | `boolean` | `true` | `true`, `false` | 自动探测 MuMu (16384)、雷电 (5555)、夜神 (62001) 等端口 |
  | `connect_address`| 指定连接地址 | `string` | `""` | `127.0.0.1:16384` | 可选指定连接目标的 `IP:Port` 调试地址 |
  | `repair_mode` | 诊断并重启 ADB 服务 | `boolean` | `false` | `false`, `true` | 是否在扫描前重启底层 ADB 服务以完成脱机自愈 |
  | `output_alias` | 输出变量名 | `string` | `mobile_devices` | `mobile_devices` | 存储设备信息 JSON 数组的变量名 |
- **输出类型：** `string`（设备 JSON 数组）

---

### 2. 屏幕触控与 UI 节点定位 (UI Element & Touch Control)

#### `MobileTapElement` - 点击 UI 元素
- **输入参数：**
  | 参数名 (Field) | 显示名称 | 类型 | 默认值 | 预设推荐值 | 说明 |
  | :--- | :--- | :--- | :--- | :--- | :--- |
  | `device` | 目标设备 | `string` | `auto` | `auto`, `MuMu`, `雷电` | 设备序列号或别名 |
  | `selector_type` | 匹配类型 | `string` | `text` | `text`, `resource_id`, `content_desc` | `text`(文本包含), `resource_id`(控件ID), `content_desc`(无障碍描述) |
  | `selector_value`| 匹配查找文本 / ID | `string` | `""` | - | 待匹配查找的文本或控件 ID 字符串 |
  | `index` | 匹配节点序号 | `number` | `0` | `0`, `1` | 匹配到多个同名节点时的索引（默认为 0 匹配首个） |
- **输出类型：** `string`

#### `MobileTap` - 屏幕点击与长按
- **输入参数：**
  | 参数名 (Field) | 显示名称 | 类型 | 默认值 | 预设推荐值 | 说明 |
  | :--- | :--- | :--- | :--- | :--- | :--- |
  | `device` | 目标设备 | `string` | `auto` | `auto`, `MuMu`, `雷电` | 设备序列号或品牌别名 |
  | `xy` | 点击坐标 (X, Y) | `string` | `500, 500` | `500, 500`, `50%, 80%` | 支持绝对像素（`500, 500`）或百分比（`50%, 80%`） |
  | `count` | 点击次数 | `number` | `1` | `1` (单击), `2` (双击) | 连续点击次数 |
  | `press_duration_ms` | 长按时长 (ms) | `number` | `0` | `0`, `500`, `1000` | `0` 为常规点击；大于 0 触发原位按压长按 |
- **输出类型：** `string`

#### `MobileClipboard` - 剪贴板操作
- **输入参数：**
  | 参数名 (Field) | 显示名称 | 类型 | 默认值 | 预设推荐值 | 说明 |
  | :--- | :--- | :--- | :--- | :--- | :--- |
  | `device` | 目标设备 | `string` | `auto` | `auto` | 设备序列号或品牌别名 |
  | `action` | 操作类型 | `string` | `get` | `get`, `set` | `get`(读取剪贴板到变量), `set`(写入文本到剪贴板) |
  | `text` | 待写入文本 | `string` | `""` | - | action 为 set 时写入的字符串内容 |
  | `output_alias` | 输出变量名 | `string` | `clipboard_text` | `clipboard_text` | action 为 get 时接收内容的上下文变量名 |
- **输出类型：** `string`

---

## 🤖 真机 7×24h 长驻守护与自动发货编排范式（以闲鱼为例）

1. **前置准备（Android 真机）**：
   - 开启开发者选项与 USB 调试（小米需开“USB 调试（安全设置）”，OPPO/vivo 需开“禁止权限监控”）。
   - 安装并启用 **ADBKeyboard** (`com.android.adbkeyboard/.AdbIME`)，保证中文发货话术与多行卡密 100% 可靠输入且绝不静默误贴旧剪贴板。
   - 保持闲鱼通知权限开启，并关闭系统电池优化。
2. **外层 `While` 守护循环（配合 `TryCatch` + `Wait`）**：
   - **`MobileDeviceGuard`**：填写具体真机序列号（如 `R58M...` 或无线 `IP:Port`）、`ensure_awake=true`、`keep_screen_on=true`、`watch_package="com.taobao.idlefish"`，自动处理掉线重连、息屏唤醒与闲鱼闪退拉起。
   - **`MobileNotifications`**：低功耗过滤 `package_name="com.taobao.idlefish"`、`keyword="付款|新订单|拍下"`、`since_timestamp_ms="${latest_notification_time}"`；无新订单时休眠 3~5 秒继续循环，极大降低发热与风控风险。
   - **触发发货（`If has_new_notifications == 1`）**：
     1. 用 `MobileFindElement`（`contains_text` / `regex`）提取订单号并在业务层（Python + DuckDB/SQLite）做 `order_id` 幂等查重，避免重复发货；若 Flutter 页面无节点，直接用 `MobileScreenCap` → `OcrFindText`（传 `${last_image}` 零落盘识别坐标）。
     2. 使用 `MobileTapElement` / `MobileTap`（开启 `jitter_px=6` 随机像素抖动）与 `MobileWaitElement` 同步进入订单对话与发货页。
     3. 使用 `MobileInput`（`input_method="auto"` 或 `"adb_keyboard"`）注入卡密与发货话术并点击“确认发货”。

### 🍎 iOS 真机双模式接入（WDA 协议 / 免签名硬件 HID）

所有通用动作已通过统一 `MobileDriver` 抽象层自动路由：
- **模式 1：iOS WDA 软件驱动**（支持原生 UI 树与剪贴板，零额外硬件）
  - 将 `device` 字段填写为 `wda://127.0.0.1:8100`（或 `ios:8100` / `http://<iPhone_IP>:8100`），宿主机通过 `tidevice wdaproxy`、`go-ios` 或 `iproxy 8100 8100` 建立 USB 转发隧道。
  - 开箱支持 `MobileDevices`（自动探测本地 `8100/8200` WDA 端口）、`MobileTap`、`MobileSwipe`、`MobileInput`（原生中文/多行 `/wda/keys`）、`MobileClipboard`、`MobileScreenCap`（零落盘原生 `Image`）、`MobileDumpUI`、`MobileFindElement`、`MobileTapElement`、`MobileWaitElement`、`MobileStartApp` / `MobileStopApp`、`MobileOrientation` 以及 `MobileDeviceGuard`（如守护 iOS 闲鱼 `watch_package="com.taobao.fleamarket"`）。
- **模式 2：iOS 免签名硬件 HID + 视觉镜像驱动**（免越狱、免 Xcode、免 7 天重签、强过风控）
  - 将 `device` 字段填写为 `hid://COM3?w=390&h=844&screen=window:AirPlay`（USB 串口 ESP32）或 `hid://192.168.1.120:9000?w=390&h=844&screen=window:QuickTime`（Wi-Fi TCP ESP32），详见 [docs/IosHidSetup.md](docs/IosHidSetup.md)。
  - 配合 `MobileScreenCap` 截取投屏窗口/HTTP 画面零落盘直通 `OcrFindText` / `MatchTemplate`，并支持物理级触控、Spotlight 应用唤起、`Cmd+A`/`Cmd+V` 剪贴板协同输入与 `MobileDeviceGuard` 7×24h 硬件链路守护。

---

## 📦 插件清单描述 (Manifest Definition)

```json
{
  "plugin_id": "xy_mobile",
  "name": "手机与安卓模拟器 (Mobile & Emulator)",
  "version": "0.52.0",
  "group": "Mobile",
  "group_icon": "📱",
  "description": "提供连接雷电/MuMu等模拟器与真机、Direct TCP 极速触控、UI 元素查找定位、百分比自适应、中文输入、剪贴板读写与 App 安装管理等功能",
  "actions": [...]
}
```

---

## 📄 许可证 (License)

本插件遵循免费专有许可协议 (Freeware)。供 小友+ 用户免费下载与使用，未经官方书面授权，严禁对二进制文件进行逆向工程、反编译或二次打包转售。
