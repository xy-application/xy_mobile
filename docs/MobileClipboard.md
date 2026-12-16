# 剪贴板操作 (MobileClipboard)

读取或设置手机与模拟器的系统剪贴板文本内容

## 运行参数

* **目标设备 (`device`)**
  * 类型: `string`
  * 默认值: `"auto"`
  * 描述: 目标设备唯一标识或模拟器端口/别名（如 'MuMu', '雷电'）。

* **操作类型 (`action`)**
  * 类型: `string`
  * 默认值: `"get"`
  * 描述: 剪贴板操作，`get` (读取) 或 `set` (写入)。常用预设：`get`, `set`。

* **待写入文本 (`text`)**
  * 类型: `string`
  * 默认值: `""`
  * 描述: action 为 set 时写入剪贴板的字符串内容。

* **输出变量名 (`output_alias`)**
  * 类型: `string`
  * 默认值: `"clipboard_text"`
  * 描述: action 为 get 时接收剪贴板文本的变量名。常用预设：`clipboard_text`。

## 输出

* 类型: `string`
* 描述: 剪贴板获取的内容或设置操作状态。

## 使用示例

```json
{
    "tag": "MobileClipboard",
    "device": "auto",
    "action": "get",
    "output_alias": "clipboard_text"
}
```
