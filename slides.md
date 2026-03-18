---
theme: seriph
background: https://images.unsplash.com/photo-1507721999472-8ed4421c4af2?w=1920
title: 純 CSS 畫面呈現 — 給後端工程師的實戰指南
info: |
  ## 純 CSS 畫面呈現
  給後端工程師的實戰指南

  由前端團隊製作
class: text-center
drawings:
  persist: false
transition: slide-left
mdc: true
monaco: true
---

# 純 CSS 畫面呈現

給後端工程師的實戰指南

<div class="abs-br m-6 flex gap-2">
  <a href="https://developer.mozilla.org/zh-TW/docs/Web/CSS" target="_blank" class="text-xl slidev-icon-btn opacity-50 !border-none !hover:text-white">
    <carbon-document />
    MDN CSS 文件
  </a>
</div>

---
transition: fade-out
layout: center
---

# 📋 今天的旅程

<div class="grid grid-cols-2 gap-6 mt-8 text-lg">
<div>

### 基礎篇

1. CSS 是什麼？
2. CSS 選擇器
3. CSS 權重
4. 單位系統

</div>
<div>

### 排版篇

5. Box Model
2. Display 屬性
3. Position 定位
4. CSS 變數
5. Flexbox 排版
6. 總結與資源

</div>
</div>

---
layout: section
---

# 01 — CSS 是什麼？

Cascading Style Sheets

---

# CSS 的角色

<div class="grid grid-cols-3 gap-8 mt-8">
<div class="text-center p-6 rounded-xl bg-blue-500/10 border border-blue-500/30">
  <div class="text-5xl mb-4">🦴</div>
  <h3 class="text-blue-400 font-bold">HTML</h3>
  <p class="text-sm mt-2 opacity-75">結構 & 內容</p>
  <p class="text-xs mt-1 opacity-50">「這是一個按鈕」</p>
</div>
<div class="text-center p-6 rounded-xl bg-green-500/10 border border-green-500/30">
  <div class="text-5xl mb-4">🎨</div>
  <h3 class="text-green-400 font-bold">CSS</h3>
  <p class="text-sm mt-2 opacity-75">外觀 & 排版</p>
  <p class="text-xs mt-1 opacity-50">「按鈕是藍色圓角的」</p>
</div>
<div class="text-center p-6 rounded-xl bg-yellow-500/10 border border-yellow-500/30">
  <div class="text-5xl mb-4">⚡</div>
  <h3 class="text-yellow-400 font-bold">JavaScript</h3>
  <p class="text-sm mt-2 opacity-75">行為 & 互動</p>
  <p class="text-xs mt-1 opacity-50">「點按鈕會送出表單」</p>
</div>
</div>

<div class="mt-8 text-center opacity-60 text-sm">

CSS = **C**ascading **S**tyle **S**heets（階層式樣式表）

</div>

---

# CSS 語法基礎

一條 CSS 規則由三個部分組成

```css
selector {
  property: value;
}
```

<div class="mt-6">

```css {monaco}
/* 試試看！修改下面的值 */
h1 {
  color: #3b82f6;
  font-size: 32px;
  font-weight: bold;
  text-align: center;
}
```

</div>

<div class="mt-4 grid grid-cols-3 gap-4 text-sm">
<div class="p-3 rounded bg-blue-900/30">

**Selector（選擇器）**<br>
找到要套用樣式的元素

</div>
<div class="p-3 rounded bg-green-900/30">

**Property（屬性）**<br>
要改變什麼，如 `color`

</div>
<div class="p-3 rounded bg-yellow-900/30">

**Value（值）**<br>
改成什麼，如 `#3b82f6`

</div>
</div>

---

# 三種寫 CSS 的方式

<div class="grid grid-cols-3 gap-6 mt-6">

<div>

### 1. Inline Style

直接寫在元素上

```html
<p style="color: red;">
  Hello
</p>
```

<div class="text-xs mt-2 text-orange-400">⚠️ 維護困難，盡量避免</div>

</div>
<div>

### 2. Internal CSS

寫在 `<style>` 標籤內

```html
<style>
  p { color: red; }
</style>
```

<div class="text-xs mt-2 text-yellow-400">📄 適合單頁或小專案</div>

</div>
<div>

### 3. External CSS

獨立的 `.css` 檔案

```html
<link rel="stylesheet"
      href="style.css">
```

