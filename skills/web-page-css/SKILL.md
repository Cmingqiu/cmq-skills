---
name: web-page-css
description: 本项目（Nuxt + TailwindCSS）编写页面/组件样式的规范。凡是新建页面、新建组件、修改布局、调整样式、做响应式适配、还原设计稿时都必须使用本 skill，即使用户没有明确提到"样式"或"CSS"。核心要求：使用项目自定义的设计变量（语义色、字号、排版类、布局 mixin），禁止使用 TailwindCSS 内置的颜色、字体、字号；采用 desktop-first 的 max-* 断点做 PC/移动端适配。还涉及 clip-path 裁剪、图片 PC/移动端切换、[&:not(:first/last-child)] 兄弟元素间距等项目中实际使用的进阶模式。
---

# Web 页面 CSS 规范

本项目基于 `TailwindCSS` + SCSS 设计变量（`app/assets/variables.scss` 的 `:root`）构建了一套自有设计体系。**所有样式必须走这套体系** — 若混入 Tailwind 内置的 `text-red-500`、`text-base`、`bg-blue-100` 等类，这些地方会脱离设计体系失控。

---

## 一、铁律（必须遵守）

### 1.1 颜色
- 只用项目语义色类：`bg-primary`、`text-1`、`text-0`、`border-default`、`bg-surface` 等
- 禁止 `text-red-500`、`bg-blue-100`、`text-white`、`text-black` 等 Tailwind 内置色
- 个别设计稿特殊色可用任意值 `bg-[#F8FAFC]`（项目中有此先例），但能对应语义变量时优先语义类
- 强调颜色用 `!text-primary` / `!text-sub`（! 避免被排版类覆盖）

### 1.2 字号
- 只用项目字号：`text-2xs text-xs text-sm text-md text-lg text-xl`
- 标题字号：`text-title-xs text-title-sm text-title-md text-title-lg text-title-xl`
- 优先用自带响应式的排版类：`typography-title-*` / `typography-summary-*`
- 禁止 `text-base text-3xl` 等 Tailwind 默认字号（注意：`text-sm`/`text-lg` 类名已被项目变量覆盖，实际值以 variables.scss 为准）
- 个别特殊数字/徽章可用任意值如 `text-[100px]`，但正文和标题必须用项目字号

### 1.3 字体
- 不设置 `font-family`，全局已由 `main.scss` 统一（Google Sans Flex / PingFang SC）

### 1.4 布局
- flex 布局优先用 `f-row-*` / `f-column-*` mixin，不手写 `display: flex; align-items: center; justify-content: center;` 组合

### 1.5 响应式
- **desktop-first**：基础类写 PC 大屏样式，用 `max-2xl:` → `max-xl:` → `max-lg:` → `max-md:` → `max-sm:` 逐级向小屏降级
- 禁止 mobile-first 的 `md:`、`lg:` 正向前缀（除非确有"仅大屏显示"需求，如 `xl:f-row`、`hidden max-xl:block`）
- 多断点 class 用数组语法，**由大到小分行分组**（见下文示例）

---

## 二、设计变量速查

### 2.1 颜色（语义 Tailwind 类）

| 用途 | 类名 | CSS 变量 | 实际值 |
|------|------|----------|--------|
| **主题红** — 背景 | `bg-primary` | `--color-bg-primary` | `#DD152B` |
| **主题红** — 文字强调 | `text-highlight` | `--color-text-highlight` | `#DD152B` |
| **主题红** — 边框 | `border-primary` / `border-primary-light` | `--color-border-primary` | `#DD152B` |
| 主题红-浅 | `bg-primary-light` | `--color-bg-primary-light` | `#FFBFC4` |
| 主题红-极浅 | `bg-primary-light2` | `--color-bg-primary-light2` | `#fff9f9` |
| **子色深蓝** — 背景 | `bg-sub` | `--color-bg-sub` | `#002A62` |
| **子色深蓝** — 文字 | `text-sub` | `--color-text-sub` | `#002A62` |
| **子色深蓝** — 边框 | `border-sub` | `--color-border-sub` | `#002A62` |
| 子色-浅 | `bg-sub-light` | `--color-bg-sub-light` | `#f2f7ff` |
| 子色-2 | `bg-sub2` | `--color-bg-sub2` | `#1C3C66` |
| 页面覆盖色 | `bg-surface` | `--color-bg-surface` | `#fbfbfb` |
| 反色文字（白） | `text-0` | `--color-text-0` | `#ffffff` |
| 一级文字 | `text-1` | `--color-text-1` | `#333333` |
| 二级文字 | `text-2` | `--color-text-2` | `#666666` |
| 三级文字 | `text-3` | `--color-text-3` | `#999999` |
| 四级文字 | `text-4` | `--color-text-4` | `#bdbdbd` |
| 默认边框 | `border-default` | `--color-border-default` | `#d9d9d9` |
| 分隔线 | `border-divider` | `--color-border-divider` | `#f0f0f0` |

