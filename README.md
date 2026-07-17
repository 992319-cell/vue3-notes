# Vue3 學習筆記

> 課程文件：https://docs.webmix.cc/vue3

---

# Vue3 課程參考資料

課程文件連結：https://docs.webmix.cc/vue3

之後問課程相關問題時，先參考此連結內容再回覆。

## 筆記規格

- 筆記內容要淺白易懂，避免艱澀術語堆疊，優先用生活化比喻或前面章節學過的概念做對照說明。

## 章節筆記

（章節筆記檔案將依你指定的章節陸續建立於此資料夾）

---

# 第二章：JS ESM 模組及 Proxy

來源：https://docs.webmix.cc/vue3/2-js-esm-mo-zu-ji-proxy

## 2.1 基本模組寫法

- 使用 `export` 匯出、`import` 匯入，讓程式碼可以拆分成多個檔案模組。
- HTML 中要使用 `import`，`<script>` 標籤必須加上 `type="module"`。

```javascript
// say_hi.js
export function hi(user) {
  return `Hi, ${user}!`;
}
```

```html
<script type="module">
  import { hi } from './modules/say_hi.js';
  console.log( hi("John") );
</script>
```

**重點**：
- `export default`：每個模組最多一個預設匯出，匯入時不需要大括號，且要寫在其他具名匯入前面。
  ```javascript
  import wow, { hi, hello } from './modules/say_hi.js';
  ```
- 模組（module）自帶「延遲執行」特性，效果類似 `defer`，會等到 DOM 建立完成（DOMContentLoaded）才執行。
- `nomodule`：給不支援 ES Module 的舊瀏覽器用的備援寫法（現代瀏覽器已普遍支援，僅供參考）。
  ```html
  <script nomodule>
    alert("如果瀏覽器不支援 module 模式...");
  </script>
  ```

## 2.2 export 和 import

- **直接匯出**：宣告變數/常數/函式/類別時前面直接加 `export`。
  ```javascript
  export let my_arr = [1, 2, 3];
  export const MyData = 2022;
  export function say_hi(){ alert("abc"); }
  export class People{ constructor(user){ console.log(user); } }
  ```

- **先宣告後匯出**：統一在檔案最後用 `export {a, b}` 一次匯出多個。
  ```javascript
  function hi(user) { return `Hi, ${user}!`; }
  function hello() { return "hello"; }
  export {hi, hello};
  ```

- **整包匯入**：用 `* as` 把模組所有匯出內容收進一個物件。
  ```javascript
  import * as say from "./modules/say_hi.js";
  say.hi("John");
  ```

- **重新命名（as）**：避免命名衝突、增加可讀性。
  ```javascript
  // 匯入時重命名
  import { hi as hi2, hello } from './modules/say_hi.js';

  // 匯出時重命名
  export {hi as hi2, hello as hello2};
  ```

## 2.3 初探 Proxy

- 概念：有一份原始資料（物件、陣列），透過另一個 **Proxy 物件** 去「代理操控」它，可以攔截/客製化讀取、寫入等行為。

```javascript
let target = {};          // 原始資料
let proxy = new Proxy(target, {});  // 代理物件
```

- `Proxy` 建構子吃兩個參數：
  1. **target**：被代理的原始物件
  2. **handler**：定義各種攔截方法（trap）的物件，決定 proxy 要怎麼操控 target

- 本節只是入門，先認識 Proxy 的基本結構，handler 的完整功能（get/set/has 等 trap）留待之後深入。
- 延伸閱讀：javascript.info 的 Proxy 完整文件。

---

## 小結
1. ESM 讓 JS 可以模組化：`export` 匯出、`import` 匯入，記得 `type="module"`。
2. `export default` 一個模組限一個，具名匯出可以任意多個，也能用 `as` 改名。
3. `Proxy` 是「用一個代理物件包住原始資料」的機制，是 Vue3 響應式系統（reactive）背後的核心原理，之後章節會再深入運用。

---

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

---

# 第四章：核心語法

