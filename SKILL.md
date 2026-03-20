---
name: fullstack-forge
description: >
  Full-stack project architect and code generator following SOLID principles.
  Use when building new projects, scaffolding modules, adding features, or reviewing architecture.
  Tech stack: Frontend — Vite + React + shadcn/ui + TailwindCSS; Backend — NestJS + SQLite + Prisma;
  Fullstack — pnpm + Turborepo monorepo; AI integration — DeepSeek API.
  Actions: create, build, scaffold, generate, design, plan, add, implement, review, refactor, audit architecture.
  Objects: project, app, feature, module, service, component, API, endpoint, page, form, layout, dashboard, schema, migration.
  Triggers: '搭建项目', '新建项目', '从零开始', '架构设计', '生成代码', '添加模块', 'scaffold project',
  'create fullstack app', 'NestJS', 'Vite React', 'Prisma schema', 'Turborepo', 'monorepo setup',
  'SOLID architecture', 'DeepSeek integration', 'AI feature', 'new backend', 'new frontend'.
argument-hint: "[description] [--frontend-only] [--backend-only] [--fullstack] [--add-module <name>] [--review] [--quick] [--ai]"
license: MIT
---

IRON LAW: NEVER GENERATE CODE BEFORE CONFIRMING SCOPE, TECH STACK SELECTION, AND SOLID COMPLIANCE PLAN. A module with wrong boundaries costs more to fix than to plan correctly upfront.

## Workflow

Copy this checklist and check off items as you complete them:

```
fullstack-forge Progress:

- [ ] Step 0: Parse Arguments ⛔ BLOCKING
- [ ] Step 1: Gather Requirements ⚠️ REQUIRED
  - [ ] 1.1 Understand domain and core entities
  - [ ] 1.2 Identify stack scope (frontend / backend / fullstack / AI)
  - [ ] 1.3 Map features to SOLID module boundaries
- [ ] Step 2: Architecture Design
  - [ ] 2.1 Define module structure
  - [ ] 2.2 Design data model (if backend)
  - [ ] 2.3 Define API contracts (if fullstack)
  - [ ] 2.4 Identify dependency injection points
- [ ] Step 3: Confirm Design ⚠️ REQUIRED — present to user before writing any code
- [ ] Step 4: Scaffold Structure
  - [ ] 4.1 Generate project config files
  - [ ] 4.2 Scaffold directory structure
  - [ ] 4.3 Write base interfaces/types
- [ ] Step 5: Implement Core
  - [ ] 5.1 Backend: Prisma schema → services → controllers (conditional)
  - [ ] 5.2 Frontend: hooks → components → pages (conditional)
  - [ ] 5.3 AI integration (conditional — only if --ai or requested)
- [ ] Step 6: Wire & Validate
  - [ ] 6.1 Connect layers
  - [ ] 6.2 Verify SOLID compliance
  - [ ] 6.3 Pre-delivery checklist
```

## Step 0: Parse Arguments

$ARGUMENTS

| Flag | Behavior |
|------|----------|
| `--frontend-only` | Skip backend steps, load references/frontend.md |
| `--backend-only` | Skip frontend steps, load references/backend.md |
| `--fullstack` | Both stacks + monorepo config, load all references |
| `--add-module <name>` | Add module to existing project — skip init, go to Step 2 |
| `--review` | Architecture review only — no code generation |
| `--quick` | Skip confirmation gates, auto-select sensible defaults |
| `--ai` | Include DeepSeek API integration |

If no flags: infer scope from description. Use AskUserQuestion if ambiguous.

## Step 1: Gather Requirements ⚠️ REQUIRED

Use AskUserQuestion to collect (combine into one call):

- What does this app do? (domain, main user actions)
- Which stack? Frontend / Backend / Fullstack?
- Does it need AI features?
- Starting fresh, or adding to existing project?

If `--quick` is passed, skip questions and use defaults:
- Stack: fullstack (monorepo)
- AI: no
- Database: SQLite via Prisma
- Auth: none (out of scope unless explicitly requested)

## Step 2: Architecture Design

### 2.1 Module Boundary Check

Load references/solid-patterns.md.

For each proposed module, ask:
- Does this module have exactly one reason to change? (SRP)
- Would adding features require modifying this module's core, or extending it? (OCP)
- Are all dependencies injected, not instantiated inline? (DIP)

