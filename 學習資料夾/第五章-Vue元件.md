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
