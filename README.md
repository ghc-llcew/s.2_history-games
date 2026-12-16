# 歷史科遊戲網站 — GitHub Pages 部署說明（老師用）

這是「歷史科遊戲」網站的部署包，解壓後可直接上載到 GitHub，並以 GitHub Pages 免費發布。學生掃描 QR code 或開啟連結，即可直接進入遊戲，不需要登入、不需要安裝任何軟件。

網站包含：

| 頁面 | 路徑 |
|---|---|
| 歷史科遊戲主頁 | `index.html`（網站首頁） |
| 法國大革命溫習大冒險 | `french-revolution-quiz/index.html` |
| 革命領袖抉擇 | `revolution-leader/index.html` |

兩款遊戲均為中英對照、適合中二學生，遊戲內設有返回主頁連結。

---

## 一、建立 GitHub Repository（只需做一次）

1. 登入 [github.com](https://github.com)，如未有帳戶，先免費註冊一個。
2. 按右上角 **＋ → New repository**。
3. **Repository name** 建議填：`history-games`
   - 名稱會成為網址的一部分，請勿隨意更改，否則網址和 QR code 都要重做。
4. Visibility 選 **Public**（GitHub Pages 免費版需要公開 repository）。
5. 不要勾選「Add a README file」等選項（本部署包已有自己的檔案，避免衝突）。
6. 按 **Create repository**。

## 二、上載部署包檔案

1. 先把收到的 ZIP 檔**解壓**，你會看到以下檔案和資料夾（注意：`index.html` 應該直接在解壓後的第一層，不要多一層外層資料夾）：

   ```
   index.html
   README.md
   .nojekyll
   french-revolution-quiz/index.html
   revolution-leader/index.html
   qr-codes/README.md
   ```

2. 在剛建立的 repository 頁面，按 **uploading an existing file**（或 Add file → Upload files）。
3. 把解壓後的**全部檔案和資料夾**拖入上載區（包括隱藏檔 `.nojekyll`；如果拖放時遺漏了 `.nojekyll`，可在 GitHub 按 Add file → Create new file，檔名填 `.nojekyll`，內容留空後提交）。
4. 在下方 Commit changes 按 **Commit changes**，等待上載完成。
5. 回到 repository 首頁檢查：根目錄應直接見到 `index.html`，以及 `french-revolution-quiz`、`revolution-leader` 兩個資料夾。

> 小提示：GitHub 網頁上載單次有檔案數量和大小限制，本部署包檔案很少，正常可一次過上載。

## 三、開啟 GitHub Pages

1. 在 repository 頁面上方按 **Settings**。
2. 左邊選單選 **Pages**。
3. 在 **Build and deployment → Source** 選 **Deploy from a branch**。
4. Branch 選 **main**，資料夾選 **/ (root)**，按 **Save**。
5. 等待約 1–3 分鐘，重新整理 Pages 設定頁，頁面頂部會顯示網站已發布的網址。

## 四、預期網址

把 `<username>` 換成你的 GitHub 用戶名：

- **主頁：** `https://<username>.github.io/history-games/`
- **法國大革命溫習大冒險：** `https://<username>.github.io/history-games/french-revolution-quiz/`
- **革命領袖抉擇：** `https://<username>.github.io/history-games/revolution-leader/`

例如用戶名是 `mrchan`，主頁就是 `https://mrchan.github.io/history-games/`。

## 五、發布後必做測試

正式上課前，請先完成以下測試：

1. 用**學校網絡**開啟主頁，確認 `github.io` 沒有被學校網絡過濾封鎖。
2. 用**學生實際會用的裝置**（平板／手提電腦／手機）分別開啟兩款遊戲。
3. 逐款按「開始遊戲（開音樂）」和「靜音開始」，確認能進入第一題／第一張卡。
4. 試按遊戲左上方的「← 返回歷史科主頁」，確認能回到主頁再進入另一款遊戲。
5. 試玩至結算頁，確認完成碼能正常產生和複製（完成碼仍交到你原有的 Google Form 統計參與人數）。

如學校網絡封鎖了 `github.io`，請聯絡學校 IT 同事放行，或暫時繼續用 Google Sites 版本上課。

## 六、更新遊戲（網址和 QR code 不用變）

日後收到新版遊戲檔案時：

1. 進入 repository，打開對應資料夾：
   - 溫習大冒險 → `french-revolution-quiz`
   - 革命領袖抉擇 → `revolution-leader`
2. 按 **Add file → Upload files**，上載新版檔案，檔名必須保持 `index.html`，選擇覆蓋／取代舊檔後 Commit。
3. 等待約 1–3 分鐘，GitHub Pages 會自動重新發布。
4. **網址不變，之前印好的 QR code 可以繼續使用**，不用重新列印。
5. 如畫面仍顯示舊版，請強制重新整理（Ctrl + F5）或清除瀏覽器快取再試。

更新主頁的方法相同：在 repository 根目錄上載新版 `index.html` 覆蓋即可。

## 七、QR Code

QR code 必須等待 GitHub 用戶名和 repository 名稱確定、網站成功發布後，才按**最終真實網址**產生，不要用範本網址產生。詳細做法和三個網址範本見 `qr-codes/README.md`。

建議準備三個 QR code：

- 一個主頁 QR code（貼在課室／派發給學生，學生自行選遊戲）
- 每款遊戲各一個專屬 QR code（該堂只玩一款時，一掃直接開始）

## 八、重要注意事項

- **網站是公開的**：任何人有連結都可以進入。不要在網站放學生姓名、學號名單、成績、未獲授權的教科書掃描圖或其他個人資料。遊戲本身和完成碼不含個人資料，可以放心使用。
- 完成碼收集仍用 Google Form 進行，做法不變；請勿把載有學生資料的 Google Sheet 連結放上這個公開網站。
- 不要更改 repository 名稱或資料夾名稱，否則網址會改變，QR code 需要全部重做。
- 建議保留一份本部署包和每次更新的舊版檔案作備份，方便需要時還原。
