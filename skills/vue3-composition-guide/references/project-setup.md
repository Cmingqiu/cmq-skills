# 新项目搭建与工具链

## 脚手架：create-vue（不是 Vue CLI）

Vue CLI 已废弃。用官方脚手架（基于 Vite）：

```bash
npm create vue@latest my-app
```

交互式选项建议（新手项目）：

- TypeScript → **Yes**
- JSX → No
- Vue Router → 多页面应用选 Yes
- Pinia → 需要全局状态选 Yes
- Vitest → 建议 Yes
- ESLint + Prettier → Yes

```bash
cd my-app
npm install
npm run dev
```

## 目录结构

```
src/
├── assets/          # 样式、图片
├── components/      # 可复用组件（UserCard.vue）
├── composables/     # useXxx.ts
├── stores/          # Pinia store
├── router/          # 路由配置
├── views/           # 页面级组件（HomeView.vue）
├── App.vue
└── main.ts
```

## main.ts 标准形态

```ts
import { createApp } from 'vue'
import { createPinia } from 'pinia'
import App from './App.vue'
import router from './router'
import './assets/main.css'

const app = createApp(App)
app.use(createPinia())
app.use(router)
app.mount('#app')
```

## 工具链要点

- **IDE**：VS Code + **Vue - Official** 扩展（即 Volar；Vetur 是 Vue 2 时代的，必须禁用）
- **类型检查**：`vue-tsc`（create-vue 已配好，`npm run type-check`）
- **路径别名**：`@` 指向 `src/`，create-vue 已配好
- **环境变量**：`.env` 文件中以 `VITE_` 开头的变量通过 `import.meta.env.VITE_XXX` 访问

## 给完全没有前端环境的新手

1. 安装 [Node.js](https://nodejs.org) LTS 版（自带 npm）
2. 验证：`node -v`（≥ 20.19 或 ≥ 22.12）
3. 再执行上面的脚手架命令
4. 浏览器打开终端提示的 `http://localhost:5173`
