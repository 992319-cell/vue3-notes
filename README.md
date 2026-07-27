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

### 4.3 補充：為什麼需要 `ref`、以及為什麼初始值要給 `null`

**先分清楚「操作資料」跟「操作 DOM 元素」的差別**

`{{ }}`、`v-bind` 這些都是操作「資料」——你只要改資料（例如 `this.message = "掰掰"`），Vue 會自動幫你把畫面同步好，你完全不用自己去找那個 `<p>` 標籤動手改。這就是 4.1 MVVM 講的「改資料，畫面自動更新」。

但有些事，**光靠改資料辦不到**，因為那些動作的對象根本不是「資料」，而是「畫面上真的被瀏覽器建出來的那個實體標籤」，例如：

- **叫瀏覽器把游標移到某個輸入框**：`el.focus()`——「游標要移去哪」不是資料能存的東西，字串 `"哈囉"` 沒有 focus 這個功能，只有真正畫在網頁上的那個 `<input>` 標籤本人，瀏覽器才認得、才能下這個指令。
- **量測一個元素畫出來之後實際多高**：`el.offsetHeight`——這個高度是瀏覽器排版完才算得出來的結果，你的 `data()` 裡從來沒存過這個值。
- **直接命令子元件做某件事**：不是透過改資料讓子元件跟著變，而是直接呼叫子元件內部的方法。

`ref="名字"` 就是解決這個問題的機制：在 HTML 標籤上貼一張「標籤紙」，讓你之後可以在 JS 裡透過這個名字，把畫面上那個真正的標籤本人挖出來，對它做這些資料層面辦不到的操作。

**為什麼 Composition API 寫法要先 `Vue.ref(null)`**

```javascript
const username = Vue.ref(null); // 先佔位，此刻還沒有東西可以指
```

這行程式碼是寫在 `setup()` 裡，**一開始就會執行**——但這時候畫面（DOM）根本還沒被瀏覽器建出來（呼應 4.14 的生命週期：`setup()` 執行的時間點等於 `created`，DOM 要到 `mounted` 才存在）。所以此刻 `username` 根本沒有真實元素可以指向，只能先給一個「佔位、之後會補上真值」的初始值。

`null` 在這裡的意思是「這裡目前是空的，但之後會有東西」，是誠實反映當下狀態的寫法（比隨便塞 `0` 或 `""` 語意更清楚）。等到 `mounted` 這個時間點，畫面真的生成了，Vue 才會自動把畫面上那個 `ref="username"` 的標籤本人，塞進 `username.value` 裡：

```javascript
Vue.onMounted(() => {
  console.log(username.value); // 這裡才真的是 <input> 元素，不再是 null
});
```

**一句話總結**：`ref` 屬性讓你跳過 Vue「改資料、自動同步畫面」的機制，直接拿到畫面上的標籤本人；Composition API 寫法要先給 `null`，是因為宣告的當下 DOM 還不存在，只能先佔位，等 `mounted` 之後 Vue 才會自動補上真正的元素。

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

## 4.15 補充 Q&A：生命週期與 computed 常見疑問

### `createApp()` 跟 `created` 有關係嗎？

沒有直接關係，只是剛好都叫 "create"，容易搞混：

- **`createApp()`**：你**主動呼叫**的 API，只呼叫一次，作用是「把元件定義物件變成一個真正的 Vue App」。就像「決定要開一家店」這個動作本身。
- **`created`**：Vue **內部自動**幫你跑 `app.mount()` 的過程中，依序經過 `beforeCreate → created → beforeMount → mounted` 時，順便觸發的其中一站，不是你主動按的按鈕。

關係是「因果」：你呼叫 `createApp().mount()`，才會**觸發**整串生命週期（包含 `created`），但兩者是不同層次的東西。

### `mount` 動作、`mounted` 鉤子、`updated` 鉤子，差在哪？

- **`app.mount("#app")`**：你主動呼叫的動作，只做一次，把元件第一次塞進真實網頁。
- **`mounted`**：對應「畫面第一次出現在網頁上」，元件一輩子只會出生一次，所以**只執行一次**。
- **`updated`**：對應「畫面重畫完成」，只要資料變動造成重新渲染，就會再觸發一次，可以發生 **0 次到無限多次**，且一定排在 `mounted` 之後才可能出現。

```
app.mount("#app")            ← 你按下去的動作，只按一次
      │
beforeMount → mounted        ← 自動經過，只發生一次
      │
      │（之後只要資料變了...）
      ▼
beforeUpdate → updated       ← 每次資料變動都會再經過一次，可重複發生
beforeUpdate → updated
      ...
```

### 生命週期鉤子的常見運用時機

| 鉤子 | 常見用途 |
|---|---|
| `created` | 發 API 請求抓資料、初始化跟畫面無關的邏輯（此時資料已就緒，但 DOM 還沒生成，不能做） |
| `mounted` | 操作真實 DOM（第三方套件如圖表庫、地圖）、手動 focus 輸入框、量測元素尺寸、綁定 `window`/`document` 事件、啟動計時器 |
| `updated` | 畫面重畫後重新校正尺寸、跟第三方套件同步。⚠️ 少用，容易在裡面改資料又觸發下一輪 `updated`，造成無限迴圈 |
| `beforeUnmount` / `unmounted` | 清理善後：清掉 `mounted` 時設的 `setInterval`/`setTimeout`、移除事件監聽、取消 API 請求或斷開連線，避免記憶體洩漏 |

**常見新手 bug**：在 `mounted` 開了計時器，卻忘記在 `unmounted` 清掉：

```javascript
mounted(){
  this.timer = setInterval(() => { this.count++ }, 1000);
},
unmounted(){
  clearInterval(this.timer); // 沒寫這行，元件消失後計時器還是會在背景繼續跑
}
```

### `computed` 跟 `updated` 差在哪？

兩者**根本不是同一種東西**：`computed` 是一份「資料」，`updated` 是一個「動作（鉤子）」。

| | `computed` | `updated` |
|---|---|---|
| 它是什麼 | 一個**資料**（給畫面用的值） | 一個**動作**（生命週期鉤子） |
| 用途 | 從其他資料「算出一個新值」 | 畫面重畫完之後「順便做點事」 |
| 有沒有回傳值 | 有，`return` 的值就是它的內容 | 沒有，只是執行一段程式碼 |
| 有沒有快取 | 有，依賴沒變就不重算 | 沒有這個概念，每次重畫都跑 |
| 畫面上怎麼用 | 像變數一樣直接用 `{{ fullName }}` | 畫面上看不到它，純粹是背景邏輯 |

### computed 的使用口訣與常見情境

判斷要不要用 `computed`，問自己一句話：**「這個值可不可以從其他現有的資料，用一個算式直接得出來？」**

- 可以 → 用 `computed`（自動同步，不會忘記手動更新）
- 不行，是使用者直接輸入或操作出來的原始值 → 用 `data`

