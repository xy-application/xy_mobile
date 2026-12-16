# 移动端文件传输 (MobileTransferFile)

在电脑本地与移动设备存储目录之间双向传输文件或文件夹

## 运行参数

* **目标设备 (`device`)**
  * 类型: `string`
  * 默认值: `"auto"`
  * 描述: 目标设备唯一标识或模拟器端口/别名（如 'MuMu', '雷电'）。

* **传输方向 (`direction`)**
  * 类型: `string`
  * 默认值: `"push"`
  * 描述: 传输方向，`push` (上传至设备) 或 `pull` (从设备下载)。常用预设：`push`, `pull`。

* **电脑本地路径 (`local_path`)**
  * 类型: `string`
  * 默认值: `""`
  * 描述: PC 宿主机文件或文件夹路径。

* **手机设备路径 (`remote_path`)**
  * 类型: `string`
  * 默认值: `"/sdcard/Download/"`
  * 描述: 移动设备内部存储路径。

## 输出

* 类型: `string`
* 描述: 文件传输结果或错误信息。

## 使用示例

```json
{
    "tag": "MobileTransferFile",
    "device": "auto",
    "direction": "push",
    "local_path": "C:\\images\\photo.png",
    "remote_path": "/sdcard/Download/photo.png"
}
```
