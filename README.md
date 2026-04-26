# 🎪 小丑牌游戏

基于 React + Vite + FastAPI 的现代化小丑牌游戏。

## 项目架构

```
小丑牌游戏_new/
├── frontend/          # React + Vite 前端
│   ├── src/
│   │   ├── components/    # React 组件
│   │   ├── game/          # 游戏逻辑
│   │   ├── App.jsx        # 主应用组件
│   │   ├── main.jsx       # 入口文件
│   │   └── index.css      # 全局样式
│   ├── package.json
│   ├── vite.config.js
│   └── index.html
│
└── backend/           # FastAPI 后端
    ├── app/
    │   └── main.py      # API 路由
    ├── requirements.txt
    └── run.py
```

## 安装和运行

### 前端

```bash
cd frontend
npm install
npm run dev
```

前端将在 http://localhost:5173 运行

### 后端

```bash
cd backend
pip install -r requirements.txt
python run.py
```

后端将在 http://localhost:8000 运行

## 游戏特性

- 🎮 10个关卡，过关解锁
- 🃏 10种小丑牌，策略搭配
- 🎨 精美的紫色金主题UI
- 📱 响应式设计
- 🏪 商店系统

## 技术栈

- **前端**: React 18, Vite, CSS3
- **后端**: FastAPI, Python 3.8+
- **通信**: REST API
