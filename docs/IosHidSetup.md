# iOS 免越狱、免签名硬件 HID + 视觉自动化指南 (`IosHidDriver`)

`IosHidDriver` 通过 **ESP32-C3 / ESP32-S3 BLE HID** 或 **USB HID 硬件桥接器** 将控制指令以物理鼠标/触控板/键盘信号发送给 iPhone，配合投屏窗口/HTTP 画面捕获直通 `xy_ai` 零落盘 OCR 与 `xy_image` 模板匹配：
- **零越狱、零 Xcode、零 7 天重签**，支持 Windows / Linux / macOS 全平台直接控制 iPhone 真机。
- **物理级外设输入，无 WDA / App 注入特征**，适合闲鱼、小红书、TikTok 等强风控场景 7×24h 挂机。

---

## 1. 设备地址 (`device`) URI 语法

所有通用动作（`MobileTap`、`MobileSwipe`、`MobileInput`、`MobileScreenCap`、`MobileStartApp`、`MobileStopApp`、`MobileDeviceGuard`、`MobileDevices`）统一在 `device` 字段填写 `hid://` URI：

| 传输方式 | 示例 URI | 说明 |
| :--- | :--- | :--- |
| **USB 串口 (Windows)** | `hid://COM3?w=390&h=844&screen=window:AirPlay` | 通过 USB 数据线连接 ESP32-C3/S3 串口，同时抓取桌面 AirPlay 投屏窗口 |
| **USB 串口 (Linux/macOS)** | `hid:///dev/ttyUSB0?baud=115200&screen=window:QuickTime` | 指定波特率与 QuickTime 镜像窗口 |
| **Wi-Fi / 局域网 TCP** | `hid://192.168.1.120:9000?w=390&h=844&screen=window:乐播投屏` | 无线控制局域网内的 ESP32 BLE HID 节点 |
| **低延迟 UDP** | `hid://udp/192.168.1.120:9001?w=390&h=844` | 极简低延迟局域网控制 |
| **相对鼠标模式** | `hid://COM3?mode=rel&scale=1.0&screen=window:AirPlay` | 适用于仅实现标准相对 BLE 鼠标的硬件（自动回左上角归零） |
| **中文剪贴板协同** | `hid://192.168.1.120:9000?screen=http://127.0.0.1:9100/shot.png&pasteboard=http://127.0.0.1:9101/clip` | 写入中文卡密至协同剪贴板桥后自动触发物理 `Cmd+V` 粘贴 |

### 查询参数说明
- `w` / `h`：iPhone 逻辑坐标宽高（如 iPhone 14/15 为 `390 x 844`，Pro Max 为 `430 x 932`）。
- `mode`：`abs`（默认，绝对触控/绝对指针 `0..32767`，零漂移）或 `rel`（相对鼠标）。
- `scale`：`mode=rel` 下的鼠标灵敏度比例系数（默认 `1.0`）。
- `screen`：`MobileScreenCap` 画面来源：
  - `window:<窗口标题关键字>`（推荐：直接截取 QuickTime / 爱思投屏 / 乐播 / AirServer / HDMI 采集卡窗口）
  - `http://<url>`（HTTP PNG/JPEG 截图接口）
  - `display:<显示器名>`（专用副屏/采集卡画面）
  - `file:<本地图片路径>`
- `pasteboard`：可选 HTTP 剪贴板同步接口，配合 `MobileInput` 实现中文/多行卡密自动 `Cmd+V`。

---

## 2. iPhone 端一次性设置（约 1 分钟）

1. 打开 **设置 → 蓝牙**，配对刷好固件的 ESP32 设备（默认蓝牙名 `XY-iOS-HID`）。
2. 打开 **设置 → 辅助功能 → 触控 → 辅助触控（AssistiveTouch）→ 开启**（并在底部关闭“执行触控手势”干扰项，将跟踪灵敏度调至适中）。
3. 打开 **设置 → 辅助功能 → 键盘 → 全键盘控制**（支持 `Cmd+H` 回桌面、`Cmd+Space` Spotlight 唤起 App、`Cmd+A`/`Cmd+V` 快捷编辑）。
4. 打开 **设置 → 显示与亮度 → 自动锁定 → 永不**，并在控制中心锁定竖屏方向。
5. 将 iPhone 画面通过 AirPlay / 爱思投屏 / QuickTime / HDMI 采集卡投到电脑屏幕，并在 `device` URI 中配置 `screen=window:<窗口标题>`。

---

## 3. `xy_hid_v1` JSON-Line 硬件通信协议

单条指令以 `\n` 结尾的 JSON 发送，硬件端执行完成后返回一行 JSON 响应：

```json
// 1. 健康检查
-> {"cmd":"PING"}
<- {"ok":true,"fw":"xy-esp32-ble-hid-1.0","ble_connected":true,"mode":"abs","width":390,"height":844,"battery":100}

// 2. 绝对坐标点击（同时携带逻辑坐标 x/y 与 15-bit 归一化绝对坐标 nx/ny 0..32767）
-> {"cmd":"TAP","x":195,"y":722,"nx":16384,"ny":28019,"hold_ms":40}
<- {"ok":true}

// 3. 长按
-> {"cmd":"LONG_PRESS","x":195,"y":722,"nx":16384,"ny":28019,"duration_ms":800}
<- {"ok":true}

// 4. 平滑滑动
-> {"cmd":"SWIPE","x1":195,"y1":700,"x2":195,"y2":200,"nx1":16384,"ny1":27166,"nx2":16384,"ny2":7762,"duration_ms":300,"steps":18}
<- {"ok":true}

// 5. 相对鼠标移动 (mode=rel)
-> {"cmd":"MOVE_REL","dx":20,"dy":-10,"buttons":1}
<- {"ok":true}

// 6. ASCII 键盘输入 / 单键 / 组合键 (Cmd+V, Cmd+A, Cmd+H, Cmd+Space)
-> {"cmd":"TEXT","text":"xianyu"}
-> {"cmd":"KEY","key":"ENTER"}
-> {"cmd":"KEY_COMBO","modifiers":["GUI"],"key":"v"}
<- {"ok":true}
```

