# 申请设备池空闲手机 (`MobilePoolAcquire`)

面向多机并发与矩阵群控的原子设备租用动作：
- **跨端筛选**：支持按 `platform`（`any` / `android` / `ios` / `ios_wda` / `ios_hid` / `ios_simulator`）与 `required_tags`（如 `shop_a,physical`）精准匹配空闲健康真机。
- **公平调度与防冲突**：按 LRU（最近最少使用）策略原子加锁，杜绝多并发流程争夺同一台手机。
- **租约 TTL 自动防死锁**：若流程意外中断未归还，到达 `lease_ttl_ms` 后自动回收为空闲。
- **分配前实时探活 (`verify_health`)**：开启后在锁外执行实时体检，异常机器自动隔离并无缝切换至下一台健康设备。
- **零门槛串联**：动作主返回值直接为设备地址（如 `192.168.1.101:5555`、`wda://127.0.0.1:8100`），可直接引用传给 `MobileStartApp` / `MobileVisualTap` 等下游动作，同时自动记录 `last_mobile_lease_id` 供 `MobilePoolRelease` 归还。