<div class="text-xs mt-2 text-green-400">✅ 推薦！易維護、可快取</div>

</div>
</div>

---
layout: section
---

# 02 — CSS 選擇器

Selectors — 找到你想改的元素

---

# 基本選擇器

<div class="grid grid-cols-2 gap-6 mt-4">
<div>

```css {monaco}
/* 元素選擇器 — 選中所有 p 標籤 */
p {
  color: #e2e8f0;
}

/* Class 選擇器 — 選中 class="highlight" */
.highlight {
  background: #fbbf24;
  color: #000;
}

/* ID 選擇器 — 選中 id="title" */
#title {
  font-size: 24px;
}

/* 通用選擇器 — 選中所有元素 */
* {
  margin: 0;
  padding: 0;
}
```

</div>
<div class="text-sm">

| 選擇器 | 語法 | 範例 |
|---------|------|------|
| 元素 | `element` | `p`, `div`, `h1` |
| Class | `.className` | `.card`, `.btn` |
| ID | `#idName` | `#header` |
| 通用 | `*` | `*` |

<div class="mt-4 p-3 rounded bg-amber-900/30 text-amber-300 text-xs">

💡 **實務建議：** 優先使用 class 選擇器。ID 有唯一性限制，而元素選擇器影響範圍太大。

</div>

</div>
</div>

---

# 組合選擇器

<div class="mt-4">

```css {monaco}
/* 後代選擇器 — nav 裡面「所有層」的 a */
nav a {
  text-decoration: none;
}

/* 子代選擇器 — ul 的「直接」子元素 li */
ul > li {
  list-style: square;
}

/* 相鄰兄弟 — 緊跟在 h2 後面的第一個 p */
h2 + p {
  font-size: 18px;
}

/* 通用兄弟 — h2 後面「所有」同層 p */
h2 ~ p {
  color: gray;
}
```

</div>

<div class="mt-4 text-sm opacity-75">

| 組合方式 | 符號 | 說明 |
|----------|------|------|
| 後代 | `A B` | A 裡面任意層的 B |
| 子代 | `A > B` | A 的直接子元素 B |
| 相鄰兄弟 | `A + B` | 緊跟在 A 後的 B |
| 通用兄弟 | `A ~ B` | A 後面同層的所有 B |

</div>

---

# 偽類選擇器

根據元素「狀態」來選擇

```css {monaco}
/* 滑鼠懸停 */
.btn:hover {
  background: #2563eb;
  transform: translateY(-2px);
}

/* 第一個子元素 */
li:first-child {
  font-weight: bold;
}

/* 第 N 個子元素（偶數） */
tr:nth-child(even) {
  background: #1e293b;
}

/* 聚焦狀態 */
input:focus {
  border-color: #3b82f6;
  outline: none;
}
```

<div class="mt-4 p-3 rounded bg-blue-900/30 text-sm">

💡 常用偽類：`:hover`, `:focus`, `:active`, `:first-child`, `:last-child`, `:nth-child(n)`, `:not()`

</div>

---

# 屬性選擇器

根據 HTML 屬性來選擇

```css {monaco}
/* 有 type 屬性的 input */
input[type] {
  border: 1px solid #ccc;
}

/* type 精確等於 "email" */
input[type="email"] {
  border-color: #3b82f6;
}

/* href 開頭是 "https" */
a[href^="https"] {
  color: green;
}

/* href 結尾是 ".pdf" */
a[href$=".pdf"] {
  color: red;
}

/* class 包含 "card" */
div[class*="card"] {
  border-radius: 8px;
}
```

---
layout: section
---

# 03 — CSS 權重

Specificity — 誰說了算？

---

# 為什麼樣式會被覆蓋？

當多條規則同時作用在 `<div class="parent"><div id="child" class="child">` 上，誰贏？

```css {monaco}
.child                          { color: blue;   }  /* 0-0-1-0 */
.parent .child                  { color: green;  }  /* 0-0-2-0 */
.parent #child                  { color: orange; }  /* 0-1-1-0 */
div.parent > div#child.child    { color: purple; }  /* 0-1-2-2 */
```

```html
<!-- inline style -->
<div style="color: gold;">                           /* 1-0-0-0 */
```

```css
.child { color: pink !important; }                   /* !important 最優先 */
```

