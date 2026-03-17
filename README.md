# React Todo App

桌面待办事项应用，基于 React + TypeScript + Vite + Electron 构建。

## 功能

- 添加待办事项
- 标记完成 / 取消完成
- 删除待办事项
- 数据本地持久化（localStorage）

## 开发

```bash
# 安装依赖
npm install

# 启动 Web 开发服务器
npm run dev

# 启动 Electron 桌面应用（开发模式）
npm run electron:dev

# 构建生产版本
npm run electron:build
```

## 技术栈

- React 18 + TypeScript
- Vite 6
- Electron 33

## 项目结构

```
src/
  components/   # React 组件
  styles/       # 样式文件
  types.ts      # TypeScript 类型定义
  App.tsx       # 主应用组件
  main.tsx      # 入口文件
electron/
  main.ts       # Electron 主进程
tests/          # 测试文件
```

## License

MIT
