# Vue Router

## サーバサイドレンダリング(SSR)とシングルページアプリケーション(SPA)の処理の違い
まず初めに、なぜシングルアプリケーションを行うのかという漠然とした理解をするためにSSRとSPAの違いを確認し、SPAのメリットに焦点をおいて話をすすめていく

### webアプリケーションの処理
基本的なwebアプリケーションの処理の流れは理解している前提で話をしたいが、簡単におさらい。

__SSRの処理の流れ__

1. ブラウザのurlに例えば `https://ドメイン/`とするとDNSを通じ、appサーバを特定
2. そのサーバが `https://ドメイン/` を受け付けたときに返却するデータがある。
3. そのデータがhtmlファイルの場合、その情報を元にブラウザ側がhtmlを表示

SSRの場合、リンクやボタンがクリックされる度にサーバにアクセスが発生し、サーバではそれを処理 => HTMLデータを返す が行われる

__SPAの処理の流れ__

SSRではページURLが変更される度に、サーバのリクエストを行う。
SPAでは初回のみ、サーバのリクエストを行い、SPAの範囲で行っているURL変更はJSの読み込みによりページレンダリングを実行している。

## RouterView
vue-routerパッケージを利用
`src/router/index.ts`

```ts
import { * } from 'vue-router'
```

createAppを実行している元のファイルでrouterオブジェクトを利用できるようにする

`src/main.ts`
```ts
import router from "./router";

const app = createApp(App);

app.use(router); // Vue Router を利用する
```

レイアウトファイルでRouterViewを使用する
RouterViewの範囲が描画が入れ替わる部分

```html
<script setup lang="ts">
import { RouterView } from "Vue";
</script>

<template>
  <RouterView/>
</template>
```

### ルーティングを行う
`src/router/index.ts`のファイルは `src/main.ts` に読み込まれる
> src/router/index.ts

```ts
import { createRouter, createWebHistory } from "vue-router";
import type { RouteRecordRaw } from "vue-router";
import AppTop from "@/views/AppTop.vue";

// ルーティングを設定
const routeSettings: RouteRecordRaw[] = [
  { path: "/", name: "AppTop", component: AppTop },
  {
      path: "/member/memberList",
      name: "MemberList",
      component: () => {
          return import("@/views/member/MemberList.vue"); //dynamic imports(動的インポート)
      }
  },
]

// 
const router = createRouter({
    history: createWebHistory(import.meta.env.BASE_URL),
    routes: routeSettings
});

export default router;
```
createWebHistory()関数は、ルーティングパスの基底部分(ベースパス)を指定する。例えば、`createWebHistory("/app/")`をすると全てのURLの最初にappが追加される。
デフォルトは`/`
`import.meta.env` は、vite.config.tsの設定情報が元になっている。 

### 動的import
通常、import文はファイルの最初に定義され、それに応じたオブジェクトを参照した。
しかし、routingでは他のパスでの設定時には不要なimportがある。他の画面コンポーネントを読む必要がなければ、読み込まず、必要になってからimportを行うようにする。この仕組みを動的importを称している。


## RouterLink
通常のaタグを利用したリンク先遷移ではなく、vue-routerを利用したコンポーネントの描画遷移を実行している。
```html
<script setup lang="ts">
import { RouterLink } from "vue-router";
</script>
<template>
    <section>
        <p>
            <RouterLink v-bind:to="{ name: 'MemberList' }"> 会員登録はこちら </RouterLink>
        </p>
    </section>
</template>
```

__RouterLinkの書き方__

```html
① <RouterLink v-bind:to="{ name: 'MemberList' }"> 会員登録はこちら </RouterLink>
② <RouterLink to="member/memberList"> 会員登録はこちら </RouterLink>
```
①: `src/router/index.ts`で記述されている各Routingオブジェクトで、name属性の値を参照する
②: to属性で直接urlを指定する。

②のように書くと一瞬分かりやすいが管理している場所がRouterLinkを記述している全てのto属性に変更を反映しなければならなくなるので、①のようにindex.tsで管理して変更を一元管理する方がメンテナンス性はよい。


## スクリプトブロックでのルーティング情報の取得

useRoute()関数で取得したオブジェクトをつかってハンドリングし、現在のルーティングに関する様々な情報を取得することができる

```ts
import {useRoute} from "vue-router"
const route = useRoute();
const idNo = route.params.id
```

> routeオブジェクトは `RouteLocationNomalized` 型

### Routerオブジェクトのプロパティ

| プロパティ | 内容 | 例  |
| ---------- | ---- | --- |
|name|ルーティング名|MemberDetail|
|fullPath|path、hash、query の全てが含まれたパス文字列|`/member/detail/4783#section?name=tanaka`|
|path|ルーティングパス文字列|`/member/derail/4783`|
|hash|ハッシュ(#以降の文字列)|`#section`|
|query|クエリ情報(?以降の情報)|`{ name: tanaka }`|
|params|ルートパラメータ|`{ id: 4783 }`|

### Routerオブジェクトのメソッド
| メソッド | 内容 |備考|
| -------- | ---- | ---- |
|push()|指定パスに遷移|画面の遷移が履歴に残る|
|replace()|現在のパスを置き換える|画面の遷移が履歴に残らない|
|back()|履歴上の一つ前の画面に戻る|go(-1)と同じ|
|forward()|履歴上の一つ次の画面に進む| go(1)と同じ|
|go()|履歴上の指定の画面に進む|引数に`-2`などでは2画面前に戻る|



## ルーティングパラメータの指定
### 複数パラメータ
```ts
path: "/member/search/:name/:points"

// 例えば、https://localhost:3000/member/search/suzuki/45 のようにして値を渡す
```

## ナビゲーションガード
Vue Router では、画面遷移が発生する前後に処理を挟むことができる。
これをナビゲーションガードという

| カテゴリ   | ガードメソッド | 記述先 |
| ---------- | -------------- | ------ |
| グローバル |bofereEach<br>beforeResolve<br>afterEach|`router/index.ts`|
|ルーティングごと|beforeEnter|`router/index.ts`|
|コンポーネントごと|beforeRouteEnter<br>beforeRouteUpdate<br>beforeRouteLeave|各コンポーネント内|


カテゴリの"グローバル"は全てのルーティングに適用され、"ルーティングごと"、"コンポーネントごと"はその名の通り、各ルーティングのみあるいは各コンポーネントのみに適用される。

![ナビゲーションガードの呼び出し順番](https://github.com/TTinoueTT/vue3_try_front/blob/main-front/src/assets/img/vue_router_1.png?raw=true)