不用 computed（容易忘記手動同步，造成資料不一致）：
```javascript
data(){
  return { firstName: "小明", lastName: "王", fullName: "王小明" }; // 手動維護
},
methods: {
  changeFirstName(newName){
    this.firstName = newName;
    this.fullName = this.lastName + newName; // 每個改到 firstName 的地方都要記得同步
  }
}
```

改用 computed（自動同步）：
```javascript
data(){
  return { firstName: "小明", lastName: "王" };
},
computed: {
  fullName(){
    return this.lastName + this.firstName; // 依賴一變就自動重算，不用手動 return() 呼叫
  }
}
```

常見情境：
- 篩選列表：`activeUsers(){ return this.users.filter(u => u.active); }`
- 排序列表：`sortedItems(){ return [...this.items].sort((a, b) => a.price - b.price); }`
- 計算總金額：`totalPrice(){ return this.cart.reduce((sum, item) => sum + item.price * item.qty, 0); }`
- 判斷是否全選（`v_model_checkbox_o.html` 的 `isCheckAll`）：永遠可以從 `checkedItems` 和 `items` 算出來，不用另開 `data` 存。

**不要用 computed 的情況**：如果是「資料變了之後要去做一件事」（發 API、console.log、操作 DOM），那是 `watch` 的工作，不是 computed——computed 只負責「算出值」，不該拿來做副作用。

---

## 小結

1. **MVVM**：改資料、Vue 自動幫你同步畫面，不用手動操作 DOM。
2. **樣版語法**：`{{ }}` 純文字、`v-html` 解析 HTML、`v-bind`（`:`）綁屬性、`v-on`（`@`）綁事件，都遵循 `v-指令:參數.修飾符="表達式"` 的固定格式。
3. **`computed` 算新值、`watch` 做副作用**——資料一變要「拿到結果」用 computed，資料一變要「順便做事」用 watch。
4. **`v-if` 整個拆掉重建、`v-show` 只是藏起來**；`v-for` 記得加 `:key`；`v-for` 跟 `v-if` 不要同時寫在同一標籤上。
5. **`v-model` 是雙向綁定的語法糖**，不同表單元素綁到的資料型態不一樣（字串、布林、陣列⋯）。
6. **生命週期**是元件從建立到銷毀的固定流程（`created` → `mounted` → `updated` → `unmounted`），需要在特定時機做事（尤其是「畫面更新完再做事」）就掛對應的鉤子。


---

# 第五章：Vue 元件

來源：https://docs.webmix.cc/vue3/5-vue-yuan-jian

## 5.1 建立及使用元件

- **元件（Component）** 就是把一段「畫面 + 邏輯」包成一個可以重複使用的積木，之後要用就直接把積木拿出來拼，不用每次都重新寫一遍。
- **全域註冊**：用 `app.component("名稱", 元件物件)` 註冊過一次，整個 App 裡任何地方都可以直接用這個元件標籤。

  ```javascript
  // TextOnly.js
  export default {
    template: "<p>這是 TextOnly 元件的段落文字</p>"
  };
  ```
  ```javascript
  import TextOnly from "./components/TextOnly.js";
  const app = Vue.createApp({});
  app.component("TextOnly", TextOnly); // 全域註冊
  app.mount("#app");
  ```
  ```html
  <text-only></text-only>
  ```

- **區域註冊**：把元件放進某個「父元件」的 `components` 選項裡，這個元件就**只有這個父元件能用**，別的地方用不到。適合「只有某個特定畫面才需要」的元件，避免全域塞太多用不到的東西。

  ```javascript
  // ButtonCounterParent.js
  import ButtonCounter from "./ButtonCounter.js";
  export default {
    components: { ButtonCounter },   // 只在這個父元件裡可以用 <button-counter>
    template: `<div><button-counter></button-counter></div>`
  };
  ```

- **要在頁面上使用一個區域元件，三個步驟**：
  1. `import` 進來：`import ButtonCounterParent from "./components/ButtonCounterParent.js";`
  2. 註冊（可全域可區域）：`app.component("ButtonCounterParent", ButtonCounterParent);`
  3. 樣板裡使用：`<button-counter-parent></button-counter-parent>`

### 5.1 補充：`app.component("TextOnly", TextOnly)` 這行到底在幹嘛

拆開三行一起看，會更清楚每一步在做什麼：

```javascript
import TextOnly from "./components/TextOnly.js";  // 第 1 步
const app = Vue.createApp({});                     // 第 2 步
app.component("TextOnly", TextOnly);                // 第 3 步
```

**第 1 步：`import` 只是把檔案內容搬進 JS 世界**

這行執行完，`TextOnly` 只是一個**普通的 JS 變數**，內容是 `TextOnly.js` 裡 `export default` 出來的物件（例如 `{ template: "<p>...</p>" }`）。到這裡為止，**Vue 完全不知道這個東西的存在**，更不知道網頁上寫的 `<text-only></text-only>` 標籤跟這個 JS 變數有什麼關係——兩者現在是互不相干的兩個世界（一個是 JS 變數，一個是 HTML 標籤）。

**第 3 步：`app.component(...)` 才是真正「牽線」的動作**

```javascript
app.component("TextOnly", TextOnly);
//            └────┬────┘  └───┬──┘
//         第一個參數：      第二個參數：
//         字串，「以後      剛剛 import 進來的
//         樣版裡看到這個    「元件定義物件」本人
//         名字」
```

這行是在跟 Vue 說：「你的樣版解析器以後如果看到叫這個名字的標籤，內容就是這個物件」——把「名字」和「內容」兩者對應起來的登記動作。

**比喻**：`import` 就像「把一份文件從隨身碟複製到電腦桌面」——文件確實在電腦裡了，但公司系統（Vue 的樣版解析器）還完全不認識它。`app.component("TextOnly", TextOnly)` 就像「拿這份文件去給行政人員登記：以後只要看到『TextOnly』這個代號，就是在指這份文件」——這樣公司系統之後查到這個代號，才對得上內容。

**為什麼一定要這一步，不能 `import` 完就直接用**：因為 HTML 樣版（`<text-only></text-only>`）跟 JS 變數是兩個不同的世界，Vue 解析樣版時看到 `<text-only>` 這幾個字，**不會自動去猜**它對應哪個 JS 變數，必須靠 `app.component()` 手動把對應關係講清楚。

**補充：兩個名字可以取不同的**，範例裡字串跟變數剛好都叫 `TextOnly` 只是方便對照：
```javascript
app.component("MyText", TextOnly); // 註冊的名字改成 MyText
```
```html
<my-text></my-text> <!-- HTML 標籤就要跟著改用 MyText -->
```

- **元件標籤命名**：可以混用「連字號小寫（kebab-case）」或「駝峰式大寫開頭（PascalCase）」，也可以寫成「自我封閉標籤」或「開始/結束成對標籤」，總共 4 種寫法效果一樣：
  ```html
  <button-counter></button-counter>
  <button-counter />
  <ButtonCounter></ButtonCounter>
  <ButtonCounter />
  ```

