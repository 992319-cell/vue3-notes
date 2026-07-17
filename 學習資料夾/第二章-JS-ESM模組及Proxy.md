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
