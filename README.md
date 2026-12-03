# pacs-vue

基于 **Vue 2.7 + Vite 5** 的前端项目脚手架，使用 JavaScript。

## 技术栈

- Vue 2.7.16
- Vite 5 + @vitejs/plugin-vue2
- vue-router 3（history 模式）
- Vuex 3

## 快速开始

```bash
pnpm install
pnpm dev      # 开发服务器，默认 http://localhost:5173
pnpm build    # 生产构建，输出到 dist/
pnpm preview  # 预览生产构建
```

## 目录结构

```
├── index.html          # Vite 入口 HTML
├── vite.config.js      # Vite 配置（@ 别名指向 src）
├── jsconfig.json       # 编辑器路径别名提示
└── src/
    ├── main.js         # 应用入口
    ├── App.vue         # 根组件（导航 + router-view）
    ├── router/index.js # 路由表
    ├── store/index.js  # Vuex 根 store
    └── views/
        ├── Home.vue    # 首页（Vuex 计数器示例）
        └── About.vue   # 关于页（路由跳转示例）
```