### 5.1 補充二：全域跟區域註冊，範例檔看起來一樣是因為差異藏在更深一層

以 `component1.html` 的實際練習檔為例：

```javascript
// component1.html（root app）
import TextOnly from "./components/TextOnly.js";
import ButtonCounterParent from "./components/ButtonCounterParent.js";

app.component("TextOnly", TextOnly);                      // 全域註冊
app.component("ButtonCounterParent", ButtonCounterParent); // 也是全域註冊！
```

如果只看 root app 這一層，會發現 `TextOnly` 跟 `ButtonCounterParent` 的載入、註冊、使用方式**寫法一模一樣**——這不是錯覺，因為 `ButtonCounterParent` 對 root app 來說**真的也是全域註冊**。**真正的「區域註冊」藏在 `ButtonCounterParent.js` 檔案內部**，要打開那個檔案才看得到：

```javascript
// ButtonCounterParent.js
import ButtonCounter from "./ButtonCounter.js";
export default {
  components: { ButtonCounter },   // 區域註冊：註冊對象是「這個元件自己」，不是 app
  template: `
    <div>
      <h1>這是按鈕父層元件</h1>
      <button-counter></button-counter>
    </div>
  `
}
```

**兩者的差異不是「怎麼寫」，是「註冊完之後，誰能用這個標籤」**：

| | 全域註冊 `app.component()` | 區域註冊 `components: {...}` |
|---|---|---|
| 註冊在誰身上 | 整個 `app`（根應用程式） | 某一個特定元件自己 |
| 誰能用這個標籤 | 任何地方的樣版都能用（root、其他元件內部都行） | 只有註冊它的那個元件自己的樣版能用 |

`component1.html` 的 root app 從頭到尾**只認識 `TextOnly` 跟 `ButtonCounterParent`**（因為只有這兩個在 `app` 上註冊過）。`ButtonCounter` 這個名字，root app 完全不認識，它只活在 `ButtonCounterParent` 自己的世界裡。

**可驗證的實驗**：如果直接在 `component1.html` 的 `#my_block` 裡加一行 `<button-counter></button-counter>`（不是 `button-counter-parent`），畫面會是**空白**，因為 `button-counter` 從沒被註冊在 `app` 上——這就是全域跟區域的實際差別，肉眼要打開子元件檔案才看得出來。

### 5.1 補充三：`components` 選項跟 `template` 屬性的關係

這兩個欄位是寫在**同一個元件定義物件**裡、互相搭配的東西：

```javascript
export default {
  components: { ButtonCounter },   // 先「宣告」：我允許用 ButtonCounter 這個子元件
  template: `<button-counter></button-counter>`  // 才是真正「使用」的地方
}
```

- **`components`**：宣告「這個元件的 `template` 裡，允許使用哪些子元件標籤」。
- **`template`**：這個元件「畫面長什麼樣子」的地方，真正把標籤寫出來、渲染成畫面。

沒有 `components` 宣告過的標籤，就算寫在 `template` 裡，Vue 也不認識它，會被當成一個普通、沒作用的 HTML 標籤。而「區域註冊只有這個元件自己能用」的真正意思，就是 `components` 宣告的子元件，只有在**同一個物件裡的那個 `template`** 才找得到，其他任何物件的 `template`（包括 root app 的、包括其他元件的）都找不到。

對照只有純 HTML、沒有用到其他元件的 `TextOnly.js`：
```javascript
export default {
  template: `<p>這是 TextOnly 元件的段落文字</p>`  // 沒用到別的元件，所以不需要 components 欄位
}
```
`components` 欄位只有在 `template` 裡想用別的元件時才需要宣告。

## 5.2 元件上的屬性 - props

- **`props`** 是「父元件傳資料給子元件」的管道，子元件在標籤上開放哪些「屬性」可以被外部塞值進來。

  ```javascript
  // 子元件
  export default {
    props: ['greetMsg'],
    template: `<p>{{ greetMsg }}</p>`
  };
  ```

- **命名慣例**：JS 裡宣告用駝峰式（`greetMsg`），但 HTML 標籤上要改用連字號小寫（`greet-msg`），這是 HTML 屬性不分大小寫的天生限制，Vue 會自動幫你互轉。

  ```html
  <text-only greet-msg="哈囉"></text-only>
  ```

- **元件內部怎麼讀 props**：
  - Options API：直接 `this.greetMsg`
  - Composition API：`setup(props)` 的第一個參數就是 props，讀 `props.greetMsg`

- **靜態 props vs 動態 props**：
  - 靜態：直接寫死字串 `greet-msg="哈囉"`
  - 動態：用 `:`（`v-bind`）綁父元件自己的資料，資料變、子元件收到的值也跟著變
    ```html
    <text-only :greet-msg="myMessage"></text-only>
    ```

## 5.3 練習：分頁器（Paginator）

用一個「分頁元件」的練習，把 5.1（建立元件）+ 5.2（props）+ 4.6（computed）三個概念兜在一起：

1. **第一步：照著靜態畫面做出元件**——先有一份寫死的分頁 HTML（上一頁/下一頁箭頭 + 數字按鈕 1~10），把它原封不動包成 `components/ThePaginator.js`，掛載到 `#paginator_block`。這步驟只是把「畫面」搬進元件裡，還沒有動態邏輯。

2. **第二步：加上 props 跟 computed，讓它變成真的能用的分頁器**：
   - 開放三個 props：
     - `total-items`：資料總筆數
     - `items-per-page`：每頁要顯示幾筆
     - `current-page`：目前在第幾頁
   - 用 `computed` 算出 `totalPages`（總共有幾頁）：
     ```javascript
     props: ['totalItems', 'itemsPerPage', 'currentPage'],
     computed: {
       totalPages(){
         return Math.ceil(this.totalItems / this.itemsPerPage);
       }
     }
     ```
   - 樣版裡的頁碼按鈕改成依 `totalPages` 用 `v-for` 動態產生，不再是寫死的 1~10。

**重點**：這題示範了元件開發的典型流程——先做出「畫面骨架」，再用 `props` 決定「外部可以餵給它什麼資料」，最後用 `computed` 把資料換算成畫面需要的呈現值。

## 5.4 元件上的事件 - Events

- Props 是「父傳資料給子」的單向管道，但如果**子元件想通知父元件發生了什麼事**（例如按了按鈕），就要靠 **自訂事件**。
- **`emits`**：在子元件宣告「我會發出哪些事件」（跟 `props` 宣告「我能收哪些資料」是對稱的概念）。
- **`$emit`**：在子元件內部，時機到了就「觸發」這個事件。

  ```javascript
  // ButtonOnly.js
  export default {
    emits: ['myEvent'],
    methods: {
      handleClick(e){
        this.$emit('myEvent', e, '其它資料'); // 觸發事件，可以附帶參數
      }
    },
    template: `<button @click="handleClick">按我</button>`
  };
  ```

