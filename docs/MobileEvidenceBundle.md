# 真机现场取证打包 (`MobileEvidenceBundle`)

面向 7×24h 无人值守商业任务与风控审计的一键现场取证动作，建议放置在 `TryCatch` 异常分支或关键业务校验节点中，单次调用自动收集以下文件至 `<output_dir>/evidence_<label>_<timestamp>/`：
- `screen.png`：实时屏幕截图（支持 Android ADB / iOS WDA / iOS 免签名 HID / Simulator）。
- `ui_hierarchy.xml`：UI 控件树快照（Android `uiautomator` / iOS WDA `XCUITest`；iOS HID 通道自动安全降级记录提示）。
- `ocr_lines.json`：可选本地 OCR 文字与坐标清单（Flutter / 游戏 / iOS HID 画面同样可留存完整文本证据）。
- `preflight.json`：可选真机健康诊断（电量、温度、锁屏状态、前台应用、连接状态）。
- `pool_status.json`：可选指定设备池的当前租用与熔断隔离快照。
- `evidence_manifest.json`：包含事件标签、异常原因、时间戳与全部文件路径的主清单。

主返回值直接为取证包目录路径，并同步写入上下文变量 `evidence_dir` 与 `<output_alias>`（完整 JSON 报告）。
