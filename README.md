# CampusGo · 校园帮帮

校园跑腿互助平台 MVP，使用 React、TypeScript 与 Vite 构建。

## 本地运行

```bash
npm install
npm run dev
```

## 构建

```bash
npm run build
```

## 部署

推送到 `main` 分支后，GitHub Actions 会自动构建并部署到 GitHub Pages。

> 当前版本使用浏览器 LocalStorage 保存任务数据，适合演示核心交互；尚未接入云端数据库、账号认证或跨设备实时同步。
