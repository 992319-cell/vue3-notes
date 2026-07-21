# 第六章：Vite

來源：https://docs.webmix.cc/vue3/6-vite

## 6.1 簡介

- **Vite**（官網：https://vitejs.dev/）是一個「開發＋打包工具」。前面幾章我們都是用 `<script src="vue.global.js">` 這種方式手動載入 Vue，這種做法在小練習沒問題，但專案一大（很多元件檔、很多樣式檔），手動管理載入順序、檔案路徑會變得很麻煩——Vite 就是幫你打理這些雜事的工具。

- **優點**（白話版）：
  - **有自己的本機網址可以直接開**：不用像之前那樣煩惱「要用本機伺服器開，不能雙擊開 HTML」，Vite 自己就會啟動一個網址給你用。
  - **框架獨立**：不是「只懂 Vue」的工具，換框架也能用同一套工具邏輯。
  - **支援 Vue 單一檔案元件（SFC）語法**：也就是之後會學到的 `.vue` 檔案格式（一個檔案裡同時寫 template、script、style）。
  - **Options API、Composition API 都支援**：不影響你之前學的兩種寫法。
  - **支援 SASS/SCSS**：CSS 的加強版語法（6.6 會細講）。
  - **熱模組替換（HMR）**：白話講就是「你改一行程式碼，瀏覽器只更新那一小塊畫面，不用整頁重新整理」，開發效率比手動重新整理快很多。

- **注意事項**：**要不要用 Vite，得在專案「開始前」就決定好**，不要網站做一半才臨時導入。這就像蓋房子——地基（專案的基礎架構）中途要換，會牽動整個結構，不是加一根柱子這麼簡單。

## 6.2 安裝

- **前置需求**：Node.js 22.12 以上版本。用 `node -v` 檢查目前版本（例如顯示 `v24.16.0`）。沒有的話到 https://nodejs.org/en 下載安裝。

- **建立 Vite 專案，三個步驟**：

  **第一步：建立專案骨架**
  ```bash
  npm create vite@latest
  ```
  過程中會依序詢問：
  - 專案名稱（例如 `my_vite`）
  - 框架選擇（選 Vue）
  - 變體選擇（選 JavaScript）
  - 是否現在安裝依賴（可以選否，稍後手動裝）

  完成後會產生一個 `my_vite` 資料夾，裡面已經是一份完整的 Vite + Vue 專案骨架。

  **第二步：安裝依賴套件**
  ```bash
  cd my_vite
  npm install
  ```
  這一步會產生 `node_modules` 資料夾（存放所有套件本體）跟 `package-lock.json`（記錄版本號的鎖定檔）。

  **第三步：啟動開發伺服器**
  ```bash
  npm run dev
  ```
  伺服器會跑在 `http://localhost:5173`，打開這個網址就能看到畫面。

- **常見錯誤處理**：如果安裝過程出錯，可以試著清快取重裝：
  ```bash
  npm cache clean --force
  ```
  （如果遇到權限問題，前面加 `sudo`）另外要確認**上層資料夾沒有其他 `package.json`**，避免專案設定互相干擾。

- **編輯器加強**：VS Code 可以裝「Vue VSCode Snippets」擴充套件，加快撰寫 Vue 語法的速度。

## 6.3 dev、build、preview

Vite 專案有三個核心指令，分別對應「開發」「打包上線」「預覽上線版本」三個不同階段，呼應 3.1 學過的「開發版 vs 正式版」概念：

| 指令 | 做什麼 | 網址 |
|---|---|---|
| `npm run dev` | 啟動開發用的本機伺服器，邊改邊看、有 HMR | `http://localhost:5173` |
| `npm run build` | 把專案打包、優化，產出 `dist` 資料夾（上線部署要用這個資料夾） | 無網址，只是產生檔案 |
| `npm run preview` | 啟動一個本機伺服器，讓你檢視 `dist` 資料夾打包後的實際效果 | `http://localhost:4173` |

- **手機測試**：如果想用手機連到開發中的網頁（跟電腦同一個 Wi-Fi），指令加上 `--host`：
  ```bash
  npm run dev -- --host
  ```
  執行後畫面會多顯示一個 Network 網址，手機瀏覽器輸入這個網址就能連上。

- **一句話分辨三者**：`dev` 是「邊做邊看的工地現場」，`build` 是「把工地產出正式的成品箱子（`dist`）」，`preview` 是「打開成品箱子，驗收裡面東西對不對」。

