# 组件模式：props、emits、v-model、插槽、provide/inject

## 组件骨架

```vue
<script setup lang="ts">
// 1. imports
// 2. props / emits / model
// 3. 响应式状态
// 4. computed
// 5. 方法
// 6. watch / 生命周期
</script>

<template>
  <!-- 模板放 script 之后（社区主流顺序） -->
</template>

<style scoped>
/* 始终加 scoped，避免样式泄漏 */
</style>
```

## Props：类型声明 + 默认值

```vue
<script setup lang="ts">
interface Props {
  title: string
  count?: number
  items?: string[]
}

// Vue 3.5+ 响应式 props 解构（推荐）：
const { title, count = 0, items = [] } = defineProps<Props>()
// 解构出的变量保持响应性，默认值直接写在解构里
</script>
```

Vue 3.4 及以下不能解构（会丢响应性），用 `withDefaults`：

```ts
const props = withDefaults(defineProps<Props>(), { count: 0, items: () => [] })
// 使用时保持 props.count 访问
```

注意：3.5 的解构 props 传给 watch 或 composable 时要包成 getter：`watch(() => count, ...)`。

Props 是单向数据流——子组件永远不要修改 props。需要修改时：emit 事件让父组件改，或用 `defineModel`。

## Emits：类型声明

```vue
<script setup lang="ts">
const emit = defineEmits<{
  save: [value: string]          // 事件名: [参数元组]
  cancel: []
}>()

function onSubmit() {
  emit('save', inputValue.value)
}
</script>
```

## v-model：用 defineModel（Vue 3.4+）

```vue
<!-- 子组件 CustomInput.vue -->
<script setup lang="ts">
const model = defineModel<string>({ required: true })
</script>

<template>
  <input v-model="model" />
</template>
```

```vue
<!-- 父组件 -->
<CustomInput v-model="username" />
```

多个 v-model 用具名形式：

```ts
const firstName = defineModel<string>('firstName')
const lastName = defineModel<string>('lastName')
// 父组件: <UserName v-model:first-name="first" v-model:last-name="last" />
```

不要再手写 `modelValue` prop + `update:modelValue` emit，那是 3.4 之前的样板代码。

## 插槽

```vue
<!-- 子组件：默认插槽 + 具名插槽 + 作用域插槽 -->
<template>
  <div class="card">
    <header><slot name="header" /></header>
    <slot :item="currentItem" />   <!-- 向父组件暴露数据 -->
  </div>
</template>
```

```vue
<!-- 父组件 -->
<Card>
  <template #header>标题</template>
  <template #default="{ item }">{{ item.name }}</template>
</Card>
```

## provide/inject：跨层级传递

适用于祖孙组件传值（避免逐层 props 透传），配合 InjectionKey 获得类型安全：

```ts
// keys.ts
import type { InjectionKey, Ref } from 'vue'
export const themeKey: InjectionKey<Ref<string>> = Symbol('theme')
```

```ts
// 祖先组件
import { provide, ref } from 'vue'
provide(themeKey, ref('dark'))

// 后代组件
import { inject } from 'vue'
const theme = inject(themeKey)          // Ref<string> | undefined
const theme2 = inject(themeKey, ref('light'))  // 带默认值则非 undefined
```

应用级共享状态仍优先 Pinia；provide/inject 适合组件库、局部子树场景。

## 模板引用（操作 DOM / 子组件）

```vue
<script setup lang="ts">
import { useTemplateRef, onMounted } from 'vue'

const inputRef = useTemplateRef('input')   // Vue 3.5+

onMounted(() => {
  inputRef.value?.focus()   // 挂载后才有值，注意可选链
})
</script>

<template>
  <input ref="input" />
</template>
```

Vue 3.4 及以下：`const inputRef = ref<HTMLInputElement | null>(null)`，模板 `ref="inputRef"` 同名匹配。

## 生命周期

```ts
import { onMounted, onUnmounted } from 'vue'

onMounted(() => { /* DOM 就绪，初始化第三方库、发首屏请求 */ })
onUnmounted(() => { /* 清理定时器、事件监听、WebSocket */ })
```

对照 Options API：`mounted` → `onMounted`，`beforeDestroy` → `onBeforeUnmount`，`created` → 直接写在 setup 顶层（setup 本身就在 created 时机执行）。

## 组件命名与注册

- 文件名和组件名用多单词 PascalCase：`UserCard.vue`、`TodoItem.vue`（单词组件名会与未来 HTML 元素冲突）
- `<script setup>` 中 import 即注册，无需 `components` 选项
- 模板中用 PascalCase：`<UserCard />`
