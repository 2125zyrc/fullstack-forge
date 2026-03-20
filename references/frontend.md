# Frontend Reference — Vite + React + shadcn/ui + TailwindCSS

## Table of Contents
1. [Project Structure](#project-structure)
2. [Vite + TypeScript Config](#vite-config)
3. [shadcn/ui Usage Rules](#shadcn-rules)
4. [TailwindCSS Conventions](#tailwind-conventions)
5. [React Query Data Hooks](#react-query)
6. [Form Pattern (react-hook-form)](#forms)
7. [Component Composition Patterns](#components)

---

## Project Structure

```
apps/web/
├── src/
│   ├── main.tsx
│   ├── App.tsx
│   ├── lib/
│   │   ├── api.ts         # API client (fetch wrapper)
│   │   └── query-client.ts
│   ├── hooks/             # Data fetching hooks
│   │   └── use-[domain].ts
│   ├── components/
│   │   └── ui/            # shadcn components (DO NOT EDIT)
│   ├── features/
│   │   └── [domain]/      # Feature-scoped components
│   │       ├── [domain]-list.tsx
│   │       ├── [domain]-form.tsx
│   │       └── [domain]-detail.tsx
│   ├── pages/             # Route-level components
│   │   └── [domain]-page.tsx
│   └── types/             # Shared TypeScript types
│       └── [domain].ts
├── index.html
├── vite.config.ts
└── tailwind.config.ts
```

---

## Vite + TypeScript Config

```typescript
// vite.config.ts
import { defineConfig } from 'vite';
import react from '@vitejs/plugin-react';
import path from 'path';

export default defineConfig({
  plugins: [react()],
  resolve: {
    alias: { '@': path.resolve(__dirname, './src') },
  },
  server: {
    proxy: {
      '/api': { target: 'http://localhost:3000', changeOrigin: true },
    },
  },
});
```

```json
// tsconfig.json paths
{
  "compilerOptions": {
    "baseUrl": ".",
    "paths": { "@/*": ["./src/*"] }
  }
}
```

---

## shadcn/ui Usage Rules

**NEVER** modify files in `src/components/ui/`. They are shadcn primitives.

**Correct extension patterns**:

```typescript
// Pattern 1: Compose shadcn primitives into domain components
import { Button } from '@/components/ui/button';
import { Loader2 } from 'lucide-react';

export function LoadingButton({ isLoading, children, ...props }) {
  return (
    <Button disabled={isLoading} {...props}>
      {isLoading && <Loader2 className="mr-2 h-4 w-4 animate-spin" />}
      {children}
    </Button>
  );
}

// Pattern 2: Wrap with domain-specific props
export function DeleteButton({ onConfirm }: { onConfirm: () => void }) {
  return (
    <AlertDialog>
      <AlertDialogTrigger asChild>
        <Button variant="destructive">Delete</Button>
      </AlertDialogTrigger>
      <AlertDialogContent>
        <AlertDialogAction onClick={onConfirm}>Confirm Delete</AlertDialogAction>
      </AlertDialogContent>
    </AlertDialog>
  );
}
```

**Install components via CLI** (never copy-paste):
```bash
pnpm dlx shadcn@latest add button card form input table dialog
```

---

## TailwindCSS Conventions

```typescript
// Use cn() utility for conditional classes
import { cn } from '@/lib/utils';

function StatusBadge({ status }: { status: 'active' | 'inactive' }) {
  return (
    <span className={cn(
      'px-2 py-1 rounded-full text-xs font-medium',
      status === 'active' ? 'bg-green-100 text-green-700' : 'bg-gray-100 text-gray-600',
    )}>
      {status}
    </span>
  );
}
```

**Conventions**:
- Spacing: use scale (`p-4`, `gap-6`), not arbitrary values (`p-[17px]`)
- Colors: use semantic names (`text-foreground`, `bg-muted`) from shadcn theme when available
- Responsive: mobile-first (`sm:`, `md:`, `lg:`)
- Do NOT write custom CSS for layout, spacing, or color — use Tailwind

---

## React Query Data Hooks

```typescript
// hooks/use-users.ts
import { useQuery, useMutation, useQueryClient } from '@tanstack/react-query';
import { api } from '@/lib/api';

// Query keys — centralize to avoid typos
export const userKeys = {
  all: ['users'] as const,
  list: () => [...userKeys.all, 'list'] as const,
  detail: (id: string) => [...userKeys.all, 'detail', id] as const,
};

export function useUsers() {
  return useQuery({
    queryKey: userKeys.list(),
    queryFn: () => api.get<User[]>('/users'),
  });
}

export function useUser(id: string) {
  return useQuery({
    queryKey: userKeys.detail(id),
    queryFn: () => api.get<User>(`/users/${id}`),
    enabled: Boolean(id),
  });
}

export function useCreateUser() {
  const queryClient = useQueryClient();
  return useMutation({
    mutationFn: (data: CreateUserDto) => api.post<User>('/users', data),
    onSuccess: () => queryClient.invalidateQueries({ queryKey: userKeys.list() }),
  });
}
```

---

## Form Pattern (react-hook-form)

```typescript
import { useForm } from 'react-hook-form';
import { zodResolver } from '@hookform/resolvers/zod';
import { z } from 'zod';
import { Form, FormField, FormItem, FormLabel, FormControl, FormMessage } from '@/components/ui/form';

const schema = z.object({
  email: z.string().email(),
  name: z.string().min(2),
});
type FormValues = z.infer<typeof schema>;

export function UserForm({ onSubmit }: { onSubmit: (data: FormValues) => void }) {
  const form = useForm<FormValues>({ resolver: zodResolver(schema) });

  return (
    <Form {...form}>
      <form onSubmit={form.handleSubmit(onSubmit)}>
        <FormField control={form.control} name="email" render={({ field }) => (
          <FormItem>
            <FormLabel>Email</FormLabel>
            <FormControl><Input {...field} /></FormControl>
            <FormMessage />
          </FormItem>
        )} />
        <Button type="submit">Submit</Button>
      </form>
    </Form>
  );
}
```

---

## Component Composition Patterns

### Page → Feature → Component hierarchy
```typescript
// pages/users-page.tsx — route-level, composes features
export function UsersPage() {
  return (
    <div className="container py-8">
      <UserList />
    </div>
  );
}

// features/users/user-list.tsx — owns domain state
export function UserList() {
  const { data: users, isLoading } = useUsers();
  const createUser = useCreateUser();

  if (isLoading) return <Skeleton className="h-64" />;

  return (
    <div>
      <UserTable users={users} />
      <UserCreateButton onCreate={createUser.mutate} />
    </div>
  );
}

// components — pure, no data fetching
function UserTable({ users }: { users: User[] }) { ... }
```

### Loading and Error States
```typescript
// Always handle all query states
const { data, isLoading, isError, error } = useUsers();

if (isLoading) return <TableSkeleton />;
if (isError) return <ErrorAlert message={error.message} />;
return <UserTable users={data} />;
```
