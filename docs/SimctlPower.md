# iOS 模拟器电源控制 (SimctlPower)

在 Mac 电脑上唤醒启动或关闭休眠 iOS 苹果模拟器

## 运行参数

* **目标模拟器 UDID (`device`)**
  * 类型: `string`
  * 默认值: `"booted"`
  * 描述: 目标 iOS 模拟器 UDID，`booted` 操作当前已运行项，或 `all`。常用预设：`booted`, `all`。

* **电源动作 (`action`)**
  * 类型: `string`
  * 默认值: `"boot"`
  * 描述: 电源操作类型，`boot` (开机唤醒) 或 `shutdown` (关机休眠)。常用预设：`boot`, `shutdown`。

## 输出

* 类型: `string`
* 描述: 开关操作执行结果。

## 使用示例

```json
{
    "tag": "SimctlPower",
    "device": "booted",
    "action": "boot"
}
```
