# 真机长驻守护与自愈 (`MobileDeviceGuard`)

专为 7×24h Android 真机挂机与自动发货守护设计的一体化巡检节点：自动检测并自愈 ADB 断线、安全亮屏（使用 `KEYCODE_WAKEUP` 不会误熄已亮屏幕）、USB 常亮保活、自动解锁、前台 App 防闪退拉起以及电池电量与温度监控。

## 参数说明

| 参数 | 类型 | 默认值 | 说明 |
| :--- | :--- | :--- | :--- |
| `device` | String | `auto` | 目标真机硬件序列号或 `IP:Port` |
| `reconnect_address` | String | `""` | 无线调试断线时自动重连地址 |
| `auto_restart_adb` | Bool | `true` | 重连仍失败时自动重启本地 ADB 服务 |
| `ensure_awake` | Bool | `true` | 息屏时发送 `KEYCODE_WAKEUP (224)` 唤醒 |
| `keep_screen_on` | Bool | `false` | 执行 `svc power stayon usb` 防止挂机自动息屏 |
| `unlock_swipe` | Bool | `false` | 检测到无密码锁屏时自动上滑解锁 |
| `watch_package` | String | `""` | 前台守护目标包名（如闲鱼 `com.taobao.idlefish`），异常退出时自动拉起 |
| `output_alias` | String | `device_guard_state` | 输出完整健康快照 JSON 的变量名 |

## 上下文输出变量

- `device_online`：`1` / `0`
- `screen_on`：`1` / `0`
- `foreground_package`：当前前台应用包名
- `battery_level` / `battery_temp_c`：电量百分比与电池温度（℃）
