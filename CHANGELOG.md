# Changelog

[繁體中文](CHANGELOG.zh-TW.md)

## v1.8.0

- A "What's new" window appears on the first launch of a new version, listing the changes since the version you last used, with an English / Chinese switch that is remembered
- New Changelog icon at the bottom right of the status bar to view the changes in every version at any time
- The changelog moved out of the README into `CHANGELOG.md` (English) and `CHANGELOG.zh-TW.md` (Traditional Chinese), both bundled with the program
- Layout ids now match the Device IDs the firmware reports (P4(V1), P4(V2), P4(V2R))
- When the connected device reports a Device ID that differs from the selected model, the Device ID in the title bar is highlighted, a warning is logged, and you are asked whether to continue or disconnect to check the Device model setting
- The Selected sensor panel shows the sensor's ADC / GPO pins (e.g. ADC03 / GPO12), or a dash when the layout does not define them
- New optional `pin_map` in the layout JSON, drawn cell for cell in the same shape as `map` so the wiring can be checked against the screen; a wrong line width, a bad token or a pin on an empty cell is reported as a layout error
- New `"enabled": false` in the layout JSON keeps a model in the Device model list but greyed out; if the model you last used is disabled, the first usable one is selected instead
- P4V1 and P4V2 are disabled for now, leaving P4V2R as the only selectable model
- Chinese text uses the system's CJK fonts (Microsoft JhengHei and others) instead of an embedded Chinese font
- The README is rewritten as a user guide for the released program, with an English version

## v1.7.0

- New High Resolution option in the "Features" menu: available only when the device reports support; when on, sensor readings go from integer mV to µV resolution (UART 0xB2)
- New reading unit switch (mV / µV) under View ▸ Unit, remembered between runs; mV shows three decimals and µV shows integers, applied to the sensor map, side panel, statistics table and chart Y axis. The menu is disabled while High Resolution is off, and readings stay integers
- Value text on the sensor map shrinks automatically to fit longer readings; the font size depends on the range limits, so it does not jump with the reading. Cells that are too small hide the text until you zoom in
- Recorded CSV files use the unit selected when recording starts (mV with three decimals, µV as integers); changing the display unit while recording does not affect the file. With High Resolution off, values stay integers
- New `value_unit` field in the CSV header (raw / mV / uV); `idle_value` and `adc_max` use the same unit. `baseline` is a calibration value and is not converted
- With High Resolution on, the SNR threshold scales with the resolution, so low-noise signals still show a value
- The simulator supports High Resolution, so you can preview it without a device
- Requires `uart-link` 0.7.0 or later

## v1.6.0

- New third tab "Bar Chart": one bar per sensor on the sensor map shows its current reading, colored with the sensor map's color scale (colors near idle are greyed and lightened so they stay visible on the dark background); sensors not placed on the layout are not drawn
- Order by row, by column or by sensor #, with gaps between rows / columns labeled R0.. / C0..
- Bars can start at 0, or extend up / down from the layout's `idle_value` (the Y axis keeps absolute readings)
- Y axis range can be Auto or Full scale (it expands temporarily when a reading exceeds the limit, then shrinks back)
- "Window min/max" overlays each sensor's min–max range within the current window
- Hover a bar to see the sensor, its position and reading; click to select that sensor
- The Charts tab is smoother with many sensors: traces are 1 px wide without antialiasing, and the statistics table refreshes at about 8 Hz
- Removed the trace legend; the Trace sparkline column in the statistics table is replaced by a color swatch column before the Sensor column showing each sensor's trace color; sorting by it brings checked sensors to the top
- The statistics table no longer re-sorts on every update, only when a column header is clicked, so rows stop jumping around
- Remaining Chinese tooltips are now in English, so the whole interface is in English

## v1.5.1

