# SOLID Patterns Reference

## Table of Contents
1. [SRP — Single Responsibility](#srp)
2. [OCP — Open/Closed](#ocp)
3. [LSP — Liskov Substitution](#lsp)
4. [ISP — Interface Segregation](#isp)
5. [DIP — Dependency Inversion](#dip)
6. [NestJS Module Boundary Patterns](#nestjs-patterns)
7. [React Component Responsibility Patterns](#react-patterns)

---

## SRP — Single Responsibility

**Rule**: A class/service has one reason to change.

**Violation signals**:
- Service method does validation + business logic + persistence
- Component fetches data AND renders AND handles errors
- Controller method has `if (type === 'A') ... else if (type === 'B')` chains

**Correct NestJS pattern**:
```typescript
// BAD: UserService does too much
class UserService {
  async register(dto: RegisterDto) {
    // validates email format
    // checks if email already exists
    // hashes password
    // sends welcome email
    // creates audit log
    // saves to DB
  }
}

// GOOD: split responsibilities
class UserService {
  constructor(
    private readonly userRepo: IUserRepository,
    private readonly authService: IAuthService,
    private readonly emailService: IEmailService,
  ) {}

  async register(dto: RegisterDto): Promise<User> {
    await this.authService.assertEmailAvailable(dto.email);
    const user = await this.userRepo.create(dto);
    await this.emailService.sendWelcome(user);
    return user;
  }
}
```

**Correct React pattern**:
```typescript
// BAD: component does everything
function UserProfile({ userId }) {
  const [user, setUser] = useState(null);
  useEffect(() => { fetch(`/users/${userId}`).then(...) }, []);
  if (!user) return <Spinner />;
  return <div>{user.name}</div>;
}

// GOOD: hook owns data, component owns display
function useUser(userId: string) {
  return useQuery({ queryKey: ['user', userId], queryFn: () => api.getUser(userId) });
}

function UserProfile({ userId }: { userId: string }) {
  const { data: user, isLoading } = useUser(userId);
  if (isLoading) return <Spinner />;
  return <div>{user.name}</div>;
}
```

---

## OCP — Open/Closed

**Rule**: Add features by extension, not by modifying existing code.

**Violation signals**:
- `if (provider === 'openai') ... else if (provider === 'deepseek')` in business logic
- Adding a new payment method requires editing `PaymentService`
- Switch statements that grow with new feature types

**Correct pattern — Strategy via injection**:
```typescript
// Define the abstraction
interface IAIProvider {
  complete(prompt: string): Promise<string>;
  stream(prompt: string): AsyncIterable<string>;
}

// Each provider is independently extensible
@Injectable()
class DeepSeekProvider implements IAIProvider { ... }

@Injectable()
class OpenAIProvider implements IAIProvider { ... }

// High-level service never changes when new providers are added
@Injectable()
class AIService {
  constructor(private readonly provider: IAIProvider) {}
  async complete(prompt: string) { return this.provider.complete(prompt); }
}
```

---

## LSP — Liskov Substitution

**Rule**: Any implementation can replace its interface without callers noticing.

**Violation signals**:
- Implementation throws exceptions the interface doesn't declare
- Implementation silently ignores required method parameters
- Caller checks `instanceof ConcreteClass` to handle a special case

**Correct pattern**:
```typescript
interface IUserRepository {
  findById(id: string): Promise<User | null>;  // null is documented contract
  create(data: CreateUserDto): Promise<User>;
}

// Both implementations honor the same contract
class PrismaUserRepository implements IUserRepository { ... }
class InMemoryUserRepository implements IUserRepository { ... }  // for tests
```

---

## ISP — Interface Segregation

**Rule**: Clients depend only on methods they use.

**Violation signals**:
- Repository interface has `findAll`, `findById`, `create`, `update`, `delete`, `export`, `import`, `audit` — no service uses all of these
- Component receives a 15-field props object but uses 3

**Correct pattern**:
```typescript
// BAD: fat interface
interface IUserRepository {
  findById(id: string): Promise<User>;
  create(data: any): Promise<User>;
  exportToCSV(): Promise<string>;   // only admin uses this
  importFromCSV(file: Buffer): Promise<void>;  // only admin uses this
}

// GOOD: split by consumer
interface IUserReader { findById(id: string): Promise<User>; }
interface IUserWriter { create(data: CreateUserDto): Promise<User>; }
interface IUserBulkOps { exportToCSV(): Promise<string>; importFromCSV(file: Buffer): Promise<void>; }

class PrismaUserRepository implements IUserReader, IUserWriter, IUserBulkOps { ... }
```

---

## DIP — Dependency Inversion

**Rule**: High-level modules depend on abstractions (interfaces), not concrete classes.

**Violation signals**:
- `import { PrismaClient } from '@prisma/client'` inside a service class
- `new EmailService()` inside a controller
- `import { DeepSeek } from 'deepseek'` inside business logic

**Correct NestJS DI pattern**:
```typescript
// Define token for the abstraction
export const USER_REPOSITORY = Symbol('IUserRepository');

// Bind in module
@Module({
  providers: [
    { provide: USER_REPOSITORY, useClass: PrismaUserRepository },
  ],
})
export class UserModule {}

// Inject abstraction, not concrete class
@Injectable()
export class UserService {
  constructor(
    @Inject(USER_REPOSITORY)
    private readonly userRepo: IUserRepository,
  ) {}
}
```

---

## NestJS Module Boundary Patterns

### Standard Module Structure
```
src/
└── [domain]/
    ├── [domain].module.ts       # DI wiring
    ├── [domain].controller.ts   # HTTP routing only
    ├── [domain].service.ts      # Business logic
    ├── [domain].repository.ts   # Data access (implements interface)
    ├── interfaces/
    │   ├── i-[domain].repository.ts
    │   └── i-[domain].service.ts
    ├── dto/
    │   ├── create-[domain].dto.ts
    │   └── update-[domain].dto.ts
    └── entities/
        └── [domain].entity.ts
```

### Cross-Module Dependency Rule
- Modules communicate via exported services only
- Never import a repository from another module
- Use events (EventEmitter2) for side effects across module boundaries

---

## React Component Responsibility Patterns

### Component Hierarchy
```
pages/          # Route-level, composes features
features/       # Domain feature, owns state logic
components/     # Pure UI, no data fetching
hooks/          # Data fetching + business logic
lib/api/        # API client, no React
```

### Hook Responsibilities
- `use[Domain]` — fetches + caches data (react-query)
- `use[Domain]Form` — form state + validation (react-hook-form)
- `use[Domain]Actions` — mutation handlers (react-query mutations)

### Component Responsibilities
- Receives data as props
- Renders UI
- Calls action handlers passed as props
- No direct API calls, no direct store access
