# Pinia：全局状态管理

Vuex 已进入维护模式，新项目一律用 Pinia。

## 安装与注册

```bash
npm i pinia
```

```ts
// main.ts
import { createPinia } from 'pinia'
app.use(createPinia())
```

## Setup Store 写法（推荐）

与 Composition API 心智一致：`ref` 是 state，`computed` 是 getter，函数是 action。

```ts
// stores/counter.ts
import { defineStore } from 'pinia'
import { ref, computed } from 'vue'

export const useCounterStore = defineStore('counter', () => {
  // state
  const count = ref(0)
  // getter
  const double = computed(() => count.value * 2)
  // action（同步异步都直接写函数）
  function increment() {
    count.value++
  }
  async function fetchInitial() {
    count.value = await api.getCount()
  }

  return { count, double, increment, fetchInitial }
  // 注意：所有 state 都必须 return，否则 SSR 和 devtools 会出问题
})
```

命名约定：id 用小驼峰，导出名 `useXxxStore`，文件放 `src/stores/`。

## 组件中使用：storeToRefs 是关键坑位

```vue
<script setup lang="ts">
import { storeToRefs } from 'pinia'
import { useCounterStore } from '@/stores/counter'

const store = useCounterStore()

// ❌ 直接解构 state/getter 丢失响应性
// const { count, double } = store

// ✅ state 和 getter 用 storeToRefs
const { count, double } = storeToRefs(store)

// ✅ action 直接解构（函数不需要响应性）
const { increment } = store
</script>

<template>
  <button @click="increment">{{ count }} / {{ double }}</button>
</template>
```

## 修改 state 的方式

```ts
store.count++                          // 直接改，可以
store.$patch({ count: 10, name: 'x' }) // 批量改
store.$reset()                         // 仅 Options Store 支持；Setup Store 需自定义 reset action
```

## 何时建 store

按"就近原则"逐级升级，不要一上来就全局：

1. 父子组件 → props / emits
2. 祖孙组件 → provide / inject
3. 多个不相关组件、跨页面、需持久化 → Pinia

按领域拆分多个小 store（`useUserStore`、`useCartStore`），不要单个巨型 store。store 之间可以互相调用：在 action 里直接 `const user = useUserStore()`。