<div class="mt-4 flex items-center justify-center gap-3 flex-wrap">
  <div class="text-center p-3 rounded-lg bg-pink-500/20 border border-pink-500/50">
    <div class="text-xl font-bold text-pink-400">!important</div>
    <div class="text-xs mt-1 opacity-50">.child { !important }</div>
  </div>
  <div class="text-xl opacity-30">></div>
  <div class="text-center p-3 rounded-lg bg-yellow-500/20 border border-yellow-500/50">
    <div class="text-xl font-bold text-yellow-400">1-0-0-0</div>
    <div class="text-xs mt-1 opacity-50">inline style</div>
  </div>
  <div class="text-xl opacity-30">></div>
  <div class="text-center p-3 rounded-lg bg-purple-500/20 border border-purple-500/50">
    <div class="text-xl font-bold text-purple-400">0-1-2-2</div>
    <div class="text-xs mt-1 opacity-50">div.parent > div#child.child</div>
  </div>
  <div class="text-xl opacity-30">></div>
  <div class="text-center p-3 rounded-lg bg-orange-500/20 border border-orange-500/50">
    <div class="text-xl font-bold text-orange-400">0-1-1-0</div>
    <div class="text-xs mt-1 opacity-50">.parent #child</div>
  </div>
  <div class="text-xl opacity-30">></div>
  <div class="text-center p-3 rounded-lg bg-green-500/20 border border-green-500/50">
    <div class="text-xl font-bold text-green-400">0-0-2-0</div>
    <div class="text-xs mt-1 opacity-50">.parent .child</div>
  </div>
  <div class="text-xl opacity-30">></div>
  <div class="text-center p-3 rounded-lg bg-blue-500/20 border border-blue-500/50">
    <div class="text-xl font-bold text-blue-400">0-0-1-0</div>
    <div class="text-xs mt-1 opacity-50">.child</div>
  </div>
</div>

---

# 權重計算規則

<div class="grid grid-cols-2 gap-8 mt-6">
<div>

### 等級制（不能進位！）

```
inline style  →  1-0-0-0
ID            →  0-1-0-0
class / 偽類  →  0-0-1-0
element       →  0-0-0-1
```

<div class="mt-4 p-3 rounded bg-red-900/30 text-sm text-red-300">

⚠️ **11 個 class 也贏不了 1 個 ID！**<br>
等級之間不能進位，就像上校再多也不是將軍。

</div>

</div>
<div>

### 計算範例

```css
/* 0-0-0-1 */
p { }

/* 0-0-1-1 */
p.intro { }

/* 0-1-1-1 */
#main .intro p { }

/* 0-1-2-1 */
#main .intro p.highlight { }
```

</div>
</div>

---

# !important — 最後的王牌

```css {monaco}
.btn {
  background: blue;
}

.btn {
  background: red !important; /* 我最大！ */
}

/* 只有另一個 !important 能覆蓋 !important */
.btn.primary {
  background: green !important; /* 我更大 */
}
```

<div class="mt-6 p-4 rounded-lg bg-red-900/20 border border-red-500/30">

### 🚨 為什麼要避免 `!important`

- 破壞正常的權重規則，讓 CSS 變得難以預測
- 一旦開始用，就會陷入「!important 互蓋」的惡性循環
- 正確做法：**提高選擇器的權重等級**，而不是直接用 `!important`

</div>

<div class="mt-3 text-sm opacity-60">

