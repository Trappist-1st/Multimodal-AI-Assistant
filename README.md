# 实时语音对话项目

一个实时语音对话项目，具备语音转文字、AI 对话和文字转语音功能。该应用支持多种语言，提供低延迟的无缝对话体验。

## 功能特性

- 🎤 实时语音输入与语音活动检测（VAD）
- 🤖 基于 LLaMA 模型的 AI 智能对话
- 🔊 文字转语音合成
- ⚡ 低延迟音频流传输
- 📊 实时延迟监控与日志记录
- 🎯 基于 WebSocket 的通信机制

## 系统要求

- Node.js
- npm 或 yarn
- 支持 WebAudio API 的现代浏览器

## 项目结构

```
/backend
- server.js: 主 WebSocket 服务器，处理音频流和 AI 交互
- config.js: API 和服务器参数配置
- package.json: 后端依赖和脚本
```

```
/frontend
- pages/: Next.js 页面
  - index.tsx: 主应用界面
- components/: 可复用的 UI 组件
- public/: 静态资源
  - audioWorklet.js: 音频处理和 VAD 实现
- next.config.js: Next.js 配置
- tailwind.config.js: Tailwind CSS 设置
- package.json: 前端依赖和脚本
```

## 安装步骤

1. 克隆仓库
2. 安装后端依赖：`cd backend && npm install`
3. 安装前端依赖：`cd frontend && npm install`
4. 在 backend/config.js 中配置 API 密钥（参考 config.js.example）

## 使用方法

1. 启动后端服务器：`cd backend && npm start`
2. 启动前端开发服务器：`cd frontend && npm run dev`
3. 在浏览器中打开 http://localhost:3000
4. 点击"开始录音"按钮开始对话

## 许可证

MIT

