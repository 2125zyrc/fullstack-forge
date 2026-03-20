# Backend Reference — NestJS + Prisma + SQLite

## Table of Contents
1. [Project Structure](#project-structure)
2. [Prisma Schema Conventions](#prisma-schema)
3. [NestJS Module Template](#nestjs-module)
4. [Repository Pattern](#repository-pattern)
5. [DTO Validation](#dto-validation)
6. [Error Handling](#error-handling)
7. [Config & Environment](#config)

---

## Project Structure

```
apps/api/
├── src/
│   ├── app.module.ts
│   ├── main.ts
│   ├── [domain]/          # One folder per domain
│   │   ├── [domain].module.ts
│   │   ├── [domain].controller.ts
│   │   ├── [domain].service.ts
│   │   ├── [domain].repository.ts
│   │   ├── interfaces/
│   │   ├── dto/
│   │   └── entities/
│   ├── prisma/
│   │   └── prisma.service.ts  # Singleton PrismaClient
│   └── common/
│       ├── filters/       # Global exception filters
│       ├── guards/
│       └── interceptors/
├── prisma/
│   ├── schema.prisma
│   └── migrations/
└── test/
```

---

## Prisma Schema Conventions

```prisma
// schema.prisma
generator client {
  provider = "prisma-client-js"
}

datasource db {
  provider = "sqlite"
  url      = env("DATABASE_URL")  // "file:./dev.db"
}

// Standard model fields
model User {
  id        String   @id @default(cuid())
  createdAt DateTime @default(now())
  updatedAt DateTime @updatedAt

  email     String   @unique
  name      String

  // Relations
  posts     Post[]
}
```

**Conventions**:
- `id`: `String @id @default(cuid())` — not auto-increment integers
- Always include `createdAt` and `updatedAt`
- Use `@unique` for natural keys (email, slug)
- Foreign keys: `userId String` + `user User @relation(fields: [userId], references: [id])`

---

## NestJS Module Template

```typescript
// [domain].module.ts
@Module({
  imports: [PrismaModule],
  controllers: [UserController],
  providers: [
    UserService,
    { provide: USER_REPOSITORY, useClass: UserRepository },
  ],
  exports: [UserService],
})
export class UserModule {}

// [domain].controller.ts — routing only
@Controller('users')
export class UserController {
  constructor(private readonly userService: UserService) {}

  @Get(':id')
  findOne(@Param('id') id: string): Promise<UserEntity> {
    return this.userService.findById(id);
  }

  @Post()
  create(@Body() dto: CreateUserDto): Promise<UserEntity> {
    return this.userService.create(dto);
  }
}

// [domain].service.ts — business logic only
@Injectable()
export class UserService {
  constructor(
    @Inject(USER_REPOSITORY)
    private readonly repo: IUserRepository,
  ) {}

  async findById(id: string): Promise<UserEntity> {
    const user = await this.repo.findById(id);
    if (!user) throw new NotFoundException(`User ${id} not found`);
    return user;
  }
}
```

---

## Repository Pattern

```typescript
// interfaces/i-user.repository.ts
export interface IUserRepository {
  findById(id: string): Promise<UserEntity | null>;
  findByEmail(email: string): Promise<UserEntity | null>;
  create(data: CreateUserDto): Promise<UserEntity>;
  update(id: string, data: UpdateUserDto): Promise<UserEntity>;
  delete(id: string): Promise<void>;
}

// user.repository.ts — Prisma implementation
@Injectable()
export class UserRepository implements IUserRepository {
  constructor(private readonly prisma: PrismaService) {}

  async findById(id: string): Promise<UserEntity | null> {
    return this.prisma.user.findUnique({ where: { id } });
  }

  async create(data: CreateUserDto): Promise<UserEntity> {
    return this.prisma.user.create({ data });
  }
}

// prisma/prisma.service.ts — singleton
@Injectable()
export class PrismaService extends PrismaClient implements OnModuleInit {
  async onModuleInit() { await this.$connect(); }
}
```

---

## DTO Validation

```typescript
// Using class-validator
import { IsEmail, IsString, MinLength } from 'class-validator';

export class CreateUserDto {
  @IsEmail()
  email: string;

  @IsString()
  @MinLength(2)
  name: string;
}

// main.ts — enable global validation pipe
app.useGlobalPipes(new ValidationPipe({ whitelist: true, forbidNonWhitelisted: true }));
```

---

## Error Handling

```typescript
// Use NestJS built-in HTTP exceptions
throw new NotFoundException(`Resource ${id} not found`);
throw new ConflictException('Email already registered');
throw new BadRequestException('Invalid input');
throw new UnauthorizedException('Invalid credentials');

// Global exception filter for unexpected errors
@Catch()
export class AllExceptionsFilter implements ExceptionFilter {
  catch(exception: unknown, host: ArgumentsHost) {
    // Log + return structured error response
  }
}
```

Do NOT: use try-catch in services for expected business errors — throw instead.

---

## Config & Environment

```typescript
// config/app.config.ts
export default registerAs('app', () => ({
  port: parseInt(process.env.PORT ?? '3000', 10),
  nodeEnv: process.env.NODE_ENV ?? 'development',
}));

// config/deepseek.config.ts (if AI enabled)
export default registerAs('deepseek', () => ({
  apiKey: process.env.DEEPSEEK_API_KEY,
  baseUrl: process.env.DEEPSEEK_BASE_URL ?? 'https://api.deepseek.com',
  model: process.env.DEEPSEEK_MODEL ?? 'deepseek-chat',
}));
```

```
# .env.example
DATABASE_URL="file:./dev.db"
PORT=3000
NODE_ENV=development
DEEPSEEK_API_KEY=sk-...        # Required for AI features
DEEPSEEK_MODEL=deepseek-chat   # Optional, default: deepseek-chat
```
