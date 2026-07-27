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
