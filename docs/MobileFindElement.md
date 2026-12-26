# 查找 UI 元素与提取文本 (`MobileFindElement`)

基于 `quick-xml` 真实 XML 解析查找 Android 界面中的控件节点，提取文本、无障碍描述（`content-desc`，适配闲鱼等 Flutter 应用）、矩形范围与中心坐标。未找到节点时不中断流程，适合与 `If` 条件节点配合实现长驻守护状态机。

## 参数说明

| 参数 | 类型 | 默认值 | 说明 |
| :--- | :--- | :--- | :--- |
| `device` | String | `auto` | 目标真机序列号或设备别名 |
| `selector_type` | String | `contains_text` | `contains_text` / `text` / `resource_id` / `content_desc` / `regex` / `class_name` |
| `selector_value` | String | `""` | 匹配文本、正则模式或控件 ID |
| `index` | Number | `0` | 多节点命中时的序号 |
| `clickable_only` | Bool | `false` | 仅匹配 `clickable="true"` 的节点 |
| `package_filter` | String | `""` | 仅匹配指定包名（如 `com.taobao.idlefish`） |
| `ui_xml` | String | `""` | 可复用前序 `MobileDumpUI` 产物避免重复抓取 |
| `output_alias` | String | `mobile_element` | 接收完整匹配 JSON 的上下文变量名 |

## 上下文输出变量

- `found`：`1`（找到）或 `0`（未找到）
- `match_count`：匹配总数
- `element_text` / `element_desc`：选中节点的 `text` / `content-desc`
- `element_xy`：中心点坐标 `"cx, cy"`，可直接传给 `MobileTap`
- `element_bounds`：原始矩形 `"[x1,y1][x2,y2]"`