🔧 工具推薦：[Specificity Calculator](https://specificity.keegan.st/) — 線上計算選擇器權重

</div>

---
layout: section
---

# 04 — 單位系統

px, %, rem, em, vh, vw

---

# CSS 單位一覽

<div class="grid grid-cols-2 gap-6 mt-4">
<div>

### 絕對單位

```css {monaco}
/* px — 像素，固定不變 */
.box {
  width: 200px;
  height: 100px;
  font-size: 16px;
}
```

<div class="mt-2 text-sm opacity-60">

適合：邊框、小間距、固定尺寸元素

</div>

### 相對於父元素

```css
/* % — 相對於父元素 */
.child {
  width: 50%;    /* 父元素寬度的一半 */
  padding: 10%;  /* 父元素寬度的 10% */
}
```

</div>
<div>

### 相對於文字

```css
/* rem — 相對於根元素 (html) 的 font-size */
/* 預設 html font-size = 16px */
.text {
  font-size: 1.5rem;  /* = 24px */
  margin: 2rem;       /* = 32px */
}

/* em — 相對於「自身」的 font-size */
.box {
  font-size: 20px;
  padding: 1.5em;     /* = 30px */
}
```

### 相對於視窗

```css
/* vw / vh — 視窗寬度 / 高度的 1% */
.hero {
  width: 100vw;   /* 整個視窗寬 */
  height: 100vh;  /* 整個視窗高 */
}
```

</div>
</div>

---

# 單位怎麼選？

<div class="mt-6">

| 場景 | 推薦單位 | 原因 |
|------|----------|------|
| 字體大小 | `rem` | 統一基準，使用者可調整 |
| 間距 (padding/margin) | `rem` 或 `px` | `rem` 有彈性，`px` 精準 |
| 寬度 | `%` 或 `vw` | 響應式佈局 |
| 全螢幕區塊 | `vh` / `vw` | 填滿視窗 |
| 邊框 / 陰影 | `px` | 固定視覺效果 |
| 行高 | 無單位數值 | `line-height: 1.5` 最佳 |

</div>

<div class="mt-6 p-4 rounded-lg bg-blue-900/20 border border-blue-500/30 text-sm">

💡 **實務心法**：先用 `rem` 當預設，只在需要精確控制時用 `px`，需要響應式時用 `%` 或 `vw/vh`。

</div>

---
layout: section
---

# 05 — Box Model

每個元素都是一個盒子

---

# Box Model 結構

<div class="grid grid-cols-2 gap-8 mt-4">
<div>

由內到外四層：

```
┌─────────────────────────────┐
│          margin              │
│  ┌───────────────────────┐  │
│  │       border           │  │
│  │  ┌─────────────────┐  │  │
│  │  │    padding        │  │  │
│  │  │  ┌───────────┐  │  │  │
│  │  │  │  content   │  │  │  │
│  │  │  └───────────┘  │  │  │
│  │  └─────────────────┘  │  │
│  └───────────────────────┘  │
└─────────────────────────────┘
```

</div>
<div>

```css {monaco}
.card {
  /* 內容區域的寬高 */
  width: 300px;
  height: 200px;

  /* 內邊距 — 內容與邊框的距離 */
  padding: 20px;

  /* 邊框 */
  border: 2px solid #3b82f6;

  /* 外邊距 — 與其他元素的距離 */
  margin: 16px;

  /* 背景色只到 padding 區域 */
  background: #1e293b;
}
```

</div>
</div>

---

# box-sizing 差異

這是初學者最常踩的坑！

<div class="grid grid-cols-2 gap-8 mt-6">
<div>

### content-box（預設）

```css
.box {
  box-sizing: content-box;
  width: 300px;
  padding: 20px;
  border: 2px solid blue;
}
/* 實際佔寬 = 300 + 20*2 + 2*2 = 344px 😱 */
```

<div class="mt-2 text-red-400 text-sm">width 只算 content</div>

</div>
<div>

### border-box ✅ 推薦

```css
.box {
  box-sizing: border-box;
  width: 300px;
  padding: 20px;
  border: 2px solid blue;
}
/* 實際佔寬 = 300px（含 padding + border）✅ */
```

<div class="mt-2 text-green-400 text-sm">width 包含 padding + border</div>

</div>
</div>

<div class="mt-6 p-3 rounded bg-green-900/30 text-sm">

💡 **最佳實踐**：在全域 CSS 最頂部加上這段，一勞永逸：

```css
*, *::before, *::after {
  box-sizing: border-box;
}
```

</div>

---
layout: section
---

# 06 — Display 屬性

元素怎麼排列？

---

# block vs inline vs inline-block

<div class="grid grid-cols-3 gap-6 mt-6">
<div>

### block

```css
display: block;
```

- 佔滿整行寬度
- 會換行
- 可設定寬高
- `div`, `p`, `h1` 預設

</div>
<div>

### inline

```css
display: inline;
```

- 只佔內容寬度
- 不會換行
- **不能**設定寬高
- `span`, `a`, `em` 預設

</div>
<div>

### inline-block

```css
display: inline-block;
```

- 只佔內容寬度
- 不會換行
- **可以**設定寬高
- 兩者的混合體

</div>
</div>

<div class="mt-8">

```css {monaco}
/* 試試把 display 改成 block / inline / inline-block 看看差異 */
.tag {
  display: inline-block;
  width: 100px;
  height: 40px;
  background: #3b82f6;
  margin: 4px;
  text-align: center;
  line-height: 40px;
}
```

</div>

---

# 常見元素的預設 Display

<div class="grid grid-cols-2 gap-8 mt-6">
<div>

### Block 元素

| 元素 | 用途 |
|------|------|
| `<div>` | 通用容器 |
| `<p>` | 段落 |
| `<h1>`~`<h6>` | 標題 |
| `<ul>`, `<ol>`, `<li>` | 列表 |
| `<form>` | 表單 |
| `<header>`, `<footer>` | 語意區塊 |

</div>
<div>

### Inline 元素

| 元素 | 用途 |
|------|------|
| `<span>` | 通用行內容器 |
| `<a>` | 連結 |
| `<strong>`, `<em>` | 粗體、斜體 |
| `<img>` | 圖片 (inline) |
| `<input>` | 輸入欄位 |
| `<button>` | 按鈕 (inline-block) |

</div>
</div>

<div class="mt-6 p-3 rounded bg-amber-900/30 text-sm text-amber-300">

💡 你可以用 `display` 屬性覆蓋任何元素的預設值，例如讓 `<a>` 變成 block。

</div>

---
layout: section
---

# 07 — Position 定位

把元素放在你想要的位置

---

# 五種定位模式

```css {monaco}
.box {
  /* 試試切換不同的 position 值 */
  position: relative;
  top: 20px;
  left: 30px;
}
```

<div class="grid grid-cols-2 gap-6 mt-6 text-sm">
<div>

| 值 | 說明 |
|------|------|
| `static` | 預設，依照正常排列 |
| `relative` | 相對自己原本位置偏移 |
| `absolute` | 相對最近的非 static 祖先定位 |
| `fixed` | 相對視窗固定不動 |
| `sticky` | 滾動到門檻值時「黏住」 |

</div>
<div>

### 搭配方向屬性

```css
top: 20px;     /* 距離上方 */
right: 10px;   /* 距離右方 */
bottom: 0;     /* 距離下方 */
left: 30px;    /* 距離左方 */
```

<div class="mt-2 text-amber-300">

⚠️ 只有非 `static` 時，方向屬性才會生效

</div>

</div>
</div>

---

# relative + absolute 實戰組合

這是最常用的定位技巧

```css {monaco}
/* 父元素設 relative 當作定位基準 */
.card {
  position: relative;
  width: 300px;
  height: 200px;
  background: #1e293b;
  border-radius: 12px;
}

/* 子元素設 absolute 定位在父元素內 */
.badge {
  position: absolute;
  top: -8px;
  right: -8px;
  width: 24px;
  height: 24px;
  background: #ef4444;
  border-radius: 50%;
}
```

<div class="mt-4 p-3 rounded bg-blue-900/30 text-sm">

💡 **口訣**：父 relative 子 absolute。常見用途：徽章、關閉按鈕、浮層 overlay、tooltip。

</div>

---

# fixed 與 sticky

<div class="grid grid-cols-2 gap-8 mt-6">
<div>

### fixed — 釘在視窗上

```css
/* 固定在畫面頂部的導覽列 */
.navbar {
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  z-index: 100;
}
```

<div class="text-sm mt-2 opacity-75">

不隨頁面滾動，常用於 navbar、回到頂部按鈕。

</div>

</div>
<div>

### sticky — 滾到就黏住

```css
/* 表格的欄位標題 */
.table-header {
  position: sticky;
  top: 0;
  background: #0f172a;
  z-index: 10;
}
```

<div class="text-sm mt-2 opacity-75">

正常排列，滾動到 `top: 0` 時黏住。常用於表頭、側邊選單。

</div>

</div>
</div>

<div class="mt-6 p-3 rounded bg-amber-900/30 text-sm text-amber-300">

⚠️ `sticky` 需要父元素有足夠高度才會有效果，且父元素不能是 `overflow: hidden`。

</div>

---
layout: section
---

# 08 — CSS 變數

Custom Properties — 讓樣式可維護

---

# 定義與使用變數

```css {monaco}
/* 在 :root 定義全域變數 */
:root {
  --primary: #3b82f6;
  --secondary: #64748b;
  --radius: 8px;
  --spacing: 16px;
}

/* 用 var() 取用變數 */
.btn {
  background: var(--primary);
  border-radius: var(--radius);
  padding: var(--spacing);
  color: white;
}

.card {
  border: 1px solid var(--secondary);
  border-radius: var(--radius);
  padding: var(--spacing);
}
```

<div class="mt-4 p-3 rounded bg-green-900/30 text-sm">

💡 改一個變數，所有引用的地方同時更新！就像程式裡的常數。

</div>

---

# 變數的作用域與 fallback

```css {monaco}
:root {
  --color: blue;
}

.dark-section {
  /* 區域覆蓋 — 只在這個元素和子元素內生效 */
  --color: lightblue;
}

.text {
  /* 使用 fallback — 當變數不存在時的備用值 */
  color: var(--color);
  font-size: var(--text-size, 16px);  /* 如果 --text-size 未定義，用 16px */
}
```

<div class="mt-6 p-4 rounded-lg bg-blue-900/20 border border-blue-500/30">

### 實際應用場景

- **主題切換**：暗色/亮色模式只需切換 `:root` 的變數值
- **間距系統**：統一管理 `--spacing-sm`, `--spacing-md`, `--spacing-lg`
- **品牌色彩**：`--brand-primary`, `--brand-secondary` 一處定義全站使用
- **元件客製化**：每個元件可以有自己的區域變數

</div>

---
layout: section
---

# 09 — Flexbox 排版

一維佈局的神器

---

# Flexbox 核心觀念

<div class="grid grid-cols-2 gap-8 mt-4">
<div>

### 兩個角色

```css
/* 容器 (Container) */
.container {
  display: flex;
}

/* 項目 (Items) — 容器的直接子元素 */
.item {
  /* 自動變成 flex item */
}
```

### 兩條軸線

- **主軸 (Main Axis)**：項目排列的方向
- **交叉軸 (Cross Axis)**：垂直於主軸

</div>
<div>

```
flex-direction: row (預設)

主軸 →→→→→→→→→→→→→
┌────┐ ┌────┐ ┌────┐
│ 1  │ │ 2  │ │ 3  │  ↕ 交叉軸
└────┘ └────┘ └────┘


flex-direction: column

主軸 ↓
┌──────────────┐
│      1       │  ↔ 交叉軸
├──────────────┤
│      2       │
├──────────────┤
│      3       │
└──────────────┘
```

</div>
</div>

---

# justify-content — 主軸對齊

<div class="grid grid-cols-2 gap-6">
<div>

```css {monaco}
.container {
  display: flex;
  justify-content: flex-start;
  gap: 8px;
}
```

</div>
<div class="text-sm">

| 值 | 效果 |
|----|------|
| `flex-start` | 靠左排（預設） |
| `flex-end` | 靠右排 |
| `center` | 置中 |
| `space-between` | 左右貼邊，中間等分 |
| `space-around` | 每個項目左右等距 |
| `space-evenly` | 所有間距完全相等 |

</div>
</div>

---

# align-items — 交叉軸對齊

<div class="grid grid-cols-2 gap-6">
<div>

```css {monaco}
.container {
  display: flex;
  height: 200px;
  align-items: stretch;
}
```

<div class="mt-4 p-3 rounded bg-green-900/30 text-sm">

💡 **垂直水平置中**：`display: flex; justify-content: center; align-items: center;`

</div>

</div>
<div class="text-sm">

| 值 | 效果 |
|----|------|
| `stretch` | 拉伸填滿（預設） |
| `flex-start` | 靠上對齊 |
| `flex-end` | 靠下對齊 |
| `center` | 垂直置中 |
| `baseline` | 文字基線對齊 |

</div>
</div>

---

# flex-grow / flex-shrink / flex-basis

<div class="grid grid-cols-2 gap-6">
<div>

```css {monaco}
.sidebar {
  flex: 0 0 250px;
  /* 不成長、不縮小、固定 250px */
}

.main {
  flex: 1;
  /* 自動填滿剩餘空間 */
}
```

</div>
<div class="text-sm">

| 屬性 | 說明 | 預設值 |
|------|------|--------|
| `flex-grow` | 多餘空間的分配比例 | `0` |
| `flex-shrink` | 空間不足時的縮小比例 | `1` |
| `flex-basis` | 初始大小 | `auto` |
| `flex` | 以上三者的簡寫 | `0 1 auto` |

</div>
</div>

---

# Flexbox 實戰 — Navbar

<div class="grid grid-cols-2 gap-6">
<div>

```css {monaco}
.navbar {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 0 24px;
  height: 60px;
}
```

</div>
<div>

```css {monaco}
.nav-links {
  display: flex;
  gap: 24px;
  list-style: none;
}

.nav-links a:hover {
  color: #3b82f6;
}
```

</div>
</div>

---

# Flexbox 實戰 — Card Layout

<div class="grid grid-cols-2 gap-6">
<div>

```css {monaco}
.card-grid {
  display: flex;
  flex-wrap: wrap;
  gap: 16px;
}

.card {
  flex: 1 1 280px;
  padding: 24px;
  border-radius: 12px;
}
```

</div>
<div>

<div class="p-3 rounded bg-green-900/30 text-sm">

💡 `flex: 1 1 280px` + `flex-wrap: wrap` = 自動響應式卡片排列，不需要 media query！

</div>

<div class="mt-4 p-3 rounded bg-blue-900/30 text-sm">

💡 `flex-wrap: wrap` 讓項目超出時自動換行，搭配 `flex-basis` 設最小寬度。

</div>

</div>
</div>

---

# flex-direction — 改變主軸方向

<div class="grid grid-cols-2 gap-6">
<div>

```css {monaco}
.container {
  display: flex;
  flex-direction: row;
}
```

</div>
<div class="text-sm">

| 值 | 主軸方向 |
|----|----------|
| `row` | 左 → 右（預設） |
| `row-reverse` | 右 → 左 |
| `column` | 上 → 下 |
| `column-reverse` | 下 → 上 |

</div>
</div>

<div class="mt-4 p-3 rounded bg-amber-900/30 text-sm text-amber-300">

⚠️ 改變 `flex-direction` 後，`justify-content` 和 `align-items` 的作用軸也跟著對調！

</div>

---

# flex-wrap & flex-flow

<div class="grid grid-cols-2 gap-6">
<div>

### flex-wrap — 換行控制

```css {monaco}
.container {
  display: flex;
  flex-wrap: nowrap;
}
```

| 值 | 效果 |
|----|------|
| `nowrap` | 不換行，擠壓（預設） |
| `wrap` | 超出時換行 |
| `wrap-reverse` | 換行但反向排列 |

</div>
<div>

### flex-flow — 簡寫

```css
/* flex-flow = flex-direction + flex-wrap */
.container {
  flex-flow: row wrap;
}

/* 等同於 */
.container {
  flex-direction: row;
  flex-wrap: wrap;
}
```

</div>
</div>

---

# order — 改變項目順序

<div class="grid grid-cols-2 gap-6">
<div>

```css {monaco}
.item-a { order: 2; }
.item-b { order: 0; }  /* 預設 */
.item-c { order: -1; } /* 最前面 */
```

</div>
<div class="text-sm">

- 預設所有項目 `order: 0`
- 數字**越小越前面**
- 可用負數
- 相同 order 按原始 HTML 順序排

<div class="mt-4 p-3 rounded bg-amber-900/30 text-amber-300">

⚠️ `order` 只改變視覺順序，不影響 Tab 鍵和螢幕閱讀器的順序。

</div>

</div>
</div>

---

# align-self — 單一項目對齊

<div class="grid grid-cols-2 gap-6">
<div>

```css {monaco}
.container {
  display: flex;
  align-items: flex-start;
}

.special {
  align-self: flex-end;
  /* 覆蓋容器的 align-items */
}
```

</div>
<div class="text-sm">

| 值 | 效果 |
|----|------|
| `auto` | 繼承容器的 align-items（預設） |
| `flex-start` | 靠交叉軸起點 |
| `flex-end` | 靠交叉軸終點 |
| `center` | 交叉軸置中 |
| `stretch` | 拉伸填滿 |
| `baseline` | 基線對齊 |

</div>
</div>

---

# align-content — 多行對齊

<div class="grid grid-cols-2 gap-6">
<div>

```css {monaco}
.container {
  display: flex;
  flex-wrap: wrap;
  align-content: flex-start;
  height: 400px;
}
```

<div class="mt-3 p-3 rounded bg-blue-900/30 text-sm">

💡 只在 `flex-wrap: wrap` 且有**多行**時才有效果。

</div>

</div>
<div class="text-sm">

| 值 | 效果 |
|----|------|
| `flex-start` | 所有行靠上 |
| `flex-end` | 所有行靠下 |
| `center` | 所有行置中 |
| `space-between` | 首尾行貼邊，中間等分 |
| `space-around` | 每行上下等距 |
| `stretch` | 拉伸填滿（預設） |

</div>
</div>

---

# Flexbox Cheat Sheet

<div class="grid grid-cols-2 gap-6 text-xs">
<div>

### 容器屬性 (Container)

| 屬性 | 值 | 預設 |
|------|-----|------|
| `display` | `flex`, `inline-flex` | — |
| `flex-direction` | `row`, `row-reverse`, `column`, `column-reverse` | `row` |
| `flex-wrap` | `nowrap`, `wrap`, `wrap-reverse` | `nowrap` |
| `flex-flow` | `<direction> <wrap>` | `row nowrap` |
| `justify-content` | `flex-start`, `flex-end`, `center`, `space-between`, `space-around`, `space-evenly` | `flex-start` |
| `align-items` | `stretch`, `flex-start`, `flex-end`, `center`, `baseline` | `stretch` |
| `align-content` | `stretch`, `flex-start`, `flex-end`, `center`, `space-between`, `space-around` | `stretch` |
| `gap` | `<length>` | `0` |

</div>
<div>

### 項目屬性 (Items)

| 屬性 | 值 | 預設 |
|------|-----|------|
| `order` | `<integer>` | `0` |
| `flex-grow` | `<number>` | `0` |
| `flex-shrink` | `<number>` | `1` |
| `flex-basis` | `<length>`, `auto` | `auto` |
| `flex` | `<grow> <shrink> <basis>` | `0 1 auto` |
| `align-self` | `auto`, `flex-start`, `flex-end`, `center`, `stretch`, `baseline` | `auto` |

<div class="mt-4 p-3 rounded bg-green-900/30 text-sm">

🎮 練習推薦：[Flexbox Froggy](https://flexboxfroggy.com/) — 用遊戲掌握以上所有屬性！

</div>

</div>
</div>

---
layout: section
---

# 10 — 總結與資源

你的 CSS 學習地圖

---

# 今日重點回顧

<div class="grid grid-cols-2 gap-6 mt-4">
<div>

### 核心觀念

- **選擇器** — 找到元素的各種方式
- **權重** — 先比等級，再比順序
- **單位** — rem 為主，px 為輔
- **Box Model** — 記得用 `border-box`
- **Display** — block / inline / inline-block

</div>
<div>

### 排版工具

- **Position** — 父 relative 子 absolute
- **CSS 變數** — 統一管理，一處修改
- **Flexbox** — 一維排版首選

### 常見地雷 ⚠️

- margin collapse（上下 margin 會合併）
- `overflow: hidden` 的副作用
- z-index 只在非 static 元素上生效

</div>
</div>

---

# 推薦學習資源

<div class="grid grid-cols-2 gap-8 mt-6">
<div>

### 📖 文件 & 教學

- [MDN CSS 文件](https://developer.mozilla.org/zh-TW/docs/Web/CSS) — 最權威的參考
- [web.dev Learn CSS](https://web.dev/learn/css) — Google 出品，系統化教學
- [CSS-Tricks](https://css-tricks.com) — 經典技巧與完整指南

### 🎮 互動練習

- [Flexbox Froggy](https://flexboxfroggy.com/) — 青蛙遊戲學 Flexbox
- [Grid Garden](https://cssgridgarden.com/) — 花園遊戲學 Grid
- [CSS Diner](https://flukeout.github.io/) — 學 CSS 選擇器

</div>
<div>

### 🔧 實用工具

- [Specificity Calculator](https://specificity.keegan.st/) — 權重計算器
- [Can I Use](https://caniuse.com/) — 瀏覽器支援度查詢
- **Chrome DevTools** — 你最好的朋友

### 📝 下一步

- Grid 排版（二維佈局）
- Responsive Design（media query）
- CSS 動畫（transition / animation）
- CSS 預處理器（Sass/SCSS）

</div>
</div>

---
layout: center
class: text-center
---

# 🎉 Happy Coding

開啟 DevTools，開始動手寫 CSS 吧

<div class="mt-8 opacity-60 text-sm">

有任何問題，歡迎隨時來問前端團隊 🙌

</div>
