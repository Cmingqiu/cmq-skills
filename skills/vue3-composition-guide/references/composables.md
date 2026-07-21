# Composables：可复用逻辑的提取与设计

Composable 是"利用 Composition API 封装可复用**有状态**逻辑的函数"，取代 Vue 2 的 mixin（mixin 的问题：来源不清、命名冲突、隐式耦合）。

## 基本形态

```ts
// composables/useCounter.ts
import { ref, computed } from 'vue'

export function useCounter(initial = 0) {
  const count = ref(initial)
  const double = computed(() => count.value * 2)

  function increment() {
    count.value++
  }

  return { count, double, increment }
}
```

```vue
<script setup lang="ts">
import { useCounter } from '@/composables/useCounter'

const { count, double, increment } = useCounter(10)
// 返回的是 ref 组成的普通对象，解构不丢响应性
</script>
```

## 约定

- 命名 `useXxx`，放在 `src/composables/` 目录，一个文件一个 composable
- **返回 ref 组成的普通对象**（不要返回 reactive 包裹的对象），调用方可自由解构
- 每次调用创建独立状态；需要跨组件共享单例状态时用 Pinia
- 只在 `<script setup>` 顶层或其他 composable 中同步调用（生命周期钩子和 provide/inject 依赖当前组件实例）

## 接受灵活的参数：MaybeRefOrGetter

库级 composable 应同时接受普通值、ref、getter，内部用 `toValue()` 归一化：

```ts
import { ref, watchEffect, toValue, type MaybeRefOrGetter } from 'vue'

export function useFetch<T>(url: MaybeRefOrGetter<string>) {
  const data = ref<T | null>(null)
  const error = ref<Error | null>(null)
  const loading = ref(false)

  watchEffect(async () => {
    loading.value = true
    data.value = null
    error.value = null
    try {
      // toValue 在 effect 内调用，url 变化时自动重新请求
      const res = await fetch(toValue(url))
      if (!res.ok) throw new Error(res.statusText)
      data.value = await res.json()
    } catch (e) {
      error.value = e as Error
    } finally {
      loading.value = false
    }
  })

  return { data, error, loading }
}
```

```ts
// 三种调用方式都可以：
useFetch('/api/users')                       // 静态
useFetch(urlRef)                             // ref，变化时重新请求
useFetch(() => `/api/users/${props.id}`)     // getter，依赖 props
```

## 生命周期清理

composable 内注册的副作用要在其中一并清理，调用方无需关心：

```ts
export function useEventListener(target: EventTarget, event: string, handler: EventListener) {
  onMounted(() => target.addEventListener(event, handler))
  onUnmounted(() => target.removeEventListener(event, handler))
}
```

## 先查 VueUse

写通用 composable 前先确认 [VueUse](https://vueuse.org) 是否已提供：`useLocalStorage`、`useDebounceFn`、`useEventListener`、`useIntersectionObserver`、`useDark`、`onClickOutside` 等 200+ 个。已有轮子直接用：

```bash
npm i @vueuse/core
```

业务强相关的逻辑（如 `useOrderForm`）才自己写。