### 5.4 補充：`$emit('myEvent', $event, '其它資料')` 三個參數各自代表什麼

以實際練習檔 `ButtonOnly.js` 的寫法為例：
```html
<button @click="$emit('myEvent', $event, '其它資料')">這是按鈕</button>
```

三個參數各自的角色：

| `$emit` 參數順序 | 這個範例的值 | 作用 |
|---|---|---|
| 第 1 個 | `'myEvent'` | 決定要觸發哪個事件，必須跟 `emits: ["myEvent"]` 宣告的名字一致，Vue 用它來找對應的監聽器，**不會傳給父元件** |
| 第 2 個 | `$event` | 原生的瀏覽器 DOM 事件物件。因為 `@click` 這裡是直接寫表達式（inline），不是呼叫一個方法名稱，所以要拿到原生 `event`，得靠 Vue 提供的特殊變數 `$event` 手動傳（呼應 4.10 事件綁定學過的規則） |
| 第 3 個 | `'其它資料'` | 你自己想額外夾帶給父元件的任何資料，跟 Vue 或原生事件都無關，可以換成任何值（字串、數字、物件、變數） |

**父元件怎麼接住這些參數**：
```html
<button-only @my-event="test"></button-only>
```
```javascript
methods: {
  test(e, myData){
    //   └┬┘ └──┬──┘
    //  對應第2個參數  對應第3個參數
  }
}
```

**關鍵規則**：`$emit` 的**第 1 個參數（事件名稱）不會出現在父元件的函式參數裡**，父元件收到的參數是從 `$emit` 的**第 2 個參數開始依序對應**下去的（第 2 個對應 `test` 的第 1 個參數，第 3 個對應第 2 個參數，以此類推）。

- **父元件監聽子元件事件**：跟監聽原生 DOM 事件的 `@` 語法一模一樣，只是事件名稱換成你自訂的：
  ```html
  <button-only @my-event="test"></button-only>
  ```
  ```javascript
  methods: {
    test(e, myData){
      console.log(e, myData); // 依序收到 $emit 傳出來的參數
    }
  }
  ```

- 事件也能加修飾符，例如 `.once`：`@my-event.once="test"`，只處理第一次觸發。
- **官方建議**：`emits` 雖然不寫也能動（不像 `props` 沒宣告就完全收不到值），但官方建議還是要寫，理由是**方便其他人讀程式碼時，一眼就看出這個元件會發出哪些事件**（自我文件化）。

## 5.5 練習：頁籤（Tabs）

用「頁籤切換」練習動態元件的概念：

- **`<component :is="元件名稱">`**：Vue 內建的特殊標籤，`:is` 綁的值是「元件名稱字串」，Vue 會即時把畫面換成該名稱對應的元件。這是「動態切換要顯示哪個元件」的標準做法。

- **實作步驟**：
  1. 用 `v-for` 迴圈跑出頁籤按鈕，被選到的按鈕加上 `active` class，點擊時更新 `currentTab` 這個資料。
  2. 分別註冊三個內容元件：`tab1_content`、`tab2_content`、`tab3_content`（各自的 `template` 就是該頁籤要顯示的內容）。
  3. 用 `computed` 算出「目前應該顯示哪個元件的名稱」，通常是把 `currentTab` 的值跟固定字串拼起來：
     ```javascript
     computed: {
       current_tab_component(){
         return this.currentTab + '_content'; // 例如 "tab1" + "_content" = "tab1_content"
       }
     }
     ```
  4. 樣版裡用算出來的名稱動態渲染：
     ```html
     <component :is="current_tab_component"></component>
     ```

**重點**：這題把「一組按鈕決定狀態」→「用 computed 把狀態換算成一個字串」→「用 `<component :is>` 依這個字串動態渲染對應元件」串起來，是很常見的頁籤/分頁內容切換模式。

## 5.6 Fallthrough Attributes（穿透屬性）

- 白話理解：如果你在元件標籤上寫了一個屬性，但這個屬性**沒有被子元件宣告成 `props`**，Vue 不會直接丟掉它，而是**自動把它「流」到子元件樣板裡的根元素**上（例如 `class`、`id`、原生 HTML 屬性）。

  ```javascript
  // FallthroughButton.js（沒有宣告 class 相關的 prop）
  export default {
    template: `<button>按我</button>`
  };
  ```
  ```html
  <fallthrough-button class="large"></fallthrough-button>
  ```
  結果會自動變成：
  ```html
  <button class="large">按我</button>
  ```
  即使 `FallthroughButton` 內部完全沒寫任何跟 `class` 有關的邏輯，Vue 也會自動幫你把 `class="large"` 接到樣板的根元素上。

- **關閉這個自動行為**：在元件選項加上 `inheritAttrs: false`，這樣屬性就不會自動流過去，改由你自己決定要接到哪個元素上。
- **手動存取穿透過來的屬性**：用 `$attrs`。
  ```javascript
  export default {
    inheritAttrs: false,
    mounted(){
      console.log(this.$attrs.class); // 手動讀取外部傳進來、沒被宣告成 prop 的屬性
    },
    template: `<div><span class="icon"></span><div v-bind="$attrs">文字區塊</div></div>`
    // 手動把 $attrs 綁到想要的元素，例如變成 <div class="large">文字區塊</div>
  };
  ```

**重點**：這是「props 沒接住的屬性，何去何從」的機制——預設會自動貼到根元素，需要更細膩控制（例如貼到根元素以外的地方）才需要關掉自動行為、改手動處理。

## 5.7 Slots（插槽）

- **基本用法**：`<slot>` 是子元件樣板裡「挖一個洞」，讓父元件可以把**內容（HTML 片段，不只是資料）**塞進這個洞裡。
  ```javascript
  // FancyButton.js
  export default {
    template: `<button class="fancy-btn"><slot>預設文字</slot></button>`
  };
  ```
  ```html
  <fancy-button>點我</fancy-button>
  <!-- 洞裡塞了「點我」，最終畫面：<button class="fancy-btn">點我</button> -->

  <fancy-button></fancy-button>
  <!-- 父元件沒塞內容，就顯示 <slot> 裡寫的預設文字：<button class="fancy-btn">預設文字</button> -->
  ```
  - `<slot>` 標籤裡面寫的內容，就是「父元件沒有提供內容時的預設值」。

- **具名插槽（Named Slots）**：一個元件如果要挖「不只一個洞」，每個洞要取名字區分，沒取名字的洞名字預設叫 `default`。
  ```javascript
  // BaseLayout.js
  export default {
    template: `
      <div class="header"><slot name="header"></slot></div>
      <div class="main"><slot></slot></div>
      <div class="footer"><slot name="footer"></slot></div>
    `
  };
  ```
  父元件用 `v-slot:洞名稱`（簡寫 `#洞名稱`）搭配 `<template>` 指定要塞進哪個洞：
  ```html
  <base-layout>
    <template #header><h1>標題區</h1></template>
    <p>這段沒指定名稱，會自動塞進沒取名的 default 洞</p>
    <template #footer><p>頁尾區</p></template>
  </base-layout>
  ```

