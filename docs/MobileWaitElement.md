# 等待 UI 元素出现或消失 (`MobileWaitElement`)

以可配置的轮询间隔与超时时间等待 Android 界面中指定控件出现（`appear`）或消失（`disappear`），用于页面跳转同步、订单详情加载等待或弹窗关闭确认。

## 参数说明

| 参数 | 类型 | 默认值 | 说明 |
| :--- | :--- | :--- | :--- |
| `device` | String | `auto` | 目标设备序列号或别名 |
| `selector_type` | String | `contains_text` | `contains_text` / `text` / `resource_id` / `content_desc` / `regex` / `class_name` |
| `selector_value` | String | `""` | 目标文本、正则或控件 ID |
| `mode` | Enum | `appear` | `appear`（等待出现）或 `disappear`（等待消失） |
| `timeout_ms` | Number | `10000` | 最大超时毫秒数 |
| `poll_interval_ms` | Number | `500` | 轮询间隔毫秒数 |
| `fail_on_timeout` | Bool | `false` | 超时后是否返回失败；为 `false` 时置 `found=0` 供分支处理 |
| `output_alias` | String | `wait_element_result` | 接收 JSON 结果的变量名 |
