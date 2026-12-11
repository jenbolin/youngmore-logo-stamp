# 漾沐美學 · 瑞醫 · Logo 貼標工具

線上版：**https://jenbolin.github.io/youngmore-logo-stamp/**

打開就有漾沐與瑞醫的 Logo，把 AI 生成的貼文圖丟進去、蓋上 Logo、下載原尺寸 PNG。
不需安裝、不需登入，**圖片完全不會上傳**，全部在你的瀏覽器裡處理。

## 用法

1. 拖曳圖片進去，或直接 `⌘V` 貼上（從 ChatGPT 複製圖最快）
2. 選 Logo（漾沐美學／漾沐診所全稱／瑞醫診所全稱）、調角落與大小
3. 填檔名，例如 `缺鋅貼文` → 輸出 `缺鋅貼文-1.png`、`-2.png`…
4. 一次多張可拖曳縮圖排順序，「下載全部」拿到一個 zip

也可以切到「純文字」模式，在角落放姓名或標題而不是 Logo。

## 這個 repo 是什麼

只有一個建置好的 `index.html`，Logo 以 base64 內嵌，供 GitHub Pages 提供服務。

**這裡不放原始碼。** 版面與建置流程在私有的工作庫 `clinic-marketing`
（`tools/logo-stamp/template.html` 與 `scripts/build_logo_stamp.py`）。
商標的向量原始檔也留在那裡，不放進公開 repo。

通用版（不含任何品牌、Logo 由使用者自行上傳）在 https://github.com/jenbolin/logo-stamp

## 更新方式

在私有庫重新建置後，把產出的 HTML 複製過來覆蓋 `index.html`，commit 並 push，
GitHub Pages 會自動更新。