## 6.4 簡化原始碼

Vite 預設骨架的 `src` 資料夾結構不一定符合我們習慣的分類方式，這節示範怎麼重新規劃：

1. **清空 `src` 資料夾**：把 Vite 預設產生的範例檔案全部刪掉，變成空資料夾。
2. **在 `src` 底下建立三個資料夾**：`assets`（靜態資源）、`components`（元件）、`vendors`（第三方函式庫，呼應之前手動下載 Vue 檔案放的資料夾）。
3. **在 `assets` 底下再建四個資料夾**：`css`、`fonts`、`images`、`js`，把對應類型的檔案分類放好。
4. **更新 `index.html`**：

   ```html
   <!doctype html>
   <html lang="zh-Hant">
     <head>
       <meta charset="UTF-8">
       <link rel="icon" type="image/svg+xml" href="/favicon.svg">
       <meta name="viewport" content="width=device-width, initial-scale=1.0">
       <title>網站標題</title>
     </head>
     <body>
       <h1>總覽</h1>
       <div id="app"></div>
       <script type="module" src="./src/assets/js/index.js"></script>
     </body>
   </html>
   ```
   並建立一個空的 `./src/assets/js/index.js` 檔案作為程式進入點。

5. **更新 `vite.config.js`**：

   ```javascript
   import { defineConfig } from 'vite'
   import vue from '@vitejs/plugin-vue'
   import path from 'path'

   export default defineConfig({
     base: "./",             // 讓打包後的路徑用相對路徑，避免部署到子路徑時跑版
     plugins: [vue()],       // 啟用 Vue 的 SFC 支援
     resolve: {
       alias: {
         "@": path.resolve(__dirname, "./src")  // "@" 代表 src 資料夾的捷徑
       }
     }
   })
   ```

   - **`alias` 是什麼**：幫「路徑」取一個好記的「代號」。以後在程式裡想引用 `src` 底下的檔案，不用寫一長串 `../../src/assets/...`，直接用 `@/assets/...` 就能代表 `src/assets/...`，不管檔案實際巢狀多深，寫法都固定。

完成設定後，可以再測試一次 `dev`、`build`、`preview` 三個指令，確認架構調整後一切正常。

## 6.5 環境變數

- **要解決的問題**：本機開發環境（`npm run dev`）跟正式上線環境（`npm run build` 之後）常常需要不同的設定值（例如網站標題、API 網址、部署路徑），環境變數就是讓同一份程式碼，依「目前處在哪個環境」自動套用不同的值。

- **設定方式**：在專案根目錄建立兩個檔案：
  - `.env.development`：`npm run dev` 時會讀取這份
  - `.env.production`：`npm run build`（連帶 `npm run preview`）時會讀取這份

  ```
  # .env.development
  VITE_WEB_TITLE=網頁標題(開發階段)
  ```
  ```
  # .env.production
  VITE_WEB_TITLE=網頁標題
  ```

- **⚠️ 重要規則：變數名一定要用 `VITE_` 開頭**。這不是隨意的命名慣例，而是 Vite 的安全機制——**只有 `VITE_` 開頭的變數，才會被打包進最終送到瀏覽器的程式碼裡**，其他變數會被擋下來，避免不小心把後端才該知道的機密設定（例如資料庫密碼）暴露到前端程式碼中。

- **怎麼使用**：
  - HTML 檔裡：`%VITE_WEB_TITLE%`
  - JS 檔裡：`import.meta.env.VITE_WEB_TITLE`

- 用 `npm run preview` 可以驗證打包後（讀取 `.env.production`）的結果是否正確。

## 6.6 寫法: CSS

- **載入 Normalize.css**（官網：https://necolas.github.io/normalize.css/，用來統一不同瀏覽器的預設樣式差異）：
  ```bash
  npm install normalize.css
  ```
  ```html
  <link rel="stylesheet" href="./node_modules/normalize.css/normalize.css">
  ```

