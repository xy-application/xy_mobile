# 真机环境一键体检 (`MobilePreflightCheck`)

非破坏性环境诊断动作，自动按设备地址类型检查对应真机链路并给出可操作修复指引：
- **Android ADB**：ADB 服务状态、设备授权/在线状态、`wm size`、ADBKeyboard 中文输入法是否安装/启用、亮屏与锁屏状态、电池温度预警、目标包名安装校验。
- **iOS WDA**：`/status` 连通与 iOS 版本、Session 创建、逻辑分辨率、锁屏状态、电量、前台 Bundle ID。
- **iOS 免签名 HID**：硬件桥 `PING` 与 BLE/USB 配对状态、主机串口枚举、逻辑分辨率与坐标模式、投屏画面源实测抓帧、可选协同剪贴板桥连通性。

动作面板顶部自带 `header_toolbar` 工具条，支持点击 **📱 扫描真机与串口** 与 **🩺 一键真机体检**。
