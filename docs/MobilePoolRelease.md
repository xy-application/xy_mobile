# 归还设备池手机 (`MobilePoolRelease`)

将 `MobilePoolAcquire` 租用的移动真机归还至设备池，并根据本次任务执行结果驱动熔断器状态流转：
- **`success`**：归还为空闲状态并清零连续失败计数。
- **`failed`**：累加连续失败次数；当达到设备池 `max_failures` 阈值时自动触发熔断隔离并进入 `cooldown_secs` 冷却期，避免后续任务继续命中故障机。
- **`quarantine`**：立即将该设备移入异常隔离队列直至冷却结束或手动 `reset_quarantine`。

若 `pool` 与 `lease_id` 留空，将自动复用当前上下文最近一次 `MobilePoolAcquire` 写入的 `last_mobile_pool` 与 `last_mobile_lease_id`。
