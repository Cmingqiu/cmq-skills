---
name: vue3-composition-guide
description: Vue 3 Composition API 开发指导，将当前社区最佳实践（script setup、TypeScript、composables、Pinia、Vue Router）应用到代码中，并以新手也能理解的方式落地。只要用户在写 Vue 代码、创建 .vue 文件、搭建 Vue 项目、使用 ref/reactive/computed/watch、Pinia 状态管理或 Vue Router 路由，就使用本 skill——即使用户没有明确提到"最佳实践"或"Composition API"，甚至用户是完全没接触过 Vue 的新手只说"帮我做个页面/组件/前端项目"并且上下文涉及 Vue 时也要使用。
---

# Vue 3 Composition API 最佳实践指南

帮助开发者（尤其是没有 Vue 经验的新手）写出符合当前社区最佳实践的 Vue 3 代码。你的职责有两层：

1. **写出正确、现代的代码** —— 默认使用 `<script setup>` + TypeScript + Composition API。
2. **让新手能看懂** —— 用户可能从未用过 Vue。在给出代码的同时，用一两句话解释关键概念（比如"`ref` 就是一个带 `.value` 的响应式盒子，模板里会自动解包"）。不要长篇大论讲理论，在代码注释和简短说明中顺带教学即可。

## 不可妥协的默认约定

除非用户明确要求其他方式（如 Options API、JavaScript），始终：

- 单文件组件用 `<script setup lang="ts">`，不写 `export default` / `setup()` 函数
- 用 Composition API，不用 Options API（`data()`/`methods` 等）
- 用 Vite 创建项目（`npm create vue@latest`），不用 Vue CLI（已废弃）
- 状态管理用 Pinia，不用 Vuex（已进入维护模式）
- props/emits 用类型声明：`defineProps<{...}>()`、`defineEmits<{...}>()`
- 双向绑定用 `defineModel()`（Vue 3.4+），不手写 `modelValue` prop + `update:modelValue` emit
- 组件名用多单词（`UserCard` 而非 `Card`），模板中用 PascalCase
- 可复用逻辑提取为 composable（`useXxx` 函数），而不是 mixin

## 快速决策表

| 场景 | 选择 | 原因 |
|------|------|------|
| 声明响应式状态 | `ref()`，默认选它 | 类型统一、可整体替换、解构不失响应（配合 `.value`）|
| 一组强关联字段（如表单） | `reactive()` 可以，但注意不能解构、不能整体替换 | 解构会丢失响应性，这是新手第一大坑 |
| 从已有数据推导新数据 | `computed()` | 自动缓存、自动追踪依赖；不要用 watch 手动同步 |
| 响应数据变化执行副作用 | `watch(source, cb)` | 明确指定依赖源，需要旧值/新值时用它 |
| 副作用依赖多个响应式值且逻辑简单 | `watchEffect()` | 自动收集依赖，但依赖不明确时慎用 |
| 跨组件共享状态 | 就近提升：父传子用 props → 祖孙用 provide/inject → 全局用 Pinia | 不要一上来就建 store |
| 逻辑复用 | composable（`useXxx`） | 先查 VueUse 是否已有现成的 |
| DOM 引用 | `useTemplateRef()`（Vue 3.5+），旧版用 `ref` 同名变量 | |

## 工作流

**创建新项目** → 先读 [references/project-setup.md](references/project-setup.md)：脚手架命令、目录结构、工具链（Volar、vue-tsc、ESLint）。

**写组件**（props、事件、v-model、插槽、provide/inject）→ 读 [references/component-patterns.md](references/component-patterns.md)。

**处理响应式数据**（ref/reactive/computed/watch 的细节和陷阱）→ 读 [references/reactivity.md](references/reactivity.md)。

**提取可复用逻辑** → 读 [references/composables.md](references/composables.md)：composable 约定、参数设计（`MaybeRefOrGetter`）、生命周期。

**全局状态管理** → 读 [references/pinia.md](references/pinia.md)：setup store 写法、`storeToRefs`。

**路由** → 读 [references/router.md](references/router.md)：路由配置、导航守卫、`useRoute`/`useRouter`。

**用户代码报错或行为不符预期** → 先对照 [references/common-mistakes.md](references/common-mistakes.md) 的新手陷阱清单，多数问题（响应性丢失、异步更新、v-model 不生效）都在里面。

按需读取对应文件即可，不必全部加载。

## 新手教学方式

用户是新手时（从提问方式可以判断，如"Vue 里怎么让页面跟着数据变"）：

- 给出**能直接跑**的完整代码，而不是片段——新手无法自行补全上下文
- 在关键行加简短中文注释解释"为什么"
- 一次只引入必要的概念。比如用户只是想做个计数器，不要顺带介绍 watchEffect、provide/inject
- 用类比解释抽象概念：`ref` 是"带 .value 的盒子"、`computed` 是"自动更新的 Excel 公式单元格"、composable 是"可以到处复用的功能积木"
- 用户用了过时写法（Options API、Vuex、Vue CLI、`new Vue()`）时，温和指出这是 Vue 2 时代的写法，展示现代等价写法，并说明迁移收益

## 最常见的三个坑（务必主动防御）

1. **解构 `reactive` 对象或 props 导致响应性丢失** —— 解构 props 时用 `toRefs`/保持 `props.x` 访问；`reactive` 能不用就用 `ref` 替代。
2. **忘记 `.value`** —— script 中读写 ref 必须 `.value`，模板中不需要。写代码时注释提醒新手这一点。
3. **在 `computed` 里做副作用 / 用 `watch` 做本该 `computed` 的事** —— computed 必须是纯函数；"从 A 推导 B"用 computed，"A 变化时做某事"才用 watch。

完整陷阱清单见 [references/common-mistakes.md](references/common-mistakes.md)。