### 2.2 Stack-Specific Design

**Backend (NestJS + Prisma + SQLite)**
→ Load references/backend.md
Layer order: Prisma schema → Repository interface → Service → Controller → Module

**Frontend (Vite + React + shadcn/ui + TailwindCSS)**
→ Load references/frontend.md
Layer order: Types → API hooks → Atomic components → Page layout

**Fullstack (pnpm + Turborepo)**
→ Load references/monorepo.md
Design: workspace structure, shared packages, build pipeline

**AI Integration (DeepSeek API)**
→ Load references/ai-integration.md
Design: AIService interface → provider implementation → streaming hook

## Step 3: Confirm Design ⚠️ REQUIRED

Present to the user before writing any implementation:

1. **Module map** — each module with a one-sentence responsibility
2. **Prisma schema draft** (if backend involved)
3. **Directory tree** (top 2 levels only)
4. **API surface** — endpoint list with method + path (if backend/fullstack)
5. **SOLID notes** — any tradeoffs or boundary decisions made

Ask:
- Proceed with this design?
- Any modules to add, split, or merge?
- Any naming changes?

⚠️ Do NOT write implementation code before user confirms.

If `--quick`: present summary only, auto-proceed.

## Step 4: Scaffold Structure

Generate in strict order:

1. Config files: `package.json` / `pnpm-workspace.yaml` / `turbo.json` / `tsconfig.json`
2. `.env.example` — every env var documented with description
3. Directory tree with empty placeholder files
4. Shared types package (if fullstack)

Do NOT include business logic at this step — structure only.

## Step 5: Implement Core

Implement layer by layer, not feature by feature.

**Backend order**: Prisma schema → generate client → repository interfaces → service implementations → controllers → module wiring

**Frontend order**: API client types → react-query hooks → atomic components → composed page components

**AI order**: AIService interface → DeepSeek provider → streaming response handler → UI stream consumer

Anti-patterns (never do these):
- Business logic in NestJS controllers (belongs in services)
- Data fetching directly in React components (use hooks)
- Circular module dependencies in NestJS
- Prisma client instantiated multiple times (use global singleton)
- DeepSeek API key hardcoded (always env var `DEEPSEEK_API_KEY`)
- shadcn/ui components modified directly (compose or wrap, never edit source)
- `any` types used to bypass TypeScript (define proper interfaces)

## Step 6: Wire & Validate

### SOLID Compliance Check

Load references/solid-patterns.md and verify each principle:

- **SRP**: Ask — how many reasons could this class change? If >1, split it.
- **OCP**: Ask — does adding a new feature require editing existing code? If yes, refactor to use injection or strategy pattern.
- **LSP**: Ask — can every repository/service implementation be swapped without breaking callers?
- **ISP**: Ask — does any class implement methods it never uses? If yes, split the interface.
- **DIP**: Ask — does any high-level module import a concrete class where an interface should be? Replace with abstraction.

### Pre-Delivery Checklist

#### Correctness
- [ ] All `import` paths resolve (no broken references)
- [ ] Prisma schema has no syntax errors
- [ ] `tsconfig.json` paths match actual directories
- [ ] No hardcoded secrets anywhere in source
- [ ] `.env.example` covers every env var in code

#### SOLID
- [ ] Each service/class has one reason to change
- [ ] Extensions done via composition, not modification
- [ ] All external dependencies injected via constructor
- [ ] No concrete class imported where interface should be used

#### Code Quality
- [ ] No `TODO` or `FIXME` in generated code
- [ ] No `console.log` in production paths
- [ ] shadcn components used as-is or via composition
- [ ] TailwindCSS classes used; no custom CSS for things Tailwind covers

#### Completeness
- [ ] User's original request fully covered
- [ ] All workflow items checked off
- [ ] Summary output delivered

## Output Format

After generation, always deliver this summary:

```
## fullstack-forge Summary

**Stack**: [frontend / backend / fullstack + AI]
**Modules**: [list with one-line responsibility each]
**Files generated**: [N] files

**Run commands**:
[exact install + migrate + dev commands]

**Next steps**:
[3-5 concrete follow-up items not included in this generation]
```