來源：https://docs.webmix.cc/vue3/4-he-xin-yu-fa

## 4.1 MVVM 模式及根元件

- **MVVM** 白話講就是「資料（Model）」跟「畫面（View）」中間有個自動幫你同步兩邊的人（**ViewModel**）。你只要改資料，畫面會自動更新，不用自己手動去改 DOM——這就是 Vue 在做的事。
- **根元件**：`Vue.createApp({...})` 傳進去的那個物件，掛載（`mount`）到某個 DOM 選擇器上，就是這個 App 的「根」。一個網頁可以同時有好幾個獨立的 Vue App，各自管各自的區域。

```javascript
// Options API：資料每秒 +1
const app = Vue.createApp({
  data(){ return { counter: 0 }; },
  mounted(){
    setInterval(() => { this.counter += 1; }, 1000);
  }
});
app.mount("#counter");
```

```javascript
// Composition API：同一件事
const app = Vue.createApp({
  setup(){
    const counter = Vue.ref(0);
    Vue.onMounted(() => {
      setInterval(() => { counter.value += 1; }, 1000);
    });
    return { counter };
  }
});
```

## 4.2 樣版 template - 語法

- **`v-html`**：正常 `{{ }}` 只會把資料當「純文字」印出來（就算裡面有 `<b>` 標籤也不會生效）；想讓資料裡的 HTML 標籤真的被解析成畫面元素，才用 `v-html`。
  ```html
  <div v-html="htmlContent"></div>
  ```
  ⚠️ 資料來源不可信任時（例如使用者輸入）要小心，容易被塞入惡意的 HTML/腳本。

- **`v-bind`（簡寫 `:`）**：把資料動態綁到 HTML 屬性上，屬性值就會跟著資料變。
  ```html
  <p :id="dynamicId" :class="className"></p>
  <button :disabled="isDisabled">按鈕</button>
  ```

- **樣版裡可以寫簡單運算**：`{{ }}` 裡面不是只能放變數名稱，也能寫簡單的 JS 表達式（三元判斷、字串方法都行）。
  ```html
  {{ count + 1 }}
  {{ ok ? 'YES' : 'NO' }}
  ```

- **指令（directive）長什麼樣子**：`v-指令名:參數.修飾符="表達式"`，這是後面所有 `v-if`、`v-for`、`v-on` 共用的固定寫法規則，先認得這個格式就好。

## 4.3 樣版 template - ref 屬性

- 這裡的 `ref` 不是指第二章、第三章的 `Vue.ref()`（那個是拿來做「響應式資料」用的）。這裡的 `ref` 是**在 HTML 標籤上做的標記**，用來讓 JS 直接拿到「這個標籤本人」（真正的 DOM 元素），適合要直接操作 DOM 的情境（例如手動 focus 一個輸入框）。

```html
<input type="text" ref="username">
```

```javascript
// Options API：透過 this.$refs
mounted(){
  let el = this.$refs.username;
  console.log(el.value);
}
```

```javascript
// Composition API：ref 變數名要跟 template 的 ref="" 對上
const username = Vue.ref(null);
Vue.onMounted(() => { console.log(username.value); });
return { username };
```

- 用在 `v-for` 迴圈裡的標籤上，拿到的會是「一整批元素的陣列」，而不是單一元素。

## 4.4 指令 directive - 基礎

先認識幾個最常用的指令，之後小節會各自展開細節：

- **`v-once`**：資料只綁定「這一次」，之後資料變了畫面也不會跟著動（適合真的不會再變的內容，省效能）。
- **`v-if` / `v-else-if` / `v-else`**：條件成立才「畫」這個元素，不成立就整個元素從 DOM 移除。
- **`v-show`**：不管條件成不成立，元素都還在 DOM 裡，只是用 CSS `display:none` 讓它看不見（比 `v-if` 省一個「重新建立元素」的動作）。
- **`v-on`（簡寫 `@`）**：綁定事件，像 `@click="increment"`。
- **`v-model`**：讓輸入框跟資料「雙向同步」——資料變畫面跟著變，使用者打字資料也跟著變。