- **作用域插槽（Slot Props）**：更進階的用法，子元件不只讓父元件塞內容，還可以**把自己內部的資料，透過 slot 標籤上的屬性「傳回」給父元件用**。
  ```javascript
  // FancyList.js
  export default {
    template: `
      <li v-for="item in items" :key="item.id">
        <slot :itemData="item"></slot>
      </li>
    `
  };
  ```
  父元件用 `v-slot:洞名稱="接收用的變數名"` 接住子元件傳回來的資料：
  ```html
  <fancy-list>
    <template v-slot:default="slotProps">
      {{ slotProps.itemData.title }}
    </template>
  </fancy-list>
  ```

**重點**：三種 slot 是由淺入深的關係——基本 slot（塞內容+預設值）→ 具名 slot（一個元件挖多個洞）→ 作用域 slot（子元件的資料也能透過洞傳回來給父元件用）。

## 5.8 Provide 及 Inject 概念

- **要解決的問題（Prop Drilling）**：正常資料要往下傳，得靠 `props` 一層一層往下遞，即使中間的元件根本用不到這份資料，也得幫忙「代轉」一手，元件層級一多，會很麻煩、很囉唆。

  ```
  祖先元件（有資料）
        │ props 往下傳
        ▼
  中間元件（自己用不到，但還是要幫忙轉一手）
        │ props 繼續往下傳
        ▼
  後代元件（真正要用資料的地方）
  ```

- **解法：`provide` + `inject`**：祖先元件用 `provide()` 把資料「攤開放著」，底下**不管隔幾層**的任何後代元件，只要用 `inject()` 講出對應的名字，就能直接拿到，不需要中間元件手動代傳。

  ```javascript
  // 祖先元件 PostContent.js
  export default {
    data(){ return { msg: "哈囉" }; },
    provide(){
      return { msg: this.msg }; // 攤開提供給後代用
    }
  };
  ```
  ```javascript
  // 後代元件 PostMsg.js（不管隔幾層都能拿到）
  export default {
    inject: ['msg'],
    template: `<p>{{ msg }}</p>`
  };
  ```

- **⚠️ 響應式陷阱**：上面 `provide(){ return { msg: this.msg } }` 這樣寫，傳出去的只是「當下那一刻的值」，之後 `this.msg` 變了，後代元件拿到的 `msg` **不會**跟著更新。要讓資料保持響應式（之後改了，後代也會同步更新），要用 `Vue.computed()` 包起來再 provide：

  ```javascript
  provide(){
    return {
      msg: Vue.computed(() => this.msg) // 包成 computed，才會保持響應式連動
    };
  }
  ```

**重點**：`props` 適合「一層或少數幾層」的資料傳遞；當元件層級很深、中間元件都用不到卻要幫忙轉傳資料時，才換用 `provide`/`inject`，且要記得包 `computed` 才不會失去響應性。

---

## 小結

1. **元件**是把畫面+邏輯包成可重複使用的積木，註冊分**全域**（到處能用）跟**區域**（只有指定的父元件能用）。
2. **`props`** 是父傳資料給子的單向管道，JS 用駝峰式命名、HTML 標籤用連字號命名，可綁靜態值或動態值。
3. **`emits` + `$emit`** 是子元件通知父元件「發生了什麼事」的機制，跟 `props` 方向相反、概念對稱。
4. **`<component :is="...">`** 能依資料動態切換要渲染的元件，是頁籤、多頁內容切換的標準做法。
5. **Fallthrough Attributes**：沒被宣告成 prop 的屬性，預設會自動流到子元件樣板的根元素，`inheritAttrs: false` + `$attrs` 可以關閉並手動控制。
6. **Slots** 讓父元件把「內容」（不只是資料）塞進子元件樣板裡挖好的洞，具名 slot 可以挖多個洞，作用域 slot 還能讓子元件把自己的資料傳回給父元件使用。
7. **`provide`/`inject`** 解決「中間元件要代轉資料」的麻煩（prop drilling），讓祖先直接把資料攤給任意深度的後代用，記得包 `Vue.computed()` 才能保持響應式。


---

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


---

# 第七章：Vue Router

來源：https://docs.webmix.cc/vue3/7-vue-router

## 7.1 簡介

- **官方網站**：https://router.vuejs.org/
- **優點**：
  - 可做 **Single Page Application（SPA，單頁式應用程式）**。
  - 設定「網址路由」顯示「特定元件」。

- **白話理解 SPA**：傳統網站換頁面，是「整本書換一本」——點連結後瀏覽器整頁重新整理，重新跟伺服器要一份新的 HTML。Vue Router 做的 SPA 比較像「同一個相框換裡面的畫」：網址雖然變了，但其實整個網頁只載入一次，之後只是 Vue 依照目前的網址，動態把畫面容器裡的「內容」換成對應的元件，網頁本身沒有重新整理過。

## 7.2 安裝

- **前置需求**：本課程在 Vite 環境底下使用 Vue Router，所以要先照著「6.4 簡化原始碼」把專案骨架準備好（例如專案資料夾取名 `vue_router_pinia`）。

- **修改 `vite.config.js` 的 `base` 設定**：

  ```javascript
  import { defineConfig } from 'vite'
  import vue from '@vitejs/plugin-vue'
  import path from 'path'

  export default defineConfig({
    base: "/ckd101/g1/", // 設定自己的專案，根資料夾路徑
    plugins: [vue()],
    resolve: {
      alias: {
        "@": path.resolve(__dirname, "./src")
      }
    }
  })
  ```
  這裡的 `base` 是「網站之後實際部署到伺服器上的子路徑」，之後 7.7 講的 history 模式設定也會用到這個值。

- **安裝 Vue Router**：
  ```bash
  npm install vue-router
  ```
  跟 6.6 安裝 `sass` 的方式一樣，套件本體會下載到 `node_modules`，`package.json` 裡也會多一筆記錄。

- **解除安裝**：
  ```bash
  npm uninstall vue-router
  ```

## 7.3 建立根元件

- 前面章節的 root app，都是用 `Vue.createApp({...})` 直接寫一個「內聯的物件」當根元件。這節開始，改把根元件獨立寫成一個 **`.vue` 檔案**（也就是 6.1 提過「之後會學到」的 **SFC 單一檔案元件**），跟 5.1 學過的一般元件寫法概念相通，只是連 root 本身也變成一個可以 `import` 進來的元件檔。

  ```html
  <!-- src/components/Main.vue -->
  <template>
    <div class="main_block">
      <h1>這是 Main 元件</h1>
    </div>
  </template>

  <script>
    export default {
    }
  </script>

  <style scoped>
    div.main_block{
      border: 2px solid black;
    }
    div.main_block h1{
      margin: 0;
    }
  </style>
  ```

  ```javascript
  // src/assets/js/index.js
  import { createApp } from "vue";
  import Main from "@/components/Main.vue";

  createApp(Main).mount("#app");
  ```
  跟 6.7 提過的 `@` 路徑捷徑一樣，這裡也直接用 `@/components/Main.vue` 代表 `src/components/Main.vue`。

