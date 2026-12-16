# 点击 UI 元素 (MobileTapElement)

自动转储当前界面并匹配指定文本/ID/属性的控件节点，智能计算中心点并点击

## 运行参数

* **目标设备 (`device`)**
  * 类型: `string`
  * 默认值: `"auto"`
  * 描述: 目标设备唯一标识或模拟器端口/别名（如 'MuMu', '雷电'）。

* **匹配类型 (`selector_type`)**
  * 类型: `string`
  * 默认值: `"text"`
  * 描述: 匹配类型，`text` (文本包含), `resource_id` (控件ID) 或 `content_desc` (描述)。常用预设：`text`, `resource_id`, `content_desc`。

* **匹配查找文本 / ID (`selector_value`)**
  * 类型: `string`
  * 默认值: `""`
  * 描述: 待匹配的目标文本、控件 ID 或无障碍描述字符串。

* **匹配节点序号 (`index`)**
  * 类型: `number`
  * 默认值: `0`
  * 描述: 当匹配到多个相同节点时的选择索引 (默认为 0 匹配首个)。常用预设：`0`, `1`。

## 输出

* 类型: `string`
* 描述: 点击结果或找不到元素节点提示。

## 使用示例

```json
{
    "tag": "MobileTapElement",
    "device": "auto",
    "selector_type": "text",
    "selector_value": "确定",
    "index": 0
}
```
