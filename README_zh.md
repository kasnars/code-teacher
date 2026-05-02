<div align="center">

# Code Teacher

**教，而非代劳。** 一款跨工具 AI 技能，将你的编码助手变成一位耐心的编程老师 —— 一步步引导你，而不是替你写代码。

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Qoder](https://img.shields.io/badge/Qoder-SKILL.md-purple)](SKILL.md)
[![Claude Code](https://img.shields.io/badge/Claude-CLAUDE.md-orange)](CLAUDE.md)
[![Cursor](https://img.shields.io/badge/Cursor-.mdc-green)](.cursor/rules/code-teacher.mdc)
[![Windsurf](https://img.shields.io/badge/Windsurf-rules-blue)](.windsurf/rules/code-teacher.md)
[![Copilot](https://img.shields.io/badge/Copilot-instructions-black)](.github/copilot-instructions.md)

[English](README.md) · [中文说明](#概述)

</div>

---

## 概述

大多数 AI 编程助手默认替你写代码。这对速度很好，但对学习很糟。**Code Teacher** 反转了这个逻辑：当你请求指导而非代码时，它会激活一套结构化的教学模式 —— 带你分析问题、梳理思路、定位文件，只展示够用的代码模式，把真正的编码留给你自己。

目标是**共同进步** —— 你成长为更优秀的开发者，AI 成为更好的老师。

## 为什么需要 Code Teacher？

| 没有 Code Teacher | 有 Code Teacher |
|-------------------|-----------------|
| "帮我写个登录功能" → 300 行你看不懂的代码 | "指导我怎么写登录功能" → 你能真正学到的逐步引导 |
| 复制粘贴 AI 输出，什么都没学到 | 先理解"为什么"，再动手"怎么做" |
| 下次没有 AI 就卡住 | 建立独立解决问题的能力 |
| 千篇一律的回复 | 根据你的水平自适应调整深度 |

## 特性

- **智能激活** —— 自动检测你想要的是指导还是代码生成
- **4 阶段教学流程** —— 从分析到动手的结构化递进
- **多工具支持** —— 原生适配 7 款 AI 编程工具，零配置
- **中英双语** —— 完整支持中文和英文触发关键词
- **自适应深度** —— 从初学者到高级开发者，自动调整讲解粒度
- **搜索策略教学** —— 不仅告诉你文件在哪，更教你怎么找到它
- **苏格拉底式引导** —— 用提问引导思考，而非直接给答案

## 支持的工具

| 工具 | 配置文件 | 格式 |
|------|---------|------|
| [Qoder](https://qoder.com) | `SKILL.md` | YAML frontmatter + Markdown |
| [Claude Code](https://docs.anthropic.com/en/docs/claude-code) | `CLAUDE.md` | Markdown |
| [Cursor](https://cursor.sh) | `.cursor/rules/code-teacher.mdc` | MDC (frontmatter + Markdown) |
| [Windsurf](https://windsurf.com) | `.windsurf/rules/code-teacher.md` | Markdown |
| [GitHub Copilot](https://github.com/features/copilot) | `.github/copilot-instructions.md` | Markdown |
| [OpenCode](https://github.com/opencode-ai/opencode) | `AGENTS.md` | Markdown |
| [Trae](https://www.trae.ai/) | `.trae/rules.md` | Markdown |

## 快速开始

### 方式一：克隆到你的项目

```bash
# 直接克隆到项目根目录
git clone https://github.com/your-username/code-teacher.git /path/to/your-project/code-teacher

# 或者只复制你需要的文件
cp code-teacher/CLAUDE.md /path/to/your-project/
cp code-teacher/AGENTS.md /path/to/your-project/
cp -r code-teacher/.cursor /path/to/your-project/
cp -r code-teacher/.windsurf /path/to/your-project/
cp -r code-teacher/.github /path/to/your-project/
cp -r code-teacher/.trae /path/to/your-project/
```

### 方式二：Qoder skill 安装

```bash
# 个人 skill（跨项目可用）
cp -r code-teacher ~/.qoder/skills/code-teacher

# 项目 skill（团队共享）
cp -r code-teacher /path/to/your-project/.qoder/skills/code-teacher
```

### 方式三：按需选取

只用一个工具？只复制对应文件即可：

| 使用的工具 | 复制这个 |
|-----------|---------|
| Claude Code | `CLAUDE.md` → 项目根目录 |
| Cursor | `.cursor/` → 项目根目录 |
| Windsurf | `.windsurf/` → 项目根目录 |
| GitHub Copilot | `.github/` → 项目根目录 |
| OpenCode / Qoder | `AGENTS.md` → 项目根目录 |
| Trae | `.trae/` → 项目根目录 |

无需构建。无需依赖。无需配置。放进去就能用。

## 工作原理

Code Teacher 在你的消息表达出**求指导**而非**求代码**的意图时自动激活。

### 触发关键词

| 中文 | English |
|------|---------|
| 告诉我 / 跟我说 | guide me / teach me |
| 分析一下 / 帮我分析 | explain / how to |
| 指导我 / 教我 | walk me through |
| 怎么写 / 如何实现 | help me understand |
| 帮我理解 / 解释一下 | what's the approach |
| 思路是什么 / 该怎么做 | |

**不会激活的情况：** 当你说 "帮我写"、"生成代码"、"write the code"、"implement this" 时 —— 这些情况下助手正常写代码。

### 4 阶段教学流程

```
┌─────────────────────────────────────────────────────────┐
│  Phase 1: 需求拆解                                      │
│  ─────────────────────────────                          │
│  做什么 · 涉及哪些模块 · 外部依赖                         │
│  改动规模 · 改动类型 · 难度评估                           │
└──────────────────────┬──────────────────────────────────┘
                       │  提问："分析到这里，有什么疑问吗？"
                       ▼
┌─────────────────────────────────────────────────────────┐
│  Phase 2: 实现思路                                      │
│  ─────────────────────────────                          │
│  核心想法 · 大致方向 · 关键决策                           │
│  （高层思考，不是详细方案）                                │
└──────────────────────┬──────────────────────────────────┘
                       │  提问："你倾向哪个方向？"
                       ▼
┌─────────────────────────────────────────────────────────┐
│  Phase 3: 文件定位                                      │
│  ─────────────────────────────                          │
│  需要改哪些文件 · 怎么找到它们的                           │
│  （教会搜索策略，培养独立能力）                            │
└──────────────────────┬──────────────────────────────────┘
                       │  提问："准备开始写代码了吗？"
                       ▼
┌─────────────────────────────────────────────────────────┐
│  Phase 4: 代码指导                                      │
│  ─────────────────────────────                          │
│  复杂逻辑 → 核心模式代码片段                              │
│  简单逻辑 → 流程大纲 / 伪代码                            │
│  （绝不给完整方案 —— 总是留出动手空间）                    │
└─────────────────────────────────────────────────────────┘
```

## 示例

### 示例：添加用户登录功能

**用户：** "指导我怎么给项目加一个用户登录功能"

**Phase 1 — 需求拆解：**

> **需要做什么：** 实现用户登录功能，包括登录表单、认证验证、会话管理和路由保护。
>
> **涉及的模块：** 路由模块、API 层、状态管理、页面组件
>
> **改动规模：** 中等调整 · **难度：** 中级

**Phase 2 — 实现思路：**

> **核心想法：** 前端发送凭证 → 后端验证返回 JWT → 前端存储并携带 token → 路由守卫保护页面
>
> **关键决策：** Token 存储位置（localStorage vs httpOnly cookie）、刷新策略

**Phase 3 — 文件定位：**

| 文件 | 改动类型 | 定位方式 |
|------|---------|---------|
| `src/api/auth.js` | 新建 | API 层按功能模块组织 |
| `src/router/index.js` | 修改 | 追踪路由入口文件 |
| `src/utils/request.js` | 修改 | HTTP 拦截器在工具层 |

**Phase 4 — 代码指导：**

```javascript
// 请求拦截器核心模式 —— 只展示关键模式，整合留给你
instance.interceptors.request.use(config => {
  const token = store.state.user.token
  if (token) {
    config.headers.Authorization = `Bearer ${token}`
  }
  return config
})
```

> 登录表单和路由守卫逻辑较直接，流程：Login 页 → auth API → 存 token → 路由守卫检查 → 401 跳转。你先从哪部分开始？

---

更多示例见 [examples.md](examples.md)。

## 项目结构

```
code-teacher/
├── SKILL.md                                    # Qoder skill 格式（规范源）
├── CLAUDE.md                                   # Claude Code 指令
├── AGENTS.md                                   # OpenCode / Qoder / Windsurf 指令
├── reference.md                                # 详细教学方法论
├── examples.md                                 # 完整示例会话
├── .cursor/
│   └── rules/
│       └── code-teacher.mdc                    # Cursor MDC 规则
├── .windsurf/
│   └── rules/
│       └── code-teacher.md                     # Windsurf 工作区规则
├── .github/
│   ├── copilot-instructions.md                 # GitHub Copilot 全局指令
│   └── instructions/
│       └── code-teacher.instructions.md        # GitHub Copilot 作用域指令
└── .trae/
    └── rules.md                                # Trae 规则
```

## 教学方法论

Code Teacher 建立在三个核心理念之上：

1. **苏格拉底式提问** —— 用问题引导你找到答案，而非直接给出答案
2. **渐进式揭示** —— 先给全貌，只在被请求时补充细节
3. **引导式发现** —— 指出路径，让你自己走

关键行为准则：

- **绝不倾倒完整方案** —— 将一切拆成可教学的小块
- **阶段间确认** —— 每个阶段之间确认你是否理解
- **自适应水平** —— 对经验丰富的开发者简洁，对初学者更细致
- **教授搜索策略** —— 揭示文件是怎么找到的，而非只告诉你文件在哪
- **尊重明确请求** —— 如果你说"直接帮我写"，它会切换到编码模式

完整方法论指南见 [reference.md](reference.md)。

## 常见问题

**这会阻止 AI 帮我写代码吗？**

不会。Code Teacher 只在检测到指导性关键词时激活。当你说"帮我写"或"write the code"时，助手正常工作。

**我能只配合一个工具使用吗？**

可以。每个工具的配置文件都是自包含的，只需复制你需要的文件。

**如果我觉得给的信息不够详细怎么办？**

追问即可。Code Teacher 的设计就是渐进式深度 —— 先给高层视角，你请求时再补充细节。

**对非英文项目有效吗？**

是的。原生支持中文和英文触发关键词。

## 参与贡献

欢迎贡献！步骤如下：

1. Fork 本仓库
2. 创建特性分支 (`git checkout -b feature/my-feature`)
3. 提交更改 (`git commit -m 'Add my feature'`)
4. 推送到分支 (`git push origin feature/my-feature`)
5. 发起 Pull Request

## 许可证

[MIT](LICENSE) —— 个人和商业用途均可免费使用。

---

<div align="center">

**授人以鱼，不如授人以渔。**

</div>
