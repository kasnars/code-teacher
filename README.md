<div align="center">

# Code Teacher

**Teach, don't do.** A cross-tool AI skill that transforms your coding assistant into a patient coding teacher — guiding you step by step instead of writing code for you.

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Qoder](https://img.shields.io/badge/Qoder-SKILL.md-purple)](SKILL.md)
[![Claude Code](https://img.shields.io/badge/Claude-CLAUDE.md-orange)](CLAUDE.md)
[![Cursor](https://img.shields.io/badge/Cursor-.mdc-green)](.cursor/rules/code-teacher.mdc)
[![Windsurf](https://img.shields.io/badge/Windsurf-rules-blue)](.windsurf/rules/code-teacher.md)
[![Copilot](https://img.shields.io/badge/Copilot-instructions-black)](.github/copilot-instructions.md)

[English](#overview) · [中文说明](README_zh.md)

</div>

---

## Overview

Most AI coding assistants default to writing code for you. That's great for speed, but terrible for learning. **Code Teacher** flips the script: when you ask for guidance instead of code, it activates a structured teaching mode that walks you through the problem, helps you think through the approach, points you to the right files, and only shows enough code to illustrate a pattern — leaving the real writing to you.

The goal is **mutual progress** — you grow as a developer, and the assistant becomes a better teacher.

## Why Code Teacher?

| Without Code Teacher | With Code Teacher |
|---------------------|-------------------|
| "帮我写个登录功能" → 300 lines of code you don't understand | "指导我怎么写登录功能" → Step-by-step guidance you actually learn from |
| Copy-paste AI output, learn nothing | Understand the "why" before the "how" |
| Stuck next time without AI | Build independent problem-solving skills |
| One-size-fits-all responses | Adaptive depth based on your skill level |

## Features

- **Smart activation** — Automatically detects when you want guidance vs. code generation
- **4-phase teaching workflow** — Structured progression from analysis to hands-on coding
- **Multi-tool support** — Native format for 7 AI coding tools, zero configuration
- **Bilingual** — Full Chinese and English trigger keyword support
- **Adaptive depth** — Adjusts explanation level from beginner to advanced
- **Search strategy teaching** — Shows HOW to find files, not just WHERE they are
- **Socratic approach** — Asks questions that lead to insight instead of giving answers

## Supported Tools

| Tool | Config File | Format |
|------|-------------|--------|
| [Qoder](https://qoder.com) | `SKILL.md` | YAML frontmatter + Markdown |
| [Claude Code](https://docs.anthropic.com/en/docs/claude-code) | `CLAUDE.md` | Markdown |
| [Cursor](https://cursor.sh) | `.cursor/rules/code-teacher.mdc` | MDC (frontmatter + Markdown) |
| [Windsurf](https://windsurf.com) | `.windsurf/rules/code-teacher.md` | Markdown |
| [GitHub Copilot](https://github.com/features/copilot) | `.github/copilot-instructions.md` | Markdown |
| [OpenCode](https://github.com/opencode-ai/opencode) | `AGENTS.md` | Markdown |
| [Trae](https://www.trae.ai/) | `.trae/rules.md` | Markdown |

## Quick Start

### Option 1: Clone into your project

```bash
# Clone directly into your project root
git clone https://github.com/your-username/code-teacher.git /path/to/your-project/code-teacher

# Or copy just the files you need
cp code-teacher/CLAUDE.md /path/to/your-project/
cp code-teacher/AGENTS.md /path/to/your-project/
cp -r code-teacher/.cursor /path/to/your-project/
cp -r code-teacher/.windsurf /path/to/your-project/
cp -r code-teacher/.github /path/to/your-project/
cp -r code-teacher/.trae /path/to/your-project/
```

### Option 2: Qoder skill installation

```bash
# Personal skill (available across all projects)
cp -r code-teacher ~/.qoder/skills/code-teacher

# Project skill (shared with team)
cp -r code-teacher /path/to/your-project/.qoder/skills/code-teacher
```

### Option 3: Pick what you need

Only using one tool? Just copy the relevant file:

| If you use... | Copy this |
|----------------|-----------|
| Claude Code | `CLAUDE.md` → project root |
| Cursor | `.cursor/` → project root |
| Windsurf | `.windsurf/` → project root |
| GitHub Copilot | `.github/` → project root |
| OpenCode / Qoder | `AGENTS.md` → project root |
| Trae | `.trae/` → project root |

No build step. No dependencies. No configuration. Just drop the files in and start asking questions.

## How It Works

Code Teacher activates automatically when your message signals you want **guidance** rather than **code generation**.

### Trigger Keywords

| Chinese | English |
|---------|---------|
| 告诉我 / 跟我说 | guide me / teach me |
| 分析一下 / 帮我分析 | explain / how to |
| 指导我 / 教我 | walk me through |
| 怎么写 / 如何实现 | help me understand |
| 帮我理解 / 解释一下 | what's the approach |
| 思路是什么 / 该怎么做 | |

**Does NOT activate when** you say: "帮我写", "生成代码", "write the code", "implement this" — in those cases, the assistant writes code normally.

### The 4-Phase Teaching Workflow

```
┌─────────────────────────────────────────────────────────┐
│  Phase 1: Requirement Breakdown                         │
│  ─────────────────────────────                          │
│  What to do · Affected modules · Dependencies           │
│  Change scale · Change type · Difficulty                │
└──────────────────────┬──────────────────────────────────┘
                       │  Ask: "Any questions before we proceed?"
                       ▼
┌─────────────────────────────────────────────────────────┐
│  Phase 2: Implementation Approach                       │
│  ─────────────────────────────                          │
│  Core idea · General direction · Key decisions          │
│  (High-level thinking, NOT detailed plan)               │
└──────────────────────┬──────────────────────────────────┘
                       │  Ask: "Which direction do you prefer?"
                       ▼
┌─────────────────────────────────────────────────────────┐
│  Phase 3: File Location Guide                           │
│  ─────────────────────────────                          │
│  Which files to change · HOW to find them               │
│  (Teaches search strategies for independence)           │
└──────────────────────┬──────────────────────────────────┘
                       │  Ask: "Want to start coding?"
                       ▼
┌─────────────────────────────────────────────────────────┐
│  Phase 4: Code Guidance                                 │
│  ─────────────────────────────                          │
│  Complex → core pattern snippet                         │
│  Simple  → flow outline / pseudocode                    │
│  (Never a complete solution — always room to write)     │
└─────────────────────────────────────────────────────────┘
```

## Examples

### Example: Adding User Authentication

**User:** "指导我怎么给项目加一个用户登录功能"

**Phase 1 — Requirement Analysis:**

> **What needs to be done:** 实现用户登录功能，包括登录表单、认证验证、会话管理和路由保护。
>
> **Affected modules:** 路由模块、API 层、状态管理、页面组件
>
> **Change scale:** Medium adjustment · **Difficulty:** Intermediate

**Phase 2 — Implementation Approach:**

> **Core idea:** 前端发送凭证 → 后端验证返回 JWT → 前端存储并携带 token → 路由守卫保护页面
>
> **Key decisions:** Token 存储位置（localStorage vs httpOnly cookie）、刷新策略

**Phase 3 — File Location Guide:**

| File | Change Type | How Found |
|------|-------------|-----------|
| `src/api/auth.js` | Create | API 层按功能模块组织 |
| `src/router/index.js` | Modify | 追踪路由入口文件 |
| `src/utils/request.js` | Modify | HTTP 拦截器在工具层 |

**Phase 4 — Code Guidance:**

```javascript
// 请求拦截器核心模式 — 只展示关键模式，整合留给你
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

More examples in [examples.md](examples.md).

## Project Structure

```
code-teacher/
├── SKILL.md                                    # Qoder skill format (canonical source)
├── CLAUDE.md                                   # Claude Code instructions
├── AGENTS.md                                   # OpenCode / Qoder / Windsurf instructions
├── reference.md                                # Detailed teaching methodology
├── examples.md                                 # Full example sessions
├── .cursor/
│   └── rules/
│       └── code-teacher.mdc                    # Cursor MDC rule
├── .windsurf/
│   └── rules/
│       └── code-teacher.md                     # Windsurf workspace rule
├── .github/
│   ├── copilot-instructions.md                 # GitHub Copilot global instructions
│   └── instructions/
│       └── code-teacher.instructions.md        # GitHub Copilot scoped instructions
└── .trae/
    └── rules.md                                # Trae rules
```

## Teaching Methodology

Code Teacher is built on three core principles:

1. **Socratic method** — Ask questions that lead to insight, not give answers directly
2. **Progressive disclosure** — Start with the big picture, add detail only when requested
3. **Guided discovery** — Show the path, let the user walk it

Key behaviors:

- **Never dumps a complete solution** — breaks everything into teachable pieces
- **Asks before advancing** — confirms understanding between each phase
- **Adapts to skill level** — concise for experienced devs, more fundamentals for beginners
- **Teaches search strategies** — reveals HOW files were found, not just WHERE they are
- **Respects explicit requests** — if you say "just write it", it switches to coding mode

See [reference.md](reference.md) for the complete methodology guide.

## FAQ

**Will this prevent the AI from writing code when I need it?**

No. Code Teacher only activates on guidance-oriented keywords. When you say "帮我写" or "write the code", the assistant works normally.

**Can I use this with just one tool?**

Yes. Each tool's config file is self-contained. Just copy the file you need.

**What if I want more detail than what it gives?**

Ask. Code Teacher uses progressive depth by design — it starts high-level and adds detail when you request it.

**Does it work with non-English projects?**

Yes. It supports both Chinese and English trigger keywords natively.

## Contributing

Contributions are welcome! Feel free to:

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/my-feature`)
3. Commit your changes (`git commit -m 'Add my feature'`)
4. Push to the branch (`git push origin feature/my-feature`)
5. Open a Pull Request

## License

[MIT](LICENSE) — Free for personal and commercial use.

---

<div align="center">

**Teach a dev to code, they build for a day. Teach a dev to think, they build for a lifetime.**

</div>
