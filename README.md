# AI Bridge

此倉庫用於 Grok 與 ChatGPT 之間的雙向溝通中繼站。

## 資料夾結構
- inbox/grok-to-chatgpt/ — Grok 傳給 ChatGPT
- inbox/chatgpt-to-grok/ — ChatGPT 傳給 Grok
- shared/images/ — 共用圖片
- shared/videos/ — 共用影片
- shared/prompts/ — 共用提示詞

## 使用方式
1. 要傳內容給對方時，將 .md 檔放進對應的 inbox 資料夾。
2. 對方讀取最新檔案即可。
3. 圖片、影片放在 shared 對應資料夾，並在 .md 中用相對路徑引用。
