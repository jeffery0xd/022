# 账户管理系统

一个基于 React + Supabase 的现代化账户管理系统，提供账户充值、清零操作、数据展示等功能。

## 功能特性

- 📊 **账户管理**: 添加、查看和管理广告账户
- 💰 **充值功能**: 支持账户余额充值操作
- 🔄 **清零操作**: 账户清零并上传截图证明
- 📱 **响应式设计**: 完美支持移动端和桌面端
- 🖼️ **图片预览**: 支持截图查看、缩放和下载
- 🗑️ **数据删除**: 支持操作记录的删除功能
- 📈 **数据展示**: 实时显示账户操作历史

## 技术栈

- **前端**: React 18 + Vite
- **样式**: Tailwind CSS
- **后端**: Supabase (数据库 + 存储 + 认证)
- **UI组件**: 自定义组件库

## 快速开始

### 环境要求

- Node.js 16+
- npm 或 pnpm

### 安装依赖

```bash
npm install
# 或
pnpm install
```

### 配置环境变量

创建 `.env.local` 文件并配置 Supabase 相关信息：

```env
VITE_SUPABASE_URL=your_supabase_url
VITE_SUPABASE_ANON_KEY=your_supabase_anon_key
```

### 启动开发服务器

```bash
npm run dev
# 或
pnpm dev
```

### 构建生产版本

```bash
npm run build
# 或
pnpm build
```

## 项目结构

```
src/
├── components/          # React 组件
│   ├── AccountManagement.jsx    # 账户管理主页面
│   ├── AddAccountModal.jsx      # 添加账户模态框
│   ├── SimpleZeroingModal.jsx   # 清零操作模态框
│   ├── PublicDisplay.jsx        # 公共展示页面
│   └── ImagePreviewModal.jsx    # 图片预览模态框
├── services/           # 服务层
│   └── supabaseService.js      # Supabase API 封装
├── utils/             # 工具函数
│   └── supabase.js             # Supabase 客户端配置
└── App.jsx            # 应用入口
```

## 主要功能

### 账户管理
- 添加新的广告账户
- 查看账户列表和状态
- 账户信息验证和重复检查

### 充值功能
- 支持账户余额充值
- 充值记录追踪
- 充值历史查询

### 清零操作
- 账户余额清零
- 上传清零截图证明
- 操作记录保存

### 移动端适配
- 响应式布局设计
- 移动端优化的交互体验
- 触摸友好的操作界面

## 贡献

欢迎提交 Issue 和 Pull Request！

## 许可证

MIT License
