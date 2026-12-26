# 管理移动设备池 (`MobilePoolManage`)

跨端多机矩阵设备池管理动作，用于将多台 Android ADB、iOS WDA 与 iOS 免签名 HID 真机纳入统一的逻辑设备池，提供：
- **自动扫描同步 (`sync`)**：一键发现并注册在线真机，自动标记 `android` / `ios` / `wda` / `hid` / `physical` 标签。
- **标签与分组注册 (`register`)**：支持 JSON 数组或逐行 `设备地址 | 标签1,标签2` 录入业务分组标签（如 `shop_a`、`vip`）。
- **批量健康巡检 (`health_sweep`)**：对池内空闲设备逐台执行非破坏性体检，异常设备自动隔离。
- **熔断策略 (`max_failures` / `cooldown_secs`)**：配置单机连续失败熔断阈值与自动恢复冷却时间；支持 `reset_quarantine` 一键解除隔离。
- **配置持久化与 Fleet 机群上报 (`save_config` / `load_config`)**：默认保存至 `~/.xy-app/mobile_pools/<设备池名>.json`，重启后 `MobilePoolAcquire` 可自动热恢复标签配置，同时 Fleet 工作节点会自动扫描该目录向控制台上报 `mobile_automation`、`mobile:<platform>`、`mobile_pool:<name>` 与 `mobile_devices:<count>` 能力标签。

面板顶部自带 `header_toolbar` 工具条，支持 **🔄 扫描并同步设备池**、**🩺 批量健康巡检**、**💾 保存池配置** 与 **📂 加载池配置**。
