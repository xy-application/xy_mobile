# 屏幕方向切换 (MobileOrientation)

设置或切换移动设备与模拟器的屏幕显示方向（横屏/竖屏/自动旋转）

## 运行参数

* **目标设备 (`device`)**
  * 类型: `string`
  * 默认值: `"auto"`
  * 描述: 目标设备唯一标识或模拟器端口/别名（如 'MuMu', '雷电'）。

* **屏幕方向 (`orientation`)**
  * 类型: `string`
  * 默认值: `"portrait"`
  * 描述: 屏幕方向，`portrait` (竖屏), `landscape` (横屏) 或 `auto` (自动)。常用预设：`portrait`, `landscape`, `auto`。

## 输出

* 类型: `string`
* 描述: 屏幕方向设置结果。

## 使用示例

```json
{
    "tag": "MobileOrientation",
    "device": "auto",
    "orientation": "landscape"
}
```