---

## 4. ESP32-C3 / ESP32-S3 参考固件（Arduino / PlatformIO）

依赖开源库：`ArduinoJson` + `ESP32-BLE-Combo`（或 `NimBLE-Arduino` 绝对指针描述符）。将下列参考代码烧录至 ESP32 后，插上电脑 USB（或连接局域网 Wi-Fi）即可直接被 `xy_mobile` 的 `hid://COMx` 或 `hid://<IP>:9000` 驱动：

```cpp
// Reference ESP32 BLE HID Bridge speaking xy_hid_v1 over USB Serial (115200) & Wi-Fi TCP (:9000)
#include <Arduino.h>
#include <ArduinoJson.h>
#include <WiFi.h>
#include <BleCombo.h>

static const char* WIFI_SSID = ""; // Optional: fill to enable hid://<IP>:9000 TCP mode
static const char* WIFI_PASS = "";
WiFiServer tcpServer(9000);

void handleJsonLine(const String& line, Stream& replyStream) {
  StaticJsonDocument<512> doc;
  if (deserializeJson(doc, line)) {
    replyStream.println("{\"ok\":false,\"error\":\"invalid_json\"}");
    return;
  }
  const char* cmd = doc["cmd"] | "";
  if (strcmp(cmd, "PING") == 0) {
    StaticJsonDocument<256> out;
    out["ok"] = true;
    out["fw"] = "xy-esp32-ble-hid-1.0";
    out["ble_connected"] = Keyboard.isConnected();
    out["mode"] = "rel"; // Switch to "abs" when using an Absolute Digitizer HID descriptor
    out["battery"] = 100;
    serializeJson(out, replyStream);
    replyStream.println();
    return;
  }
  if (!Keyboard.isConnected()) {
    replyStream.println("{\"ok\":false,\"error\":\"ble_not_connected\"}");
    return;
  }
  if (strcmp(cmd, "MOVE_REL") == 0) {
    int dx = doc["dx"] | 0;
    int dy = doc["dy"] | 0;
    int btns = doc["buttons"] | 0;
    if (btns & 1) Mouse.press(MOUSE_LEFT); else Mouse.release(MOUSE_LEFT);
    if (dx != 0 || dy != 0) Mouse.move(dx, dy);
    replyStream.println("{\"ok\":true}");
  } else if (strcmp(cmd, "TEXT") == 0) {
    const char* text = doc["text"] | "";
    Keyboard.print(text);
    replyStream.println("{\"ok\":true}");
  } else if (strcmp(cmd, "KEY") == 0) {
    const char* key = doc["key"] | "";
    if (strcmp(key, "ENTER") == 0) Keyboard.write(KEY_RETURN);
    else if (strcmp(key, "BACKSPACE") == 0 || strcmp(key, "DEL") == 0) Keyboard.write(KEY_BACKSPACE);
    else if (strcmp(key, "ESC") == 0) Keyboard.write(KEY_ESC);
    else if (strcmp(key, "WAKEUP") == 0) Keyboard.write(KEY_LEFT_SHIFT);
    replyStream.println("{\"ok\":true}");
  } else if (strcmp(cmd, "KEY_COMBO") == 0) {
    JsonArray mods = doc["modifiers"].as<JsonArray>();
    for (const char* m : mods) {
      if (strcmp(m, "GUI") == 0) Keyboard.press(KEY_LEFT_GUI);
      else if (strcmp(m, "CTRL") == 0) Keyboard.press(KEY_LEFT_CTRL);
      else if (strcmp(m, "SHIFT") == 0) Keyboard.press(KEY_LEFT_SHIFT);
      else if (strcmp(m, "ALT") == 0) Keyboard.press(KEY_LEFT_ALT);
    }
    const char* k = doc["key"] | "";
    if (strcmp(k, "space") == 0) Keyboard.press(' ');
    else if (strcmp(k, "tab") == 0) Keyboard.press(KEY_TAB);
    else if (strlen(k) == 1) Keyboard.press(k[0]);
    delay(35);
    Keyboard.releaseAll();
    replyStream.println("{\"ok\":true}");
  } else {
    replyStream.println("{\"ok\":false,\"error\":\"unsupported_cmd\"}");
  }
}

void setup() {
  Serial.begin(115200);
  Keyboard.begin();
  Mouse.begin();
  if (strlen(WIFI_SSID) > 0) {
    WiFi.begin(WIFI_SSID, WIFI_PASS);
    tcpServer.begin();
  }
}

void loop() {
  if (Serial.available()) {
    String line = Serial.readStringUntil('\n');
    line.trim();
    if (line.length() > 0) handleJsonLine(line, Serial);
  }
  WiFiClient client = tcpServer.available();
  if (client && client.connected()) {
    String line = client.readStringUntil('\n');
    line.trim();
    if (line.length() > 0) handleJsonLine(line, client);
    client.stop();
  }
}
```
