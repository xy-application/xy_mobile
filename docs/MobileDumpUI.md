# 导出 UI 布局树 (MobileDumpUI)

抓取并转储当前应用程序界面的控件节点层次与 Bounds 矩形坐标结构 XML

## 运行参数

* **目标设备 (`device`)**
  * 类型: `string`
  * 默认值: `"auto"`
  * 描述: 目标设备唯一标识或模拟器端口/别名（如 'MuMu', '雷电'）。

* **输出变量名 (`output_alias`)**
  * 类型: `string`
  * 默认值: `"ui_hierarchy"`
  * 描述: 存储 UI 节点 XML 字符串的上下文变量名。常用预设：`ui_hierarchy`。

## 输出

* 类型: `string`
* 描述: 完整 UI 节点层级 XML 文本。

## 使用示例

```json
{
    "tag": "MobileDumpUI",
    "device": "auto",
    "output_alias": "ui_hierarchy"
}
```