## 7.4 路由檔

- **頁面元件**：把「每個路由對應的畫面」各自寫成一個 `.vue` 檔案，放在 `src/pages/` 資料夾：

  ```html
  <!-- src/pages/HomeView.vue -->
  <template>
    <div class="page_block">
      <h1>Home 頁面</h1>
    </div>
  </template>
  <script>
    export default {}
  </script>
  <style scoped>
    div.page_block{
      border: 2px solid blue;
      color: blue;
    }
  </style>
  ```

  ```html
  <!-- src/pages/AboutView.vue -->
  <template>
    <div class="page_block">
      <h1>About 頁面(AboutVue.vue 元件)</h1>
    </div>
  </template>
  <script>
    export default {}
  </script>
  <style scoped>
    div.page_block{
      border: 2px solid red;
      color: red;
    }
  </style>
  ```

- **路由設定檔 `src/router/index.js`**：用一個陣列，把「網址路徑」跟「要顯示的元件」對應起來：

  ```javascript
  import { createRouter, createWebHistory } from "vue-router";

  // path → component
  const routes = [
    { path: '/', component: () => import('@/pages/HomeView.vue') },
    { path: '/about', component: () => import('@/pages/AboutView.vue') }
  ];

  // 建立 router
  const router = createRouter({
    history: createWebHistory(import.meta.env.BASE_URL), // vite 設定檔中的 base
    routes: routes
  });

  // 匯出 router
  export default router;
  ```

  - `component: () => import(...)` 這種「箭頭函式回傳 `import(...)`」的寫法，是**動態載入**：只有使用者真的連到這個路徑，瀏覽器才會去下載該頁面的程式碼，不是網站一開啟就把所有頁面的程式全部載完，等於自動幫每個頁面做了「延遲載入」。

- **在根元件註冊 router**：

  ```javascript
  // src/assets/js/index.js
  import { createApp } from "vue";
  import router from "@/router/index.js";
  import Main from "@/components/Main.vue";

  createApp(Main).use(router).mount("#app");
  ```
  這裡的 `.use(router)` 是註冊一個 **Vue 外掛（plugin）**，跟 5.1 學過的 `app.component()`（登記元件）是類似的概念——都是「先讓 Vue 知道這個東西存在」，才能在樣版裡使用它提供的功能（這裡就是接下來 7.5、7.6 要學的 `RouterView`、`RouterLink` 標籤）。

## 7.5 RouterView 元件

- **`<RouterView></RouterView>`**：放在根元件的樣版裡，是「目前路由對應的元件」要被畫出來的位置。可以想成 5.7 學過的 `<slot>`（挖一個洞讓外部塞內容）的親戚，差別是：slot 的洞是由「父元件」決定要塞什麼，而 `RouterView` 這個洞是由「目前的網址」自動決定要塞哪個頁面元件進去，不用手動指定。

  ```html
  <!-- src/components/Main.vue -->
  <template>
    <div class="main_block">
      <h1>這是 Main 元件</h1>

      <h2>頁面網址：{{ $route.fullPath }}</h2>
      <RouterView></RouterView>
    </div>
  </template>
  <script>
    export default {}
  </script>
  ```
  - `$route.fullPath`：目前完整的網址路徑，內建可直接在樣版裡讀取。
  - 瀏覽 `http://localhost:5173`，之後的路徑會依 `vite.config.js` 的 `base` 設定自動導向；例如網址是 `/about`，`RouterView` 這個位置畫出來的就會是 `AboutView` 元件的內容。

## 7.6 RouterLink 元件

- **`<RouterLink to="路徑"></RouterLink>`**：用來取代一般的 `<a href="...">`，功能是「連到某個路由」。

  ```html
  <ul>
    <li><RouterLink to="/">首頁(RouterLink)</RouterLink></li>
    <li><RouterLink to="/about">關於我們(RouterLink)</RouterLink></li>

    <li><a href="/ckd101/g1/">首頁(a tag)</a></li>
    <li><a href="/ckd101/g1/about">關於我們(a tag)</a></li>
  </ul>
  ```

- **兩者的關鍵差異**：課程用一個嵌在頁面裡的 YouTube 影片做實驗——點擊 `RouterLink` 切換頁面時，**影片不會中斷**，因為頁面根本沒有重新整理，只有 `RouterView` 那塊內容被替換掉；但如果點的是一般 `<a>` 標籤，瀏覽器會整頁重新整理，影片就會被打斷重播。這正好直接驗證了 7.1 提到的 SPA 概念：`RouterLink` 換頁是「只換相框裡的畫」，一般 `<a>` 換頁是「整本書換一本」。

## 7.7 history 模式

- **HTML5 Mode**：`src/router/index.js` 裡用的 `createWebHistory` 函式，就是採用 **HTML5 Mode**——網址不會出現 `#` 這種醜醜的符號，看起來跟一般網站的網址一樣自然。

- **這個模式會遇到的問題**：因為 SPA 實際上「只有一份 `index.html`」，其他看起來像獨立頁面的網址（例如 `/about`），伺服器上根本沒有對應的實體檔案。如果使用者直接在網址列輸入 `/about` 或按下重新整理，伺服器會找不到這個檔案，回傳 **404 錯誤**——這跟「頁面切換」時 `RouterLink` 只是在瀏覽器內部換內容（不會真的去跟伺服器要新檔案）是不同的情境。

- **解法：`.htaccess` 設定檔**（Apache 伺服器的設定檔），放在 `public` 資料夾裡：

  ```html
  <IfModule mod_rewrite.c>
      RewriteEngine On
      RewriteBase /ckd101/g1
      RewriteRule ^ckd101/g1/index\.html$ - [L]
      RewriteCond %{REQUEST_FILENAME} !-f
      RewriteCond %{REQUEST_FILENAME} !-d
      RewriteRule . /ckd101/g1/index.html [L]
  </IfModule>
  ```
  **目的**：只要伺服器找不到使用者要求的實體檔案，一律改成回傳 `index.html`，把「這個網址該顯示什麼」的判斷權交還給 Vue Router 自己處理，避免真的出現 404 錯誤頁。執行 `npm run build` 打包後，這個檔案會自動被複製到 `dist` 資料夾裡。

## 7.8 動態 router

- **問題情境**：像「文章 1」「文章 2」這種頁面，畫面結構其實一模一樣，只有內容裡的 id 不同，如果每篇文章都手動加一條路由規則會沒完沒了。

- **解法：路徑參數 `:id`**：
  ```javascript
  { path: '/post/:id', component: () => import('@/pages/PostView.vue') }
  ```
  白話比喻：這就像連鎖店面——每一間店的裝潢（同一個 `PostView.vue` 元件）都一樣，只有招牌上的店號（`:id` 參數）不同。`/post/1`、`/post/2`、`/post/abc` 全部都會共用同一個元件，只是拿到的 `id` 不一樣。

