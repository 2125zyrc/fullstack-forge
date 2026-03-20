# Monorepo Reference — pnpm + Turborepo

## Table of Contents
1. [Workspace Structure](#workspace-structure)
2. [pnpm Workspace Config](#pnpm-config)
3. [Turborepo Config](#turbo-config)
4. [Shared Packages](#shared-packages)
5. [TypeScript Path Aliases](#typescript-paths)
6. [Common Scripts](#scripts)

---

## Workspace Structure

```
project-root/
├── apps/
│   ├── api/               # NestJS backend
│   └── web/               # Vite React frontend
├── packages/
│   ├── shared-types/      # Shared TypeScript types + DTOs
│   └── ui/                # (optional) shared UI components
├── pnpm-workspace.yaml
├── turbo.json
├── package.json           # Root — scripts only, no deps
└── .env                   # Shared env (gitignored)
```

---

## pnpm Workspace Config

```yaml
# pnpm-workspace.yaml
packages:
  - 'apps/*'
  - 'packages/*'
```

```json
// package.json (root)
{
  "name": "my-project",
  "private": true,
  "scripts": {
    "dev": "turbo run dev",
    "build": "turbo run build",
    "lint": "turbo run lint",
    "db:migrate": "pnpm --filter api prisma migrate dev",
    "db:generate": "pnpm --filter api prisma generate",
    "db:studio": "pnpm --filter api prisma studio"
  },
  "devDependencies": {
    "turbo": "latest",
    "typescript": "^5.0.0"
  },
  "engines": {
    "node": ">=18",
    "pnpm": ">=8"
  }
}
```

---

## Turborepo Config

```json
// turbo.json
{
  "$schema": "https://turbo.build/schema.json",
  "tasks": {
    "build": {
      "dependsOn": ["^build"],
      "outputs": ["dist/**"]
    },
    "dev": {
      "persistent": true,
      "cache": false
    },
    "lint": {
      "outputs": []
    },
    "typecheck": {
      "dependsOn": ["^build"]
    }
  }
}
```

**Key rules**:
- `^build` means "build dependencies first" — shared packages build before apps
- `dev` is `persistent: true` so it stays running in watch mode
- `cache: false` on `dev` prevents stale dev servers

---

## Shared Packages

### shared-types package

```
packages/shared-types/
├── src/
│   ├── index.ts           # Re-export everything
│   ├── user.types.ts
│   └── api.types.ts
├── package.json
└── tsconfig.json
```

```json
// packages/shared-types/package.json
{
  "name": "@my-project/shared-types",
  "version": "0.0.0",
  "main": "./src/index.ts",
  "types": "./src/index.ts",
  "exports": {
    ".": "./src/index.ts"
  }
}
```

```typescript
// packages/shared-types/src/user.types.ts
export interface User {
  id: string;
  email: string;
  name: string;
  createdAt: string;
}

export interface CreateUserDto {
  email: string;
  name: string;
}
```

### Consuming shared types

```json
// apps/api/package.json
{
  "dependencies": {
    "@my-project/shared-types": "workspace:*"
  }
}

// apps/web/package.json
{
  "dependencies": {
    "@my-project/shared-types": "workspace:*"
  }
}
```

```typescript
// Both apps import the same types
import type { User, CreateUserDto } from '@my-project/shared-types';
```

---

## TypeScript Path Aliases

```json
// tsconfig.base.json (root)
{
  "compilerOptions": {
    "strict": true,
    "moduleResolution": "bundler",
    "paths": {
      "@my-project/shared-types": ["../../packages/shared-types/src/index.ts"]
    }
  }
}
```

```json
// apps/web/tsconfig.json
{
  "extends": "../../tsconfig.base.json",
  "compilerOptions": {
    "paths": {
      "@/*": ["./src/*"]
    }
  }
}
```

---

## Common Scripts

```bash
# Install all workspace dependencies
pnpm install

# Run both dev servers simultaneously
pnpm dev

# Run only the backend
pnpm --filter api dev

# Run only the frontend
pnpm --filter web dev

# Database operations
pnpm db:migrate           # Apply pending migrations
pnpm db:generate          # Regenerate Prisma client after schema change
pnpm db:studio            # Open Prisma Studio GUI

# Add a dependency to a specific app
pnpm --filter web add @tanstack/react-query
pnpm --filter api add @nestjs/config

# Add to shared package
pnpm --filter shared-types add -D typescript
```

---

## Setup Sequence for New Monorepo

```bash
# 1. Initialize workspace
mkdir my-project && cd my-project
pnpm init

# 2. Create pnpm-workspace.yaml (as above)

# 3. Install turbo
pnpm add -Dw turbo

# 4. Create apps and packages directories
mkdir -p apps/api apps/web packages/shared-types

# 5. Scaffold NestJS API
cd apps/api && pnpm dlx @nestjs/cli new . --skip-git --package-manager pnpm

# 6. Scaffold Vite React web
cd ../web && pnpm create vite . --template react-ts

# 7. Install shadcn/ui
pnpm dlx shadcn@latest init

# 8. Initialize Prisma in API
cd ../api && pnpm add prisma @prisma/client
pnpm prisma init --datasource-provider sqlite
```
