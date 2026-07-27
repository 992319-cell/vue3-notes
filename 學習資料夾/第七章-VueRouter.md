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