- **元件裡讀取參數**：
  ```html
  <!-- src/pages/PostView.vue -->
  <template>
    <div class="post_block">
      文章 id: {{ $route.params.id }}
    </div>
  </template>

  <script>
    export default {
      mounted(){
        document.title = `文章 ${this.$route.params.id}`;
        this.$watch(
          () => this.$route.params.id,
          (newId, oldId) => {
            document.title = `文章 ${this.$route.params.id}`;
          }
        );
      }
    }
  </script>

  <script setup>
    import { onMounted, watch } from "vue";
    import { useRoute } from "vue-router";
    const route = useRoute();
    onMounted(() => {
      document.title = `文章 ${route.params.id}`;
    });
    watch(() => route.params.id, (newId, oldId) => {
      document.title = `文章 ${route.params.id}`;
    });
  </script>
  ```
  - Options API：用 `this.$route.params.id` 讀取；Composition API：用 `useRoute()` 拿到 `route` 物件後讀 `route.params.id`。
  - **為什麼要另外 `watch` 參數變化**：從 `/post/1` 換到 `/post/2` 時，因為畫面用的是**同一個元件**（只是換參數），Vue 不會把這個元件重新掛載一次，所以 `mounted()` 只會在第一次進入這個頁面時跑一次。如果不額外用 `watch`（呼應 4.6 學過的 `watch` 屬性）盯著 `$route.params.id` 的變化，網頁標題（`document.title`）就不會隨著文章切換而更新。

## 7.9 meta 及 beforeEach

- **目標**：讓每個頁面都能自動設定對應的 `<title>` 文字。

- **`meta`**：在路由設定裡多加一個欄位，附加「這個路由的額外資訊」，資訊內容自己定義：
  ```javascript
  const routes = [
    { path: '/', component: () => import('@/pages/HomeView.vue'), meta: { title: '首頁' } },
    { path: '/about', component: () => import('@/pages/AboutView.vue'), meta: { title: '關於我們' } },
    { path: '/post/:id', component: () => import('@/pages/PostView.vue'), meta: { title: '文章頁面' } }
  ];
  ```

- **`router.beforeEach(...)`**：**全域導航守衛**，每次「準備要換頁」之前都會先執行這段程式，很適合拿來做「換頁前統一要做的事」：
  ```javascript
  const router = createRouter({
    history: createWebHistory(import.meta.env.BASE_URL),
    routes: routes
  });

  router.beforeEach((to, from) => {
    //console.log(to);   // 連到目前的網址的物件資料
    //console.log(from); // 從哪個網址連過來的物件資料
    document.title = to.meta.title;
  });

  export default router;
  ```
  `to` 是「要去的路由」、`from` 是「從哪個路由來」，這裡直接拿 `to.meta.title` 設定網頁標題，就不用在每個頁面元件裡各自手動設定一次了。

## 7.10 router 防護

- **目標**：有些路由要「登入後才能進入」（例如關於我們頁面）。

- **第一步：在 `meta` 加上 `requiredLogin` 標記**：
  ```javascript
  const routes = [
    { path: '/', component: () => import('@/pages/HomeView.vue'), meta: { title: '首頁', requiredLogin: false } },
    { path: '/about', component: () => import('@/pages/AboutView.vue'), meta: { title: '關於我們', requiredLogin: true } },
    { path: '/post/:id', component: () => import('@/pages/PostView.vue'), meta: { title: '文章頁面', requiredLogin: false } }
  ];
  ```

- **第二步：在 `beforeEach` 裡判斷登入狀態**：
  ```javascript
  router.beforeEach((to, from) => {
    if(to.meta.requiredLogin){

      // ======= 以下要取得使用者目前的登入狀態，會是 bool == //
      // 取得是否已登入，可能是從 localStorage 抓資料或從後端判斷。
      let isAuthenticated = true;
      // ============================================== //

      if(isAuthenticated){
        document.title = to.meta.title;
      }else{ // 未登入，就直接導回到首頁或其它頁面。
        return "/"; // 導回首頁
      }
    }else{
      document.title = to.meta.title;
    }
  });
  ```
  **關鍵規則**：在 `beforeEach` 裡 `return` 一個路徑字串，效果就是「取消原本要去的頁面，改導向這個路徑」——這裡未登入時 `return "/"` 就會被導回首頁，不讓使用者進入需要登入的頁面。

- **第三步：串接真實 API 判斷登入狀態**，而不是寫死 `let isAuthenticated = true`：
  ```javascript
  const res = await fetch("https://notes.webmix.cc/login_test/login.php");
  const data = await res.json();
  let isAuthenticated = data.login_status;
  ```
  因為 `fetch` 是非同步的，要用 `await` 等資料回來，所以整個 `beforeEach` 的回呼函式要改成 `async function` 才能在裡面使用 `await`（這裡的登入狀態實務上也可能是從 `localStorage` 讀，不一定要每次都打 API）。

---

## 小結

1. **Vue Router** 讓 Vue 專案變成 **SPA**：網址雖然會變，但頁面不會整個重新整理，只有內容跟著換。
2. **建置流程**：`npm install vue-router` → 根元件改寫成 `.vue` 檔（SFC）→ `src/router/index.js` 用 `routes` 陣列把「路徑」對應到「元件」→ `createApp(Main).use(router).mount("#app")` 註冊。
3. **`RouterView`** 是畫面上「換內容的洞」，**`RouterLink`** 是「不整頁重新整理的連結」，兩者搭配才是完整的 SPA 換頁體驗，跟一般 `<a href>` 明顯不同。
4. **history 模式**（`createWebHistory`）網址乾淨好看，但重新整理非首頁路徑會 404，要靠伺服器端的 `.htaccess` 統一導回 `index.html` 解決。
5. **動態路由** `path: '/post/:id'` 讓同一個元件依參數顯示不同內容，因為元件不會重新掛載，記得換參數時要另外用 `watch` 處理需要同步更新的邏輯（例如網頁標題）。
6. **`meta` + `beforeEach`**：`meta` 幫每個路由附加自訂資訊（標題、是否需要登入等），`beforeEach` 是換頁前一定會執行的全域守衛，`return` 一個路徑字串就能做到「登入檢查失敗，導回其他頁面」的路由防護。


---

# 第八章：Pinia

來源：https://docs.webmix.cc/vue3/8-pinia

## 8.1 簡介

- **官方網站**：https://pinia.vuejs.org/
- **優點**：Pinia 是一個 **Store Library（狀態管理套件）**，可以把「資料」抽離出來，獨立存放，讓不同元件之間可以共用同一份資料。

- **什麼是 Store**：Store 是一個獨立的實體（Entity），專門用來儲存資料跟程式邏輯，**不綁定在任何特定元件身上**。任何元件只要引用它，就能存取、修改同一份資料。

