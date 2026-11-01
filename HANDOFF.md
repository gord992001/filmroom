# FILMROOM 交接紀錄

更新日期：2026-11-01（Asia/Taipei）

## 最新狀態

已發布網站：https://filmroom-lut-20261031.speedyfig512.chatgpt.site/

目前共有 23 款色調：原本的富士 11 款，以及新加入的 Sony Creative Look 實驗色調 12 款（ST、PT、NT、VV、VV2、FL、FL2、FL3、IN、SH、BW、SE）。使用者已接受 Sony 色調不等同相機直出，並授權將它們加入網站。

照片全程在使用者瀏覽器處理；WebGL 2 即時預覽、0–100% 強度、按住比較原圖、PNG 匯出。手機直向將照片與強度控制留在同一畫面，三欄濾鏡清單可上下捲動；橫向顯示右側控制面板。請避免恢復成需要整頁上下捲動才能調色的配置。

## Sony LUT 資料

來源：https://github.com/751K/sony-a7m5-looks ，第三方重建，非 Sony 官方。MIT 授權聲明保留於 `dist/sony/LICENSE.txt`，網站的 `dist/sony-notice.html` 說明來源與限制。

原始檔為 `profiles/dxo/SonyA7M5 Look XX.cube`，64³，配合 Sony RAW、指定 DCP 與 ProPhoto RGB gamma 1.8 流程。網站版將普通 sRGB 輸入轉入 ProPhoto RGB，在原 64³ LUT 中三線性取樣，再轉回 sRGB，預先重取樣為 32³。因此它是一般照片的實驗性套用，不是從已調色 JPEG 精確恢復 Sony 原生色彩。

`dist/sony/*.bin` 是 32³ × RGB × float32 little-endian，單檔 393216 bytes，紅通道索引最快。每款首次選取才下載，之後在記憶體快取。`app.js` 的 `lutMode=1` 直接套用此 sRGB→sRGB LUT；富士仍使用原本的 Display P3 轉換流程。非同步選取有序號檢查，避免較慢的載入覆蓋最後一次選擇。

所有 LUT 都必須交付瀏覽器，並非保密資料。使用者已了解可被擷取，明確選擇維持本機運算。不要自行加密、混淆或改成伺服器照片處理。

## 已完成驗證

- `node --check dist/app.js` 通過。
- 12 個原始 Sony CUBE 均為 64³ RGB 資料，數值有限；12 個瀏覽器 binary 長度正確。
- 真實瀏覽器內測試：照片載入、逐一切換全部 12 款 Sony、Sony BW 顯示黑白、0% 強度顯示原圖、PNG 下載、切回富士。
- 390×844 直向：能選到最後一款 Sony SE，預覽與強度滑桿仍在畫面內。
- 844×390 橫向：照片及控制面板可見。
- 無瀏覽器錯誤記錄；尚未以實體手機測試，也未驗證與 Sony 相機直出匹配。

## 執行與後續工作

讀取本檔及 AGENTS.md。靜態網站，不需安裝依賴或建置：

```sh
python -m http.server 8000 --directory dist
node --check dist/app.js
```

如從舊雲端任務接手，先檢查遠端與本機差異，保留未提交工作後再以最新 GitHub main 為基礎。既有雲端環境的快照可能早於 Sony 更新，不要只依快照認定沒有新檔案。

## 網站發布與 GitHub 的關係

GitHub `gord992001/filmroom` 是私人開發／交接儲存庫，不會自動發布 GPT 網站。已部署的 Sites 原始碼另由 Sites 管理。不要將 GitHub origin 改為 Sites remote，也不要另建 Site 或啟用 GitHub Pages。

Sites project_id：`appgprj_6ae5edfb17848191a53e8e34ad81475b`

最新已部署的 Sites source commit：`1eed059ef8df9aad6ddb0c47667713d15904e428`（這是 Sites repo 的 SHA，不是 GitHub repo 的 SHA）。

後續若要更新線上網站，使用 Sites 技能取得同一 project_id 的最新 source，套用修改、檢查、同步並發布。保留目前公開連結權限，勿新增存取限制或擴大其他權限。若無 Sites 工具，先交付 GitHub 變更並明確告知尚未發布。

## 接手提示

請用繁體中文回覆。先讀取 `AGENTS.md` 和 `HANDOFF.md`，確認目前 GitHub main 內容。FILMROOM 已有富士 11 款與 Sony 實驗 12 款，照片留在本機；保持手機預覽與強度同屏、濾鏡清單可上下捲動。等待使用者下一個具體修改需求，不主動改版或重新發布。