- Connect / Disconnect, Calibrate, Features and Record on the toolbar are now equal-width icon buttons with their labels moved to tooltips, saving space in narrow windows; while recording, Record turns into a dark red stop button
- "Baseline" is renamed "Calibrate" (the button actually sends the calibration command); the log message is now "Calibrated · N sensors"
- The sensor map's Diff, Calibration, Resistance and AI touches checkboxes moved into the "View" drop-down menu, which stays open while toggling so you can change several at once
- New resistance unit switch (Ω / kΩ) under View ▸ Resistance, remembered between runs; applied to the sensor map and statistics table, while the side panel always shows Ω
- Fixed the AI status text being pushed to the middle of the header

## v1.5.0

- New "Features" drop-down on the toolbar to turn firmware features on and off (currently Auto-Ranging): on connect it queries the features the device supports (0x84) and has enabled (0x85), and the checkboxes always follow what the device reports; the button is highlighted when any feature is on
- The Features menu is locked while recording, and enabled features are written to the `features` field in the CSV header
- With Auto-Ranging on, readings above the layout's `adc_max` continue on a cyan-to-purple over-range color scale (provisional limit 6000); the left half of the color bar is the normal range and the right half the over-range (not to scale), and saturation detection uses this limit too
- With older firmware (before protocol 0.6.0) that does not report features, the Features button stays disabled
- The simulator supports Auto-Ranging, so you can preview it without a device
- Requires `uart-link` 0.6.0 or later

## v1.4.4

- Narrower windows are supported: the minimum width drops from 1587 px to about 1114 px; the old single-row toolbar did not fit on many laptop screens
- Frame rate / Frames / Device ID / Firmware moved from the toolbar to the title bar and are always shown; the four values share an equal base width, the Device ID is always shown in full, and firmware versions longer than 24 characters are truncated with the full text on hover
- When the window is narrower than the full toolbar, a compact layout kicks in: Gain becomes a drop-down (synced with the buttons and locked while recording), the model menu shows short names, field spacing shrinks, and the Live tab's side panel hides to give the sensor map more room
- The title bar reserves room for the REC badge, the longest Device ID and the connection status text, so starting a recording or connecting does not widen the window
- Long sensor map subtitles and AI status text are truncated with "…", so incoming data no longer widens the window
- Fixed the window not shrinking to its minimum width on the first drag after launch

## v1.4.3

- Before the first frame arrives, the sensor map shows a neutral "—" grid instead of a solid saturated orange "0" (which was easy to mistake for every sensor bottoming out)
- Drop-downs get an arrow icon and look faded when disabled, so settings locked while connected are obvious at a glance
- The statistics table opens sorted by ascending sensor index
- Recording is more visible: the Record button shows a red dot and a timer, the title bar shows a REC badge, and the status bar turns dark red
- The tab bar now spans the full width with an underline; checkboxes no longer draw a darker background
- The rescan arrow and recording dot are now drawn with QPainter, fixing boxes shown for glyphs missing from the IBM Plex font

## v1.4.2

- The Gain buttons are locked while recording, so the gain recorded in the CSV header stays valid for the whole recording, with a tooltip explaining why
- The "Stop rec" button now has its own tooltip instead of reusing Record's
- The device model, COM port, rescan and baud rate are locked while connected, since changing them does not affect an open connection

## v1.4.1

- Fixed the app staying in the connected state after the device was unplugged: the uart_link receive thread ended on a read error but only logged the exception without notifying the UI; the worker now detects this and emits `connection_lost` to disconnect automatically
- The COM port list is polled every second as a second safeguard: if the connected port disappears from the list, the app disconnects
- The COM port drop-down updates as devices are plugged and unplugged, and reselects the last used port when it reappears, so reconnecting takes a single click
- Updates pause while the drop-down is open, so the list does not jump while you pick

## v1.4.0

- New full-screen toggle button and F11 shortcut
- The version number now shows in the in-app title bar instead of the window title
- Tooltips are themed so the full-screen button's hint is readable
- The sensor map can zoom out below fit-to-window (down to 0.8x), so small windows or full screen show the whole grid with margins
- New "Diff" checkbox: each cell shows the reading minus the layout's `idle_value` (0 / +1 / -1 …), making small changes from the untouched baseline easier to see; when on, the color bar end labels switch to the relative range (e.g. -1200 / +1200) while the colors stay the same
- Color bar labels have a fixed width, so toggling Diff does not shift the checkboxes in the header
- Map checkbox labels drop the word "Show" to save header space (e.g. "AI touches")

