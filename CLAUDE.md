# React Todo App

## 技术栈
- React 18 + TypeScript + Vite 6 + Electron 33
- 样式：纯 CSS（无框架）
- 测试：Vitest

## 开发命令
- `npm run dev` — 启动 Vite 开发服务器
- `npm run electron:dev` — 启动 Electron 开发模式
- `npm run test` — 运行测试
- `npm run lint` — 运行 ESLint

## 架构
- src/components/ 存放 React 组件
- src/styles/ 存放样式
- electron/main.ts 是 Electron 主进程入口
- 数据通过 localStorage 持久化
