# 記憶星海（加密版）

- 網址：https://sailingkay.github.io/whale-memory-sea/
- 內容：肥魚陳伯（年輕陳伯）的記憶星圖
- **已用 AES-256-GCM 加密**，數據以密文形式存放於 index.html
- 密碼：不寫在這裡

## 技術

- PBKDF2-SHA256（210,000 次）→ AES-256-GCM
- 瀏覽器用 WebCrypto 解密，解密前畫面上只有登入框
- 金鑰只存在於輸入密碼後的記憶體中，不會儲存

## 注意

密碼是四位數字，離線暴力破解只需幾分鐘。這層加密只擋「隨手點進來的人」，
擋不住有心的攻擊者。真正的私密內容不要放進來。

由 C:\Users\saili\OneDrive\Documents\deepseek-harness\default-workspace\memory\build-locked.mjs 生成。