# 日程管理工具 · Schedule Manager

一个基于纯前端技术的网页版日程管理工具，零依赖、单文件、即开即用。

---

## 功能特性

- **三视图切换** — 月视图（日历网格）、周视图（7 列时间轴）、日视图（单日详情），自由切换
- **日程管理** — 新建、编辑、删除日程，支持标题、日期、时间范围、分类、颜色、描述
- **分类系统** — 工作 / 个人 / 会议 / 学习 / 生活 / 其他，六种预设分类，每种独立配色
- **数据持久化** — 基于浏览器 Web Storage，刷新或关闭页面后数据不丢失
- **搜索过滤** — 按标题和描述实时搜索，按分类一键筛选
- **迷你日历** — 侧边栏小日历，快速跳转任意日期
- **即将到来** — 自动展示最近 5 条待办日程
- **快捷键** — `Ctrl+N` / `Cmd+N` 快速新建日程
- **响应式设计** — 桌面端侧边栏布局，移动端浮动操作按钮，全平台适配
- **零依赖** — 单个 HTML 文件，不依赖任何框架、CDN 或后端服务

## 技术栈

| 层级 | 技术 |
|------|------|
| 结构 | HTML5 |
| 样式 | CSS3（CSS Variables、Grid、Flexbox） |
| 逻辑 | Vanilla JavaScript（ES6+） |
| 存储 | Web Storage（localStorage） |
| 部署 | 静态文件，任意 HTTP 服务器或直接双击打开 |

## 使用方式

### 在线使用

访问 GitHub Pages 部署地址：

```
https://lrz8023nolan.github.io/Proya_Schedule-Manager/schedule-manager.html
```

### 本地使用

1. 下载 `schedule-manager.html`
2. 双击在浏览器中打开
3. 开始管理你的日程

### 快捷键

| 快捷键 | 功能 |
|--------|------|
| `Ctrl+N` / `Cmd+N` | 新建日程 |
| `Esc` | 关闭弹窗 |

## 项目结构

```
Proya_Schedule-Manager/
├── schedule-manager.html    # 主应用（单文件，包含全部 HTML/CSS/JS）
└── README.md                # 项目说明
```

---

# Schedule Manager

A web-based schedule management tool built with pure frontend technology — zero dependencies, single file, ready to use.

## Features

- **Three View Modes** — Month view (calendar grid), Week view (7-column timeline), Day view (daily detail)
- **Event CRUD** — Create, edit, and delete events with title, date, time range, category, color, and description
- **Category System** — Work / Personal / Meeting / Study / Life / Other, each with customizable colors
- **Data Persistence** — Powered by browser Web Storage; data survives page refresh and browser restart
- **Search & Filter** — Real-time search by title or description; one-click filter by category
- **Mini Calendar** — Sidebar calendar for quick date navigation
- **Upcoming Events** — Auto-displays the next 5 upcoming events
- **Keyboard Shortcuts** — `Ctrl+N` / `Cmd+N` to quickly create a new event
- **Responsive Design** — Sidebar layout on desktop, floating action button on mobile
- **Zero Dependencies** — Single HTML file, no frameworks, no CDNs, no backend required

## Tech Stack

| Layer | Technology |
|-------|------------|
| Structure | HTML5 |
| Styling | CSS3 (CSS Variables, Grid, Flexbox) |
| Logic | Vanilla JavaScript (ES6+) |
| Storage | Web Storage (localStorage) |
| Deployment | Static file — any HTTP server or double-click to open |

## Getting Started

### Online

Visit the GitHub Pages deployment:

```
https://lrz8023nolan.github.io/Proya_Schedule-Manager/schedule-manager.html
```

### Local

1. Download `schedule-manager.html`
2. Double-click to open in your browser
3. Start managing your schedule

### Keyboard Shortcuts

| Shortcut | Action |
|----------|--------|
| `Ctrl+N` / `Cmd+N` | Create new event |
| `Esc` | Close modal |

## Project Structure

```
Proya_Schedule-Manager/
├── schedule-manager.html    # Main application (single file with all HTML/CSS/JS)
└── README.md                # Project documentation
```
