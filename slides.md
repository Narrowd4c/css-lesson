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
5. CSS 變數

</div>
<div>

### 排版篇

6. Box Model
7. Display 屬性
8. Position 定位
9. Flexbox 排版
10. 總結與資源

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

<div class="grid grid-cols-2 gap-6 mt-4">
<div>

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
<div class="text-sm">

| 組合方式 | 符號 | 說明 |
|----------|------|------|
| 後代 | `A B` | A 裡面任意層的 B |
| 子代 | `A > B` | A 的直接子元素 B |
| 相鄰兄弟 | `A + B` | 緊跟在 A 後的 B |
| 通用兄弟 | `A ~ B` | A 後面同層的所有 B |

<div class="mt-4 p-3 rounded bg-amber-900/30 text-amber-300 text-xs">

💡 **最常用：後代選擇器 `A B`**<br>
選中所有後代，不限層數。<br>
要只選直接子元素請用 `A > B`。

</div>

</div>
</div>

---

# 偽類選擇器

根據元素「狀態」來選擇

<div class="grid grid-cols-3 gap-6 mt-2">
<div class="col-span-2">

```css {monaco}
/* 滑鼠懸停 */
.btn:hover {
  background: #2563eb;
  transform: translateY(-2px);
}

/* 第一個子元素 */
li:first-child { font-weight: bold; }

/* 第 N 個子元素（偶數） */
tr:nth-child(even) { background: #1e293b; }

/* 聚焦狀態 */
input:focus { border-color: #3b82f6; outline: none; }
```

</div>
<div class="text-sm flex flex-col gap-3">

<div>
<div class="text-xs text-slate-400 mb-1">狀態類</div>
<div class="flex flex-wrap gap-1">
  <code class="px-1.5 py-0.5 rounded bg-blue-500/20 text-blue-300 text-xs">:hover</code>
  <code class="px-1.5 py-0.5 rounded bg-blue-500/20 text-blue-300 text-xs">:focus</code>
  <code class="px-1.5 py-0.5 rounded bg-blue-500/20 text-blue-300 text-xs">:active</code>
  <code class="px-1.5 py-0.5 rounded bg-blue-500/20 text-blue-300 text-xs">:disabled</code>
  <code class="px-1.5 py-0.5 rounded bg-blue-500/20 text-blue-300 text-xs">:checked</code>
</div>
</div>

<div>
<div class="text-xs text-slate-400 mb-1">結構類</div>
<div class="flex flex-wrap gap-1">
  <code class="px-1.5 py-0.5 rounded bg-purple-500/20 text-purple-300 text-xs">:first-child</code>
  <code class="px-1.5 py-0.5 rounded bg-purple-500/20 text-purple-300 text-xs">:last-child</code>
  <code class="px-1.5 py-0.5 rounded bg-purple-500/20 text-purple-300 text-xs">:nth-child(n)</code>
  <code class="px-1.5 py-0.5 rounded bg-purple-500/20 text-purple-300 text-xs">:not()</code>
</div>
</div>

<div class="p-2 rounded bg-green-900/30 text-xs text-green-300">
  💡 偽類可以疊加<br>
  <code>a:hover:not(.disabled)</code>
</div>

</div>
</div>

---

# 屬性選擇器

根據 HTML 屬性來選擇

<div class="grid grid-cols-2 gap-6 mt-2">
<div>

```css
/* 有 type 屬性的 input */
input[type] { border: 1px solid #ccc; }

/* type 精確等於 "email" */
input[type="email"] { border-color: #3b82f6; }

/* href 開頭是 "https" */
a[href^="https"] { color: green; }

/* href 結尾是 ".pdf" */
a[href$=".pdf"] { color: red; }

/* class 包含 "card" */
div[class*="card"] { border-radius: 8px; }
```

</div>
<div class="text-sm">

| 語法 | 說明 |
|------|------|
| `[attr]` | 有此屬性即可 |
| `[attr="val"]` | 精確等於 val |
| `[attr^="val"]` | 開頭是 val |
| `[attr$="val"]` | 結尾是 val |
| `[attr*="val"]` | 包含 val |
| `[attr~="val"]` | 空格分隔的值含 val |

</div>
</div>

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

# 05 — CSS 變數

Custom Properties — 讓樣式可維護

---

# 定義與使用變數

<div class="grid grid-cols-2 gap-6 mt-4">
<div>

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

</div>
<div class="flex flex-col gap-4">

