# CCS Log Viewer

eTreego CCS 充電通訊紀錄分析工具。讀取 DC 充電樁 SECC 端的 V2G 測試紀錄（DIN SPEC 70121 / ISO 15118-2），繪製物理量曲線。

## 使用方式

單一 HTML 檔，不需安裝，可離線使用：

1. 下載 `index.html`，雙擊用瀏覽器（Chrome / Edge）開啟
2. 按「開啟紀錄檔 (.txt)」或直接把 .txt 拖進視窗，可一次載入多個檔案
3. 在左側勾選要顯示的物理量

## 功能

- 自動解析 `JSON representation of <Msg>` 格式的 V2G 訊息，物理量以 Value × 10^Multiplier 換算（W、Wh 自動轉為 kW、kWh）
- 不同單位各自一條 Y 軸；「跨訊息合併」把同一欄位在 PreCharge、CurrentDemand、WeldingDetection 中的值接成一條曲線；計算值 V×I 功率
- 背景標示充電階段（協商、絕緣檢測、預充、充電中、焊接檢測、結束），WARN/ERROR 以虛線標示
- 框選放大、滾輪縮放、Shift 或右鍵拖曳平移、雙擊重設；游標讀值
- Session 資訊：協定、EVCCID、EVSEID、SOC 起訖、EV/EVSE 上限、最大輸出電流與功率、估算能量、結束原因
- 訊息與事件列表，點選可跳到該時間並檢視完整 JSON
- 匯出 PNG、CSV（UTF-8 BOM，Excel 可直接開啟）
- 中文 / English 介面切換（右上角按鈕，會記住上次選擇）

## 紀錄格式

```
2026-11-08T05:40:53,800 INFO  [ConnectionThread-...] EXIficientCodec: JSON representation of CurrentDemandReq:
{"Header":{"SessionID":"..."},"Body":{"CurrentDemandReq":{...}}}
```

注意：紀錄中的 Req/Res 為抽樣記錄，數量不一定成對，因此每條曲線都依各自的時間點繪製。
