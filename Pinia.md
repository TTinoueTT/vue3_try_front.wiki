# Pinia

## Piniaとは
コンポーネントやページを跨いで状態(State)を共有、管理するためのライブラリ(Storeライブラリ)
状態を管理するということはアプリケーションで利用するデータそのもの、データへの変更、加工処理もまとめて管理できることを意味する。
ストアで用意した専用の関数を利用する。

## piniaを利用する
### 特徴
Vue3からはPiniaを使用することが推奨
デフォルトの状態で型推論までTypeScriptをフルサポート

### インストール、設定手順
```bash
npm install pinia
```

`src/main.ts`でimport
```ts
import { createPinia } from "pinia";

const pinia = createPinia();
app.use(pinia)
```

Vue DevTools で表示されるようになる
![Vue DevTools で表示されるようになる](https://github.com/TTinoueTT/vue3_try_front/blob/main-front/src/assets/img/pinia_1.png?raw=true)

`src/stores/counter.ts` が作られる

```ts
import { ref, computed } from 'vue'
import { defineStore } from 'pinia'

export const useCounterStore = defineStore('counter', () => {
  const count = ref(0)
  const doubleCount = computed(() => count.value * 2)
  function increment() {
    count.value++
  }

  return { count, doubleCount, increment }
})

```

#### ストア内の定義(テンプレート)

```ts
// import { ref, computed } from 'vue'
import { defineStore } from 'pinia'

interface State {
  ステートのデータ名: データ型;
  // その他の型
}

export const useストア名Store = defineStore({

  id: ストア名,       //ファイル名と統一させる
  
  state: (): State => {
    return {
      データ名: 初期値,
      // その他の定義
    };
  },
  
  getters: {
    ゲッタ名: (state): 加工データの型 => {
      // ステートを元に加工したデータを用意する処理
      return 加工データ;
    },
    // その他のゲッタ処理
  },
  
  actions: {
    アクション関数名(): void {
      // ステートの変更処理
    },
    // その他のアクション処理
  }
  
})
```

### ストアを利用した出力

App.vue で以下のように記述

```html
<script setup lang="ts">
import { computed } from "vue";
import { useCounterStore } from "@/stores/counter"; // counterストアの利用

const counterStore = useCounterStore();
const count = computed((): number => {
    return counterStore.counter;
});

const doubleCount = computed((): number => {
    return counterStore.doubleCount;
});

const onIncrementClick = () => {
    counterStore.incrementCount();
};
</script>

<template>
    
  <p>現在のポイント: {{ count }}(counterの値)</p>
  <p>現在のポイントさらに倍: {{ doubleCount }}(getterを利用したdoubleCountの値)</p>
  <button @click="onIncrementClick">加算(actionsを利用したonIncrementClickを発火)</button>
    
</template>
```

Vue Devtoolsにも変更が確認できる
![Vue Devtoolsにも変更が確認できる](https://github.com/TTinoueTT/vue3_try_front/blob/main-front/src/assets/img/pinia_2.png?raw=true)
