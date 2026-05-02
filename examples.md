# Code Teacher - Usage Examples

## Example 1: Adding User Authentication (Chinese)

**User:** "指导我怎么给项目加一个用户登录功能"

**Agent Response:**

### Phase 1: Requirement Analysis

**What needs to be done:**
实现用户登录功能，包括登录表单、认证验证、会话管理和路由保护。

**Affected modules/components:**
- 路由模块 - 需要添加登录页面路由和路由守卫
- API 层 - 需要添加登录接口调用
- 状态管理 - 需要存储用户登录状态
- 页面组件 - 需要创建登录页面

**External dependencies:**
- 视项目情况可能需要 jwt-decode（如果用 JWT）
- 如果用 cookie-session 方案则无需新依赖

**Change scale:** Medium adjustment
**Change type:** Feature addition
**Difficulty:** Intermediate - 涉及前后端联动和安全性考虑

---

需要我先看看项目的现有结构来确认具体方案吗？还是你对认证方案有偏好（JWT vs Session）？

---

**User:** "用JWT吧，继续"

### Phase 2: Implementation Approach

**Core idea:**
前端发送登录凭证到后端，后端验证后返回 JWT token，前端存储 token 并在后续请求中携带，同时通过路由守卫保护需要登录的页面。

**General direction:**
1. 先搭建后端登录接口，返回 JWT
2. 再做前端登录页面和状态管理
3. 最后加路由守卫和请求拦截器

**Key design decisions:**
- Token 存储位置：localStorage（简单但需防 XSS）vs cookie（更安全但需防 CSRF）- 建议用 httpOnly cookie
- Token 刷新策略：短期 token + refresh token，还是单长期 token

---

### Phase 3: Files to Modify

| File | Change Type | How I Found It |
|------|-------------|----------------|
| src/api/auth.js | Create | API 层通常按功能模块组织 |
| src/router/index.js | Modify | 追踪路由入口文件 |
| src/store/user.js | Create/Modify | 状态管理按功能模块组织 |
| src/views/Login.vue | Create | 页面组件放在 views 目录 |
| src/utils/request.js | Modify | HTTP 请求拦截器通常在工具层 |

**定位思路：** 从 `src/main.js` 入口开始，追踪 router 和 store 的引入路径，就能找到所有需要修改的文件。

---

### Phase 4: Code Guidance

这个功能涉及前后端交互，核心模式是 **请求拦截器附加 token**，我给你展示这个关键模式：

```javascript
// 请求拦截器核心模式 - 在 src/utils/request.js 中
instance.interceptors.request.use(config => {
  const token = store.state.user.token  // 从状态管理取 token
  if (token) {
    config.headers.Authorization = `Bearer ${token}`  // 附加到请求头
  }
  return config
})
```

这是最核心的一环。其他部分（登录表单、路由守卫）逻辑相对直接，流程如下：

1. Login 页面收集用户名密码 -> 调用 auth API -> 拿到 token -> 存入 store
2. 路由守卫 `beforeEach` 检查 store 中是否有 token -> 无则跳转登录页
3. 响应拦截器检测 401 -> 清除 token -> 跳转登录页

你先从后端接口开始还是从前端页面开始？

---

## Example 2: Debugging a Performance Issue (English)

**User:** "help me understand why my list component is slow"

**Agent Response:**

### Phase 1: Requirement Analysis

**What needs to be done:**
Identify and resolve performance bottlenecks in a list rendering component.

**Affected modules/components:**
- List component - likely the primary bottleneck
- Data fetching layer - may be over-fetching
- Any parent components - may be causing unnecessary re-renders

**External dependencies:**
- None required - React DevTools Profiler is built into dev tools

**Change scale:** Small to medium tweak
**Change type:** Performance optimization
**Difficulty:** Intermediate - requires understanding of React rendering behavior

---

Before we dive in, let me ask: is the slowness on initial load, or when interacting with the list (scrolling, filtering)?

---

**User:** "Scrolling is laggy, especially with images"

### Phase 2: Implementation Approach

**Core idea:**
The likely culprit is rendering too many DOM nodes at once, especially with heavy image elements. The fix is to only render what's visible (virtualization).

**General direction:**
1. First confirm the diagnosis - check how many DOM nodes are being rendered
2. Implement virtualization to only render visible items
3. Add image lazy loading as a secondary optimization

**Key design decisions:**
- Virtualization library: react-virtualized (mature) vs react-window (lightweight, recommended) vs tanstack-virtual (modern)
- Image loading: native loading="lazy" vs Intersection Observer for more control

---

### Phase 3: Files to Modify

| File | Change Type | How I Found It |
|------|-------------|----------------|
| src/components/ProductList.js | Modify | The slow component itself |
| package.json | Modify | Adding virtualization library |

**How I found it:** Searched for the list rendering component by tracing the page component -> finding the list import -> locating the file.

---

### Phase 4: Code Guidance

The core pattern with react-window is:

```jsx
// Core virtualization pattern
import { FixedSizeList } from 'react-window'

<FixedSizeList
  height={600}          // viewport height
  itemCount={items.length}
  itemSize={80}         // each row height
  width="100%"
>
  {({ index, style }) => (
    <div style={style}>  // MUST apply the style prop
      <ItemComponent item={items[index]} />
    </div>
  )}
</FixedSizeList>
```

The key insight: `style` prop is NOT optional - it positions each item. Without it, all items stack on top of each other.

Try implementing this and let me know if you hit any issues with variable-height items!

---

## Example 3: Configuration Change (Chinese)

**User:** "告诉我怎么把项目从 webpack 迁移到 vite"

**Agent Response:**

### Phase 1: Requirement Analysis

**What needs to be done:**
将构建工具从 webpack 切换到 Vite，需要替换配置、调整开发脚本、处理兼容性问题。

**Affected modules/components:**
- 构建配置 - webpack.config.js -> vite.config.js（完全替换）
- package.json - 替换依赖和脚本命令
- 入口文件 - index.html 位置和内容需调整
- 环境变量 - 变量前缀从 WEBPACK_ 改为 VITE_
- 所有使用 process.env 的代码 - 需改为 import.meta.env

**External dependencies:**
- 移除 webpack 相关包（webpack, webpack-cli, loaders, plugins）
- 新增 vite 及需要的插件（@vitejs/plugin-vue 等）

**Change scale:** Large refactor
**Change type:** Configuration + Refactoring
**Difficulty:** Advanced - 涉及构建工具底层差异，需要处理很多边界情况

---

这是一个比较大的改动，建议分步骤来。你想我按什么顺序指导你？还是按我建议的顺序：先搭 Vite 配置 -> 再迁移环境变量 -> 最后处理兼容问题？

---

## Example 4: Simple Bug Fix (English)

**User:** "guide me through fixing this - my form submit isn't sending the data"

**Agent Response:**

### Phase 1: Requirement Analysis

**What needs to be done:**
Form submission is not including the form data in the request.

**Affected modules/components:**
- Form component - where the submit handler is defined
- API call - where the data is sent

**External dependencies:**
- None required

**Change scale:** Small tweak
**Change type:** Bug fix
**Difficulty:** Beginner - likely a data binding or event handling issue

---

Let's debug this step by step. Can you check one thing first: in your submit handler, add a `console.log` with the form data before the API call. Is the data populated at that point?

This will tell us if the bug is in data binding (data is empty) or in the API call (data exists but isn't sent correctly).
