# 純 CSS 畫面呈現 — 給後端工程師的實戰指南

使用 [Slidev](https://sli.dev/) 製作的 CSS 教學簡報，專為後端工程師設計。

## 如何開啟

```bash
# 安裝依賴
npm install

# 啟動開發模式（瀏覽器會自動開啟）
npm run dev
```

開啟後前往 http://localhost:3030 即可瀏覽簡報。

## 內容大綱

### 基礎篇

1. **CSS 是什麼？** — CSS 角色、語法基礎、三種撰寫方式
2. **CSS 選擇器** — 基本選擇器、組合選擇器、偽類、屬性選擇器
3. **CSS 權重** — Specificity 計算規則、`!important` 的使用與注意事項
4. **單位系統** — px、%、rem、em、vh/vw 的差異與選擇時機

### 排版篇

5. **Box Model** — content / padding / border / margin、`box-sizing` 差異
6. **Display 屬性** — block / inline / inline-block 的行為差異
7. **Position 定位** — static / relative / absolute / fixed / sticky 五種模式
8. **CSS 變數** — Custom Properties 定義、作用域、fallback
9. **Flexbox 排版** — 軸線觀念、對齊、flex 屬性、實戰範例
10. **總結與資源** — 重點回顧、推薦學習資源

## 其他指令

```bash
# 建置靜態網站
npm run build

# 匯出 PDF
npm run export
```
