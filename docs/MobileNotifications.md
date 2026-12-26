# 监听系统通知栏消息 (`MobileNotifications`)

通过 `dumpsys notification --noredact` 低功耗读取 Android 通知栏推送，支持按应用包名（如闲鱼 `com.taobao.idlefish`）、订单关键字正则与时间戳水位增量拉取，无需高频亮屏或频繁 `uiautomator dump`。

## 参数说明

| 参数 | 类型 | 默认值 | 说明 |
| :--- | :--- | :--- | :--- |
| `device` | String | `auto` | 目标设备序列号或别名 |
| `package_name` | String | `""` | 过滤指定包名，例如 `com.taobao.idlefish` |
| `keyword` | String | `""` | 关键字或正则过滤（如 `付款\|新订单\|拍下\|发货`） |
| `since_timestamp_ms` | Number | `0` | 水位时间戳，仅返回晚于该时间的新通知 |
| `output_alias` | String | `mobile_notifications` | 接收 JSON 数组的上下文变量名 |

## 上下文输出变量

- `notification_count`：本次命中的新通知数量
- `has_new_notifications`：`1`（有新通知）或 `0`
- `latest_notification_time`：最新通知的 `post_time_ms`，可回写作为下一轮 `since_timestamp_ms`