**文字层级用法**：标题 `text-1` → 正文/摘要 `text-2` → 辅助信息 `text-3` / `text-4` → 深色背景反白 `text-0` → 强调 `text-highlight` 或 `text-sub`。

### 2.2 字号

| 类名 | 值 | 说明 |
|------|----|------|
| `text-2xs` | 13px | 最小正文 |
| `text-xs` | 14px | 辅助文字 |
| `text-sm` | 15px | 小号正文 |
| `text-md` | 17px | 标准正文 |
| `text-lg` | 20px | 大号正文 |
| `text-xl` | 22px | 超大正文 |
| `text-title-xs` | 22px | 最小标题 |
| `text-title-sm` | 26px | 小标题 |
| `text-title-md` | 30px | 中标题 |
| `text-title-lg` | 34px | 大标题 |
| `text-title-xl` | 38px | 最大标题 |

### 2.3 排版类（自带响应式，优先使用）

定义于 `app/assets/utilities.scss`，已按断点自动降级并带 `font-semibold` + 行高 + `text-1`：

| 类名 | 用途 | 自动降级路径 |
|------|------|-------------|
| `typography-title-xl` | 页面主标题 | → 2xl:title-lg → lg:title-md → md:title-sm |
| `typography-title-lg` | 区块主标题 | → 2xl:title-md → lg:title-sm → md:text-xl |
| `typography-title-md` | 区块子标题 | → 2xl:title-sm → lg:title-xs → md:text-lg |
| `typography-title-sm` | 卡片标题 | → 2xl:title-xs → md:text-lg |
| `typography-title-xs` | 小标题/高亮 | → 2xl:text-lg → md:text-md |
| `typography-summary-lg` | 大段摘要 | → sm:text-md |
| `typography-summary-md` | 标准摘要/正文 | → sm:text-sm |

**层级建议**：页面主标题用 `xl`，区块标题用 `md`/`sm`，卡片标题用 `xs`，正文用 `summary-md`。

### 2.4 排版插件类（备选）

`typography-plugin.ts` 提供精确字号+行高组合，无响应式降级：

| 类名 | 字号/行高 | 用途 |
|------|----------|------|
| `title-md` | var(--title-xs)/1.33 (22px) | 小标题 |
| `title-lg` | var(--title-sm)/1.45 (26px) | 中标题 |
| `title-xl` | var(--title-lg)/1.26 (34px) | 大标题 |
| `summary-md` | var(--text-md)/1.33 (17px) | 标准正文 |
| `summary-lg` | var(--text-lg)/1.44 (20px) | 大号正文 |
| `summary-xl` | var(--text-xl)/1.5 (22px) | 超大正文 |

### 2.5 圆角 / 阴影 / 最大宽度

**圆角**：`rounded-sm`(4px) `rounded-md`(8px) `rounded-lg`(12px) `rounded-full`(999px) `rounded-global`(0) `rounded-input`(4px)

**阴影**：`shadow-sm` `shadow-md` `shadow-lg`（均为项目自定义值）

**内容最大宽度**：
- `max-w-content`(1820px) — 页面内容区域最大宽度
- `max-w-content-md`(1250px) — 较窄内容区
- 任意位置引用 CSS 变量：`w-[--max-width]`（`box-wrapper` 就使用此法）

