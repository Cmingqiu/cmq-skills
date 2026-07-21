# Vue Router 4：路由

## 基本配置

```ts
// router/index.ts
import { createRouter, createWebHistory } from 'vue-router'

const router = createRouter({
  history: createWebHistory(import.meta.env.BASE_URL),
  routes: [
    { path: '/', name: 'home', component: () => import('@/views/HomeView.vue') },
    { path: '/users/:id', name: 'user-detail', component: () => import('@/views/UserView.vue') },
    { path: '/:pathMatch(.*)*', name: 'not-found', component: () => import('@/views/NotFoundView.vue') },
  ],
})

export default router
```

- 路由组件用动态导入 `() => import(...)` 实现按需加载（代码分割）
- 页面级组件放 `src/views/`，可复用组件放 `src/components/`
- history 模式默认用 `createWebHistory`（需服务端配合 fallback 到 index.html）；纯静态托管无法配置时用 `createWebHashHistory`

## 组件中使用

```vue
<script setup lang="ts">
import { useRoute, useRouter } from 'vue-router'

const route = useRoute()    // 当前路由信息（响应式）
const router = useRouter()  // 路由器实例（导航方法）

const userId = computed(() => route.params.id as string)

function goHome() {
  router.push({ name: 'home' })   // 优先用命名路由，改路径不用改代码
}
</script>

<template>
  <RouterLink :to="{ name: 'user-detail', params: { id: 1 } }">用户 1</RouterLink>
  <RouterView />
</template>
```

坑：`route` 本身是响应式对象，**不要解构**（`const { params } = route` 会丢响应性）；在 watch/computed 中用 `() => route.params.id`。

## 响应路由参数变化

`/users/1` → `/users/2` 时组件会被复用，不会重新挂载。需要 watch 参数：

```ts
watch(() => route.params.id, (newId) => {
  fetchUser(newId as string)
}, { immediate: true })
```

## 导航守卫

```ts
// 全局守卫（router/index.ts）——登录鉴权的典型写法
router.beforeEach((to) => {
  const auth = useAuthStore()   // 在守卫函数内部调用，不要在模块顶层
  if (to.meta.requiresAuth && !auth.isLoggedIn) {
    return { name: 'login', query: { redirect: to.fullPath } }
  }
})
```

```ts
// 路由 meta 标记
{ path: '/admin', component: AdminView, meta: { requiresAuth: true } }
```

组件内守卫用组合式 API：

```ts
import { onBeforeRouteLeave } from 'vue-router'

onBeforeRouteLeave(() => {
  if (hasUnsavedChanges.value) return window.confirm('有未保存的修改，确定离开？')
})
```

注意：Pinia store 必须在守卫**函数体内**调用 `useXxxStore()`，模块顶层调用时 pinia 实例尚未安装。
