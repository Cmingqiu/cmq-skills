# 响应式系统：ref、reactive、computed、watch

## ref —— 默认选择

```ts
import { ref } from 'vue'

const count = ref(0)        // 类型自动推导为 Ref<number>
count.value++               // script 中必须 .value
const user = ref<User | null>(null)  // 显式泛型标注复杂类型
```

模板中自动解包，不写 `.value`：

```vue
<template>
  <button @click="count++">{{ count }}</button>
</template>
```

为什么默认用 ref 而不是 reactive：

- 可持有任意类型（原始值、对象、数组）
- 可整体替换：`user.value = newUser` 有效；而 `reactive` 对象整体替换会断开响应
- 从函数返回、传参、解构（作为 ref 本身）都不丢响应性

## reactive —— 仅限一组强关联字段

```ts
const form = reactive({ name: '', email: '', age: 0 })
form.name = 'Alice'   // 直接访问属性，无 .value
```

三个限制（也是新手最常踩的坑）：

1. **不能解构**：`const { name } = form` 得到的是普通字符串，失去响应性。需要解构时用 `toRefs(form)`。
2. **不能整体替换**：`form = { ... }` 或 `Object.assign` 到新对象都不行；只能逐属性修改或 `Object.assign(form, newData)`。
3. **只接受对象类型**，不能装原始值。

拿不准就用 `ref`。`ref({ ... })` 内部就是 reactive，但保留了整体替换能力。

## computed —— 从已有状态推导

```ts
const firstName = ref('张')
const lastName = ref('三')
const fullName = computed(() => firstName.value + lastName.value)
```

- 自动缓存：依赖不变时重复读取不重新计算
- 必须是纯函数：不要在 computed 里修改其他状态、发请求、操作 DOM
- 需要"可写"的场景用 getter/setter 形式：

```ts
const fullName = computed({
  get: () => firstName.value + lastName.value,
  set: (val) => { [firstName.value, lastName.value] = val.split(' ') }
})
```

反模式：用 `watch` 手动同步一个"派生值"。凡是"B 由 A 算出来"，一律 computed。

## watch —— 数据变化时执行副作用

```ts
// 侦听单个 ref
watch(searchQuery, async (newVal, oldVal) => {
  results.value = await search(newVal)
})

// 侦听 reactive 对象的某个属性：必须用 getter
watch(() => form.name, (newVal) => { ... })   // ✅
watch(form.name, ...)                          // ❌ 传的是普通字符串

// 侦听多个源
watch([firstName, lastName], ([f, l]) => { ... })
```

常用选项：

```ts
watch(source, cb, {
  immediate: true,   // 创建时立即执行一次
  deep: true,        // 深度侦听对象内部变化（有性能开销，按需使用）
  once: true,        // 只触发一次（Vue 3.4+）
})
```

Vue 3.5+ 副作用清理（如取消过期请求）：

```ts
import { onWatcherCleanup } from 'vue'

watch(id, async (newId) => {
  const controller = new AbortController()
  onWatcherCleanup(() => controller.abort())
  data.value = await fetch(`/api/${newId}`, { signal: controller.signal }).then(r => r.json())
})
```

## watchEffect —— 自动收集依赖

```ts
watchEffect(() => {
  // 回调里用到的响应式值都会被自动追踪
  console.log(`${count.value} 次点击`)
})
```

适合依赖多且逻辑简单的场景；依赖关系需要读者明确知晓时，优先 `watch` 显式声明源。

## nextTick —— DOM 更新是异步的

状态修改后 DOM 不会立刻变。需要读取更新后的 DOM 时：

```ts
import { nextTick } from 'vue'

count.value++
await nextTick()
// 此时 DOM 已更新
```

## shallowRef —— 大数据/第三方实例的性能优化

```ts
const chart = shallowRef<ECharts>()   // 只有 .value 整体替换才触发更新
const bigList = shallowRef<Item[]>([])
bigList.value = [...bigList.value, newItem]   // 替换引用触发更新
```

用于 ECharts/地图等第三方库实例、不需要深度响应的大数组。深层属性修改不会触发视图更新，这是特性不是 bug。
