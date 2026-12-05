[README.txt](https://github.com/user-attachments/files/35905399/README.txt)
拓荒之地圖鑑｜GitHub Pages 精簡部署包

檔案：
- index.html：圖鑑頁面
- data.json.gz：壓縮後的完整圖鑑資料

部署：
1. 將 index.html 與 data.json.gz 一起放在 GitHub repository 根目錄（或同一個子資料夾）。
2. GitHub repository → Settings → Pages。
3. 選擇部署分支與資料夾（通常 main / root）。
4. 開啟 Pages 網址。

注意：
- 不要只上傳 index.html；data.json.gz 必須與它在同一資料夾。
- 請透過 GitHub Pages 網址開啟，不要直接用 file:// 開啟，因為瀏覽器會限制 fetch。
- 本版本使用瀏覽器 DecompressionStream('gzip') 解壓縮，需使用較新的 Chrome、Edge、Firefox 或 Safari。