<div class="p-4 rounded-lg bg-slate-800 text-sm flex flex-col gap-3">
  <div class="font-bold text-slate-300">變數預覽</div>
  <div class="flex items-center gap-3">
    <div class="w-8 h-8 rounded-lg shrink-0" style="background: #3b82f6;"></div>
    <code class="text-blue-300 text-xs">--primary: #3b82f6</code>
  </div>
  <div class="flex items-center gap-3">
    <div class="w-8 h-8 rounded-lg shrink-0" style="background: #64748b;"></div>
    <code class="text-blue-300 text-xs">--secondary: #64748b</code>
  </div>
  <div class="flex items-center gap-3">
    <div class="w-8 h-2 rounded-full shrink-0 bg-white/20"></div>
    <code class="text-blue-300 text-xs">--radius: 8px</code>
  </div>
</div>

<div class="p-3 rounded bg-green-900/30 text-sm text-green-300">
  💡 改一個變數，所有引用的地方同時更新！就像程式裡的常數。
</div>

</div>
</div>

---

# 變數的作用域與 fallback

<div class="grid grid-cols-2 gap-6 mt-4">
<div>

```css {monaco}
:root {
  --color: blue;
}

.dark-section {
  /* 區域覆蓋 — 只在這個元素內生效 */
  --color: lightblue;
}

.text {
  /* fallback — 變數不存在時的備用值 */
  color: var(--color);
  font-size: var(--text-size, 16px);
}
```

</div>
<div class="flex flex-col gap-3">

<div class="p-3 rounded-lg bg-slate-800 text-sm">

**作用域規則**

變數只在定義它的元素及其子元素內生效。`:root` 定義的變數等同全域。

</div>

<div class="p-3 rounded-lg bg-blue-900/20 border border-blue-500/30 text-sm">

**實際應用場景**

- **主題切換**：切換 `:root` 變數值即可換色
- **間距系統**：`--spacing-sm` / `--spacing-md`
- **品牌色彩**：`--brand-primary` 一處定義全站用
- **元件客製化**：區域變數覆蓋全域預設值

</div>

</div>
</div>

---
layout: section
---

# 06 — Box Model

每個元素都是一個盒子

---

# Box Model 結構

<div class="grid grid-cols-2 gap-8 mt-4">
<div>

由內到外四層：

<img src="/the-box-model.webp" class="mt-4 rounded-lg" />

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

<div class="grid grid-cols-2 gap-8 mt-4">
<div>

### Block 元素

| 元素 | 用途 |
|------|------|
| `<div>` | 通用容器 |
| `<p>` | 段落 |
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
| `<img>` | 圖片 (inline) |
| `<input>` | 輸入欄位 |
| `<button>` | 按鈕 (inline-block) |

<div class="mt-3 p-2 rounded bg-amber-900/30 text-xs text-amber-300">

💡 用 `display` 可覆蓋任何元素的預設值，例如讓 `<a>` 變成 block。

</div>

</div>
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

<div class="grid grid-cols-2 gap-8 mt-4">
<div>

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

</div>
<div class="flex flex-col gap-6">

<div class="p-6 flex items-center justify-center">
  <div style="position: relative; width: 180px; height: 120px; background: #1e293b; border-radius: 12px; border: 1px solid #334155;">
    <div style="position: absolute; top: -8px; right: -8px; width: 24px; height: 24px; background: #ef4444; border-radius: 50%; display: flex; align-items: center; justify-content: center;">
      <span style="color: white; font-size: 11px; font-weight: bold;">3</span>
    </div>
    <div style="padding: 16px; color: #94a3b8; font-size: 13px;">.card</div>
    <div style="position: absolute; bottom: 8px; right: 10px; color: #475569; font-size: 11px;">.badge</div>
  </div>
</div>

<div class="p-3 rounded bg-blue-900/30 text-sm">

💡 **口訣**：父 relative 子 absolute

常見用途：徽章、關閉按鈕、浮層 overlay、tooltip

</div>

</div>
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

# 09 — Flexbox 排版

一維佈局的神器

---

# Flexbox 核心觀念

<div class="grid grid-cols-2 gap-8 mt-4">
<div class="flex flex-col gap-4">

<div class="border border-slate-600 rounded-xl p-4 bg-slate-800/50">
  <div class="transition-all duration-500"
    :style="{ display: 'flex', flexDirection: direction, gap: '12px', height: direction === 'column' ? '180px' : 'auto', alignItems: direction === 'column' ? 'stretch' : 'center' }">
    <div v-for="n in 3" :key="n"
      class="rounded-lg bg-blue-500 flex items-center justify-center text-white font-bold text-lg shrink-0 transition-all duration-500"
      :style="direction === 'column' ? { width: '100%', height: '48px' } : { width: '64px', height: '64px' }">
      {{ n }}
    </div>
  </div>
</div>

<div class="p-4 rounded-lg bg-slate-800 font-mono text-sm">
  <div class="text-slate-400">.container {</div>
  <div class="pl-4 text-slate-400">display: flex;</div>
  <div class="pl-4"><span class="text-slate-400">flex-direction: </span><span class="text-yellow-300 font-bold">{{ direction }}</span><span class="text-slate-400">;</span></div>
  <div class="text-slate-400">}</div>
