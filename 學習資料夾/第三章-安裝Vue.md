# 第三章：安裝 Vue

來源：https://docs.webmix.cc/vue3/3-an-zhuang-vue

## 3.1 下載安裝

- **手動下載 Vue**：到 [UNPKG](https://unpkg.com/browse/vue/) 的 vue 套件頁面，選定版本（例如 3.5.39），進入 `dist` 資料夾，把需要的檔案下載到專案的 `vendors/vue` 資料夾。
  - `vue.global.js` / `vue.global.prod.js`：全域掛載版（開發版 / 正式版）
  - `vue.esm-browser.js` / `vue.esm-browser.prod.js`：ES Module 版（開發版 / 正式版）
- **瀏覽器開發工具**：Chrome 安裝「Vue Devtools」擴充功能，方便檢視元件、除錯響應式資料。
- **編輯器設定**：VS Code 安裝「`Vue - Official`」擴充套件（前身為 Volar），讓編輯器正確辨識 `.vue` 檔與 Vue 相關語法。

## 3.2 第一個 Vue

### 淺白說明（用 `hello1_o.html` 實例拆解）

```html
<div id="app">
    {{ message }}
</div>

<script src="./modules/vendors/vue/vue.global.js"></script>
<script>
    const app = Vue.createApp({});
    app.mount("#app");
</script>
```

分成兩件事：
1. **`<div id="app">`**：這是一塊「畫面區域」，交給 Vue 管理。
2. **`Vue.createApp(...)`**：建立一個 Vue 應用，裡面放的物件用來定義這塊畫面需要什麼資料、什麼行為。

**「載入方式」在做什麼？**
`<script src="...vue.global.js">` 只是把 Vue 的原始碼載進來，載入後全域就會多一個 `Vue` 物件可用（所以才能直接寫 `Vue.createApp`），這就是 **Global Script** 方式，跟載入 jQuery 的方式一樣。
如果換成 **ES Module** 方式，就不是 `<script src>`，而是：
```html
<script type="module">
  import { createApp } from './vendors/vue/vue.esm-browser.js';
  const app = createApp({...});
  app.mount('#app');
</script>
```
這時候沒有全域的 `Vue`，要 `import` 出你要用的東西（`createApp`、`ref`...）。**兩種方式只是「怎麼取得 Vue 的功能」不同，結果一樣。**

**`{{ message }}` 是什麼？**
上面範例 `Vue.createApp({})` 是空的，所以 `{{ message }}` 找不到 `message`，畫面會空白。要讓它顯示文字，得把資料放進 `createApp`：
```javascript
const app = Vue.createApp({
    data() {
        return {
            message: "哈囉 Vue!!"
        };
    }
});
app.mount('#app');
```
- `data()` 是一個函式，**回傳一個物件**，物件裡的 `message` 就變成畫面可以用的資料。
- HTML 的 `{{ message }}` 會自動抓這個 `message` 的值，顯示「哈囉 Vue!!」。
- 這就是「Options API」寫法：用 `data`、`methods` 這些**固定名稱的選項（option）** 組織程式。

**Composition API 是另一種寫法，做同一件事：**
```javascript
const app = Vue.createApp({
    setup() {
        const message = Vue.ref("哈囉 Vue!!");
        return { message };
    }
});
app.mount('#app');
```
不用 `data()`，改用 `setup()`；`Vue.ref(...)` 建立一個「響應式」的值，最後 `return { message }` 把它交給畫面用。結果跟 Options API 一模一樣，只是寫法不同。

**一句話總結**：3.2 其實只有兩個獨立的選擇要理解——

| | 選項 A | 選項 B |
|---|---|---|
| Vue 怎麼載進來 | Global Script（`<script src>`，用全域 `Vue`） | ES Module（`import`） |
| 資料怎麼寫 | Options API（`data()`） | Composition API（`setup()` + `ref()`）|

四個範例檔（`hello1_o` / `hello1_c` / `hello2_o` / `hello2_c`）就是這兩個選擇的四種組合（`1`=Global、`2`=ESM，`o`=Options、`c`=Composition），畫面效果都一樣，只是寫法不同。

### 重點條列

- **兩種載入方式**：
  1. **全域掛載（Global Script）**：`<script src=".../vue.global.js"></script>`，載入後全域會有 `Vue` 物件可用。
  2. **ES Module**：`<script type="module">` 搭配 `import { createApp, ref } from '.../vue.esm-browser.js'`。
- **開發版 vs 正式版**：開發版（無 `.prod`）檔案較大，可搭配 Vue Devtools、console 會顯示完整除錯訊息；正式版（`.prod`）檔案較小，用於上線環境。
- **兩種寫法風格**：
  - **Options API**：用 `data()` 函式回傳一個物件來管理狀態。
    ```javascript
    const app = Vue.createApp({
      data() {
        return {
          message: "哈囉 Vue!!"
        };
      }
    });
    app.mount('#app');
    ```
  - **Composition API**：在 `setup()` 內用 `ref()` 建立響應式資料。
    ```javascript
    const app = Vue.createApp({
      setup() {
        const message = Vue.ref("哈囉 Vue!!");
        return { message };
      }
    });
    app.mount('#app');
    ```
- **範例檔案（2 種載入方式 × 2 種 API 風格）**：
  - `hello1_o.html`：Global Script + Options API
  - `hello1_c.html`：Global Script + Composition API
  - `hello2_o.html`：ES Module + Options API
  - `hello2_c.html`：ES Module + Composition API
- HTML 內用 `{{ message }}` 做文字插值（interpolation），畫面顯示「哈囉 Vue!!」。
- **注意**：建議透過本機伺服器（local domain）開啟測試，不要直接雙擊開啟 HTML 檔案，才能正常運作並使用 Vue Devtools。

### 3.2 補充：Options API 跟 Composition API 差在哪

兩者是平行的寫法風格，做的事情一樣，差在「怎麼組織程式碼」。用計數器例子對比：

**Options API**：資料、方法分別放進固定名稱的選項（`data`、`methods`...），讀寫要透過 `this`。
```javascript
const app = Vue.createApp({
  data() {
    return { count: 0 };
  },
  methods: {
    increment() { this.count++; }
  }
});
```

**Composition API**：所有東西寫在 `setup()` 一個函式裡，自己決定怎麼組織，讀寫 `ref` 建立的值要透過 `.value`。
```javascript
const app = Vue.createApp({
  setup() {
    const count = Vue.ref(0);
    function increment() { count.value++; }
    return { count, increment };
  }
});
```
只有 `return` 出去的東西，畫面（template）才看得到。

**核心差異對照**：

| | Options API | Composition API |
|---|---|---|
| 組織邏輯 | 按「選項類型」分類（data 一區、methods 一區） | 按「功能」分類，同一功能的 state/方法寫在一起 |
| 存取資料 | `this.xxx` | `xxx.value`（`ref`）或直接 `xxx`（`reactive`） |
| `this` | 靠 `this` 綁定物件實例 | 不用 `this`，靠閉包 |
| 程式碼複用 | 用 mixins（容易命名衝突、來源不清楚） | 用「composable」函式（自訂 hook，來源清楚） |
| 適合場景 | 小元件、邏輯簡單，一眼看懂 | 元件變大、邏輯複雜、需要抽取共用邏輯時優勢明顯 |

**為什麼會有 Composition API**：Options API 在元件變大時，同一個功能的程式碼會被拆到 `data`、`computed`、`methods`、`watch` 好幾個地方，要改一個功能得跳來跳去找。Composition API 讓「同一件事」的邏輯寫在一起，甚至能抽成獨立函式（composable）到處重複使用，這是它主要解決的痛點。

小專案兩者差不多，選順手的；元件邏輯開始變複雜、想要複用邏輯時，Composition API 的優勢才會顯現。這也呼應 3.3 計數器範例最後走向「元件化」的原因——邏輯複用的需求，正是 Composition API 存在的理由。

## 3.3 計數器

用「計數器」範例，示範同一個功能如何用不同寫法（由淺入深）逐步演進：

1. **原生 JS 版**：純手刻，按鈕（黑底白字樣式）搭配 `<script>` 自行寫 DOM 操作邏輯，手動監聽點擊事件並更新畫面文字。
2. **Vue Options API 版**：把按鈕包進 Vue app（`<div id="MyApp">`），用 `data()` 管理計數狀態、`methods` 定義點擊要執行的函式。
3. **Vue Composition API 版**：畫面結構相同，改用 `setup()` + `ref()` 管理計數狀態，點擊函式直接在 `setup()` 內定義並回傳。
4. **元件化（Component）版**：把計數器拆成可重複使用的元件 `SimpleCounter.js`（放在 `practice/components/` 資料夾），畫面中可多次實例化、各自傳入不同文字標籤（prop），元件間狀態互不影響。

**重點**：同一個功能，隨程式規模變大，會從「原生 DOM 操作」→「Vue 響應式資料綁定」→「元件化、可重用」逐步演進，這也是後續章節（元件、props）的鋪陳。

---

## 小結
1. 安裝 Vue 可下載 `dist` 資料夾內的檔案（global 或 esm 版本），並依需求選擇開發版或正式版。
2. 開發時建議加裝 Vue Devtools（瀏覽器）與 `Vue - Official`（VS Code），並透過本機伺服器開啟頁面，而非直接開啟檔案。
3. Vue App 可用 Options API（`data()` + `methods`）或 Composition API（`setup()` + `ref()`）撰寫，效果相同，是兩種平行的寫法風格。
4. 計數器範例展現同一功能從原生 JS → Vue 資料綁定 → 元件化的演進過程，元件化能讓程式碼重複使用、狀態彼此獨立。