## 4.5 data 函式與 methods 屬性

這節其實就是把第三章已經用過的東西講更完整：

- **`data()`**：一定要是函式，而且一定要 `return` 一個物件，回傳的物件裡每個欄位都會變成「響應式資料」，畫面可以直接用。
  ```javascript
  data(){
    return { message: "內容", count: 0 };
  }
  ```
- **`methods`**：放元件要用的函式，裡面用 `this.資料名` 讀寫 `data()` 回傳的資料。
  ```javascript
  methods: {
    increment(){ this.count++; },
    greet(name){ alert(`Hello, ${name}`); }
  }
  ```
- 這對應到我們在 `simple_counter_component.html` 除錯時遇到的實際狀況：`data()` 忘記 `return` 就是最典型的錯誤。

## 4.6 computed 屬性和 watch 屬性

- **`computed`（計算屬性）**：像是「會自動重算的資料」。你給它一個算法，它依賴的原始資料沒變的話，結果會被**快取**住，不會每次都重算；原始資料一變，它才重新算一次。適合「由其他資料算出來的值」，例如全名 = 姓 + 名。

  ```javascript
  // Options API
  computed: {
    fullName(){ return this.firstName + this.lastName; }
  }
  ```
  ```javascript
  // Composition API
  const fullName = Vue.computed(() => firstName.value + lastName.value);
  ```

- **`watch`（監控）**：不是拿來「算出一個新值」，而是「資料一變，就順便去做某件事」（例如發 API 請求、寫 log）。

  ```javascript
  // Options API
  watch: {
    question(newVal, oldVal){
      console.log(`從 ${oldVal} 改為 ${newVal}`);
    }
  }
  ```
  ```javascript
  // Composition API
  Vue.watch(data, (newVal, oldVal) => {
    console.log(`從 ${oldVal} 改為 ${newVal}`);
  });
  ```

  **簡單分辨**：要「一個新的值」→ 用 `computed`；要「值變了之後做點事」→ 用 `watch`。

## 4.7 指令 directive - class 和 style

- **`:class` 綁物件**：物件的 key 是 class 名稱，value 是 true/false，true 才會加上這個 class。
  ```html
  <p :class="{ active: isActive, 'text-danger': hasError }">文字</p>
  ```
- **`:class` 綁陣列**：陣列裡放要套用的 class 名稱（可以搭配三元判斷做條件）。
  ```html
  <p :class="[isActive ? activeClass : '', errorClass]">文字</p>
  ```
- **`:style`**：綁物件，key 是 CSS 屬性名（駝峰式），value 是值。
  ```html
  <p :style="{ color: textColor, fontSize: size + 'px' }"></p>
  ```
  也能綁陣列同時套用多組 style 物件：`:style="[baseStyle, conditionalStyle]"`。

## 4.8 指令 directive - 條件式判斷

- **`v-if` vs `v-show` 怎麼選**：
  - `v-if`：條件不成立時，元素**整個從 DOM 消失**，切換時有「重新建立」的成本，適合「不太常切換」的情境。
  - `v-show`：元素**一直都在**，只是用 CSS 藏起來，切換成本低，適合「常常切換顯示/隱藏」的情境（例如 tab 切換）。
- **`<template v-if="...">`**：想要「條件成立時同時渲染好幾個元素」，又不想多包一層沒意義的 `<div>`，可以用 `<template>` 當外殼，它本身不會出現在畫面的 DOM 裡。
  ```html
  <template v-if="condition">
    <h1>標題</h1>
    <p>段落</p>
  </template>
  ```
- `v-else` / `v-else-if` 一定要**緊接在** `v-if`（或前一個 `v-else-if`）後面，中間不能被其他標籤打斷。

## 4.9 指令 directive - 迴圈

