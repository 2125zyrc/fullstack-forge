# fullstack-forge

A Claude Code skill for scaffolding full-stack projects following SOLID principles.

## What it does

Interactive architecture guide — confirms design before generating code, enforces SOLID boundaries, and generates layer-by-layer implementations.

**Tech stack:**
- Frontend: Vite + React + shadcn/ui + TailwindCSS
- Backend: NestJS + SQLite + Prisma
- Fullstack: pnpm + Turborepo monorepo
- AI: DeepSeek API

## Installation

**Option A — Clone directly into skills directory:**
```bash
git clone https://github.com/2125zyrc/fullstack-forge ~/.claude/skills/fullstack-forge
```

**Option B — Download the packaged `.skill` file:**
Download `fullstack-forge.skill` from Releases, then extract it into `~/.claude/skills/`.

## Usage

```
/fullstack-forge 帮我做一个任务管理应用
/fullstack-forge --frontend-only 做一个用户管理页面
/fullstack-forge --backend-only 设计订单模块
/fullstack-forge --fullstack --ai 带 AI 对话功能的全栈应用
/fullstack-forge --add-module payment
/fullstack-forge --review
```

## Flags

| Flag | Description |
|------|-------------|
| `--frontend-only` | Frontend only (Vite + React + shadcn) |
| `--backend-only` | Backend only (NestJS + Prisma) |
| `--fullstack` | Full monorepo (pnpm + Turborepo) |
| `--add-module <name>` | Add a module to an existing project |
| `--review` | Architecture review, no code generation |
| `--ai` | Include DeepSeek API integration |
| `--quick` | Skip confirmation gates, use defaults |

## License

MIT