---

## 三、断点体系与响应式策略

### 3.1 断点列表

```
xxs(320) → xs(480) → sm(640) → md(768) → lg(1024) → xl(1280) → 2xl(1536) → 3xl(1870) → 4xl(2210)
```

### 3.2 设计基准与适配路径

设计基准是**大屏 PC**（内容宽 1820px，需 3xl 以上完整展示）：

| 断点 | 设备 | 主要调整内容 |
|------|------|-------------|
| `max-3xl:` | 常规大屏 | 内容区加 `px-6` 侧边距（`box-wrapper` 已内置） |
| `max-2xl:` | 常规笔记本 | 字号/间距第一档缩小，grid gap 缩小 |
| `max-xl:` | 小笔记本/平板横屏 | **多列 grid 在此收拢**（4 列→2 列），flex row→column 切换 |
| `max-lg:` | 平板竖屏 | 进一步缩间距，字号降档 |
| `max-md:` | 手机 | **grid 收为 1 列**，间距最小档 |
| `max-sm:` | 小屏手机 | 正文字号降一档，部分 flex row→column |

### 3.3 间距响应式降级参考

```
160px → max-3xl:140 → max-2xl:120 → max-xl:80 → max-lg:60 → max-md:40 → max-sm:30
```

普通间距通常降 2~3 档：`my-[50px] max-2xl:my-[30px] max-lg:my-[20px]`

**任意值间距（如 `mt-[58px]`）是项目常态**，无需凑 Tailwind 刻度。

### 3.4 class 数组组织规范

```html
<div
    :class="[
        'mt-[58px] grid grid-cols-4 gap-[30px]',
        'max-2xl:gap-[20px]',
        'max-xl:grid-cols-2 max-xl:gap-[25px]',
        'max-md:mt-[30px] max-md:grid-cols-1'
    ]"
>
```

短的静态 class 直接写字符串：`<div class="gap-2 f-row-start/center">`，无需数组。

---

## 四、页面结构模式

### 4.1 区块骨架（每个页面 section 必用）

```html
<div class="box">                <!-- 区块根：响应式 mt + 水平居中flex -->
    <div class="box-wrapper">    <!-- 内容容器：w-[--max-width] + max-3xl:px-6 -->
        <!-- 区块内容 -->
    </div>
</div>
```

通栏背景色加在 `box` 上，上下内边距加 `box-py`（120→30px 响应式）：

```html
<div class="box box-py bg-[#F8FAFC]">
    <div class="box-wrapper">...</div>
</div>
```

### 4.2 区块标题组件

```html
<Title :data="titleData" horizontal="left|center|right" />
```

```ts
const titleData = {
    littleTitle: 'Why Choose Us',     // 红点 + 红色分类标签
    title: '<p>Main Heading</p>',     // 蓝色大标题（支持 html）
    description: '<p>Sub text</p>'    // 灰色摘要（支持 html）
};
```

---

## 五、项目 Mixin 工具类

定义于 `app/config/mixin.plugins.ts`。

### 5.1 flex 布局（最常用）

`f-row` / `f-column`，值格式为 `justify-content/align-items`：

| 写法 | 效果 |
|------|------|
| `f-row-center` | row + center/center |
| `f-row-start/center` | row + flex-start/center |
| `f-row-between/center` | row + space-between/center |
| `f-column-center` | column + center/center |
| `f-column-start` | column + flex-start/flex-start |
| `f-column-between/center` | column + space-between/center |
| `between` | space-between/stretch |

### 5.2 多行省略

```html
<div class="text-lines-2">最多两行</div>
<div class="text-lines-[8]">任意行数</div>
```

### 5.3 图片 hover 缩放

```html
<div class="image-zoom"><img src="..." /></div>
<div class="image-zoom-[1.1/0.3s]"><img src="..." /></div>
```

### 5.4 其他

```html
<div class="background-image-[url('@/assets/imgs/bg.png')/cover]"></div>
<i class="iconfont-[\\e646/30px] text-lg text-primary"></i>
<span class="link">Click me</span>
```

