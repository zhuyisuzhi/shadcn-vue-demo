# AGENTS.md

## 项目概况

Vue 3 + Vite 8 + Tailwind CSS v4 脚手架项目，纯 JavaScript（无 TypeScript）。项目名含 "shadcn-vue"，但尚未安装 shadcn-vue 组件库。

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
- **路径别名**：`@` → `./src`（在 `vite.config.js` 中配置）
- **入口**：`src/main.js` → `App.vue`

## Tailwind CSS v4 注意事项

项目使用 Tailwind CSS v4，与 v3 有重大差异：

- 通过 `@tailwindcss/vite` 插件集成（非 PostCSS）
- CSS 中使用 `@import "tailwindcss"`（非 `@tailwind` 指令）
- **无 `tailwind.config.js`** — 主题配置通过 CSS `@theme` 指令完成
- 自定义颜色、间距等应在 CSS 中使用 `@theme {}` 声明

## shadcn-vue 集成状态

`components.json` 不存在，`package.json` 中无 shadcn-vue 相关依赖。如需添加 shadcn-vue 组件，需先完成初始化配置。
