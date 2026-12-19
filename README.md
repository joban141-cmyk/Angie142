# 後中醫入學考・讀書追蹤

繁體中文的備考追蹤網站（單一 `index.html`，無需安裝、無需後端）。

## 功能
- **本週計畫**：可勾選、可直接修改的任務（每項 15–45 分鐘）、每週學習量目標區間、每週日晚上 7 點的下週排程（依工時分級自動產生）
- **今日練習**：普通化學計算題限時練習、英文生命科學／醫學短文閱讀
- **複習提醒**：艾賓豪斯間隔（第 1、2、4、7、15、30 天）
- **弱點分析**：各科正確率、錯因分布、錯題搜尋與篩選、CSV／JSON 匯出、依答題結果產生下週建議
- **備考藍圖**：65 週四階段架構、依每週工時調整讀書量、依補習班講義頁數的逐章進度表

## 部署到 GitHub Pages
1. 在 GitHub 建立新的 repository（例如 `tcm-study`，需設為 Public；私人 repo 的 Pages 需付費方案）。
2. 點 **Add file → Upload files**，上傳 `index.html` 與 `README.md`，按 **Commit changes**。
3. 到 **Settings → Pages**，Source 選 **Deploy from a branch**，Branch 選 `main`、資料夾選 `/ (root)`，按 **Save**。
4. 等待約 1–2 分鐘，網址會是 `https://<你的帳號>.github.io/<repository 名稱>/`。

## 注意事項
- 所有資料（任務、錯題、複習進度）只存在**使用網站的瀏覽器**（localStorage），不會上傳到 GitHub，也不會在不同裝置之間同步。
- 換網址（例如改 repository 名稱）或清除瀏覽器資料，資料就會消失。請定期用「弱點分析 → 匯出 JSON」備份。
- 網站字型使用 Google Fonts，需要網路連線；離線時會改用系統字型。