---

## 六、进阶模式

### 6.1 Clip-path 裁剪

```html
<div class="[clip-path:polygon(0_0,100%_0,100%_calc(100%-60px),calc(100%-60px)_100%,0_100%)]">
```

### 6.2 兄弟元素间距

```html
<div class="divide-y divide-divider">
    <div class="[&:not(:first-child)]:pt-[15px] [&:not(:last-child)]:pb-[15px]">...</div>
</div>
```

### 6.3 PC / 移动端图片切换

```html
<img :src="ship"       class="h-full w-full object-cover max-xl:hidden" />
<img :src="shipMobile" class="hidden h-full w-[95%] object-cover max-xl:block max-md:w-full" />
```

### 6.4 图标圆角背景容器

```html
<div class="aspect-square w-[60px] bg-[#FFF0F1] p-[10px] f-row-center max-2xl:w-[50px]">
    <img :src="item.icon" class="aspect-square w-full" />
</div>
```

### 6.5 绝对定位徽章

```html
<div class="relative">
    <div class="absolute -right-[10%] bottom-[10%] max-xl:right-0 max-md:bottom-[5%]">
        <!-- 浮在父容器右下角 -->
    </div>
</div>
```

### 6.6 分隔线

```html
<div class="my-[50px] w-full border-b border-divider max-2xl:my-[30px]"></div>
```

---

## 七、完整示例

### 7.1 带标题的卡片区块

```html
<template>
    <div class="box box-py bg-surface">
        <div class="box-wrapper">
            <Title :data="titleData" />
            <div
                :class="[
                    'mt-[58px] grid grid-cols-4 gap-[30px]',
                    'max-2xl:gap-[20px]',
                    'max-xl:grid-cols-2 max-xl:gap-[25px]',
                    'max-md:mt-[30px] max-md:grid-cols-1'
                ]"
            >
                <div
                    v-for="item in list"
                    :key="item.title"
                    class="rounded-md bg-primary-light2 p-6 shadow-sm f-column"
                >
                    <div class="typography-title-xs">{{ item.title }}</div>
                    <div class="mt-3 typography-summary-md text-lines-3">{{ item.content }}</div>
                    <span class="mt-auto pt-4 text-sm text-highlight link">Learn More</span>
                </div>
            </div>
        </div>
    </div>
</template>
```

### 7.2 四栏图标卡片（含 clip-path）

```html
<div class="grid grid-cols-4 gap-[30px] max-2xl:gap-[20px] max-xl:grid-cols-2 max-md:grid-cols-1">
    <div v-for="item in items" :key="item.title"
         class="bg-[#F8FAFC] px-6 py-10 f-column [clip-path:polygon(0_0,100%_0,100%_calc(100%-60px),calc(100%-60px)_100%,0_100%)]">
        <div class="aspect-square w-[50px] bg-[#FFF0F1] p-3 f-row-center">
            <img :src="item.icon" class="aspect-square w-full" />
        </div>
        <div class="mt-5 typography-title-sm">{{ item.title }}</div>
        <div class="mt-3 divide-y divide-divider">
            <div v-for="desc in item.descriptions" :key="desc" class="py-4 typography-summary-md">
                {{ desc }}
            </div>
        </div>
    </div>
</div>
```

---

## 八、自查清单

- [ ] 没有出现 Tailwind 内置色（`*-red-*`、`*-gray-*`、`text-white`、`text-black` 等）
- [ ] 没有出现 `text-base`/`text-2xl` 等非项目字号
- [ ] 标题/摘要优先用了 `typography-*` 排版类
- [ ] flex 用的是 `f-row-*`/`f-column-*` 而非手写 `flex items-center`
- [ ] 响应式全部是 `max-*` 前缀且由大到小分行分组
- [ ] 页面区块套了 `box` / `box-wrapper` 结构
- [ ] 多列 grid 有 `max-xl` 和 `max-md` 两级收拢
- [ ] 图片考虑了 PC / 移动端两套（`max-xl:hidden` / `hidden max-xl:block`）
