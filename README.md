# 機關島大冒險

給孩子練習圖形推理的網頁遊戲。主畫面是一整座島的地圖：六個機關地區（各四道門加一個大門守衛）、尋寶灣、石像棋場、港口、燈塔、市集、故事屋，出海還有鸚鵡島、怪怪島、蹺蹺板島、滾球島，另外藏著 9 間祕密房間；題目會念出來，不計時、不扣分。

## 放上 GitHub Pages
1. 建立一個新的 repository，把這個資料夾裡的所有檔案拖進上傳頁（`index.html` 要在最外層）。
2. Settings → Pages → Source 選 Deploy from a branch，Branch 選 `main`、`/ (root)`，按 Save。
3. 等一兩分鐘，網址是 `https://你的帳號.github.io/repository名稱/`。

## 在 iPad 離線玩
1. 連網時用 Safari 打開上面的網址，等右下角出現「可以離線玩了」。
2. 分享 → 加入主畫面。
3. 從主畫面的圖示打開一次，再等到「可以離線玩了」，之後沒有網路也能玩。

遊戲進度只存在那台裝置上。

## 題目來源與授權
- 自製題庫 640 題。
- 「看例子變變看」54 題，改編自 [ARC-AGI](https://github.com/fchollet/ARC-AGI)（Apache 2.0）、[Mini-ARC](https://github.com/ksb21ST/Mini-ARC)（Apache 2.0）、[ConceptARC](https://github.com/victorvikram/ConceptARC)（MIT）。配色改過，選項是另外做的。
- 「九宮格圖案」34 題來自 [MaRs-IB](https://osf.io/g96f4/)：Chierchia, Fuhrmann et al. (2019), *Royal Society Open Science* 6(10):190232，CC BY-NC 3.0，**只能非商業使用**。圖片合併、換底色、黃色調深、選項重排。
- 字型 Noto Sans CJK TC（SIL Open Font License 1.1），只保留用到的字。
- 授權全文在 `LICENSE-*.txt`。

## 檔案
`index.html` 是遊戲本體，`d1.js`…`d5.js` 是圖片、聲音和字型（切成小檔），`sw.js` 負責離線。