</div>

</div>
<div class="flex flex-col gap-4">

<div>

### 兩個角色

- **容器 (Container)**：設 `display: flex`
- **項目 (Items)**：容器的直接子元素

### 兩條軸線

- **主軸 (Main Axis)**：項目排列的方向
- **交叉軸 (Cross Axis)**：垂直於主軸

</div>

<div class="flex gap-3">
  <div v-for="opt in directions" :key="opt.value"
    @click="direction = opt.value"
    class="cursor-pointer flex-1 p-3 rounded-lg border text-center transition-all select-none"
    :class="direction === opt.value ? 'border-blue-500 bg-blue-500/20 text-blue-300' : 'border-slate-600 hover:border-slate-500 text-slate-300'">
    <div class="font-mono font-bold text-sm">{{ opt.value }}</div>
    <div class="text-xs opacity-60 mt-0.5">{{ opt.desc }}</div>
  </div>
</div>

</div>
</div>

<script setup>
import { ref } from 'vue'
const direction = ref('row')
const directions = [
  { value: 'row', desc: '← → 水平排列' },
  { value: 'column', desc: '↑ ↓ 垂直排列' },
]
</script>

---

# justify-content — 主軸對齊

<div class="grid grid-cols-2 gap-8 mt-4">
<div class="flex flex-col gap-4">

<div class="border border-slate-600 rounded-xl p-6 bg-slate-800/50">
  <div class="flex gap-3 transition-all duration-300" :style="{ justifyContent: current }">
    <div v-for="n in 3" :key="n" class="w-16 h-16 rounded-lg bg-blue-500 flex items-center justify-center text-white font-bold text-xl shrink-0">{{ n }}</div>
  </div>
</div>

<div class="p-4 rounded-lg bg-slate-800 font-mono text-sm leading-relaxed">
  <div class="text-slate-400">.container {</div>
  <div class="pl-4 text-slate-400">display: flex;</div>
  <div class="pl-4"><span class="text-slate-400">justify-content: </span><span class="text-yellow-300 font-bold">{{ current }}</span><span class="text-slate-400">;</span></div>
  <div class="text-slate-400">}</div>
</div>

</div>
<div class="flex flex-col gap-2">

<div
  v-for="opt in options"
  :key="opt.value"
  @click="current = opt.value"
  class="cursor-pointer p-3 rounded-lg border transition-all select-none"
  :class="current === opt.value ? 'border-blue-500 bg-blue-500/20 text-blue-300' : 'border-slate-600 hover:border-slate-500 text-slate-300'"
>
  <div class="font-mono font-bold text-sm">{{ opt.value }}</div>
  <div class="text-xs opacity-60 mt-0.5">{{ opt.desc }}</div>
</div>

</div>
</div>

<script setup>
import { ref } from 'vue'
const current = ref('flex-start')
const options = [
  { value: 'flex-start', desc: '靠左排（預設）' },
  { value: 'flex-end', desc: '靠右排' },
  { value: 'center', desc: '置中' },
  { value: 'space-between', desc: '左右貼邊，中間等分' },
  { value: 'space-around', desc: '每個項目左右等距' },
  { value: 'space-evenly', desc: '所有間距完全相等' },
]
</script>

---

# align-items — 交叉軸對齊

<div class="grid grid-cols-2 gap-8 mt-4">
<div class="flex flex-col gap-4">

<div class="border border-slate-600 rounded-xl px-6 py-4 bg-slate-800/50" style="height: 160px;">
  <div class="flex gap-3 h-full transition-all duration-300" :style="{ alignItems: current }">
    <div class="w-14 rounded-lg bg-blue-500 flex items-center justify-center text-white font-bold shrink-0"
      :style="current === 'stretch' ? {} : { height: '40px' }">1</div>
    <div class="w-14 rounded-lg bg-purple-500 flex items-center justify-center text-white font-bold shrink-0"
      :style="current === 'stretch' ? {} : { height: '72px' }">2</div>
    <div class="w-14 rounded-lg bg-green-500 flex items-center justify-center text-white font-bold shrink-0"
      :style="current === 'stretch' ? {} : { height: '52px' }">3</div>
  </div>
</div>

<div class="p-4 rounded-lg bg-slate-800 font-mono text-sm">
  <div class="text-slate-400">.container {</div>
  <div class="pl-4 text-slate-400">display: flex;</div>
  <div class="pl-4"><span class="text-slate-400">align-items: </span><span class="text-yellow-300 font-bold">{{ current }}</span><span class="text-slate-400">;</span></div>
  <div class="text-slate-400">}</div>