- **陣列迴圈**：`v-for="item in items"`，`:key` 建議一定要加（給 Vue 辨識每個項目的身分，資料變動時才能精準更新，不會整批重畫）。
  ```html
  <li v-for="item in items" :key="item.id">{{ item.name }}</li>
  <li v-for="(item, index) in items" :key="item.id">{{ index }} - {{ item.name }}</li>
  ```
- **物件迴圈**：`v-for="(value, key, index) in obj"`，可以拿到值、鍵、索引。
- **數字迴圈**：`v-for="n in 10"` 會跑 1 到 10。
- **`v-for` + `v-if` 不要寫在同一個標籤上**：Vue 建議用 `<template>` 包一層再分開寫，避免「先判斷還是先迴圈」的優先權問題搞混。
  ```html
  <template v-for="item in items" :key="item.id">
    <li v-if="item.active">{{ item.name }}</li>
  </template>
  ```

## 4.10 指令 directive - 事件綁定

- **基本用法**：`@click="方法名"` 或直接寫表達式 `@click="count += 1"`。
- **事件物件**：方法的最後一個參數會自動拿到瀏覽器原生的 `event` 物件；如果是在標籤上直接寫表達式呼叫方法（inline），要拿 event 得手動傳 `$event`。
  ```html
  <button @click="greet('Alice', $event)">問候</button>
  ```
- **常用修飾符**（接在指令後面，用 `.` 串接）：
  - `.prevent`：阻止預設行為（例如表單送出不要重新整理頁面）
  - `.stop`：阻止事件冒泡（不要往外層元素繼續觸發）
  - `.once`：只觸發一次
  - `.enter`：只在按 Enter 鍵時觸發（鍵盤事件用）
  - `.self`：只有「點在這個元素本身」才觸發，點到裡面的子元素不算
  ```html
  <form @submit.prevent="handleSubmit">
    <a @click.prevent.stop="handleLink">連結</a>
  </form>
  ```
- 也能一次呼叫多個方法：`@click="foo(), bar()"`。

## 4.11 指令 directive - v-model

`v-model` 就是幫你把「監聽輸入事件」+「更新資料」這兩件事包在一起的語法糖，不同表單元素綁的資料型態不一樣：

| 表單元素 | 綁定的資料型態 |
|---|---|
| 文字輸入框 / textarea | 字串 |
| checkbox 單一個 | 布林值（打勾與否） |
| checkbox 多個（用同一個 `v-model`） | 陣列（打勾項目的 value 集合） |
| radio | 選中那個 radio 的 value |
| select | 選中 option 的 value |

```html
<input v-model="message">
<input type="checkbox" value="a" v-model="selected">
<input type="checkbox" value="b" v-model="selected">
<select v-model="choice">
  <option v-for="opt in options" :value="opt.value">{{ opt.text }}</option>
</select>
```

修飾符：
- `.lazy`：預設是打字當下就同步，加這個改成「失焦或按 Enter 才同步」
- `.trim`：自動去掉頭尾空白
- `.number`：自動把輸入的字串轉成數字

## 4.12 練習：checkbox 全選

這題把 4.6 的 `computed`、4.9 的 `v-for`、4.11 的 `v-model` 三個概念兜在一起，是很好的綜合練習：

```javascript
data(){
  return {
    items: [
      { id: "opt1", value: "a" },
      { id: "opt2", value: "b" },
      { id: "opt3", value: "c" }
    ],
    checkedItems: []   // 存放目前被勾選的 value
  };
},
computed: {
  // 只要「已勾選數量」等於「總數量」，就代表全選了
  isCheckAll(){
    return this.checkedItems.length === this.items.length;
  }
},
methods: {
  checkAllItems(){
    if(this.isCheckAll){
      this.checkedItems = [];               // 已全選 → 點一下變全不選
    } else {
      this.checkedItems = this.items.map(item => item.value); // 未全選 → 點一下變全選
    }
  }
}
```

```html
<input type="checkbox" id="all" :checked="isCheckAll" @click="checkAllItems">
<label for="all">全選</label>

<input v-for="item in items" :key="item.id"
       type="checkbox" :value="item.value" v-model="checkedItems">
```