- **CSS 預處理器（SASS/SCSS）**：讓你寫比原生 CSS 更精簡、更有邏輯性的樣式語法（例如巢狀寫法、變數），寫完再被編譯成瀏覽器看得懂的一般 CSS。

  安裝：
  ```bash
  npm install -D sass
  ```
  （`-D` 是 `--save-dev` 的縮寫，代表「只在開發階段需要，上線不用打包進去」；`npm add` 跟 `npm install` 是同一件事的兩種寫法）

  **用法一：獨立的 CSS 檔案**——副檔名改成 `.sass` 或 `.scss`，一樣用 `<link>` 載入：
  ```html
  <link rel="stylesheet" href="./src/assets/css/index.sass">
  ```

  **用法二：寫在 SFC（單一檔案元件）裡面**：
  ```html
  <style scoped lang="sass">
  </style>
  ```
  `lang="sass"` 告訴 Vite「這段要用 SASS 語法解析」；`scoped` 是關鍵字，代表**這段樣式只會套用在這個元件自己身上**，不會影響到其他元件（避免不同元件的 class 名稱互相打架）。

## 6.7 寫法: Images

- **在 `index.html` 裡直接用**：跟平常 HTML 寫法一樣，相對路徑指到圖片位置：
  ```html
  <img src="./src/assets/images/1.jpg">
  ```

- **在 JS 或 SFC 裡動態載入圖片**，有兩種寫法：

  **方法一：用 `import` 匯入圖片路徑**
  ```javascript
  import imageUrl from "@/assets/images/2.jpg"; // 用到 6.4 設定的 "@" 捷徑
  let my_img_el = document.getElementById("my_img");
  my_img_el.src = imageUrl;
  ```

  **方法二：用 `URL` 建構子**
  ```javascript
  let my_img_el = document.getElementById("my_img");
  my_img_el.src = new URL("@/assets/images/2.jpg", import.meta.url).href;
  ```

- **在 SFC 樣版裡用 `v-bind`**（呼應 4.2 學過的 `:` 綁定屬性）：
  ```html
  <img :src="imageUrl">
  ```
  `imageUrl` 是前面用 `import` 拿到的圖片路徑變數。

## 6.8 Multi-Page（多頁面）

- **情境**：一個網站不會只有一頁，這節示範怎麼讓 Vite 專案支援多個獨立的 HTML 頁面（例如首頁 `index.html` 之外，再加一個 `about_us.html`）。

- **`npm run dev` 不用額外設定就能動**——開發階段 Vite 會自動找到新增的 HTML 檔案。但 `npm run build` 跟 `npm run preview` **會失敗**，因為打包階段 Vite 需要**明確知道有哪些頁面要打包**，不會自動去猜。

- **解法：在 `vite.config.js` 裡設定每個頁面的進入點**：
  ```javascript
  build: {
    rolldownOptions: {
      input: {
        index: path.resolve(__dirname, 'index.html'),
        about_us: path.resolve(__dirname, 'about_us.html')
      }
    }
  }
  ```
  `input` 底下列出的每一組 `key: 路徑`，就是告訴 Vite「這些都是獨立的頁面入口，打包時每個都要處理」。少列一個，`build`/`preview` 就抓不到那個頁面。

---

## 小結

1. **Vite** 是開發＋打包工具，取代手動管理 `<script src="vue.global.js">` 的麻煩，優點是本機開發伺服器方便、支援 HMR（改一行只更新一小塊畫面）、也支援 SFC 與 SASS/SCSS，但要在專案「一開始」就決定是否採用。
2. **三個核心指令**：`npm run dev`（開發，邊改邊看）、`npm run build`（打包產出 `dist`，上線用）、`npm run preview`（預覽打包後的成果）。
3. **`vite.config.js`** 是整個專案的設定中心：`base` 控制路徑寫法、`plugins` 啟用 Vue 支援、`resolve.alias` 可以設定像 `@` 這種路徑捷徑。
4. **環境變數**（`.env.development` / `.env.production`）讓同一份程式碼依環境套用不同設定，變數名**一定要 `VITE_` 開頭**才會被打包進前端，這是刻意設計的安全機制。
5. **CSS** 可以用 Normalize.css 統一瀏覽器預設樣式，也能安裝 `sass` 套件寫 SASS/SCSS，SFC 裡搭配 `scoped` 讓樣式只套用在該元件自己身上。
6. **圖片** 在純 HTML 裡直接寫相對路徑即可；在 JS/SFC 裡要動態控制圖片路徑，改用 `import` 或 `new URL(...)` 兩種寫法。
7. **多頁面專案**：`dev` 階段不用設定，但 `build`/`preview` 一定要在 `vite.config.js` 的 `build` 選項裡，把每個 HTML 頁面明確列成打包的進入點。