</div>

</div>
<div class="flex flex-col gap-2">

<div
  v-for="opt in options"
  :key="opt.value"
  @click="current = opt.value"
  class="cursor-pointer p-3 rounded-lg border transition-all select-none"
  :class="current === opt.value ? 'border-blue-500 bg-blue-500/20 text-blue-300' : 'border-slate-600 hover:border-slate-500 text-slate-300'"
>
  <div class="font-mono font-bold text-sm">{{ opt.value }}</div>
  <div class="text-xs opacity-60 mt-0.5">{{ opt.desc }}</div>
</div>

<div class="mt-2 p-3 rounded bg-green-900/30 text-xs text-green-300">
  💡 垂直水平置中：<br><span class="font-mono">justify-content: center</span><br><span class="font-mono">align-items: center</span>
</div>

</div>
</div>

<script setup>
import { ref } from 'vue'
const current = ref('stretch')
const options = [
  { value: 'stretch', desc: '拉伸填滿（預設）' },
  { value: 'flex-start', desc: '靠上對齊' },
  { value: 'flex-end', desc: '靠下對齊' },
  { value: 'center', desc: '垂直置中' },
  { value: 'baseline', desc: '文字基線對齊' },
]
</script>

---

# flex-grow / flex-shrink / flex-basis

<div class="grid grid-cols-2 gap-8 mt-4">
<div class="flex flex-col gap-4">

<div class="border border-slate-600 rounded-xl p-4 bg-slate-800/50">
  <div class="flex gap-3 h-20">
    <div class="rounded-lg bg-purple-500/80 flex flex-col items-center justify-center text-white font-bold text-sm transition-all duration-500 min-w-0 overflow-hidden"
      :style="{ flex: presets[selected].sidebar }">
      <div>sidebar</div>
      <div class="text-xs opacity-70 font-mono mt-1 px-1 text-center">{{ presets[selected].sidebar }}</div>
    </div>
    <div class="rounded-lg bg-blue-500/80 flex flex-col items-center justify-center text-white font-bold text-sm transition-all duration-500 min-w-0 overflow-hidden"
      :style="{ flex: presets[selected].main }">
      <div>main</div>
      <div class="text-xs opacity-70 font-mono mt-1 px-1 text-center">{{ presets[selected].main }}</div>
    </div>
  </div>
</div>

<div class="p-4 rounded-lg bg-slate-800 font-mono text-sm">
  <div class="text-slate-400">.sidebar { <span class="text-yellow-300">flex: {{ presets[selected].sidebar }}</span>; }</div>
  <div class="mt-1 text-slate-400">.main { <span class="text-yellow-300">flex: {{ presets[selected].main }}</span>; }</div>
</div>

</div>
<div class="flex flex-col gap-2">

<div
  v-for="(opt, i) in presets"
  :key="i"
  @click="selected = i"
  class="cursor-pointer p-3 rounded-lg border transition-all select-none"
  :class="selected === i ? 'border-blue-500 bg-blue-500/20 text-blue-300' : 'border-slate-600 hover:border-slate-500 text-slate-300'"
>
  <div class="font-bold text-sm">{{ opt.label }}</div>
  <div class="text-xs opacity-60 mt-0.5 font-mono">sidebar: {{ opt.sidebar }} / main: {{ opt.main }}</div>
</div>

</div>
</div>

<script setup>
import { ref } from 'vue'
const selected = ref(0)
const presets = [
  { label: '側邊欄固定，主區域彈性', sidebar: '0 0 160px', main: '1' },
  { label: '兩欄等寬', sidebar: '1', main: '1' },
  { label: '主區域是側邊欄的兩倍', sidebar: '1', main: '2' },
  { label: '兩欄都固定寬度', sidebar: '0 0 120px', main: '0 0 220px' },
]
</script>

---

# flex-direction — 改變主軸方向

<div class="grid grid-cols-2 gap-8 mt-4">
<div class="flex flex-col gap-4">

<div class="border border-slate-600 rounded-xl p-4 bg-slate-800/50" style="min-height: 200px;">
  <div class="h-full transition-all duration-500"
    :style="{ display: 'flex', flexDirection: current, gap: '12px', alignItems: current.includes('column') ? 'stretch' : 'center' }">
    <div v-for="item in items" :key="item.label"
      class="rounded-lg flex items-center justify-center text-white font-bold text-sm transition-all duration-500 shrink-0"
      :class="item.color"
      :style="current.includes('column') ? { height: '44px', width: '100%' } : { width: '64px', height: '64px' }">
      {{ item.label }}
    </div>
  </div>
</div>

