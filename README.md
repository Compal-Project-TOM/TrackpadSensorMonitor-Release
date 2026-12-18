# Trackpad Sensor Monitor

透過 UART 即時顯示 Trackpad 感測器數據的桌面監控程式。把每個感測器的讀值依實際擺放位置畫成熱圖，
並提供波形、統計表、長條圖、AI 觸控結果疊加與原始數據錄製，方便調校韌體與分析感測器行為。

- [版本紀錄](CHANGELOG.zh-TW.md)
- 程式內也看得到：新版本第一次開啟時會跳出這一版的改動，狀態列右下角的圖示可打開所有版本的紀錄
- English version: [see below](#english)

## 下載與安裝

1. 到 [Releases](https://github.com/Compal-Project-TOM/TrackpadSensorMonitor-Release/releases/latest) 下載最新的 `TrackpadSensorMonitor_vX.Y.Z.zip`
2. 解壓縮後執行資料夾內的 `TrackpadSensorMonitor_vX.Y.Z.exe`，不需要安裝

程式啟動時會檢查是否有新版本，有的話會跳出提示並附下載連結。升級時直接下載新的 zip 即可；
若改過 `layouts/` 裡的版面檔，請手動把改動搬到新版的資料夾。

## 快速開始

1. 在工具列選擇 **Device model**（裝置型號）、**COM 埠** 與 **鮑率**（預設 1500000）
2. 按 **Connect** 連線，連線後立即開始串流
3. 在不觸碰的狀態下按 **Calibrate**，取得每個感測器的校正基準
4. 需要保存數據時按 **Record**，選好 CSV 檔案位置後開始錄製，再按一次停止

沒有接裝置時選擇 `(simulated)` 的埠即可用模擬資料預覽所有功能。
上次使用的型號、COM 埠、鮑率與錄製資料夾會被記住，下次開啟自動帶入。

## 主要功能

### Live Sensors

- 感測器熱圖：依版面檔的位置畫出每個感測器，色階以閒置值（無觸碰時的理論讀值）為中心
- View 選單可切換 Diff（相對閒置值的差值）、Calibration、Resistance（Ω / kΩ）、AI touches 與讀值單位（mV / µV）
- 滑鼠滾輪縮放、右鍵或中鍵拖曳平移，雙擊右鍵或中鍵重設
- 點選感測器後，側邊面板顯示它的讀值、Δ、Vpp、σ、SNR、校正值、電阻與 ADC / GPO 腳位
- AI 觸控疊加：標示韌體回報的每根手指位置、接觸 ID 與信心度
- Port log 面板同時顯示程式訊息與裝置輸出的文字 log

### Charts & Statistics

- 勾選感測器（最多 6 個）顯示即時波形
- 統計表列出每個感測器在目前視窗內的 Now、Min、Max、Mean、Vpp、σ 與校正值（可切換為電阻），可排序並匯出 CSV

### Bar Chart

- 每個感測器一根長條，可依列、行或感測器編號排列
- 長條原點可選 0 或閒置值，Y 軸可選 Auto 或 Full scale，可疊加視窗內的 min–max 範圍

### 裝置控制

- **Gain**：切換 ADC 增益，連線時以裝置回報為準
- **Features**：開關韌體功能（Auto-Ranging、High Resolution），只有裝置回報支援的項目可以勾選
- 錄製期間會鎖定 Gain 與 Features，確保 CSV 檔頭記錄的設定在整份記錄中都有效

### 原始數據錄製

- 將收到的影格寫成 CSV，可設定錄製間隔（0 為每個影格都記錄）
- 檔頭記錄型號、版面位置、增益、開啟的功能、讀值單位與校正基準等設定資訊
- 可直接用 Excel 開啟

### 介面

- 支援全螢幕（F11）與窄視窗：視窗變窄時自動切換為精簡版面
- 標題列顯示 Frame rate、Frames、Device ID 與韌體版本；裝置回報的 Device ID 與所選型號不符時會警告

## 自訂感測器版面

每個型號是 `layouts/` 資料夾裡的一個 JSON 檔，定義感測器數量、擺放位置、量程、閒置值與 ADC / GPO 腳位等。
新增型號或調整位置只要用文字編輯器修改這個檔案，重開程式就會生效。

解壓後的資料夾內有兩份 `layouts/`：

```
TrackpadSensorMonitor_vX.Y.Z/
├─ TrackpadSensorMonitor_vX.Y.Z.exe
├─ layouts/          ← 改這裡，重開程式就生效
└─ _internal/
   └─ layouts/       ← 隨附的預設值，別動
```

程式優先讀 exe 旁邊那份。啟動時 Port log 第一行會印出實際讀取的目錄，格式錯誤的檔案會被跳過並在 log 中說明原因。
欄位說明請見同一個 `layouts/` 資料夾裡的 `README.md`。

## 系統需求

- Windows 10 / 11（64 位元）
- 透過 USB 轉 UART 連接的 Trackpad 裝置（沒有裝置也可用模擬資料預覽）

---

## English

A desktop monitor that shows Trackpad sensor data over UART in real time. Each sensor's reading is drawn as a heat map
at its physical position, with traces, a statistics table, a bar chart, an AI touch overlay and raw data recording,
to help tune firmware and analyze sensor behavior.

- [Changelog](CHANGELOG.md)
- Also in the app: the first launch of a new version shows what changed, and the icon at the bottom right of the status bar opens the changelog for every version

### Download and install

1. Download the latest `TrackpadSensorMonitor_vX.Y.Z.zip` from [Releases](https://github.com/Compal-Project-TOM/TrackpadSensorMonitor-Release/releases/latest)
2. Unzip it and run `TrackpadSensorMonitor_vX.Y.Z.exe` in the folder; no installation needed

The app checks for a new version at startup and shows a notice with a download link if there is one. To upgrade, just
download the new zip; if you edited layout files in `layouts/`, copy your changes into the new version's folder by hand.

### Quick start

1. On the toolbar, pick the **Device model**, **COM port** and **baud rate** (default 1500000)
2. Click **Connect**; streaming starts right after connecting
3. Without touching the trackpad, click **Calibrate** to capture each sensor's reference
4. To save data, click **Record**, choose where to save the CSV file, and click it again to stop

Without a device, pick the `(simulated)` port to preview every feature with simulated data.
The last used model, COM port, baud rate and recording folder are remembered and filled in on the next launch.

### Main features

#### Live Sensors

- Sensor heat map: every sensor is drawn at its position from the layout file, with the color scale centered on the idle value (the expected reading with no touch)
- The View menu toggles Diff (difference from the idle value), Calibration, Resistance (Ω / kΩ), AI touches and the reading unit (mV / µV)
- Zoom with the mouse wheel, pan by dragging with the right or middle button, and double-click the right or middle button to reset
- Click a sensor to see its reading, Δ, Vpp, σ, SNR, calibration value, resistance and ADC / GPO pins in the side panel
- AI touch overlay: marks each finger reported by the firmware with its position, contact ID and confidence
- The Port log panel shows both the app's messages and the text log printed by the device

#### Charts & Statistics

- Check sensors (up to 6) to show live traces
- The statistics table lists each sensor's Now, Min, Max, Mean, Vpp, σ and calibration value (switchable to resistance) over the current window, sortable and exportable to CSV

#### Bar Chart

- One bar per sensor, ordered by row, by column or by sensor number
- Bars start at 0 or at the idle value, the Y axis can be Auto or Full scale, and each sensor's min–max range over the window can be overlaid

#### Device control

- **Gain**: switches the ADC gain; on connect it follows what the device reports
- **Features**: turns firmware features on and off (Auto-Ranging, High Resolution); only features the device reports as supported can be checked
- Gain and Features are locked while recording, so the settings recorded in the CSV header stay valid for the whole recording

#### Raw data recording

- Writes received frames to a CSV file, with an adjustable recording interval (0 records every frame)
- The header records the model, layout positions, gain, enabled features, reading unit, calibration reference and other settings
- Opens directly in Excel

#### Interface

- Full screen (F11) and narrow windows are supported: a compact layout kicks in when the window gets narrow
- The title bar shows the frame rate, frame count, Device ID and firmware version, with a warning when the reported Device ID does not match the selected model

### Custom sensor layouts

Each model is a JSON file in the `layouts/` folder that defines the sensor count, positions, range, idle value, ADC / GPO pins and more.
To add a model or move sensors, edit the file in a text editor and restart the app.

The unzipped folder has two copies of `layouts/`:

```
TrackpadSensorMonitor_vX.Y.Z/
├─ TrackpadSensorMonitor_vX.Y.Z.exe
├─ layouts/          ← edit this one; restart the app to apply
└─ _internal/
   └─ layouts/       ← bundled defaults, do not edit
```

The app reads the copy next to the exe first. At startup, the first line of the Port log shows which folder was read;
files with errors are skipped and the reason is shown in the log.
The fields are described in `README.md` inside the same `layouts/` folder (in Chinese).

### System requirements

- Windows 10 / 11 (64-bit)
- A Trackpad device connected through a USB-to-UART adapter (without one, you can preview with simulated data)
