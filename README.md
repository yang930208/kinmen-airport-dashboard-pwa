# 金門航空站歷年營運統計與季節性趨勢分析

國立金門大學 資訊工程學系 碩士班一年級｜資料科學期末報告（繁體中文互動式 PWA）。

繁體中文互動式 PWA：金門航空站 1999–2026 年（民國 88–115 年）旅客人數、航班起降架次、每月季節性、疫情前後比較與架次–旅客關聯性。

- 固定連結（GitHub Pages 啟用後）：https://yang930208.github.io/kinmen-airport-dashboard-pwa/
- 資料快照：2026-12-23 擷取；統計至 2026 年 10 月。
- 2026 年 11、12 月未公布，標示為缺失值，不計為零。
- 共 334 個有值月份、2 個缺失月份；每月加總與官方小計核對差異為 0。

## 原始資料來源

- 歷年旅客數：https://www.kma.gov.tw/BulletinBoard/StatPassenger.aspx?1=1&MenuID=423
- 歷年起降數：https://www.kma.gov.tw/BulletinBoard/StatFlight.aspx?1=1&MenuID=424&Print=1
- 歷年營運量統計總表：https://www.kma.gov.tw/BulletinBoard/StatTotal.aspx?1=1&MenuID=425

## 部署

GitHub Pages 採 branch 部署：Settings → Pages → Build and deployment → Deploy from a branch → `main` / `/ (root)`。
之後 push 到 `main` 即更新固定連結；本頁為靜態快照，不會自動跟隨官方資料更新。

## 檔案

- `index.html`：儀表板本體
- `manifest.webmanifest`、`sw.js`、`icons/icon.svg`：PWA 安裝與離線快取
- `data/data.json`：旅客與起降月資料（缺失值為 `null`）
- `data/eda_result.json`：EDA 計算結果
- `data/kinmen_airport_monthly_1999_2026.csv`：月資料（336 列，缺失月份數值留空）
- `data/kinmen_airport_annual_1999_2026.csv`：年度統計（28 列）