<div class="p-4 rounded-lg bg-slate-800 font-mono text-sm">
  <div class="text-slate-400">.container {</div>
  <div class="pl-4 text-slate-400">display: flex;</div>
  <div class="pl-4"><span class="text-slate-400">flex-direction: </span><span class="text-yellow-300 font-bold">{{ current }}</span><span class="text-slate-400">;</span></div>
  <div class="text-slate-400">}</div>
</div>

</div>
<div class="flex flex-col gap-2">

<div
  v-for="opt in options"
  :key="opt.value"
  @click="current = opt.value"
  class="cursor-pointer p-3 rounded-lg border transition-all select-none"
  :class="current === opt.value ? 'border-blue-500 bg-blue-500/20 text-blue-300' : 'border-slate-600 hover:border-slate-500 text-slate-300'"
>
  <div class="font-mono font-bold text-sm">{{ opt.value }}</div>
  <div class="text-xs opacity-60 mt-0.5">{{ opt.desc }}</div>
</div>

<div class="mt-2 p-3 rounded bg-amber-900/30 text-xs text-amber-300">
  ⚠️ 改變 flex-direction 後，justify-content 和 align-items 的作用軸也跟著對調！
</div>

</div>
</div>

<script setup>
import { ref } from 'vue'
const current = ref('row')
const options = [
  { value: 'row', desc: '左 → 右（預設）' },
  { value: 'row-reverse', desc: '右 → 左' },
  { value: 'column', desc: '上 → 下' },
  { value: 'column-reverse', desc: '下 → 上' },
]
const items = [
  { label: '1', color: 'bg-blue-500' },
  { label: '2', color: 'bg-purple-500' },
  { label: '3', color: 'bg-green-500' },
]
</script>

---

# flex-wrap & flex-flow

<div class="grid grid-cols-2 gap-8 mt-4">
<div class="flex flex-col gap-4">

<div class="border border-slate-600 rounded-xl p-4 bg-slate-800/50" style="height: 180px;">
  <div class="h-full transition-all duration-300"
    :style="{ display: 'flex', flexWrap: current, gap: '8px', alignContent: 'flex-start' }">
    <div v-for="n in 7" :key="n"
      class="w-14 h-12 rounded-lg bg-blue-500 flex items-center justify-center text-white font-bold shrink-0">
      {{ n }}
    </div>
  </div>
</div>

<div class="p-4 rounded-lg bg-slate-800 font-mono text-sm">
  <div class="text-slate-400">.container {</div>
  <div class="pl-4 text-slate-400">display: flex;</div>
  <div class="pl-4"><span class="text-slate-400">flex-wrap: </span><span class="text-yellow-300 font-bold">{{ current }}</span><span class="text-slate-400">;</span></div>
  <div class="pl-4 text-slate-500">/* flex-flow: row {{ current }}; */</div>
  <div class="text-slate-400">}</div>
</div>

</div>
<div class="flex flex-col gap-4">

<div class="flex flex-col gap-2">
  <div
    v-for="opt in options"
    :key="opt.value"
    @click="current = opt.value"
    class="cursor-pointer p-3 rounded-lg border transition-all select-none"
    :class="current === opt.value ? 'border-blue-500 bg-blue-500/20 text-blue-300' : 'border-slate-600 hover:border-slate-500 text-slate-300'"
  >
    <div class="font-mono font-bold text-sm">{{ opt.value }}</div>
    <div class="text-xs opacity-60 mt-0.5">{{ opt.desc }}</div>
  </div>
</div>

<div class="p-3 rounded bg-blue-900/30 text-xs text-blue-300">
  💡 <span class="font-mono">flex-flow</span> 是 <span class="font-mono">flex-direction + flex-wrap</span> 的簡寫<br>
  例：<span class="font-mono">flex-flow: row wrap</span>
</div>

</div>
</div>

<script setup>
import { ref } from 'vue'
const current = ref('nowrap')
const options = [
  { value: 'nowrap', desc: '不換行，項目可能被壓縮（預設）' },
  { value: 'wrap', desc: '超出容器時自動換行' },
  { value: 'wrap-reverse', desc: '換行但方向反轉' },
]
</script>

---

# order — 改變項目順序

<div class="grid grid-cols-2 gap-8 mt-4">
<div class="flex flex-col gap-4">

<div class="border border-slate-600 rounded-xl p-6 bg-slate-800/50">
  <div class="flex gap-3">
    <div v-for="item in sortedItems" :key="item.id"
      class="flex-1 h-16 rounded-lg flex flex-col items-center justify-center text-white font-bold transition-all duration-500"
      :class="item.color">
      <div class="text-lg">{{ item.label }}</div>
      <div class="text-xs opacity-70 font-mono">order: {{ item.order }}</div>
    </div>
  </div>
</div>

