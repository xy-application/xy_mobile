# 视觉识别并点击文字 (`MobileVisualTap`)

一步完成 **零落盘截屏 → 本地 PP-OCRv6 找字 → 图像像素坐标到真机逻辑坐标自动等比换算 → 防风控随机抖动点击**。

适用于：
- **iOS 免签名 HID 模式**（AirPlay / QuickTime 任意缩放投屏窗口自动对齐 iPhone 逻辑坐标）
- **iOS WDA Retina `@2x`/`@3x` 真机**（自动将 `1170×2532` 截图坐标缩放至 `390×844` 逻辑触控点）
- **Android Flutter / Unity 游戏 / H5 / 小程序**等无原生控件树节点的页面

## 上下文输出变量
- `found`：`1`（找到）或 `0`（未找到）
- `matched_text`：命中的完整 OCR 行文本
- `element_xy`：换算后的真机逻辑点击坐标 `"tx, ty"`
- `image_xy`：原始截图中的像素坐标 `"px, py"`
- `last_image` / `last_vision_image`：最新原生 `Image` 领域对象