**重點**：「全選」checkbox 本身不用 `v-model`，而是用 `:checked` 顯示目前是否全選、`@click` 手動控制點擊行為，因為它要控制的是「一群」checkbox，邏輯比單純雙向綁定複雜一點。

## 4.13 生命週期中的 updated

- 重點觀念：**資料變了，不代表畫面（DOM）馬上就變了**。Vue 會把畫面更新排成一批，稍後才一次處理，所以「改資料」的那行程式碼後面，馬上去讀 DOM，讀到的還是舊的畫面。

```javascript
methods: {
  increment(){
    this.count++;                          // 資料已經變了
    console.log(this.$refs.el.textContent); // 但這裡讀到的還是「舊」畫面
  }
},
updated(){
  // 這個鉤子會在「DOM 真的更新完」之後才執行，這裡讀到的才是新畫面
  console.log(this.$refs.el.textContent);
}
```

- 白話理解：`updated` 就是「畫面真的畫完了，通知你一聲」的時機點，需要在資料變化「之後」去操作真實 DOM，才要用它。

## 4.14 生命週期及 template 屬性

- Vue 元件從「出生」到「死亡」會經過固定的幾個時間點，每個時間點都有一個對應的鉤子（hook）函式可以插入自己的邏輯：

| 階段 | 鉤子 | 白話說明 |
|---|---|---|
| 建立 | `beforeCreate` | 元件剛開始初始化，還拿不到 `data` |
| 建立 | `created` | `data` 已經準備好了，但畫面（DOM）還沒生出來 |
| 掛載 | `beforeMount` | 準備要把畫面塞進真實 DOM 之前 |
| 掛載 | `mounted` | 畫面已經真的出現在網頁上了，可以安全操作 DOM |
| 更新 | `beforeUpdate` | 資料變了，但畫面還沒重畫 |
| 更新 | `updated` | 畫面已經重畫完成（就是 4.13 講的那個） |
| 卸載 | `beforeUnmount` | 元件準備被移除之前 |
| 卸載 | `unmounted` | 元件已經被移除、消失了 |

- **Composition API 沒有 `create` 階段**（因為 `setup()` 執行的時機本身就等同 `created`），其餘六個都有對應的 `on開頭` 函式：
  ```javascript
  setup(){
    Vue.onBeforeMount(() => {});
    Vue.onMounted(() => {});
    Vue.onBeforeUpdate(() => {});
    Vue.onUpdated(() => {});
    Vue.onBeforeUnmount(() => {});
    Vue.onUnmounted(() => {});
  }
  ```

- **`template` 屬性**：元件定義物件裡可以直接寫一個 `template` 字串欄位，把 HTML 樣版寫在 JS 裡面（我們在 `SimpleCounter.js` 已經用過這個寫法）。好處是同一份元件定義可以重複拿去 `mount`/`unmount`，方便做「動態掛載、動態卸載」的練習。

---

## 小結

1. **MVVM**：改資料、Vue 自動幫你同步畫面，不用手動操作 DOM。
2. **樣版語法**：`{{ }}` 純文字、`v-html` 解析 HTML、`v-bind`（`:`）綁屬性、`v-on`（`@`）綁事件，都遵循 `v-指令:參數.修飾符="表達式"` 的固定格式。
3. **`computed` 算新值、`watch` 做副作用**——資料一變要「拿到結果」用 computed，資料一變要「順便做事」用 watch。
4. **`v-if` 整個拆掉重建、`v-show` 只是藏起來**；`v-for` 記得加 `:key`；`v-for` 跟 `v-if` 不要同時寫在同一標籤上。
5. **`v-model` 是雙向綁定的語法糖**，不同表單元素綁到的資料型態不一樣（字串、布林、陣列⋯）。
6. **生命週期**是元件從建立到銷毀的固定流程（`created` → `mounted` → `updated` → `unmounted`），需要在特定時機做事（尤其是「畫面更新完再做事」）就掛對應的鉤子。
