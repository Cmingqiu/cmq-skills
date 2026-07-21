# 新手常见陷阱清单

按出现频率排序。用户代码"不生效/不更新/报错"时先对照这里。

## 1. 解构导致响应性丢失

```ts
// ❌ 全部丢失响应性
const { name } = reactive({ name: 'x' })
const { count } = store                    // Pinia store
const { params } = useRoute()

// ✅
const state = reactive({ name: 'x' }); state.name
const { count } = storeToRefs(store)
const route = useRoute(); route.params
```

props 例外：Vue 3.5+ 的 `defineProps` 解构经过编译器处理，保持响应性；但传给 watch/composable 需包 getter：`watch(() => count, ...)`。

## 2. 忘记 .value / 多写 .value

- script 中读写 ref：必须 `.value`
- 模板中：不写 `.value`（自动解包）
- `reactive` 对象的属性：不写 `.value`
- watch 回调参数：已经是值，不写 `.value`

## 3. 直接修改 props

```ts
// ❌ 子组件改 props（控制台警告 + 父组件状态不同步）
props.visible = false

// ✅ emit 让父组件改，或用 defineModel
const visible = defineModel<boolean>('visible')
visible.value = false
```

## 4. v-model 用在组件上不生效

子组件没有正确声明 model。Vue 3.4+ 一律用 `defineModel()`，不要手写 `modelValue`。另外注意 Vue 3 的 v-model 默认 prop 是 `modelValue`，不是 Vue 2 的 `value`。

## 5. 修改数据后立刻读 DOM 拿到旧值

DOM 更新是异步批量的：

```ts
count.value++
await nextTick()   // 之后 DOM 才是新的
```

## 6. watch reactive 属性时直接传值

```ts
watch(form.name, cb)          // ❌ 传入的是字符串快照
watch(() => form.name, cb)    // ✅ getter
```

## 7. v-for 忘记 key 或用 index 当 key

列表会增删/排序时用唯一 id：`v-for="item in list" :key="item.id"`。用 index 当 key 在列表变动时会导致组件状态错位复用。

## 8. 异步回调 / setTimeout 里调用生命周期钩子

`onMounted` 等钩子只能在 `<script setup>` 顶层同步调用，放进 `setTimeout`/`then` 里会报 "onMounted is called when there is no active component instance"。

## 9. 模板引用在 onMounted 前访问

```ts
const el = useTemplateRef('el')
console.log(el.value)   // ❌ null，DOM 还没挂载
onMounted(() => console.log(el.value))   // ✅
```

`v-if` 控制的元素在条件为 false 时 ref 也是 null，访问时用 `?.`。

## 10. computed 里写副作用

computed 的 getter 必须是纯函数。在里面改别的 ref、发请求、写 localStorage 都会导致难以调试的问题——这类需求用 watch。

## 11. 用 Vue 2 / 过时的写法

| 过时写法 | 现代替代 |
|---------|---------|
| `new Vue({ ... })` | `createApp(App)` |
| Options API（`data()`、`methods`） | `<script setup>` + Composition API |
| mixin | composable |
| Vuex | Pinia |
| Vue CLI (`vue create`) | `npm create vue@latest`（Vite） |
| `this.$refs.x` | `useTemplateRef` |
| filter（`{{ x | fmt }}`） | computed 或方法 |
| `$listeners`、`.sync` | v-model / defineModel |

## 12. 忘记清理副作用

组件里手动 `addEventListener`、`setInterval`、WebSocket 后必须在 `onUnmounted` 清理，否则内存泄漏。更好的做法：封装成自带清理的 composable，或直接用 VueUse 的 `useEventListener`/`useIntervalFn`（自动清理）。