- **白話對照 5.8 的 provide/inject**：5.8 學過的 `provide`/`inject` 解決的是「同一條祖先—後代血緣線上」的資料傳遞問題，仍然受限於元件之間的巢狀關係。Pinia 更進一步：**完全不管元件彼此是不是父子、祖孫關係**，隨便哪個元件，只要 `import` 同一個 store 進來用，存取到的就是同一份資料——像是把資料放到一個大家都拿得到鑰匙的公用置物櫃，而不是靠家族血緣一路往下遞。

- **Store 裡三個核心欄位，直接對照前面學過的觀念**：

  | Pinia 用語 | 對照前面章節的概念 |
  |---|---|
  | **`state`** | 可在多個元件間共享的資料，想成是 `data`（4.5） |
  | **`getters`** | 從 `state` 資料計算而來的新資料，想成是 `computed`（4.6） |
  | **`actions`** | 這個 Store 專屬的函式，想成是 `methods`（4.5） |

## 8.2 安裝

- **安裝**：
  ```bash
  npm install pinia
  ```
  跟 7.2 安裝 `vue-router` 的方式一樣，套件本體會下載到 `node_modules`，`package.json` 也會多一筆記錄。

- **解除安裝**：
  ```bash
  npm uninstall pinia
  ```

## 8.3 應用程式使用 Pinia

- 在 `src/assets/js/index.js` 裡加入三行程式碼：

  ```javascript
  import { createPinia } from "pinia";
  ```
  ```javascript
  const pinia = createPinia();
  ```
  ```javascript
  createApp(Main).use(router).use(pinia).mount("#app");
  ```

- **對照 7.4 註冊 router 的方式**：Pinia 跟 Vue Router 一樣，本質上都是一個 **Vue 外掛（plugin）**，都要透過 `.use(...)` 註冊過，Vue 才會知道要啟用它。這裡可以看到 `.use()` 是可以**一路串接**下去的（`.use(router).use(pinia)`），先註冊哪個、後註冊哪個都沒差，重點是 `mount()` 一定要放在最後。

## 8.4 建立一個 Store

- 用一個購物車的例子，在 `src/stores/Cart.js` 建立 store：

  ```javascript
  import { defineStore } from "pinia";

  export const useCartStore = defineStore("Cart", {
    // data
    state(){
      return {
        products: [
          { id: "a", count: 1 },
          { id: "b", count: 2 }
        ]
      }
    },
    // computed
    getters: {
      buyCount(){
        return this.products.length;
      }
    },
    // methods
    actions: {
      getData(){ // 印出產品的 id
        this.products.forEach((item, i) => {
          console.log(item.id);
        });
      },
      addData(){ // 新增新的產品物件
        this.products.push({
          id: "t" + Date.now(),
          count: 1
        });
      }
    }
  });
  ```

  - `defineStore("Cart", {...})`：第一個參數 `"Cart"` 是這個 store 的**唯一識別名稱**（跟 5.1 補充講過 `app.component("名字", ...)` 的「登記名字」概念類似），第二個參數才是 store 實際的內容定義。
  - 匯出的 `useCartStore` 是一個**函式**，不是資料本身——之後要在元件裡拿到這個 store 的資料/方法，都要先呼叫 `useCartStore()`（8.5 會示範）。
  - `getters` 跟 `actions` 裡都可以用 `this` 直接存取 `state` 裡的資料（例如 `this.products`），寫法跟 Options API 的 `computed`/`methods` 裡用 `this.xxx` 讀 `data` 一模一樣。

## 8.5 元件中使用 Store

- **在 `HomeView.vue` 使用**：

  ```html
  <template>
    <div class="page_block">
      <h1>Home 頁面(HomeView.vue 元件)</h1>

      <button type="button" @click="cart.addData">執行 addData() 函式</button>
    </div>
  </template>

  <script>
    import { useCartStore } from "@/stores/Cart.js";

    export default {
      data(){
        return {
          cart: useCartStore()
        };
      }
    }
  </script>

  <style scoped>
    div.page_block{
      border: 2px solid blue;
      color: blue;
    }
  </style>
  ```

- **在 `PostView.vue` 使用**：

  ```html
  <template>
    <div class="post_block">
      文章id: {{ $route.params.id }}
      <button type="button" @click="cart.getData">執行 getData() 函式。計算屬性：{{ cart.buyCount }}</button>
    </div>
  </template>

  <script>
    import { useCartStore } from "@/stores/Cart.js";

    export default {
      data(){
        return {
          cart: useCartStore()
        };
      },
      mounted(){
        document.title = `文章 ${this.$route.params.id}`;

        // 監控「路由的 id」有變的話
        this.$watch(
          () => this.$route.params.id,
          (newId, oldId) => {
            document.title = `文章 ${this.$route.params.id}`;
          }
        );
      }
    }
  </script>

  <style scoped>
    div.post_block{
      border: 2px solid red;
      color: red;
      font-size: 20px;
    }
  </style>
  ```

- **用法規律**：不管在哪個元件，步驟都一樣——`import { useCartStore } from "@/stores/Cart.js"`，然後在 `data()` 裡呼叫 `useCartStore()`，存到一個變數（這裡取名 `cart`）上，之後樣版裡就能用 `cart.products`、`cart.buyCount`（getters）、`cart.addData`、`cart.getData`（actions）。

- **重點驗證**：`HomeView.vue` 跟 `PostView.vue` 是**完全沒有父子關係**的兩個頁面元件，各自獨立呼叫 `useCartStore()`，但兩邊存取到的其實是**同一份** `products` 資料——在 `HomeView` 按下 `addData` 新增一筆商品後，切換到 `PostView` 按 `getData`，會發現新增的那筆也在裡面，`buyCount` 也會跟著變多。這就是 8.1 說的「不受元件血緣關係限制」在實際操作上的樣子。

---

## 小結

1. **Pinia** 是狀態管理套件，把資料抽離成獨立的 **Store**，不管元件之間有沒有父子關係，任何元件都能存取同一份資料，比 5.8 的 `provide`/`inject` 更不受元件巢狀結構限制。
2. **Store 三個核心欄位**可以直接對照前面學過的概念：`state` ≈ `data`、`getters` ≈ `computed`、`actions` ≈ `methods`。
3. **安裝與註冊流程**：`npm install pinia` → `createPinia()` 產生實例 → `.use(pinia)` 註冊，跟第七章註冊 Vue Router 的方式（`.use(router)`）是同一套模式，兩個 `.use()` 可以串在一起寫。
4. **建立 Store**：用 `defineStore("名稱", {...})` 定義，匯出一個 `useXxxStore` 函式；`getters`、`actions` 裡都能用 `this` 存取 `state` 的資料。
5. **元件裡使用 Store**：`import` 對應的 `useXxxStore`，在 `data()` 裡呼叫並存成變數，之後樣版就能直接讀取/呼叫這個變數上的資料跟方法——不同元件各自呼叫，拿到的都是同一份共用資料。
