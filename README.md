# 解剖顯微鏡實體操作模擬器

給國中生物課使用的互動式解剖顯微鏡操作練習工具，讓學生同步比較機體調整與雙眼視野變化，建立眼距、眼焦、調焦、倍率與標本置中的操作概念。

目前版本為 **v3.2**。

## 線上使用

- 線上網站：[https://waterplant-hub.github.io/dissecting-microscope-simulator/](https://waterplant-hub.github.io/dissecting-microscope-simulator/)
- GitHub 儲存庫：[https://github.com/waterplant-hub/dissecting-microscope-simulator](https://github.com/waterplant-hub/dissecting-microscope-simulator)

支援手機直式操作，視野與對焦、移動、光源控制同步呈現；桌機保留機身與視野左右並列。

## 學習目標

- 認識解剖顯微鏡的雙眼目鏡、變倍、調焦輪、載物台與光源。
- 分辨「視野未融合」、「單眼模糊」與「整體未對焦」的差異。
- 練習眼距、眼焦與調焦輪的正確調整順序。
- 比較倍率切換後的視野範圍與影像細節。
- 將標本移至雙眼重合視野的中央。

## 練習內容

- **學生任務**：雙眼對焦、P 字置中與方向判斷、20／40 倍比較、葉片光源比較、低倍找螞蟻後高倍觀察，共五項任務。
- **自由操作**：自行更換標本、倍率與光源，觀察即時變化。
- **故障診斷**：依視野症狀判斷需要調整的部位。
- **操作紀錄**：回顧操作次數、提示使用與任務完成狀態。
- 提供 P 字、葉片與螞蟻等標本。

## 專案結構

- `index.html`：正式網站與模擬器的唯一入口，包含介面程式與內嵌圖像資源。
- `README.md`：專案用途、版本與發布紀錄。
- [v3.1 備份](https://waterplant-hub.github.io/dissecting-microscope-simulator/dissecting_microscope_simulator_v3.1.html)
- [v3.0 備份](https://waterplant-hub.github.io/dissecting-microscope-simulator/dissecting_microscope_simulator_v3.0.html)
- [v2.3 備份](https://waterplant-hub.github.io/dissecting-microscope-simulator/dissecting_microscope_simulator_v2.3.html)

## v3.2 更新

- 保留 v3.1 的操作介面、五關內容與通過條件，不要求登入或填寫姓名、班級。
- 各關分別統計檢查未通過次數、主要原因、提示次數與過關操作時間。未通過與原因是同一次檢查的兩種紀錄，不可相加。
- 切換模式或分頁隱藏時暫停單關計時，兩次互動之間最多計入 60 秒。時間僅在過關時記錄。

## v3.1 更新

- 第一關先呈現光源控制，視野下方顯示各項觀察進度。
- 倍率與葉片照明任務會保留兩張觀察影像，方便並排比較後作答。
- 故障診斷固定標本，學生可還原同一個故障再試。切換模式時會保留本次頁面內的練習進度。
- 螞蟻只開下燈時呈現輪廓，開上燈可觀察表面細節。

## v3.0 更新

- 修正 20→40 倍影像與位移的兩倍比例，目鏡圓框大小不變，影像保持正立、同方向移動。
- 改用 CSS 模糊效果，並抽查 macOS Safari 的清晰與離焦影像。
- 校正鏡座開關、上燈光束起點、下燈玻璃板光暈與載物台箭頭投影。
- 保留既有 GA4 評估 ID；本機預覽不送出統計事件。
- 完成 72 組操作組合、五項任務與八種視窗尺寸檢查。手機尺寸為模擬測試，尚未實測實體 iPhone。

檔案較大是因為圖像資源內嵌在單一 HTML 中，便於 GitHub Pages 與離線開啟。調整或壓縮資源後，需重新確認標本與顯微鏡圖像皆能正常顯示。

## 資料與使用分析

本模擬器不要求登入，也沒有姓名、班級或成績欄位。網站使用 Google Analytics 4 統計整體瀏覽與操作事件，作為課堂測試與介面改良參考；不主動傳送學生姓名或可直接識別學生身分的資料。

## 維護與發布

每次發布新版本時：

1. 以根目錄 `index.html` 作為正式版本，並同步更新頁面標題、畫面版號、頁尾版號與本 README。
2. 至少測試電腦與平板橫向版面，確認顯微鏡控制與即時視野能同時看見。
3. 完整走過入門練習，並抽查自由操作、故障診斷、三種標本與倍率切換。
4. 確認內嵌圖像沒有遺失、瀏覽器主控台沒有新的錯誤，再提交至 `main` 分支。
5. 等待 GitHub Pages 更新後，再開啟正式網址確認標題、版號與主要操作。

## 版權

© 2026 林顯豪規劃設計｜解剖顯微鏡實體操作模擬器｜v3.2
