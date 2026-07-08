# AGENTS.md

## 项目概况

Vue 3 + Vite 8 + Tailwind CSS v4 + shadcn-vue 脚手架项目，纯 JavaScript（无 TypeScript）。

## 命令

```bash
pnpm dev        # 启动开发服务器
pnpm build      # 生产构建
pnpm preview    # 预览生产构建
```

无 lint、typecheck、test、format 命令。无 CI。

## 关键约定

- **包管理器**：pnpm（lockfile: `pnpm-lock.yaml`）
- **语言**：JavaScript，ESM 模式（`"type": "module"`）
- **路径别名**：`@` → `./src`（在 `vite.config.js` 和 `jsconfig.json` 中配置）
- **入口**：`src/main.js` → `App.vue`

## Tailwind CSS v4

项目使用 Tailwind CSS v4，与 v3 有重大差异：

- 通过 `@tailwindcss/vite` 插件集成（非 PostCSS）
- CSS 中使用 `@import "tailwindcss"`（非 `@tailwind` 指令）
- **无 `tailwind.config.js`** — 主题配置通过 CSS `@theme` 指令完成
- 自定义颜色、间距等应在 CSS 中使用 `@theme {}` 声明

## shadcn-vue

已初始化：`components.json` 存在（style: `new-york`，无 TypeScript，icon library: `lucide`）。

shadcn-vue 依赖已安装：`class-variance-authority`、`clsx`、`tailwind-merge`、`@lucide/vue`、`tw-animate-css`。

`src/lib/utils.js` 提供 `cn()` 工具函数（clsx + tailwind-merge）。

添加新组件：`pnpx shadcn-vue add <component-name>`（组件会自动安装到 `src/components/ui/`，该目录目前不存在，添加第一个组件时会自动创建）

`components.json` 中的别名映射：

| 别名 | 路径 |
|------|------|
| `@/components` | `src/components` |
| `@/components/ui` | UI 组件目录 |
| `@/lib` | `src/lib` |
| `@/composables` | `src/composables` |

## CSS 主题变量

`src/styles/main.css` 包含完整的 shadcn-vue 主题变量（`:root` 和 `.dark`），使用 oklch 色彩空间。暗色模式通过 `.dark` 类切换（`@custom-variant dark (&:is(.dark *))`）。

字体通过 Google Fonts CDN 加载 Inter（`@import url(...)` 在文件顶部）。

## 参考资料

`.agents/skills/` 目录包含各技术栈的参考文档（vue, vite, vue-router, pinia, tailwindcss, shadcn-vue 等），遇到框架 API 问题时可查阅。