<div class="p-4 rounded-lg bg-slate-800 font-mono text-sm">
  <div v-for="item in items" :key="item.id" class="text-slate-400">
    .item-{{ item.label.toLowerCase() }} { <span class="text-yellow-300">order: {{ item.order }}</span>; }
  </div>
</div>

</div>
<div class="flex flex-col gap-2">

<div
  v-for="(preset, i) in presets"
  :key="i"
  @click="applyPreset(i)"
  class="cursor-pointer p-3 rounded-lg border transition-all select-none"
  :class="activePreset === i ? 'border-blue-500 bg-blue-500/20 text-blue-300' : 'border-slate-600 hover:border-slate-500 text-slate-300'"
>
  <div class="font-bold text-sm">{{ preset.label }}</div>
  <div class="text-xs opacity-60 mt-0.5 font-mono">{{ preset.desc }}</div>
</div>

<div class="mt-2 p-3 rounded bg-amber-900/30 text-xs text-amber-300">
  ⚠️ order 只改變視覺順序，不影響 Tab 鍵和螢幕閱讀器的順序。
</div>

</div>
</div>

<script setup>
import { ref, reactive, computed } from 'vue'
const activePreset = ref(0)
const items = reactive([
  { id: 1, label: 'A', order: 0, color: 'bg-blue-500' },
  { id: 2, label: 'B', order: 0, color: 'bg-purple-500' },
  { id: 3, label: 'C', order: 0, color: 'bg-green-500' },
])
const sortedItems = computed(() => [...items].sort((a, b) => a.order - b.order))
const presets = [
  { label: '預設順序', desc: 'A=0, B=0, C=0', orders: [0, 0, 0] },
  { label: 'C 移到最前', desc: 'A=0, B=0, C=-1', orders: [0, 0, -1] },
  { label: 'A 移到最後', desc: 'A=2, B=0, C=0', orders: [2, 0, 0] },
  { label: '完全反轉', desc: 'A=2, B=1, C=0', orders: [2, 1, 0] },
]
function applyPreset(i) {
  activePreset.value = i
  presets[i].orders.forEach((order, idx) => { items[idx].order = order })
}
</script>

---

# align-self — 單一項目對齊

<div class="grid grid-cols-2 gap-8 mt-4">
<div class="flex flex-col gap-4">

<div class="border border-slate-600 rounded-xl px-6 py-4 bg-slate-800/50" style="height: 180px;">
  <div class="flex gap-3 h-full" style="align-items: flex-start;">
    <div class="w-14 h-12 rounded-lg bg-slate-600 flex items-center justify-center text-slate-300 font-bold shrink-0">1</div>
    <div class="w-14 rounded-lg bg-blue-500 flex items-center justify-center text-white font-bold shrink-0 transition-all duration-300 border-2 border-yellow-400"
      :style="{ alignSelf: current, height: current === 'stretch' ? '100%' : '52px' }">
      ★
    </div>
    <div class="w-14 h-12 rounded-lg bg-slate-600 flex items-center justify-center text-slate-300 font-bold shrink-0">3</div>
  </div>
</div>

<div class="p-4 rounded-lg bg-slate-800 font-mono text-sm">
  <div class="text-slate-400">.container { align-items: <span class="text-yellow-300">flex-start</span>; }</div>
  <div class="mt-1 text-slate-400">.special {</div>
  <div class="pl-4"><span class="text-slate-400">align-self: </span><span class="text-yellow-300 font-bold">{{ current }}</span><span class="text-slate-400">;</span></div>
  <div class="text-slate-400">}</div>
</div>

</div>
<div class="flex flex-col gap-2">

<div
  v-for="opt in options"
  :key="opt.value"
  @click="current = opt.value"
  class="cursor-pointer p-3 rounded-lg border transition-all select-none"
  :class="current === opt.value ? 'border-blue-500 bg-blue-500/20 text-blue-300' : 'border-slate-600 hover:border-slate-500 text-slate-300'"
>
  <div class="font-mono font-bold text-sm">{{ opt.value }}</div>
  <div class="text-xs opacity-60 mt-0.5">{{ opt.desc }}</div>
</div>

</div>
</div>

<script setup>
import { ref } from 'vue'
const current = ref('auto')
const options = [
  { value: 'auto', desc: '繼承容器的 align-items（預設）' },
  { value: 'flex-start', desc: '靠交叉軸起點' },
  { value: 'flex-end', desc: '靠交叉軸終點' },
  { value: 'center', desc: '交叉軸置中' },
  { value: 'stretch', desc: '拉伸填滿' },
  { value: 'baseline', desc: '基線對齊' },
]
</script>

---

# align-content — 多行對齊

<div class="grid grid-cols-2 gap-8 mt-4">
<div class="flex flex-col gap-4">

