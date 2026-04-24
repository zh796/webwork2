# React 课程管理页面

一个基于 React Hooks 的课程管理页面，支持课程增删改查、搜索筛选、本地存储等功能。

## 功能特性

- ✅ 课程列表展示（卡片式布局）
- ✅ 新增课程（带输入校验）
- ✅ 删除课程
- ✅ 编辑课程（内联编辑）
- ✅ 学习按钮交互
- ✅ 课程搜索功能（防抖）
- ✅ 课程分类筛选
- ✅ 课程数量统计
- ✅ 本地存储持久化 (localStorage)
- ✅ 自动聚焦 (useRef)
- ✅ 列表缓存优化 (useMemo)
- ✅ 回调函数优化 (useCallback)

## 技术栈

- React 18 (CDN)
- React Hooks
  - useState
  - useEffect
  - useRef
  - useMemo
  - useCallback
- 自定义 Hook
  - useDebounce (防抖)
  - useLocalStorage (持久化)
- CSS3 (响应式设计)

## Hooks 使用说明

| Hook | 用途 |
|------|------|
| useState | 管理课程列表、搜索词、筛选分类、编辑状态 |
| useEffect | 页面加载时自动聚焦输入框 |
| useRef | 获取 DOM 引用，实现输入框自动聚焦 |
| useMemo | 缓存过滤后的课程列表 |
| useCallback | 缓存事件处理函数 |
| useDebounce | 自定义 Hook：搜索防抖 |
| useLocalStorage | 自定义 Hook：本地存储 |

## 项目结构

```
react-course-manager/
├── index.html      # 主页面
├── README.md       # 说明文档
└── .gitignore      # Git忽略配置
```

## 实验要求对照

| 实验要求 | 实现情况 |
|---------|---------|
| ✅ React 函数组件 | App, Header, Footer, CourseList, CourseCard 等 |
| ✅ JSX 语法 | 全部使用 JSX |
| ✅ 组件拆分 | 6 个独立组件 |
| ✅ props 传值 | 父子组件数据传递 |
| ✅ state 状态管理 | useState 管理所有状态 |
| ✅ 事件绑定 | onClick, onChange, onSubmit |
| ✅ 列表渲染 | map 渲染课程卡片 |
| ✅ 条件渲染 | 空状态显示、编辑模式切换 |
| ✅ 表单输入 | 受控组件实现 |
| ✅ 基础样式 | CSS 完整样式 |
| ✅ useEffect | 自动聚焦、数据持久化 |
| ✅ useRef | 输入框 DOM 引用 |
| ✅ useMemo | 列表过滤缓存 |
| ✅ useCallback | 事件函数优化 |
| ✅ 自定义 Hook | useDebounce, useLocalStorage |
| ✅ localStorage | 课程数据持久化 |
| ✅ 搜索功能 | 实时搜索+防抖 |
| ✅ 分类筛选 | 前端/后端/其他 |
| ✅ 数量统计 | 顶部统计栏 |
| ✅ 编辑功能 | 内联编辑 |

---

**实验 5 + 实验 7 综合实践项目**
