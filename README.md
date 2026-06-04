# CodeAlpha 项目管理工具

> Git 仓库地址：[请在此处添加您的 Git 仓库地址]

一个功能强大的类似 Trello 的协作项目管理工具，基于 MERN 技术栈构建。

## 项目简介

CodeAlpha 项目管理工具是一个现代化的团队协作平台，支持项目管理、任务分配、实时协作等功能。通过直观的看板界面，团队成员可以轻松创建、管理和跟踪项目进度，提高工作效率。

## 核心功能

- 用户认证系统（注册/登录）
- 项目创建与管理
- 拖拽式任务管理
- 团队成员任务分配
- 任务评论系统
- WebSocket 实时更新
- 响应式设计，支持多设备访问

## 技术架构

### 前端技术栈
- **React 19.1.1** - 现代化 UI 框架
- **Vite 7.1.2** - 快速的构建工具
- **React Router DOM 7.9.1** - 路由管理
- **Axios 1.12.2** - HTTP 请求库
- **Socket.io Client 4.8.1** - 实时通信
- **React Icons 5.5.0** - 图标库
- **CSS3** - 样式设计

### 后端技术栈
- **Node.js** - JavaScript 运行环境
- **Express 5.1.0** - Web 应用框架
- **MongoDB** - NoSQL 数据库
- **Mongoose 8.18.1** - MongoDB 对象建模工具
- **Socket.io 4.8.1** - 实时双向通信
- **JWT (jsonwebtoken 9.0.2)** - 身份认证
- **bcryptjs 3.0.2** - 密码加密
- **CORS 2.8.5** - 跨域资源共享
- **dotenv 17.2.2** - 环境变量管理

### 开发工具
- **Concurrently 8.2.2** - 同时运行多个命令
- **Nodemon 3.1.10** - 开发环境自动重启
- **ESLint 9.33.0** - 代码质量检查

## 项目结构

```
CodeAlpha-Project-Management-Tool-web/
├── backend/                    # 后端服务
│   ├── middleware/            # 中间件
│   │   └── auth.js           # 认证中间件
│   ├── models/               # 数据模型
│   │   ├── Comment.js       # 评论模型
│   │   ├── Project.js       # 项目模型
│   │   ├── Task.js          # 任务模型
│   │   └── User.js          # 用户模型
│   ├── routes/              # API 路由
│   │   ├── auth.js         # 认证路由
│   │   ├── comments.js     # 评论路由
│   │   ├── projects.js     # 项目路由
│   │   └── tasks.js        # 任务路由
│   ├── .env                # 环境变量
│   ├── package.json        # 后端依赖配置
│   └── server.js           # 服务器入口文件
├── frontend/                # 前端应用
│   ├── public/             # 静态资源
│   ├── src/
│   │   ├── assets/        # 资源文件
│   │   ├── components/    # React 组件
│   │   │   ├── Auth/     # 认证组件
│   │   │   ├── Dashboard/# 仪表板组件
│   │   │   ├── Layout/   # 布局组件
│   │   │   └── Project/  # 项目组件
│   │   ├── context/      # React Context
│   │   │   └── AuthContext.jsx
│   │   ├── services/     # API 服务
│   │   │   └── api.js
│   │   ├── App.jsx       # 根组件
│   │   └── main.jsx      # 应用入口
│   ├── .env.development  # 开发环境变量
│   ├── .env.production   # 生产环境变量
│   └── package.json      # 前端依赖配置
├── .gitignore            # Git 忽略文件
├── package.json          # 根目录依赖配置
└── README.md            # 项目说明文档
```

## 快速开始

### 环境要求
- Node.js (推荐 v18 或更高版本)
- MongoDB (本地或云数据库)
- npm 或 yarn 包管理器

### 安装步骤

1. 克隆项目仓库
```bash
git clone [您的 Git 仓库地址]
cd CodeAlpha-Project-Management-Tool-web
```

2. 安装所有依赖
```bash
npm run install-all
```

3. 配置环境变量

在 `backend/.env` 文件中配置以下变量：
```env
MONGODB_URI=mongodb://localhost:27017/projectmanagement
JWT_SECRET=your_jwt_secret_key
NODE_ENV=development
PORT=5000
```

在 `frontend/.env.development` 文件中配置：
```env
VITE_API_URL=http://localhost:5000
```

### 启动项目

#### 开发模式（推荐）
同时启动前端和后端：
```bash
npm run dev
```

#### 分别启动

启动后端服务：
```bash
cd backend
npm run dev
```

启动前端服务（新终端）：
```bash
cd frontend
npm run dev
```

### 访问应用

- 前端地址：http://localhost:5173
- 后端 API：http://localhost:5000
- API 文档：http://localhost:5000 (开发模式)

## 生产部署

1. 构建前端项目：
```bash
npm run build
```

2. 启动生产服务器：
```bash
npm start
```

3. 设置环境变量 `NODE_ENV=production`

## API 接口

### 认证接口
- `POST /api/auth/register` - 用户注册
- `POST /api/auth/login` - 用户登录

### 项目接口
- `GET /api/projects` - 获取所有项目
- `POST /api/projects` - 创建新项目
- `GET /api/projects/:id` - 获取项目详情
- `PUT /api/projects/:id` - 更新项目
- `DELETE /api/projects/:id` - 删除项目

### 任务接口
- `GET /api/tasks/project/:projectId` - 获取项目任务
- `POST /api/tasks` - 创建任务
- `PUT /api/tasks/:id` - 更新任务
- `DELETE /api/tasks/:id` - 删除任务

### 评论接口
- `GET /api/comments/task/:taskId` - 获取任务评论
- `POST /api/comments` - 添加评论
- `PUT /api/comments/:id` - 更新评论
- `DELETE /api/comments/:id` - 删除评论

## 实时功能

项目使用 Socket.io 实现以下实时功能：
- 任务状态更新
- 新任务创建
- 任务删除
- 评论添加
- 评论更新和删除

## 开发说明

### 代码规范
- 使用 ESLint 进行代码检查
- 遵循 React 最佳实践
- 使用组件化开发模式

### 数据库模型
- **User**: 用户信息（用户名、邮箱、密码）
- **Project**: 项目信息（名称、描述、创建者、成员）
- **Task**: 任务信息（标题、描述、状态、优先级、分配成员）
- **Comment**: 评论信息（内容、作者、关联任务）

## 常见问题

### MongoDB 连接失败
- 确保 MongoDB 服务正在运行
- 检查 `MONGODB_URI` 配置是否正确

### 前端无法连接后端
- 检查后端服务是否启动
- 确认 CORS 配置正确
- 验证 API URL 配置

### WebSocket 连接问题
- 检查 Socket.io 版本兼容性
- 确认防火墙设置允许 WebSocket 连接

## 许可证

ISC License

## 贡献指南

欢迎提交 Issue 和 Pull Request 来改进项目。

## 联系方式

如有问题或建议，请通过 Issue 联系我们。