<div class="border border-slate-600 rounded-xl p-3 bg-slate-800/50" style="height: 180px;">
  <div class="flex flex-wrap gap-2 h-full transition-all duration-300"
    :style="{ alignContent: current }">
    <div v-for="n in 8" :key="n"
      class="w-12 h-8 rounded-lg bg-blue-500 flex items-center justify-center text-white font-bold text-sm shrink-0">
      {{ n }}
    </div>
  </div>
</div>

<div class="p-3 rounded-lg bg-slate-800 font-mono text-sm">
  <div class="text-slate-400">.container {</div>
  <div class="pl-4 text-slate-400">display: flex; flex-wrap: wrap;</div>
  <div class="pl-4"><span class="text-slate-400">align-content: </span><span class="text-yellow-300 font-bold">{{ current }}</span><span class="text-slate-400">;</span></div>
  <div class="text-slate-400">}</div>
</div>

</div>
<div class="flex flex-col gap-1.5">

<div
  v-for="opt in options"
  :key="opt.value"
  @click="current = opt.value"
  class="cursor-pointer px-3 py-2 rounded-lg border transition-all select-none"
  :class="current === opt.value ? 'border-blue-500 bg-blue-500/20 text-blue-300' : 'border-slate-600 hover:border-slate-500 text-slate-300'"
>
  <div class="font-mono font-bold text-sm">{{ opt.value }}</div>
  <div class="text-xs opacity-60">{{ opt.desc }}</div>
</div>

<div class="p-2 rounded bg-blue-900/30 text-xs text-blue-300">
  💡 只在 flex-wrap: wrap 且有多行時才有效果。
</div>

</div>
</div>

<script setup>
import { ref } from 'vue'
const current = ref('flex-start')
const options = [
  { value: 'flex-start', desc: '所有行靠上' },
  { value: 'flex-end', desc: '所有行靠下' },
  { value: 'center', desc: '所有行置中' },
  { value: 'space-between', desc: '首尾行貼邊，中間等分' },
  { value: 'space-around', desc: '每行上下等距' },
  { value: 'stretch', desc: '拉伸填滿（預設）' },
]
</script>

---

# Flexbox 實戰 — Navbar

<div class="flex flex-col gap-4 mt-4">

<div class="border border-slate-600 rounded-xl overflow-hidden">
  <div class="flex items-center px-6 h-14 bg-slate-800 transition-all duration-300"
    :style="{ justifyContent: justifyNav }">
    <div class="text-white font-bold text-lg shrink-0">🚀 Logo</div>
    <div class="flex gap-6 shrink-0" :class="justifyNav === 'flex-start' ? 'ml-8' : ''">
      <span class="text-slate-300 hover:text-white cursor-pointer transition-colors text-sm">首頁</span>
      <span class="text-slate-300 hover:text-white cursor-pointer transition-colors text-sm">產品</span>
      <span class="text-slate-300 hover:text-white cursor-pointer transition-colors text-sm">關於我們</span>
    </div>
    <button class="shrink-0 px-4 py-1.5 bg-blue-500 hover:bg-blue-600 text-white rounded-lg text-sm transition-colors"
      :class="justifyNav === 'flex-start' ? 'ml-4' : ''">登入</button>
  </div>
</div>

<div class="grid grid-cols-2 gap-6">
<div class="p-4 rounded-lg bg-slate-800 font-mono text-xs leading-relaxed">
  <div class="text-slate-400">.navbar {</div>
  <div class="pl-4 text-slate-400">display: <span class="text-yellow-300">flex</span>;</div>
  <div class="pl-4 text-slate-400">justify-content: <span class="text-yellow-300">{{ justifyNav }}</span>;</div>
  <div class="pl-4 text-slate-400">align-items: <span class="text-yellow-300">center</span>;</div>
  <div class="pl-4 text-slate-400">padding: <span class="text-yellow-300">0 24px</span>;</div>
  <div class="text-slate-400">}</div>
</div>
<div class="flex flex-col gap-2">
  <div class="text-slate-400 text-xs mb-1">切換 justify-content：</div>
  <div v-for="opt in navOptions" :key="opt.value"
    @click="justifyNav = opt.value"
    class="cursor-pointer p-2 rounded-lg border transition-all select-none"
    :class="justifyNav === opt.value ? 'border-blue-500 bg-blue-500/20 text-blue-300' : 'border-slate-600 hover:border-slate-500 text-slate-300'">
    <span class="font-mono font-bold text-sm">{{ opt.value }}</span>
    <span class="text-xs opacity-60 ml-2">{{ opt.desc }}</span>
  </div>
</div>
</div>

</div>

<script setup>
import { ref } from 'vue'
const justifyNav = ref('space-between')
const navOptions = [
  { value: 'space-between', desc: '左右推開（常見導覽列）' },
  { value: 'flex-start', desc: '靠左排' },
  { value: 'center', desc: '置中' },
]
</script>

