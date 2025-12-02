# DHT11 溫濕度偵測 (ESP32 nodemcu-32s)

此專案示範如何使用 Adafruit 的 DHT 函式庫，在 ESP32 (`nodemcu-32s`) 上讀取 DHT11 感測器（資料腳位接在 `GPIO19`），並每 3 秒將溫度與濕度輸出到序列埠。

**Hardware**
- **感測器**: DHT11
- **開發板**: nodemcu-32s (ESP32)

**接線**
- **VCC**: DHT11 VCC -> `3.3V` (ESP32 使用 3.3V)
- **GND**: DHT11 GND -> `GND`
- **DATA**: DHT11 DATA -> `GPIO19`
- **上拉電阻（建議）**: 若模組沒有內建，請在 `DATA` 與 `VCC` 之間接 5k–10k 上拉電阻。

注意: 避免將 DHT11 直接接到 5V（ESP32 IO 為 3.3V），以免損壞板子。

**軟體相依性**
- `platformio.ini` 已設定 `lib_deps` 以自動安裝以下函式庫：
  - `adafruit/Adafruit Unified Sensor`
  - `adafruit/DHT sensor library`

**編譯 / 上傳 (PowerShell)**
- 編譯並上傳到 `nodemcu-32s`:
```pwsh
pio run -e nodemcu-32s -t upload
```
- 使用 PlatformIO 監看序列埠（序列速率於 `platformio.ini` 設為 `115200`）:
```pwsh
pio device monitor -e nodemcu-32s
```

或者在 VS Code 中使用 PlatformIO 的「Upload」與「Monitor」按鈕來操作。

**程式行為**
- `src/main.cpp` 使用 Adafruit DHT 函式庫：
  - 感測器類型：`DHT11`
  - 資料腳位：`GPIO19`
  - 採樣間隔：每 `3000 ms`（3 秒）

**故障排除**
- 如果序列埠沒有任何輸出：確認 USB 連線、板子上電、以及 `env` 與平台設定是否正確。
- 如果讀值顯示 `Failed to read from DHT sensor!` 或 `nan`：檢查 DATA 接線、上拉電阻是否存在、以及感測器電源是否為穩定的 3.3V。第一次初始化時可在 `setup()` 增加 `delay(2000);`。
- 若使用長線，請嘗試縮短線長或增加上拉電阻值以提高訊號穩定性。

**後續擴充建議**
- 將讀值發送到 MQTT broker（例如 `mosquitto`）或 HTTP API
- 顯示到 OLED 螢幕（SSD1306）或記錄到 SD 卡
- 加入時間戳記與本地緩存以避免短暫連線中斷導致資料遺失

如果你要我把 README 加入更多範例（例如 MQTT 範例程式或 OLED 顯示），告訴我想要的目標，我可以幫你加入程式碼與相依設定。