## v1.3.3

- ADC gain now uses `uart_link.AdcGain` instead of a local gain / code table, and gain multipliers come from `AdcGain.multiplier`
- The reported gain is decoded with `AdcGainResponse.gain_multiplier`; unknown codes still show a warning
- Requires `uart-link` 0.5.1 or later

## v1.3.2

- Record on the toolbar is now its own "Record" group, separated from Connect / Baseline by a divider, matching the Gain group
- New recording interval (ms) field: record one frame every N ms; 0 shows as "Every frame" and keeps the original record-every-frame behavior
- The recording interval is remembered, locked while recording, and written to the CSV header as `record_interval_ms`
- Recording schedules frames on a fixed cadence, so packet arrival jitter does not stretch the actual interval beyond the setting

## v1.3.1

- Streaming starts right after connecting, and the "Start stream" button is removed (current firmware does not implement Run/Stop commands yet); the simulator also streams right after starting
- StopRequest is no longer sent on connect and disconnect
- New red "danger" button style used for Disconnect, contrasting with the cyan Connect button

## v1.3.0

- The sensor map can overlay AI touch results (UART 0xB1): each finger reported by the firmware is marked with a fingertip-sized ring and crosshair, labeled with its contact ID, x/y (mm) and confidence, for easy comparison with the raw sensor values underneath
- Fingers with confidence below 50% are drawn faded; lifted fingers stay as a dashed ring that fades out within 0.4 s
- The map header shows the finger count, frame number and baseline status, with a new "AI touches" checkbox to hide the overlay
- New optional `touch_area` field in layout JSON maps mm coordinates to the grid; P4 layouts map the inner 20 x 12 cells to 107 x 59 mm, with (0, 0) at the top left
- Report Mode (0xA5) is logged in the Port log
- The simulator now generates two fingers, one of which lifts and lands periodically, so you can preview the overlay without a device
- Requires `uart-link` 0.5.0 or later

## v1.2.5

- The Port log panel now shows the plain-text log the device prints over the same UART, so you can compare it with sensor data without opening a separate serial terminal
- Device log lines use the primary text color (with special characters escaped), easy to tell apart from the tool's own messages
- The log is capped at 2000 lines so a chatty device does not flood it
- Requires `uart-link` 0.4.0 or later

## v1.2.4

- The sensor map can zoom and pan: the mouse wheel zooms around the cursor (1x–5x), and value and calibration text scale with the zoom
- When zoomed in, drag with the right or middle button to pan; double-click the right or middle button to reset zoom and pan
- New zoom out / zoom in / reset buttons at the bottom left
- Fixed zoom buttons being clipped at the edges

## v1.2.3

- New 64x and 128x ADC gain options
- New P4 V2R 16x16 sensor layout

## v1.2.2

- Fixed label (QLabel) backgrounds, now transparent, so panels no longer show darker boxes behind them
- Updated the p4v2 layout's sensor map to the mirrored orientation

## v1.2.1

- Remembers the last used model, COM port, baud rate and recording folder, and fills them in on the next launch

## v1.2.0

- New raw data recording: the "Record" button streams every received frame to a CSV file
- The CSV header records metadata (model, layout positions, gain, baseline), followed by `t_ms` and one column per sensor in device order
- Recording stops automatically on disconnect, model change or exit

## v1.1.0

- New calibration min / max values, with a Calib column in the statistics table
- Summary statistics count only sensors actually placed on the layout
- The statistics table and CSV export exclude sensors not on the layout

## v1.0.0

- First official release
- Checks GitHub Releases for a new version at startup; the update dialog offers a link and a "Later" button
- Shows resistance values; uncalibrated baselines are treated as NaN
- New application icon
- The window title and packaged output (exe name, zip) include the version number
- Sensor layouts load from JSON files, preferring the user-editable layout folder
- Sensor heat map, calibration cell display, device ID display, ADC gain and idle value handling