---

# Flexbox 實戰 — Card Layout

<div class="flex flex-col gap-4 mt-4">

<div class="border border-slate-600 rounded-xl p-4 bg-slate-800/50" style="min-height: 120px;">
  <div class="flex gap-3 transition-all duration-300" :style="{ flexWrap: wrapMode }">
    <div v-for="(card, i) in cards" :key="i"
      class="rounded-xl p-3 bg-blue-500/20 border border-blue-500/30 transition-all duration-300"
      style="flex: 1 1 180px;">
      <div class="text-blue-300 font-bold text-sm">{{ card.title }}</div>
      <div class="text-slate-400 text-xs mt-1">{{ card.desc }}</div>
    </div>
  </div>
</div>

<div class="grid grid-cols-2 gap-6">
<div class="p-4 rounded-lg bg-slate-800 font-mono text-xs leading-relaxed">
  <div class="text-slate-400">.card-grid {</div>
  <div class="pl-4 text-slate-400">display: <span class="text-yellow-300">flex</span>;</div>
  <div class="pl-4 text-slate-400">flex-wrap: <span class="text-yellow-300">{{ wrapMode }}</span>;</div>
  <div class="pl-4 text-slate-400">gap: <span class="text-yellow-300">12px</span>;</div>
  <div class="text-slate-400">}</div>
  <div class="mt-1 text-slate-400">.card { flex: <span class="text-yellow-300">1 1 180px</span>; }</div>
</div>
<div class="flex flex-col gap-2">
  <div v-for="opt in wrapOptions" :key="opt.value"
    @click="wrapMode = opt.value"
    class="cursor-pointer p-2 rounded-lg border transition-all select-none"
    :class="wrapMode === opt.value ? 'border-blue-500 bg-blue-500/20 text-blue-300' : 'border-slate-600 hover:border-slate-500 text-slate-300'">
    <div class="font-mono font-bold text-sm">{{ opt.value }}</div>
    <div class="text-xs opacity-60">{{ opt.desc }}</div>
  </div>
  <div class="mt-1 p-3 rounded bg-green-900/30 text-xs text-green-300">
    💡 wrap + flex: 1 1 180px = 自動響應式，不需要 media query！
  </div>
</div>
</div>

</div>

<script setup>
import { ref } from 'vue'
const wrapMode = ref('wrap')
const wrapOptions = [
  { value: 'nowrap', desc: '不換行，項目可能被壓縮' },
  { value: 'wrap', desc: '超出時自動換行' },
  { value: 'wrap-reverse', desc: '換行但方向反轉' },
]
const cards = [
  { title: 'Card A', desc: '前端開發' },
  { title: 'Card B', desc: '後端架構' },
  { title: 'Card C', desc: '資料庫設計' },
  { title: 'Card D', desc: 'DevOps' },
  { title: 'Card E', desc: 'UI/UX' },
]
</script>

---

# Flexbox Cheat Sheet — 容器屬性

<div class="mt-4 text-sm">

| 屬性 | 值 | 預設 |
|------|-----|------|
| `display` | `flex`, `inline-flex` | — |
| `flex-direction` | `row`, `row-reverse`, `column`, `column-reverse` | `row` |
| `flex-wrap` | `nowrap`, `wrap`, `wrap-reverse` | `nowrap` |
| `flex-flow` | `<direction> <wrap>` 的簡寫 | `row nowrap` |
| `justify-content` | `flex-start`, `flex-end`, `center`, `space-between`, `space-around`, `space-evenly` | `flex-start` |
| `align-items` | `stretch`, `flex-start`, `flex-end`, `center`, `baseline` | `stretch` |
| `align-content` | `stretch`, `flex-start`, `flex-end`, `center`, `space-between`, `space-around` | `stretch` |
| `gap` | `<length>` | `0` |

</div>

---

# Flexbox Cheat Sheet — 項目屬性

<div class="mt-4 text-sm">

| 屬性 | 值 | 預設 |
|------|-----|------|
| `order` | `<integer>` | `0` |
| `flex-grow` | `<number>` — 剩餘空間的分配比例 | `0` |
| `flex-shrink` | `<number>` — 空間不足時的縮小比例 | `1` |
| `flex-basis` | `<length>`, `auto` — 主軸方向的初始大小 | `auto` |
| `flex` | `<grow> <shrink> <basis>` 的簡寫 | `0 1 auto` |
| `align-self` | `auto`, `flex-start`, `flex-end`, `center`, `stretch`, `baseline` | `auto` |

</div>

<div class="mt-6 p-4 rounded bg-green-900/30">

🎮 練習推薦：[Flexbox Froggy](https://flexboxfroggy.com/) — 用遊戲掌握以上所有屬性！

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
