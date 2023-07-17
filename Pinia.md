# Pinia

## 🍍 Piniaとは
コンポーネントやページを跨いで状態(State)を共有、管理するためのライブラリ(Storeライブラリ)
状態を管理するということはアプリケーションで利用するデータそのもの、データへの変更、加工処理もまとめて管理できることを意味する。
ストアで用意した専用の関数を利用する。

## 👀piniaを利用する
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

`const count = counterStore.counter`とすると、リアクティブシステムが動かなくなるので、computed()関数を利用して、算出プロパティとしておく必要がある。


```ts
// コンポーネントからのステートの利用
const 変数名 = computed(
  (): データ型 => {
    return ストアオブジェクト.ステート名;
  }
)

// コンポーネントからのゲッターの利用
const 変数名 = computed(
  (): データ型 => {
    return ストアオブジェクト.ゲッタ名;
  }
)

// コンポーネントからのアクションの利用
const 変数名 = () => {
  ストアオブジェクト.アクション名();
}
```


#### ステートのリセット

いままで、ストアから呼び出したオブジェクトに対して、加工や変更を行う処理を実装していたが、`$reset()`関数を使用することでストアオブジェクトを初期値に戻すことができる。

```ts
counterStore.$reset();
```

## 🧠 引数を利用する
より、実践的なデータをステート管理してみる
会員データを想定した状態管理を行う

1. ステートとして会員情報リストデータを表すmemberListを定義する
2. memberListの初期データを生成する関数initList()をアクションに定義する
3. App.vueからinitList()を実行する

> ストア情報は以下のように

| ストア名(id) | members |
| ------------ | ------- |
| ファイル名   |members.ts|
|export名|useMembersStore|


### ストアに会員情報を登録させていく

members.ts

```ts
import { defineStore } from "pinia";
import type { Member } from "@/types";

interface MemberList {
    memberList: Map<number, Member>;
}

export const useMembersStore = defineStore({
    id: "members",
    state: (): MemberList => {
        return {
            memberList: new Map<number, Member>()
        };
    },
    getters: {},
    actions: {
        initList(): void {
            this.memberList.set(33456, { id: 33456, name: "田中太郎", email: "bow@example.com", points: 35, note: "初回入会特典あり" });
            this.memberList.set(47783, { id: 47783, name: "鈴木二郎", email: "mue@example.com", points: 53 });
        }
    }
});
```

App.vue

```html
<script setup lang="ts">
import { RouterView } from "vue-router";
import { useMembersStore } from "@/stores/members"; // export された counter ストアの利用

const membersStore = useMembersStore();
membersStore.initList();
</script>
<template>
  <main>
    <RouterView/>
  </main>
</template>
```

Vue DevTools で確認
![Vue Devtoolsにも変更が確認できる](https://github.com/TTinoueTT/vue3_try_front/blob/main-front/src/assets/img/pinia_3.png?raw=true)

### 引数付きゲッタの登録

> MemberList.vue …RouterViewで呼び出される、会員リスト表示のファイル

```html
<script setup lang="ts">
import { computed } from "vue";
import { RouterLink } from "vue-router";
import type { Member } from "@/types";
import { useMembersStore } from "@/stores/members"; // export された counter ストアの利用

const membersStore = useMembersStore();
const memberList = computed((): Map<number, Member> => {
    return membersStore.memberList;
});
</script>
<template>
  <section>
    <h2>会員リスト</h2>
      <p>新規登録は<RouterLink v-bind:to="{ name: 'MemberAdd' }">こちら</RouterLink>から</p>
      <div>
        <ul>
          <li v-for="[id, member] in memberList" v-bind:key="id">
            <RouterLink v-bind:to="{ name: 'MemberDetail', params: { id: id } }"> IDが{{ id }}の{{ member.name }}さん </RouterLink>
          </li>
        </ul>
      </div>
  </section>
</template>
```

> routerの設定
```ts
{
     path: "detail/:id",
     name: "MemberDetail",
     component: () => {
         return import("@/views/member/MemberDetail.vue"); //dynamic imports(動的インポート)
     },
     props: (routes) => {
         const idNum = Number(routes.params.id);
         return {
             id: idNum
         };
     }
 },
```

propsで受け取ったidを元に、会員情報リストデータから1人分の会員データを取得して表示。
Mapオブジェクトの`get()`メソッドを利用して、1人分の会員データを取得。getterの関数を使用してストア内の値を表示する

```html
<script setup lang="ts">
import { computed } from "vue";
import { RouterLink } from "vue-router";
import type { Member } from "@/types";
import { useMembersStore } from "@/stores/members"; // export された members ストアの利用

interface Props {
    id: number;
}
const props = defineProps<Props>();

const membersStore = useMembersStore();
const member = computed((): Member => {
    return membersStore.getById(props.id);
});


const localNote = computed((): string => {
    let localNote = "--";
    if (member.value.note != undefined) {
        localNote = member.value.note;
    }
    return localNote;
});
</script>
<template>
    <h1>会員管理</h1>
    <nav>
        <ul>
            <li>
                <RouterLink v-bind:to="{ name: 'AppTop' }"> TOP </RouterLink>
            </li>
            <li>
                <RouterLink v-bind:to="{ name: 'MemberList' }"> 会員リスト </RouterLink>
            </li>
            <li>会員詳細情報</li>
        </ul>
    </nav>
    <section>
        <h2>会員詳細情報</h2>
        <dl>
            <dt>ID</dt>
            <dd>{{ member.id }}</dd>
            <dt>名前</dt>
            <dd>{{ member.name }}</dd>
            <dt>メールアドレス</dt>
            <dd>{{ member.email }}</dd>
            <dt>保有ポイント</dt>
            <dd>{{ member.points }}</dd>
            <dt>備考</dt>
            <dd>{{ localNote }}</dd>
        </dl>
    </section>
</template>
```

コンポーネントからの引数付きのゲッタの利用
```ts
const 変数名 = computed(
  (): データ型 => {
    return ストアオブジェクト.ゲッタ名(引数);
  }
);
```

ゲッタの定義
```ts
getters: {
  ゲッタ名: (state) => {
    return (引数: 引数の型): 戻り値の型 => {
      ステートを元に加工したデータを用意する処理
      return 加工データ;
    };
  }
}
```

> member.ts内のgettersの定義
```ts
getters: {
  getById: (state) => {
    return (id: number): Member => {
      const member = state.memberList.get(id) as Member;
      return member;
    };
  }
}
```


### 引数付きアクションの利用

> 引数付きアクションの定義

```ts
actions: {
    addMember(member: Member): void {
        this.memberList.set(member.id, member);
    }
}
```

> 引数付きアクションの呼び出し

```ts
const onAdd = (): void => {
    membersStore.addMember(member);
    router.push({ name: "MemberList" });
};
```


## ⛑️ 複数ストアの利用

Piniaではデータセットが違う場合、複数のストアファイルを用意して管理できる。例えば、会員情報を管理するmembers.ts を用意して、これに加えて、注文情報を管理する orders.ts といった名前で管理したりできる。
必要なストアファイルから、ストア生成関数をインポートして利用できる。
また、Nuxt3ではVue Routerは含まれているが、Piniaは含まれておらず、Nuxt3独自のステート管理の仕組みがある。
しかし、Piniaを採用することもできる。Piniaの方が複数ストアを利用できるなど、より高度なステート管理ができるので作成するアプリケーションに応じてNuxtのステート管理を利用するかPiniaを利用するか選択できる。

