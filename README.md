# FINAL-Project24
# KAOSOUNG｜走透透，呷飽飽

高雄 Fooooooooooooooood 美食導覽網站，使用 HTML、CSS、JavaScript 製作。

## 功能

- 像素風開始畫面：閃爍按鈕、會看著游標的黑貓
- 彩蛋：點標題 KASOUNG，掉下的 O 會開啟打磚塊（Esc 結束）
- 資料夾分頁：炸物類、點心類、可以當正餐的，共 14 間店
- Google 地圖嵌入與導航連結、照片放大預覽
- 導覽精靈「咪勾」：跟隨游標、拖曳下墜反彈、隨機推薦店家
- 只能打字的搜尋欄與會逃跑的搜尋按鈕
- 回到標題畫面

字體、標題圖和搜尋欄圖片已嵌在 `index.html` 內。

## 店家照片

檔名需小寫，依下列順序：

| 檔名 | 店家 |
|---|---|
| shop01 | 儀文的店鹽酥雞 |
| shop02 | 吉羊薯薯 新堀江店 |
| shop03 | 家家香炸雞 |
| shop04 | 胖嘟嘟の鬆餅 |
| shop05 | Coppefactory x 安居咖啡 |
| shop06 | 亨利蛋糕‧點心小舖 |
| shop07 | 朵朵手作甜點 |
| shop08 | 加熊賀羅宋專賣(高雄富民店) |
| shop09 | 綠之屋 |
| shop10 | 維克美食坊-墨西哥捲餅 |
| shop11 | 富川號 |
| shop12 | 阿邊麵食 |
| shop13 | 珍珍珍日本拉麵 |
| shop14 | 北平楊寶寶蒸餃 總店 |

## 修改店家

在 `index.html` 搜尋店名即可修改文字。新增、刪除或調換店家時，`const embeds=[...]` 的地圖順序要一起調整。照片依順序編號，檔名也要跟著改。

## 部署到 GitHub Pages

1. 將檔案上傳到 repository 根目錄。
2. 進入 Settings → Pages。
3. Source 選 Deploy from a branch，分支選 `main`，資料夾選 `/ (root)`。

## 注意事項

- 地圖需要網路連線。
- 店家地址與營業狀況可能變動，出發前請再確認。

## 素材

- 字體：[Cubic 11（俐方體 11 號）](https://github.com/ACh-K/Cubic-11)，SIL Open Font License 1.1
- 地圖：Google Maps
