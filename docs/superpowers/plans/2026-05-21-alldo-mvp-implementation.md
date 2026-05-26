# alldo MVP Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** 把 `2026-05-19-alldo-mvp-design.md` 设计的 MVP 完整落地 — 本地环境就绪、前后端跑通、生产部署。

**Architecture:** Monorepo (`backend/` + `frontend/`) — NestJS + TypeORM + PostgreSQL 提供 JWT 鉴权的 Todo REST API;Vue 3 + Pinia + Tailwind 消费 API,localStorage 存 token。最终部署到 Vercel + Railway + Neon。

**Tech Stack:** Node 20+, pnpm, NestJS 10+, TypeORM 0.3+, PostgreSQL 16+, Vue 3, Vite 5+, Pinia 2+, Tailwind CSS 3+, axios。

**关于 TDD / 测试:** 设计文档 §8 明确 MVP 不写自动化测试。下面所有"验证"步骤都用**手动方式** (`curl` / 浏览器),而非 Jest/Vitest。这是有意识的简化;v2 前置条件是补 e2e。

**关于 commit 频率:** 每个 Task 末尾有一个 commit step。**严格按 Task 粒度提交** — 完成一个 Task 才提交,不要中途提交不完整的代码,也不要积攒多个 Task 一起提交。这是后端工程标准实践,练习"小步提交"的肌肉记忆。

---

## Phase 0 — 本地环境准备

### Task 0.1: 安装 PostgreSQL 与 pnpm

**Files:**
- (无代码改动,仅环境)

- [ ] **Step 1: 检查 Node 版本**

Run:
```bash
node --version
```
Expected: `v20.x.x` 或更高。低于 v20 请先升级。

- [ ] **Step 2: 安装 pnpm (如果未装)**

Run:
```bash
pnpm --version
```
如果报错"command not found":
```bash
npm install -g pnpm
```
然后再验证 `pnpm --version`。

- [ ] **Step 3: 安装 PostgreSQL 16**

下载 Windows installer: https://www.postgresql.org/download/windows/
安装时:
- 端口默认 `5432`
- 设置 `postgres` 超级用户密码 — **记住这个密码,稍后会用到**
- 勾选 "Stack Builder" 可以跳过
- 安装后自动启动 Windows 服务

- [ ] **Step 4: 验证 Postgres 跑起来了**

Run (在新开的终端):
```bash
psql --version
```
Expected: `psql (PostgreSQL) 16.x` 或更高。如果 psql 命令找不到,把 `C:\Program Files\PostgreSQL\16\bin` 加到 PATH,然后重开终端。

- [ ] **Step 5: 创建 alldo 数据库与专用用户**

Run:
```bash
psql -U postgres
```
输入 step 3 设的 postgres 密码。在 psql 提示符里:
```sql
CREATE USER alldo_user WITH PASSWORD 'alldo_dev_password';
CREATE DATABASE alldo_dev OWNER alldo_user;
GRANT ALL PRIVILEGES ON DATABASE alldo_dev TO alldo_user;
\q
```

- [ ] **Step 6: 验证用 alldo_user 能登录**

Run:
```bash
psql -U alldo_user -d alldo_dev -h localhost
```
输入 `alldo_dev_password`。能进 `alldo_dev=>` 提示符就 OK。`\q` 退出。

> **不需要 commit** — 这一 Task 没有代码改动。

---

### Task 0.2: 准备 monorepo 根

**Files:**
- Create: `D:\2026\alldo\README.md`

- [ ] **Step 1: 在仓库根写一个最小 README**

Create `D:\2026\alldo\README.md`:

```markdown
# alldo

个人 todo / 笔记应用 — 第一个全栈练手项目。

- **设计文档**: [docs/superpowers/specs/2026-05-19-alldo-mvp-design.md](docs/superpowers/specs/2026-05-19-alldo-mvp-design.md)
- **实施计划**: [docs/superpowers/plans/2026-05-21-alldo-mvp-implementation.md](docs/superpowers/plans/2026-05-21-alldo-mvp-implementation.md)

## 本地启动

需要先安装:Node 20+、pnpm、PostgreSQL 16+。

```bash
# 后端
cd backend
cp .env.example .env   # 然后改 .env 里的 DATABASE_URL / JWT_SECRET
pnpm install
pnpm start:dev

# 前端 (另开终端)
cd frontend
cp .env.example .env
pnpm install
pnpm dev
```
```

- [ ] **Step 2: Commit**

```bash
git add README.md
git commit -m "docs: 添加项目 README"
```

---

## Phase 1 — 后端脚手架

### Task 1.1: 用 NestJS CLI 创建 backend

**Files:**
- Create: `backend/` (整个目录由 CLI 生成)

- [ ] **Step 1: 在仓库根执行 nest new**

Run (在 `D:\2026\alldo` 目录):
```bash
pnpm dlx @nestjs/cli new backend --package-manager pnpm --strict
```
CLI 会问"Which package manager...",选 `pnpm`。等几分钟自动 `pnpm install`。

- [ ] **Step 2: 删掉 CLI 自动生成的 git 仓库**

NestJS CLI 会在 `backend/` 里自动 `git init`,我们用根目录 monorepo,要删掉子目录的 .git:

```bash
rm -rf backend/.git
```

- [ ] **Step 3: 启动验证脚手架**

Run:
```bash
cd backend
pnpm start:dev
```
Expected: 终端打印 `Nest application successfully started` + `Application is running on: http://localhost:3000`。

打开浏览器访问 `http://localhost:3000`,应该看到 `Hello World!`。

Ctrl+C 停掉。

- [ ] **Step 4: 安装 class-validator 和 class-transformer**

`ValidationPipe` 是 NestJS 内置的,但它**运行时**需要 `class-validator` 读 DTO 上的装饰器、`class-transformer` 做类型转换。这两个包 NestJS 脚手架不预装,要手动加:

```bash
pnpm add class-validator class-transformer
```

不装这两个包的话,启动会看到 `[PackageLoader] The "class-validator" package is missing` 的 ERROR,且 DTO 校验静默失效。

- [ ] **Step 5: 配置 main.ts 启用 CORS 和全局 ValidationPipe**

Modify `backend/src/main.ts`:

```typescript
import { NestFactory } from '@nestjs/core';
import { ValidationPipe } from '@nestjs/common';
import { AppModule } from './app.module';

async function bootstrap() {
  const app = await NestFactory.create(AppModule);

  app.useGlobalPipes(
    new ValidationPipe({
      whitelist: true,
      transform: true,
      forbidNonWhitelisted: true,
    }),
  );

  app.enableCors({
    origin: process.env.CORS_ORIGIN ?? 'http://localhost:5173',
    credentials: false,
  });

  await app.listen(process.env.PORT ?? 3000);
}
bootstrap();
```

- [ ] **Step 6: 再启动一次确认没报错**

```bash
pnpm start:dev
```
应再次看到 successfully started,且**无** `class-validator package is missing` 的 ERROR。Ctrl+C 停掉。

- [ ] **Step 7: Commit**

```bash
cd ..
git add backend/
git commit -m "feat(backend): 用 NestJS CLI 初始化后端,启用 CORS 和全局 ValidationPipe"
```

---

### Task 1.2: 配置 TypeORM + 环境变量

**Files:**
- Create: `backend/.env`
- Create: `backend/.env.example`
- Modify: `backend/src/app.module.ts`
- Install deps

- [ ] **Step 1: 安装 TypeORM 与 Postgres 驱动**

Run (在 `backend/`):
```bash
pnpm add @nestjs/typeorm typeorm pg
pnpm add @nestjs/config
```

- [ ] **Step 2: 写 `.env`** (本地凭据,**不进 git**,已被根 .gitignore 排除)

Create `backend/.env`:
```
DATABASE_URL=postgres://alldo_user:alldo_dev_password@localhost:5432/alldo_dev
JWT_SECRET=replace_me_with_a_long_random_string_for_dev
JWT_EXPIRES_IN=7d
PORT=3000
CORS_ORIGIN=http://localhost:5173
NODE_ENV=development
```

- [ ] **Step 3: 写 `.env.example`** (**进 git**,作为新机器/合作者的模板)

Create `backend/.env.example`:
```
DATABASE_URL=postgres://USER:PASSWORD@localhost:5432/alldo_dev
JWT_SECRET=generate_with_openssl_rand_hex_32
JWT_EXPIRES_IN=7d
PORT=3000
CORS_ORIGIN=http://localhost:5173
NODE_ENV=development
```

- [ ] **Step 4: 改 app.module.ts 加载 ConfigModule 和 TypeOrmModule**

Modify `backend/src/app.module.ts` — 整个文件改为:

```typescript
import { Module } from '@nestjs/common';
import { ConfigModule, ConfigService } from '@nestjs/config';
import { TypeOrmModule } from '@nestjs/typeorm';

@Module({
  imports: [
    ConfigModule.forRoot({ isGlobal: true }),
    TypeOrmModule.forRootAsync({
      inject: [ConfigService],
      useFactory: (config: ConfigService) => ({
        type: 'postgres',
        url: config.get<string>('DATABASE_URL'),
        autoLoadEntities: true,
        synchronize: config.get<string>('NODE_ENV') !== 'production',
      }),
    }),
  ],
})
export class AppModule {}
```

> 注:`synchronize: true` 仅本地。生产环境 `NODE_ENV=production`,自动切到 `false`。

- [ ] **Step 5: 启动验证能连上 Postgres**

```bash
pnpm start:dev
```
Expected: 不报数据库错。看到 `Nest application successfully started`。

如果报 `password authentication failed` → 回 Task 0.1 检查密码;
如果报 `database "alldo_dev" does not exist` → 回 Task 0.1 检查数据库是否建好。

Ctrl+C 停掉。

- [ ] **Step 6: Commit**

```bash
cd ..
git add backend/.env.example backend/package.json backend/pnpm-lock.yaml backend/src/app.module.ts
git commit -m "feat(backend): 集成 TypeORM 与 ConfigModule,本地连 Postgres"
```

> 注意:**不要 add `backend/.env`** — 它包含密码。

---

### Task 1.3: 定义 User entity 与 Todo entity

**Files:**
- Create: `backend/src/users/user.entity.ts`
- Create: `backend/src/users/users.module.ts`
- Create: `backend/src/users/users.service.ts`
- Create: `backend/src/todos/todo.entity.ts`
- Modify: `backend/src/app.module.ts`

- [ ] **Step 1: 创建 User entity**

Create `backend/src/users/user.entity.ts`:

```typescript
import {
  Entity,
  PrimaryGeneratedColumn,
  Column,
  CreateDateColumn,
  OneToMany,
} from 'typeorm';
import { Todo } from '../todos/todo.entity';

@Entity('users')
export class User {
  @PrimaryGeneratedColumn('uuid')
  id: string;

  @Column({ unique: true })
  email: string;

  @Column({ name: 'password_hash' })
  passwordHash: string;

  @CreateDateColumn({ name: 'created_at' })
  createdAt: Date;

  @OneToMany(() => Todo, (todo) => todo.user)
  todos: Todo[];
}
```

- [ ] **Step 2: 创建 Todo entity**

Create `backend/src/todos/todo.entity.ts`:

```typescript
import {
  Entity,
  PrimaryGeneratedColumn,
  Column,
  CreateDateColumn,
  ManyToOne,
  JoinColumn,
} from 'typeorm';
import { User } from '../users/user.entity';

export type TodoStatus = 'pending' | 'done';

@Entity('todos')
export class Todo {
  @PrimaryGeneratedColumn('uuid')
  id: string;

  @Column({ length: 200 })
  title: string;

  @Column({ type: 'text', nullable: true })
  description: string | null;

  @Column({ default: 'pending' })
  status: TodoStatus;

  @CreateDateColumn({ name: 'created_at' })
  createdAt: Date;

  @ManyToOne(() => User, (user) => user.todos, { onDelete: 'CASCADE' })
  @JoinColumn({ name: 'user_id' })
  user: User;
}
```

- [ ] **Step 3: 创建 UsersService 和 UsersModule (只放查询,登录注册逻辑在 AuthService 里)**

Create `backend/src/users/users.service.ts`:

```typescript
import { Injectable } from '@nestjs/common';
import { InjectRepository } from '@nestjs/typeorm';
import { Repository } from 'typeorm';
import { User } from './user.entity';

@Injectable()
export class UsersService {
  constructor(
    @InjectRepository(User) private readonly repo: Repository<User>,
  ) {}

  findByEmail(email: string): Promise<User | null> {
    return this.repo.findOne({ where: { email } });
  }

  findById(id: string): Promise<User | null> {
    return this.repo.findOne({ where: { id } });
  }

  create(data: { email: string; passwordHash: string }): Promise<User> {
    const user = this.repo.create(data);
    return this.repo.save(user);
  }
}
```

Create `backend/src/users/users.module.ts`:

```typescript
import { Module } from '@nestjs/common';
import { TypeOrmModule } from '@nestjs/typeorm';
import { User } from './user.entity';
import { UsersService } from './users.service';

@Module({
  imports: [TypeOrmModule.forFeature([User])],
  providers: [UsersService],
  exports: [UsersService],
})
export class UsersModule {}
```

- [ ] **Step 4: 注册 UsersModule 到 AppModule**

Modify `backend/src/app.module.ts` — 在 `imports` 数组里加 `UsersModule`:

```typescript
import { Module } from '@nestjs/common';
import { ConfigModule, ConfigService } from '@nestjs/config';
import { TypeOrmModule } from '@nestjs/typeorm';
import { UsersModule } from './users/users.module';

@Module({
  imports: [
    ConfigModule.forRoot({ isGlobal: true }),
    TypeOrmModule.forRootAsync({
      inject: [ConfigService],
      useFactory: (config: ConfigService) => ({
        type: 'postgres',
        url: config.get<string>('DATABASE_URL'),
        autoLoadEntities: true,
        synchronize: config.get<string>('NODE_ENV') !== 'production',
      }),
    }),
    UsersModule,
  ],
})
export class AppModule {}
```

- [ ] **Step 5: 启动后端,确认 `synchronize: true` 自动建好两张表**

```bash
cd backend
pnpm start:dev
```
Expected: 启动没报错。

新开一个终端连 Postgres 检查表是否建好:
```bash
psql -U alldo_user -d alldo_dev -h localhost
```
```sql
\dt
```
Expected: 看到两张表 `users` 和 `todos`。
```sql
\d users
\d todos
```
检查字段、类型、UNIQUE 约束、外键都在。`\q` 退出。

Ctrl+C 停掉 NestJS。

- [ ] **Step 6: Commit**

```bash
cd ..
git add backend/src/users/ backend/src/todos/todo.entity.ts backend/src/app.module.ts
git commit -m "feat(backend): 定义 User/Todo entity 与 UsersService"
```

---

## Phase 2 — Auth (注册 / 登录 / JWT)

### Task 2.1: 安装 auth 相关依赖

**Files:**
- (依赖安装)

- [ ] **Step 1: 安装 passport + jwt + bcrypt**

Run (在 `backend/`):
```bash
pnpm add @nestjs/passport @nestjs/jwt passport passport-jwt bcrypt
pnpm add -D @types/passport-jwt @types/bcrypt
```

> 注:`class-validator` 和 `class-transformer` 已在 Task 1.1 Step 4 装过,这里不重复。

- [ ] **Step 2: Commit**

```bash
cd ..
git add backend/package.json backend/pnpm-lock.yaml
git commit -m "feat(backend): 安装 passport-jwt 与 bcrypt 依赖"
```

---

### Task 2.2: AuthModule 脚手架 + JwtStrategy + JwtAuthGuard

**Files:**
- Create: `backend/src/auth/jwt.strategy.ts`
- Create: `backend/src/auth/jwt-auth.guard.ts`
- Create: `backend/src/auth/auth.module.ts`
- Create: `backend/src/common/current-user.decorator.ts`

- [ ] **Step 1: 定义 JwtStrategy**

Create `backend/src/auth/jwt.strategy.ts`:

```typescript
import { Injectable, UnauthorizedException } from '@nestjs/common';
import { ConfigService } from '@nestjs/config';
import { PassportStrategy } from '@nestjs/passport';
import { ExtractJwt, Strategy } from 'passport-jwt';
import { UsersService } from '../users/users.service';

interface JwtPayload {
  sub: string;
}

@Injectable()
export class JwtStrategy extends PassportStrategy(Strategy) {
  constructor(
    config: ConfigService,
    private readonly usersService: UsersService,
  ) {
    super({
      jwtFromRequest: ExtractJwt.fromAuthHeaderAsBearerToken(),
      ignoreExpiration: false,
      secretOrKey: config.getOrThrow<string>('JWT_SECRET'),
    });
  }

  async validate(payload: JwtPayload) {
    const user = await this.usersService.findById(payload.sub);
    if (!user) throw new UnauthorizedException();
    return { id: user.id, email: user.email };
  }
}
```

- [ ] **Step 2: 定义 JwtAuthGuard**

Create `backend/src/auth/jwt-auth.guard.ts`:

```typescript
import { Injectable } from '@nestjs/common';
import { AuthGuard } from '@nestjs/passport';

@Injectable()
export class JwtAuthGuard extends AuthGuard('jwt') {}
```

- [ ] **Step 3: 定义 @CurrentUser 装饰器**

Create `backend/src/common/current-user.decorator.ts`:

```typescript
import { createParamDecorator, ExecutionContext } from '@nestjs/common';

export interface CurrentUserPayload {
  id: string;
  email: string;
}

export const CurrentUser = createParamDecorator(
  (_data: unknown, ctx: ExecutionContext): CurrentUserPayload => {
    const request = ctx.switchToHttp().getRequest();
    return request.user;
  },
);
```

- [ ] **Step 4: 定义 AuthModule (controller / service 下个 task 加)**

Create `backend/src/auth/auth.module.ts`:

```typescript
import { Module } from '@nestjs/common';
import { JwtModule } from '@nestjs/jwt';
import { PassportModule } from '@nestjs/passport';
import { ConfigService } from '@nestjs/config';
import { UsersModule } from '../users/users.module';
import { JwtStrategy } from './jwt.strategy';

@Module({
  imports: [
    PassportModule,
    JwtModule.registerAsync({
      inject: [ConfigService],
      useFactory: (config: ConfigService) => ({
        secret: config.getOrThrow<string>('JWT_SECRET'),
        signOptions: { expiresIn: config.get<string>('JWT_EXPIRES_IN', '7d') },
      }),
    }),
    UsersModule,
  ],
  providers: [JwtStrategy],
  exports: [JwtModule],
})
export class AuthModule {}
```

- [ ] **Step 5: 注册 AuthModule 到 AppModule**

Modify `backend/src/app.module.ts` — `imports` 数组追加 `AuthModule`:

```typescript
import { AuthModule } from './auth/auth.module';
// ... 在 imports 数组的 UsersModule 后面加 AuthModule
```

完整 `imports` 现在是:
```typescript
imports: [
  ConfigModule.forRoot({ isGlobal: true }),
  TypeOrmModule.forRootAsync({ /* ... */ }),
  UsersModule,
  AuthModule,
],
```

- [ ] **Step 6: 启动确认没报错**

```bash
pnpm start:dev
```
Expected: 不报错。Ctrl+C 停掉。

- [ ] **Step 7: Commit**

```bash
cd ..
git add backend/src/auth/ backend/src/common/ backend/src/app.module.ts
git commit -m "feat(auth): JwtStrategy + JwtAuthGuard + @CurrentUser 装饰器骨架"
```

---

### Task 2.3: AuthService + AuthController (注册 + 登录)

**Files:**
- Create: `backend/src/auth/dto/register.dto.ts`
- Create: `backend/src/auth/dto/login.dto.ts`
- Create: `backend/src/auth/auth.service.ts`
- Create: `backend/src/auth/auth.controller.ts`
- Modify: `backend/src/auth/auth.module.ts`

- [ ] **Step 1: 定义 DTOs**

Create `backend/src/auth/dto/register.dto.ts`:

```typescript
import { IsEmail, IsString, MaxLength, MinLength } from 'class-validator';

export class RegisterDto {
  @IsEmail()
  email: string;

  @IsString()
  @MinLength(8)
  @MaxLength(72)
  password: string;
}
```

Create `backend/src/auth/dto/login.dto.ts`:

```typescript
import { IsEmail, IsString } from 'class-validator';

export class LoginDto {
  @IsEmail()
  email: string;

  @IsString()
  password: string;
}
```

- [ ] **Step 2: 定义 AuthService**

Create `backend/src/auth/auth.service.ts`:

```typescript
import {
  ConflictException,
  Injectable,
  UnauthorizedException,
} from '@nestjs/common';
import { JwtService } from '@nestjs/jwt';
import * as bcrypt from 'bcrypt';
import { UsersService } from '../users/users.service';

@Injectable()
export class AuthService {
  constructor(
    private readonly usersService: UsersService,
    private readonly jwtService: JwtService,
  ) {}

  async register(email: string, password: string): Promise<{ accessToken: string }> {
    const existing = await this.usersService.findByEmail(email);
    if (existing) {
      throw new ConflictException('Email already registered');
    }
    const passwordHash = await bcrypt.hash(password, 10);
    const user = await this.usersService.create({ email, passwordHash });
    return this.signToken(user.id);
  }

  async login(email: string, password: string): Promise<{ accessToken: string }> {
    const user = await this.usersService.findByEmail(email);
    if (!user) {
      throw new UnauthorizedException('Invalid credentials');
    }
    const ok = await bcrypt.compare(password, user.passwordHash);
    if (!ok) {
      throw new UnauthorizedException('Invalid credentials');
    }
    return this.signToken(user.id);
  }

  private signToken(userId: string): { accessToken: string } {
    const accessToken = this.jwtService.sign({ sub: userId });
    return { accessToken };
  }
}
```

> 注:登录失败统一返回 `Invalid credentials`,不区分 "email 不存在" 与 "密码错误" — 设计文档 §5.3 的安全约定。

- [ ] **Step 3: 定义 AuthController**

Create `backend/src/auth/auth.controller.ts`:

```typescript
import { Body, Controller, HttpCode, HttpStatus, Post } from '@nestjs/common';
import { AuthService } from './auth.service';
import { RegisterDto } from './dto/register.dto';
import { LoginDto } from './dto/login.dto';

@Controller('auth')
export class AuthController {
  constructor(private readonly authService: AuthService) {}

  @Post('register')
  register(@Body() dto: RegisterDto) {
    return this.authService.register(dto.email, dto.password);
  }

  @Post('login')
  @HttpCode(HttpStatus.OK)
  login(@Body() dto: LoginDto) {
    return this.authService.login(dto.email, dto.password);
  }
}
```

> 注:`@HttpCode(200)` 是因为 NestJS 默认 POST 返 201,但 login 在语义上是"读取/验证",200 更准确。

- [ ] **Step 4: 在 AuthModule 里注册 controller 和 service**

Modify `backend/src/auth/auth.module.ts` — 完整文件:

```typescript
import { Module } from '@nestjs/common';
import { JwtModule } from '@nestjs/jwt';
import { PassportModule } from '@nestjs/passport';
import { ConfigService } from '@nestjs/config';
import { UsersModule } from '../users/users.module';
import { JwtStrategy } from './jwt.strategy';
import { AuthService } from './auth.service';
import { AuthController } from './auth.controller';

@Module({
  imports: [
    PassportModule,
    JwtModule.registerAsync({
      inject: [ConfigService],
      useFactory: (config: ConfigService) => ({
        secret: config.getOrThrow<string>('JWT_SECRET'),
        signOptions: { expiresIn: config.get<string>('JWT_EXPIRES_IN', '7d') },
      }),
    }),
    UsersModule,
  ],
  providers: [JwtStrategy, AuthService],
  controllers: [AuthController],
  exports: [JwtModule],
})
export class AuthModule {}
```

- [ ] **Step 5: 启动后端,手动测试 register 和 login**

```bash
pnpm start:dev
```
新开终端用 `curl` 测试 (Windows PowerShell 用户可用 `Invoke-RestMethod`,或直接在 Postman/Bruno/REST Client 里测):

```bash
# 注册 (期待 201 + accessToken)
curl -X POST http://localhost:3000/auth/register \
  -H "Content-Type: application/json" \
  -d '{"email":"test@example.com","password":"password123"}'
```
Expected: `{"accessToken":"eyJ..."}`。

```bash
# 再次注册同样的 email (期待 409)
curl -X POST http://localhost:3000/auth/register \
  -H "Content-Type: application/json" \
  -d '{"email":"test@example.com","password":"password123"}'
```
Expected: HTTP 409 `{"message":"Email already registered", ...}`。

```bash
# 登录 (期待 200 + accessToken)
curl -X POST http://localhost:3000/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email":"test@example.com","password":"password123"}'
```
Expected: `{"accessToken":"eyJ..."}`。

```bash
# 错密码登录 (期待 401)
curl -X POST http://localhost:3000/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email":"test@example.com","password":"wrong"}'
```
Expected: HTTP 401 `{"message":"Invalid credentials", ...}`。

```bash
# DTO 校验 — 短密码 (期待 400)
curl -X POST http://localhost:3000/auth/register \
  -H "Content-Type: application/json" \
  -d '{"email":"x@x.com","password":"short"}'
```
Expected: HTTP 400,message 数组包含 `password must be longer than or equal to 8 characters`。

Ctrl+C 停 NestJS。

- [ ] **Step 6: Commit**

```bash
cd ..
git add backend/src/auth/
git commit -m "feat(auth): 实现 register/login 端点,bcrypt + JWT 签发"
```

---

## Phase 3 — Todos CRUD

### Task 3.1: 定义 Todo DTOs

**Files:**
- Create: `backend/src/todos/dto/create-todo.dto.ts`
- Create: `backend/src/todos/dto/update-todo.dto.ts`
- Create: `backend/src/todos/dto/list-todos.query.ts`

- [ ] **Step 1: CreateTodoDto**

Create `backend/src/todos/dto/create-todo.dto.ts`:

```typescript
import { IsOptional, IsString, MaxLength, MinLength } from 'class-validator';

export class CreateTodoDto {
  @IsString()
  @MinLength(1)
  @MaxLength(200)
  title: string;

  @IsOptional()
  @IsString()
  @MaxLength(5000)
  description?: string;
}
```

- [ ] **Step 2: UpdateTodoDto**

Create `backend/src/todos/dto/update-todo.dto.ts`:

```typescript
import { PartialType } from '@nestjs/mapped-types';
import { IsIn, IsOptional } from 'class-validator';
import { CreateTodoDto } from './create-todo.dto';
import { TodoStatus } from '../todo.entity';

export class UpdateTodoDto extends PartialType(CreateTodoDto) {
  @IsOptional()
  @IsIn(['pending', 'done'])
  status?: TodoStatus;
}
```

> 注:`PartialType` 来自 `@nestjs/mapped-types`,自动把 CreateTodoDto 所有字段变可选 + 保留校验装饰器。

- [ ] **Step 3: 安装 @nestjs/mapped-types**

Run (在 `backend/`):
```bash
pnpm add @nestjs/mapped-types
```

- [ ] **Step 4: ListTodosQuery DTO**

Create `backend/src/todos/dto/list-todos.query.ts`:

```typescript
import { IsIn, IsOptional } from 'class-validator';

export class ListTodosQuery {
  @IsOptional()
  @IsIn(['all', 'pending', 'done'])
  status?: 'all' | 'pending' | 'done';
}
```

- [ ] **Step 5: Commit**

```bash
cd ..
git add backend/src/todos/dto/ backend/package.json backend/pnpm-lock.yaml
git commit -m "feat(todos): 定义 Create/Update/ListQuery DTO"
```

---

### Task 3.2: TodosService (含用户隔离)

**Files:**
- Create: `backend/src/todos/todos.service.ts`

- [ ] **Step 1: 实现 TodosService**

Create `backend/src/todos/todos.service.ts`:

```typescript
import { Injectable, NotFoundException } from '@nestjs/common';
import { InjectRepository } from '@nestjs/typeorm';
import { Repository } from 'typeorm';
import { Todo, TodoStatus } from './todo.entity';
import { CreateTodoDto } from './dto/create-todo.dto';
import { UpdateTodoDto } from './dto/update-todo.dto';

@Injectable()
export class TodosService {
  constructor(
    @InjectRepository(Todo) private readonly repo: Repository<Todo>,
  ) {}

  list(userId: string, status?: 'all' | 'pending' | 'done'): Promise<Todo[]> {
    const where: { user: { id: string }; status?: TodoStatus } = {
      user: { id: userId },
    };
    if (status && status !== 'all') {
      where.status = status;
    }
    return this.repo.find({
      where,
      order: { createdAt: 'DESC' },
    });
  }

  async findOne(userId: string, id: string): Promise<Todo> {
    const todo = await this.repo.findOne({
      where: { id, user: { id: userId } },
    });
    if (!todo) throw new NotFoundException('Todo not found');
    return todo;
  }

  create(userId: string, dto: CreateTodoDto): Promise<Todo> {
    const todo = this.repo.create({
      title: dto.title,
      description: dto.description ?? null,
      user: { id: userId },
    });
    return this.repo.save(todo);
  }

  async update(userId: string, id: string, dto: UpdateTodoDto): Promise<Todo> {
    const todo = await this.findOne(userId, id);   // 复用越权检查
    Object.assign(todo, dto);
    return this.repo.save(todo);
  }

  async remove(userId: string, id: string): Promise<void> {
    const result = await this.repo.delete({ id, user: { id: userId } });
    if (result.affected === 0) {
      throw new NotFoundException('Todo not found');
    }
  }
}
```

> **越权防护关键点:** 每个方法都把 `userId` 作为查询/删除条件的一部分。**绝不**先 findById 再判断 owner,而是直接 `where: { id, user: { id: userId } }` — A 用户访问 B 的 todo 走这条查询会返回 0 行,抛 NotFound,既不泄露存在性也不让数据漏出。

- [ ] **Step 2: Commit**

```bash
cd ..
git add backend/src/todos/todos.service.ts
git commit -m "feat(todos): TodosService 实现 CRUD,所有查询带用户隔离"
```

---

### Task 3.3: TodosController + TodosModule

**Files:**
- Create: `backend/src/todos/todos.controller.ts`
- Create: `backend/src/todos/todos.module.ts`
- Modify: `backend/src/app.module.ts`

- [ ] **Step 1: TodosController**

Create `backend/src/todos/todos.controller.ts`:

```typescript
import {
  Body,
  Controller,
  Delete,
  Get,
  HttpCode,
  HttpStatus,
  Param,
  ParseUUIDPipe,
  Patch,
  Post,
  Query,
  UseGuards,
} from '@nestjs/common';
import { JwtAuthGuard } from '../auth/jwt-auth.guard';
import {
  CurrentUser,
  CurrentUserPayload,
} from '../common/current-user.decorator';
import { TodosService } from './todos.service';
import { CreateTodoDto } from './dto/create-todo.dto';
import { UpdateTodoDto } from './dto/update-todo.dto';
import { ListTodosQuery } from './dto/list-todos.query';

@Controller('todos')
@UseGuards(JwtAuthGuard)
export class TodosController {
  constructor(private readonly todosService: TodosService) {}

  @Get()
  list(
    @CurrentUser() user: CurrentUserPayload,
    @Query() query: ListTodosQuery,
  ) {
    return this.todosService.list(user.id, query.status);
  }

  @Post()
  create(
    @CurrentUser() user: CurrentUserPayload,
    @Body() dto: CreateTodoDto,
  ) {
    return this.todosService.create(user.id, dto);
  }

  @Get(':id')
  findOne(
    @CurrentUser() user: CurrentUserPayload,
    @Param('id', new ParseUUIDPipe()) id: string,
  ) {
    return this.todosService.findOne(user.id, id);
  }

  @Patch(':id')
  update(
    @CurrentUser() user: CurrentUserPayload,
    @Param('id', new ParseUUIDPipe()) id: string,
    @Body() dto: UpdateTodoDto,
  ) {
    return this.todosService.update(user.id, id, dto);
  }

  @Delete(':id')
  @HttpCode(HttpStatus.NO_CONTENT)
  remove(
    @CurrentUser() user: CurrentUserPayload,
    @Param('id', new ParseUUIDPipe()) id: string,
  ) {
    return this.todosService.remove(user.id, id);
  }
}
```

> 注:`ParseUUIDPipe` 拦掉非 UUID 形状的 `:id`,直接返 400,减少打到 DB 的压力。

- [ ] **Step 2: TodosModule**

Create `backend/src/todos/todos.module.ts`:

```typescript
import { Module } from '@nestjs/common';
import { TypeOrmModule } from '@nestjs/typeorm';
import { AuthModule } from '../auth/auth.module';
import { Todo } from './todo.entity';
import { TodosService } from './todos.service';
import { TodosController } from './todos.controller';

@Module({
  imports: [TypeOrmModule.forFeature([Todo]), AuthModule],
  providers: [TodosService],
  controllers: [TodosController],
})
export class TodosModule {}
```

- [ ] **Step 3: 注册 TodosModule 到 AppModule**

Modify `backend/src/app.module.ts` — `imports` 数组追加 `TodosModule`:

```typescript
import { TodosModule } from './todos/todos.module';
// 加到 imports 末尾
```

完整 `imports`:
```typescript
imports: [
  ConfigModule.forRoot({ isGlobal: true }),
  TypeOrmModule.forRootAsync({ /* ... */ }),
  UsersModule,
  AuthModule,
  TodosModule,
],
```

- [ ] **Step 4: 启动后端,手动测试完整 CRUD + 越权**

```bash
pnpm start:dev
```

新开终端 (用 step 5 of Task 2.3 拿到的 token,或重新登录拿一个):
```bash
TOKEN="把刚拿到的 accessToken 粘贴这里"

# 列表 — 期待 200 []
curl http://localhost:3000/todos -H "Authorization: Bearer $TOKEN"

# 创建 — 期待 201 + 完整 todo 对象 (含 id)
curl -X POST http://localhost:3000/todos \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"title":"买牛奶","description":"低脂"}'

# 列表 — 期待 200 [那条 todo]
curl http://localhost:3000/todos -H "Authorization: Bearer $TOKEN"

# 把上面创建返回的 id 存下来
TODO_ID="粘贴 id"

# 切 done — 期待 200 + status: "done"
curl -X PATCH http://localhost:3000/todos/$TODO_ID \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"status":"done"}'

# 按 status 筛 — 期待 200 [] (因为已 done,pending 列表为空)
curl "http://localhost:3000/todos?status=pending" -H "Authorization: Bearer $TOKEN"

# 删除 — 期待 204
curl -X DELETE http://localhost:3000/todos/$TODO_ID -H "Authorization: Bearer $TOKEN"

# 再删一次 — 期待 404
curl -X DELETE http://localhost:3000/todos/$TODO_ID -H "Authorization: Bearer $TOKEN"

# 无 token — 期待 401
curl http://localhost:3000/todos
```

- [ ] **Step 5: 越权测试 (设计文档 §1.2 的 Done 标准)**

注册账号 B,创建一条 todo,然后用账号 A 的 token 尝试访问/修改/删除 B 的 todo,应该全部返 404:

```bash
# 注册 B,拿 token
curl -X POST http://localhost:3000/auth/register \
  -H "Content-Type: application/json" \
  -d '{"email":"b@example.com","password":"password123"}'
TOKEN_B="粘贴 B 的 accessToken"

# 用 B 创建一条
curl -X POST http://localhost:3000/todos \
  -H "Authorization: Bearer $TOKEN_B" \
  -H "Content-Type: application/json" \
  -d '{"title":"B 的 todo"}'
B_TODO_ID="粘贴返回的 id"

# 用 A 的 token 访问 B 的 todo — 期待 404 (绝不能是 200 或 403)
curl http://localhost:3000/todos/$B_TODO_ID -H "Authorization: Bearer $TOKEN"
curl -X PATCH http://localhost:3000/todos/$B_TODO_ID \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"title":"hijacked"}'
curl -X DELETE http://localhost:3000/todos/$B_TODO_ID -H "Authorization: Bearer $TOKEN"

# 用 A 的 token 看列表 — 期待**只有 A 自己的 todo**,绝不能出现 B 的 "B 的 todo"
curl http://localhost:3000/todos -H "Authorization: Bearer $TOKEN"
```

**如果任何一个越权操作返了 200**,先**停下**,回 Task 3.2 检查 `where: { user: { id: userId } }` 是不是漏写了。

Ctrl+C 停 NestJS。

- [ ] **Step 6: Commit**

```bash
cd ..
git add backend/src/todos/todos.controller.ts backend/src/todos/todos.module.ts backend/src/app.module.ts
git commit -m "feat(todos): 完整 CRUD 端点 + JwtAuthGuard 保护"
```

---

## Phase 4 — 前端脚手架

### Task 4.1: 用 Vite 创建 Vue 3 + TS 项目

**Files:**
- Create: `frontend/` (整个目录由 CLI 生成)

- [ ] **Step 1: 在仓库根创建前端项目**

Run (在 `D:\2026\alldo`):
```bash
pnpm create vue@latest
```

交互式提示按以下顺序回答:
- Project name: `frontend`
- Package name (从 project 派生): 默认即可
- Add TypeScript? **Yes**
- Add JSX Support? **No**
- Add Vue Router for Single Page Application development? **Yes**
- Add Pinia for state management? **Yes**
- Add Vitest for Unit Testing? **No**
- Add an End-to-End Testing Solution? **No**
- Add ESLint for code quality? **Yes**
- Add Prettier for code formatting? **Yes**
- Skip all example code...? **No** (要 demo 代码先有个能跑的形)

- [ ] **Step 2: 安装依赖并启动**

```bash
cd frontend
pnpm install
pnpm dev
```
Expected: 终端打印 `Local: http://localhost:5173/`,浏览器访问能看到 Vite + Vue 欢迎页。Ctrl+C 停掉。

- [ ] **Step 3: Commit**

```bash
cd ..
git add frontend/
git commit -m "feat(frontend): 用 Vite 创建 Vue 3 + TS + Pinia + Router 脚手架"
```

---

### Task 4.2: 集成 Tailwind CSS

**Files:**
- Modify: `frontend/package.json` (deps)
- Create: `frontend/tailwind.config.js`
- Create: `frontend/postcss.config.js`
- Modify: `frontend/src/assets/main.css`

- [ ] **Step 1: 安装 Tailwind**

Run (在 `frontend/`):
```bash
pnpm add -D tailwindcss@^3 postcss autoprefixer
pnpm dlx tailwindcss init -p
```

> 注:**指定 v3** 因为 v4 配置方式不同,本计划基于 v3 编写。

`pnpm dlx tailwindcss init -p` 会自动生成 `tailwind.config.js` 和 `postcss.config.js`。

- [ ] **Step 2: 配置 content paths**

Modify `frontend/tailwind.config.js` — 整个文件:

```javascript
/** @type {import('tailwindcss').Config} */
export default {
  content: ['./index.html', './src/**/*.{vue,js,ts,jsx,tsx}'],
  theme: {
    extend: {},
  },
  plugins: [],
};
```

- [ ] **Step 3: 在 main.css 加 Tailwind 指令**

Modify `frontend/src/assets/main.css` — 整个文件改为:

```css
@tailwind base;
@tailwind components;
@tailwind utilities;
```

> Vite 脚手架自动生成的 base.css 也会被引用 — 一并清掉避免覆盖。

Modify `frontend/src/assets/base.css` — 整个文件改为:
```css
/* 留空 — 基础样式交给 Tailwind 的 @tailwind base */
```

- [ ] **Step 4: 启动验证 Tailwind 生效**

```bash
pnpm dev
```
浏览器仍然能看 Welcome 页 (样式可能略不一样,因为去掉了原 base.css)。

打开 `frontend/src/App.vue`,在某个标签上加 `class="text-red-500 text-3xl"` 临时测试,保存后浏览器应该出现红色大字。测完把临时改动撤销。Ctrl+C 停掉。

- [ ] **Step 5: Commit**

```bash
cd ..
git add frontend/
git commit -m "feat(frontend): 集成 Tailwind CSS v3"
```

---

### Task 4.3: 安装 axios 并写 API 客户端

**Files:**
- Create: `frontend/src/api/index.ts`
- Create: `frontend/.env`
- Create: `frontend/.env.example`

- [ ] **Step 1: 安装 axios**

Run (在 `frontend/`):
```bash
pnpm add axios
```

- [ ] **Step 2: 写 `.env` 和 `.env.example`**

Create `frontend/.env`:
```
VITE_API_BASE=http://localhost:3000
```

Create `frontend/.env.example`:
```
VITE_API_BASE=http://localhost:3000
```

- [ ] **Step 3: 创建 axios 实例 (注:暂不挂 logout 拦截器,避免循环依赖 — 下个 task 创建 auth store 后再补)**

Create `frontend/src/api/index.ts`:

```typescript
import axios, { type AxiosError } from 'axios';

export const api = axios.create({
  baseURL: import.meta.env.VITE_API_BASE,
});

api.interceptors.request.use((cfg) => {
  const token = localStorage.getItem('token');
  if (token) {
    cfg.headers.Authorization = `Bearer ${token}`;
  }
  return cfg;
});

// 401 处理在 stores/auth.ts 里注入 (避免循环依赖)
export type ApiError = AxiosError<{ message: string | string[] }>;

export function extractErrorMessage(err: unknown): string {
  const e = err as ApiError;
  const msg = e.response?.data?.message;
  if (Array.isArray(msg)) return msg.join('; ');
  if (typeof msg === 'string') return msg;
  return e.message ?? '未知错误';
}
```

- [ ] **Step 4: Commit**

```bash
cd ..
git add frontend/src/api/ frontend/.env.example frontend/package.json frontend/pnpm-lock.yaml
git commit -m "feat(frontend): 添加 axios 实例与 Authorization 请求拦截器"
```

---

### Task 4.4: 共享类型 + Auth Store

**Files:**
- Create: `frontend/src/types/todo.ts`
- Create: `frontend/src/types/user.ts`
- Create: `frontend/src/stores/auth.ts`

- [ ] **Step 1: 写类型定义**

Create `frontend/src/types/user.ts`:

```typescript
export interface User {
  id: string;
  email: string;
}
```

Create `frontend/src/types/todo.ts`:

```typescript
export type TodoStatus = 'pending' | 'done';

export interface Todo {
  id: string;
  title: string;
  description: string | null;
  status: TodoStatus;
  createdAt: string;
}

export interface CreateTodoPayload {
  title: string;
  description?: string;
}

export interface UpdateTodoPayload {
  title?: string;
  description?: string | null;
  status?: TodoStatus;
}
```

- [ ] **Step 2: 写 Auth Store**

Create `frontend/src/stores/auth.ts`:

```typescript
import { computed, ref } from 'vue';
import { defineStore } from 'pinia';
import { api } from '@/api';
import type { User } from '@/types/user';

interface JwtPayload {
  sub: string;
  exp: number;
}

function decodeJwt(token: string): JwtPayload | null {
  try {
    const [, payload] = token.split('.');
    return JSON.parse(atob(payload));
  } catch {
    return null;
  }
}

function loadUserFromStorage(): User | null {
  const raw = localStorage.getItem('user');
  if (!raw) return null;
  try {
    return JSON.parse(raw) as User;
  } catch {
    return null;
  }
}

export const useAuthStore = defineStore('auth', () => {
  const token = ref<string | null>(localStorage.getItem('token'));
  const user = ref<User | null>(loadUserFromStorage());

  const isLoggedIn = computed(() => {
    if (!token.value) return false;
    const decoded = decodeJwt(token.value);
    if (!decoded) return false;
    return decoded.exp * 1000 > Date.now();
  });

  function persistSession(newToken: string, newUser: User) {
    token.value = newToken;
    user.value = newUser;
    localStorage.setItem('token', newToken);
    localStorage.setItem('user', JSON.stringify(newUser));
  }

  async function register(email: string, password: string) {
    const { data } = await api.post<{ accessToken: string }>(
      '/auth/register',
      { email, password },
    );
    const decoded = decodeJwt(data.accessToken);
    if (!decoded) throw new Error('收到的 token 无法解析');
    persistSession(data.accessToken, { id: decoded.sub, email });
  }

  async function login(email: string, password: string) {
    const { data } = await api.post<{ accessToken: string }>(
      '/auth/login',
      { email, password },
    );
    const decoded = decodeJwt(data.accessToken);
    if (!decoded) throw new Error('收到的 token 无法解析');
    persistSession(data.accessToken, { id: decoded.sub, email });
  }

  function logout() {
    token.value = null;
    user.value = null;
    localStorage.removeItem('token');
    localStorage.removeItem('user');
  }

  return { token, user, isLoggedIn, register, login, logout };
});
```

- [ ] **Step 3: 在 main.ts 之后挂 401 响应拦截器**

Modify `frontend/src/main.ts` — 整个文件:

```typescript
import './assets/main.css';

import { createApp } from 'vue';
import { createPinia } from 'pinia';

import App from './App.vue';
import router from './router';
import { api, type ApiError } from './api';
import { useAuthStore } from './stores/auth';

const app = createApp(App);

app.use(createPinia());
app.use(router);

// 401 响应拦截器在 Pinia 装好之后挂,避免在 store 模块顶层调用 store
api.interceptors.response.use(
  (res) => res,
  (err: ApiError) => {
    if (err.response?.status === 401) {
      const auth = useAuthStore();
      auth.logout();
      router.push('/login');
    }
    return Promise.reject(err);
  },
);

app.mount('#app');
```

- [ ] **Step 4: Commit**

```bash
cd ..
git add frontend/src/types/ frontend/src/stores/auth.ts frontend/src/main.ts
git commit -m "feat(frontend): auth store + 401 响应拦截器"
```

---

### Task 4.5: Todos Store

**Files:**
- Create: `frontend/src/stores/todos.ts`

- [ ] **Step 1: 写 Todos Store**

Create `frontend/src/stores/todos.ts`:

```typescript
import { ref, watch } from 'vue';
import { defineStore } from 'pinia';
import { api } from '@/api';
import type {
  CreateTodoPayload,
  Todo,
  UpdateTodoPayload,
} from '@/types/todo';

export type StatusFilter = 'all' | 'pending' | 'done';

export const useTodosStore = defineStore('todos', () => {
  const list = ref<Todo[]>([]);
  const filter = ref<StatusFilter>('all');
  const loading = ref(false);

  async function fetchAll() {
    loading.value = true;
    try {
      const { data } = await api.get<Todo[]>('/todos', {
        params: { status: filter.value },
      });
      list.value = data;
    } finally {
      loading.value = false;
    }
  }

  async function create(payload: CreateTodoPayload): Promise<Todo> {
    const { data } = await api.post<Todo>('/todos', payload);
    list.value.unshift(data);
    return data;
  }

  async function update(id: string, payload: UpdateTodoPayload): Promise<Todo> {
    const { data } = await api.patch<Todo>(`/todos/${id}`, payload);
    const idx = list.value.findIndex((t) => t.id === id);
    if (idx !== -1) {
      list.value[idx] = data;
    }
    return data;
  }

  async function toggleStatus(id: string): Promise<Todo> {
    const todo = list.value.find((t) => t.id === id);
    if (!todo) throw new Error('Todo not in local list');
    const next = todo.status === 'pending' ? 'done' : 'pending';
    return update(id, { status: next });
  }

  async function remove(id: string): Promise<void> {
    await api.delete(`/todos/${id}`);
    list.value = list.value.filter((t) => t.id !== id);
  }

  watch(filter, fetchAll);

  function reset() {
    list.value = [];
    filter.value = 'all';
  }

  return {
    list, filter, loading,
    fetchAll, create, update, toggleStatus, remove, reset,
  };
});
```

- [ ] **Step 2: Commit**

```bash
cd ..
git add frontend/src/stores/todos.ts
git commit -m "feat(frontend): todos store (列表/筛选/CRUD)"
```

---

## Phase 5 — 前端页面与路由

### Task 5.1: Router 与登录守卫

**Files:**
- Modify: `frontend/src/router/index.ts`

- [ ] **Step 1: 重写 router**

Modify `frontend/src/router/index.ts` — 整个文件:

```typescript
import { createRouter, createWebHistory } from 'vue-router';
import { useAuthStore } from '@/stores/auth';

const router = createRouter({
  history: createWebHistory(import.meta.env.BASE_URL),
  routes: [
    {
      path: '/login',
      name: 'login',
      component: () => import('@/views/LoginView.vue'),
      meta: { requiresAuth: false },
    },
    {
      path: '/register',
      name: 'register',
      component: () => import('@/views/RegisterView.vue'),
      meta: { requiresAuth: false },
    },
    {
      path: '/',
      name: 'todos',
      component: () => import('@/views/TodoView.vue'),
      meta: { requiresAuth: true },
    },
    { path: '/:pathMatch(.*)*', redirect: '/' },
  ],
});

router.beforeEach((to) => {
  const auth = useAuthStore();
  const requiresAuth = to.meta.requiresAuth ?? true;
  if (requiresAuth && !auth.isLoggedIn) return { name: 'login' };
  if (!requiresAuth && auth.isLoggedIn) return { name: 'todos' };
  return true;
});

export default router;
```

> 注:Vite 脚手架默认生成 `HomeView` / `AboutView`,我们没用上,等下两步替换成自己的视图。

- [ ] **Step 2: 删掉默认 demo 视图**

Run (在 `frontend/`):
```bash
rm src/views/HomeView.vue src/views/AboutView.vue
rm -rf src/components/icons
rm src/components/HelloWorld.vue src/components/TheWelcome.vue src/components/WelcomeItem.vue
```
(如果命令报"file not found"忽略即可 — 部分文件名可能因脚手架版本不同。)

- [ ] **Step 3: 清空 App.vue 为最小骨架**

Modify `frontend/src/App.vue` — 整个文件:

```vue
<script setup lang="ts">
import { RouterView } from 'vue-router';
</script>

<template>
  <div class="min-h-screen bg-gray-50">
    <RouterView />
  </div>
</template>
```

- [ ] **Step 4: Commit (Login/Register/Todo View 还没建,先 commit 当前状态便于回滚)**

```bash
cd ..
git add frontend/src/
git commit -m "feat(frontend): 路由 + 登录守卫,清理 demo 模板"
```

---

### Task 5.2: LoginView 与 RegisterView

**Files:**
- Create: `frontend/src/views/LoginView.vue`
- Create: `frontend/src/views/RegisterView.vue`

- [ ] **Step 1: LoginView**

Create `frontend/src/views/LoginView.vue`:

```vue
<script setup lang="ts">
import { ref } from 'vue';
import { useRouter, RouterLink } from 'vue-router';
import { useAuthStore } from '@/stores/auth';
import { extractErrorMessage } from '@/api';

const router = useRouter();
const auth = useAuthStore();

const email = ref('');
const password = ref('');
const error = ref('');
const submitting = ref(false);

async function onSubmit() {
  error.value = '';
  submitting.value = true;
  try {
    await auth.login(email.value, password.value);
    router.push('/');
  } catch (err) {
    error.value = extractErrorMessage(err);
  } finally {
    submitting.value = false;
  }
}
</script>

<template>
  <div class="flex min-h-screen items-center justify-center p-4">
    <form
      class="w-full max-w-sm space-y-4 rounded-lg bg-white p-6 shadow"
      @submit.prevent="onSubmit"
    >
      <h1 class="text-2xl font-semibold text-gray-900">登录 alldo</h1>

      <div>
        <label class="mb-1 block text-sm font-medium text-gray-700">邮箱</label>
        <input
          v-model="email"
          type="email"
          required
          autocomplete="email"
          class="w-full rounded border border-gray-300 px-3 py-2 focus:border-blue-500 focus:outline-none"
        />
      </div>

      <div>
        <label class="mb-1 block text-sm font-medium text-gray-700">密码</label>
        <input
          v-model="password"
          type="password"
          required
          minlength="8"
          autocomplete="current-password"
          class="w-full rounded border border-gray-300 px-3 py-2 focus:border-blue-500 focus:outline-none"
        />
      </div>

      <p v-if="error" class="text-sm text-red-600">{{ error }}</p>

      <button
        type="submit"
        :disabled="submitting"
        class="w-full rounded bg-blue-600 px-4 py-2 font-medium text-white hover:bg-blue-700 disabled:opacity-50"
      >
        {{ submitting ? '登录中...' : '登录' }}
      </button>

      <p class="text-center text-sm text-gray-600">
        还没账号?
        <RouterLink to="/register" class="text-blue-600 hover:underline">
          去注册
        </RouterLink>
      </p>
    </form>
  </div>
</template>
```

- [ ] **Step 2: RegisterView**

Create `frontend/src/views/RegisterView.vue`:

```vue
<script setup lang="ts">
import { ref } from 'vue';
import { useRouter, RouterLink } from 'vue-router';
import { useAuthStore } from '@/stores/auth';
import { extractErrorMessage } from '@/api';

const router = useRouter();
const auth = useAuthStore();

const email = ref('');
const password = ref('');
const confirm = ref('');
const error = ref('');
const submitting = ref(false);

async function onSubmit() {
  error.value = '';
  if (password.value !== confirm.value) {
    error.value = '两次密码不一致';
    return;
  }
  submitting.value = true;
  try {
    await auth.register(email.value, password.value);
    router.push('/');
  } catch (err) {
    error.value = extractErrorMessage(err);
  } finally {
    submitting.value = false;
  }
}
</script>

<template>
  <div class="flex min-h-screen items-center justify-center p-4">
    <form
      class="w-full max-w-sm space-y-4 rounded-lg bg-white p-6 shadow"
      @submit.prevent="onSubmit"
    >
      <h1 class="text-2xl font-semibold text-gray-900">注册 alldo</h1>

      <div>
        <label class="mb-1 block text-sm font-medium text-gray-700">邮箱</label>
        <input
          v-model="email"
          type="email"
          required
          autocomplete="email"
          class="w-full rounded border border-gray-300 px-3 py-2 focus:border-blue-500 focus:outline-none"
        />
      </div>

      <div>
        <label class="mb-1 block text-sm font-medium text-gray-700">
          密码 <span class="text-xs text-gray-500">(至少 8 位)</span>
        </label>
        <input
          v-model="password"
          type="password"
          required
          minlength="8"
          autocomplete="new-password"
          class="w-full rounded border border-gray-300 px-3 py-2 focus:border-blue-500 focus:outline-none"
        />
      </div>

      <div>
        <label class="mb-1 block text-sm font-medium text-gray-700">确认密码</label>
        <input
          v-model="confirm"
          type="password"
          required
          minlength="8"
          autocomplete="new-password"
          class="w-full rounded border border-gray-300 px-3 py-2 focus:border-blue-500 focus:outline-none"
        />
      </div>

      <p v-if="error" class="text-sm text-red-600">{{ error }}</p>

      <button
        type="submit"
        :disabled="submitting"
        class="w-full rounded bg-blue-600 px-4 py-2 font-medium text-white hover:bg-blue-700 disabled:opacity-50"
      >
        {{ submitting ? '注册中...' : '注册' }}
      </button>

      <p class="text-center text-sm text-gray-600">
        已有账号?
        <RouterLink to="/login" class="text-blue-600 hover:underline">
          去登录
        </RouterLink>
      </p>
    </form>
  </div>
</template>
```

- [ ] **Step 3: Commit**

```bash
cd ..
git add frontend/src/views/LoginView.vue frontend/src/views/RegisterView.vue
git commit -m "feat(frontend): Login 与 Register 页面"
```

---

### Task 5.3: AppHeader + StatusFilter + TodoForm + TodoItem 组件

**Files:**
- Create: `frontend/src/components/AppHeader.vue`
- Create: `frontend/src/components/StatusFilter.vue`
- Create: `frontend/src/components/TodoForm.vue`
- Create: `frontend/src/components/TodoItem.vue`

- [ ] **Step 1: AppHeader**

Create `frontend/src/components/AppHeader.vue`:

```vue
<script setup lang="ts">
import { useRouter } from 'vue-router';
import { useAuthStore } from '@/stores/auth';
import { useTodosStore } from '@/stores/todos';

const router = useRouter();
const auth = useAuthStore();
const todos = useTodosStore();

function onLogout() {
  todos.reset();
  auth.logout();
  router.push('/login');
}
</script>

<template>
  <header class="border-b border-gray-200 bg-white">
    <div class="mx-auto flex max-w-3xl items-center justify-between px-4 py-3">
      <h1 class="text-lg font-semibold text-gray-900">alldo</h1>
      <div class="flex items-center gap-3 text-sm text-gray-600">
        <span v-if="auth.user?.email">{{ auth.user.email }}</span>
        <button
          class="rounded border border-gray-300 px-3 py-1 hover:bg-gray-100"
          @click="onLogout"
        >
          登出
        </button>
      </div>
    </div>
  </header>
</template>
```

- [ ] **Step 2: StatusFilter**

Create `frontend/src/components/StatusFilter.vue`:

```vue
<script setup lang="ts">
import { useTodosStore, type StatusFilter } from '@/stores/todos';

const todos = useTodosStore();

const options: { value: StatusFilter; label: string }[] = [
  { value: 'all', label: '全部' },
  { value: 'pending', label: '未完成' },
  { value: 'done', label: '已完成' },
];

function setFilter(value: StatusFilter) {
  todos.filter = value;
}
</script>

<template>
  <div class="flex gap-2">
    <button
      v-for="opt in options"
      :key="opt.value"
      class="rounded px-3 py-1 text-sm"
      :class="
        todos.filter === opt.value
          ? 'bg-blue-600 text-white'
          : 'border border-gray-300 bg-white text-gray-700 hover:bg-gray-100'
      "
      @click="setFilter(opt.value)"
    >
      {{ opt.label }}
    </button>
  </div>
</template>
```

- [ ] **Step 3: TodoForm**

Create `frontend/src/components/TodoForm.vue`:

```vue
<script setup lang="ts">
import { ref } from 'vue';
import { useTodosStore } from '@/stores/todos';
import { extractErrorMessage } from '@/api';

const todos = useTodosStore();

const title = ref('');
const description = ref('');
const error = ref('');
const submitting = ref(false);

async function onSubmit() {
  if (!title.value.trim()) {
    error.value = '标题不能为空';
    return;
  }
  error.value = '';
  submitting.value = true;
  try {
    await todos.create({
      title: title.value.trim(),
      description: description.value.trim() || undefined,
    });
    title.value = '';
    description.value = '';
  } catch (err) {
    error.value = extractErrorMessage(err);
  } finally {
    submitting.value = false;
  }
}
</script>

<template>
  <form class="space-y-2 rounded-lg bg-white p-4 shadow" @submit.prevent="onSubmit">
    <input
      v-model="title"
      type="text"
      placeholder="新待办 (标题)..."
      maxlength="200"
      class="w-full rounded border border-gray-300 px-3 py-2 focus:border-blue-500 focus:outline-none"
    />
    <textarea
      v-model="description"
      placeholder="详细描述 (可选)"
      rows="2"
      maxlength="5000"
      class="w-full rounded border border-gray-300 px-3 py-2 focus:border-blue-500 focus:outline-none"
    />
    <p v-if="error" class="text-sm text-red-600">{{ error }}</p>
    <button
      type="submit"
      :disabled="submitting"
      class="rounded bg-blue-600 px-4 py-2 text-sm font-medium text-white hover:bg-blue-700 disabled:opacity-50"
    >
      {{ submitting ? '添加中...' : '添加' }}
    </button>
  </form>
</template>
```

- [ ] **Step 4: TodoItem**

Create `frontend/src/components/TodoItem.vue`:

```vue
<script setup lang="ts">
import { useTodosStore } from '@/stores/todos';
import { extractErrorMessage } from '@/api';
import type { Todo } from '@/types/todo';
import { ref } from 'vue';

const props = defineProps<{ todo: Todo }>();
const todos = useTodosStore();
const error = ref('');

async function onToggle() {
  error.value = '';
  try {
    await todos.toggleStatus(props.todo.id);
  } catch (err) {
    error.value = extractErrorMessage(err);
  }
}

async function onDelete() {
  if (!confirm('确认删除这条待办?')) return;
  error.value = '';
  try {
    await todos.remove(props.todo.id);
  } catch (err) {
    error.value = extractErrorMessage(err);
  }
}
</script>

<template>
  <li class="flex items-start gap-3 rounded-lg bg-white p-4 shadow">
    <input
      type="checkbox"
      :checked="todo.status === 'done'"
      class="mt-1 h-5 w-5 cursor-pointer"
      @change="onToggle"
    />
    <div class="min-w-0 flex-1">
      <p
        class="text-sm font-medium"
        :class="todo.status === 'done' ? 'text-gray-400 line-through' : 'text-gray-900'"
      >
        {{ todo.title }}
      </p>
      <p
        v-if="todo.description"
        class="mt-1 whitespace-pre-wrap text-xs"
        :class="todo.status === 'done' ? 'text-gray-300' : 'text-gray-500'"
      >
        {{ todo.description }}
      </p>
      <p v-if="error" class="mt-1 text-xs text-red-600">{{ error }}</p>
    </div>
    <button
      class="text-xs text-red-600 hover:underline"
      @click="onDelete"
    >
      删除
    </button>
  </li>
</template>
```

- [ ] **Step 5: Commit**

```bash
cd ..
git add frontend/src/components/
git commit -m "feat(frontend): AppHeader / StatusFilter / TodoForm / TodoItem 组件"
```

---

### Task 5.4: TodoView (主页面组合)

**Files:**
- Create: `frontend/src/views/TodoView.vue`

- [ ] **Step 1: TodoView 主页面**

Create `frontend/src/views/TodoView.vue`:

```vue
<script setup lang="ts">
import { onMounted } from 'vue';
import AppHeader from '@/components/AppHeader.vue';
import TodoForm from '@/components/TodoForm.vue';
import StatusFilter from '@/components/StatusFilter.vue';
import TodoItem from '@/components/TodoItem.vue';
import { useTodosStore } from '@/stores/todos';

const todos = useTodosStore();

onMounted(() => {
  todos.fetchAll();
});
</script>

<template>
  <div>
    <AppHeader />

    <main class="mx-auto max-w-3xl space-y-4 px-4 py-6">
      <TodoForm />

      <div class="flex items-center justify-between">
        <StatusFilter />
        <span v-if="todos.loading" class="text-xs text-gray-500">加载中...</span>
      </div>

      <ul v-if="todos.list.length" class="space-y-2">
        <TodoItem
          v-for="todo in todos.list"
          :key="todo.id"
          :todo="todo"
        />
      </ul>
      <p v-else-if="!todos.loading" class="rounded-lg bg-white p-6 text-center text-sm text-gray-500 shadow">
        还没有待办,在上方添加一条吧。
      </p>
    </main>
  </div>
</template>
```

- [ ] **Step 2: 启动前后端做完整集成验收**

终端 1 (后端):
```bash
cd backend
pnpm start:dev
```

终端 2 (前端):
```bash
cd frontend
pnpm dev
```

浏览器打开 `http://localhost:5173`,自动跳到 `/login`。

走一遍 spec §1.2 的成功标准 (2):
- 点 "去注册" → 注册新账号 → 自动跳主页 → 看到空列表提示
- 添加一条 "买牛奶" + 描述 "低脂" → 列表出现
- 勾选切 done → 标题变灰带删除线
- 点 "已完成" filter → 只看到这条
- 点 "未完成" filter → 列表为空
- 点 "全部" filter → 看到这条
- 删除按钮 → confirm 后消失
- 登出 → 跳回登录页

**完成全部上述步骤 = MVP 主流程通过。**

- [ ] **Step 3: 越权测试 (spec §1.2 的成功标准 (3))**

打开**新隐身窗口** (避免 cookie/localStorage 冲突),访问 `http://localhost:5173`。注册账号 B,创建一条 todo。
然后在**原窗口** (账号 A):
- 刷新列表,**确认看不到 B 的 todo** (用 status=all)
- 打开浏览器 devtools → Application → Local Storage → 拿到 A 的 token
- 在 devtools Console 里执行,把 `<B_TODO_ID>` 换成 B 的某条 todo id:
  ```javascript
  fetch('http://localhost:3000/todos/<B_TODO_ID>', {
    method: 'PATCH',
    headers: {
      'Authorization': `Bearer ${localStorage.getItem('token')}`,
      'Content-Type': 'application/json'
    },
    body: JSON.stringify({ status: 'done' })
  }).then(r => console.log(r.status))
  ```
  Expected: `404` (绝不能 200)。

**两个测试都通过 = MVP 完成 (剩部署)。**

如果有问题 → 不要 commit,先回去修。

- [ ] **Step 4: Commit (假设上面都过了)**

Ctrl+C 停掉前后端两个 dev server。

```bash
cd ..
git add frontend/src/views/TodoView.vue
git commit -m "feat(frontend): TodoView 主页面整合所有组件"
```

---

## Phase 6 — 部署到生产

> **进 Phase 6 之前**:确认 Phase 5 Step 3 的两个验收**都过了**。生产环境出问题排查成本远高于本地。

### Task 6.1: 切换 TypeORM 到 migration 模式 + 生成首份 migration

**Files:**
- Create: `backend/src/data-source.ts`
- Modify: `backend/package.json` (scripts)
- Modify: `backend/src/app.module.ts`
- Create: `backend/src/migrations/` (空目录,migration 文件由 CLI 生成)

- [ ] **Step 1: 创建独立 data-source.ts (TypeORM CLI 用)**

Create `backend/src/data-source.ts`:

```typescript
import 'dotenv/config';
import { DataSource } from 'typeorm';
import { User } from './users/user.entity';
import { Todo } from './todos/todo.entity';

export default new DataSource({
  type: 'postgres',
  url: process.env.DATABASE_URL,
  entities: [User, Todo],
  migrations: ['src/migrations/*.ts'],
  synchronize: false,
});
```

- [ ] **Step 2: 加 package.json scripts**

Modify `backend/package.json` — 在 `scripts` 里加:

```json
"typeorm": "typeorm-ts-node-commonjs",
"migration:generate": "pnpm typeorm migration:generate -d src/data-source.ts",
"migration:run": "pnpm typeorm migration:run -d src/data-source.ts",
"migration:revert": "pnpm typeorm migration:revert -d src/data-source.ts"
```

- [ ] **Step 3: 安装 dotenv (data-source.ts 加载 .env 需要)**

Run (在 `backend/`):
```bash
pnpm add dotenv
pnpm add -D ts-node
```

- [ ] **Step 4: 生成首份 migration**

清理一下本地 DB,让 migration 从空库重建 (注意:**这会删掉本地数据**,生产无影响):
```bash
psql -U alldo_user -d alldo_dev -h localhost -c "DROP TABLE IF EXISTS todos CASCADE; DROP TABLE IF EXISTS users CASCADE;"
```

生成 migration:
```bash
pnpm migration:generate src/migrations/InitialSchema
```
Expected: `src/migrations/<timestamp>-InitialSchema.ts` 文件被创建。打开看一眼,应该是 CREATE TABLE users / todos 的 SQL。

- [ ] **Step 5: 应用 migration 验证**

```bash
pnpm migration:run
```
Expected: 终端打印 "Migration InitialSchema... has been executed successfully"。

进 psql 检查:
```bash
psql -U alldo_user -d alldo_dev -h localhost
```
```sql
\dt
```
Expected: 看到 `users`、`todos`、`migrations` 三张表。`\q` 退出。

- [ ] **Step 6: 把 synchronize 在生产环境关掉**

Modify `backend/src/app.module.ts` — `TypeOrmModule.forRootAsync` 的 useFactory 改成:

```typescript
useFactory: (config: ConfigService) => ({
  type: 'postgres',
  url: config.get<string>('DATABASE_URL'),
  autoLoadEntities: true,
  synchronize: false,                    // 永远 false,改用 migration
  migrations: [__dirname + '/migrations/*.{ts,js}'],
  migrationsRun: config.get<string>('NODE_ENV') === 'production',
}),
```

> **变化:** 本地开发也用 migration 了。`synchronize` 永久关掉。生产启动时 `migrationsRun: true` 自动跑未执行的 migration。

- [ ] **Step 7: 本地重启验证**

```bash
pnpm start:dev
```
Expected: 启动不报错,不会再"自动同步 schema"。前后端再走一遍 Task 5.4 Step 2 的主流程,功能应该完全一致。

Ctrl+C 停掉。

- [ ] **Step 8: Commit**

```bash
cd ..
git add backend/src/data-source.ts backend/src/migrations/ backend/src/app.module.ts backend/package.json backend/pnpm-lock.yaml
git commit -m "feat(backend): 切到 migration 模式,生成 InitialSchema"
```

---

### Task 6.2: 把代码推到 GitHub

- [ ] **Step 1: 在 GitHub 网页创建新仓库 `alldo`**

不要勾选"Initialize with README/.gitignore/license" — 我们本地已有 commit。

- [ ] **Step 2: 把 remote 加到本地仓库**

Run (在 `D:\2026\alldo`):
```bash
git remote add origin https://github.com/<你的用户名>/alldo.git
git push -u origin main
```

输入 GitHub 凭据 (如果用 HTTPS 会要求 personal access token,具体看 GitHub 提示)。

- [ ] **Step 3: 在浏览器打开仓库确认 commit 都上去了**

应该能看到截至目前所有 commit。

> **不需要 commit** — 这一 Task 没有代码改动。

---

### Task 6.3: Neon 数据库

- [ ] **Step 1: 在 https://neon.tech 注册并创建项目**

项目名:`alldo`。Region 选靠近你的(亚洲用户选 Singapore)。Postgres 版本默认即可。

- [ ] **Step 2: 拷贝 connection string**

进入项目 dashboard → Connection Details → 复制 `Connection string` (形如 `postgresql://user:pass@ep-xxx.region.aws.neon.tech/neondb?sslmode=require`)。

**保存到一个临时位置** — Task 6.4 要用。

- [ ] **Step 3: (可选) 用 psql 连一下验证**

```bash
psql "<那串 connection string>"
```
能进 `neondb=>` 提示符就 OK。`\q` 退出。

> **不需要 commit** — 没有代码改动。

---

### Task 6.4: 部署后端到 Railway

- [ ] **Step 1: 注册 Railway 并新建项目**

https://railway.app → "New Project" → "Deploy from GitHub repo" → 选 `alldo` 仓库 → 选 `backend` 作为 root directory (Railway 检测到 monorepo 会让你选)。

或在项目 Settings → Root Directory 填 `backend`。

- [ ] **Step 2: 设置环境变量**

Railway 项目 → Variables → 加:

```
DATABASE_URL = <Task 6.3 拷贝的 Neon connection string>
JWT_SECRET = <用 openssl rand -hex 32 生成一串新随机串,不能复用本地的>
JWT_EXPIRES_IN = 7d
NODE_ENV = production
CORS_ORIGIN = <暂时填占位,等 Task 6.5 拿到 Vercel URL 再回来改>
PORT = 3000
```

> **CORS_ORIGIN 现在不知道,先填 `https://placeholder-will-update.vercel.app`,Task 6.5 之后回来改。**

- [ ] **Step 3: 配置构建与启动命令**

Railway 一般会自动检测 NestJS,但保险起见在 Settings → Build & Deploy 确认:
- Install: `pnpm install`
- Build: `pnpm build`
- Start: `pnpm start:prod`

- [ ] **Step 4: 等 deploy 完成,拿后端 URL**

Deployments → 等到看到绿色 "Active" → Settings → Networking → "Generate Domain" 拿到形如 `alldo-backend-production.up.railway.app` 的 URL。

记下来,Task 6.5 要用。

- [ ] **Step 5: 验证后端在线**

```bash
curl https://<你的 railway URL>/auth/register \
  -X POST \
  -H "Content-Type: application/json" \
  -d '{"email":"prod-test@example.com","password":"password123"}'
```
Expected: `{"accessToken":"eyJ..."}`。如果 502 → 看 Railway 的 Deploy Logs。

- [ ] **Step 6: 验证 migration 跑过了**

回 Neon dashboard → SQL Editor:
```sql
SELECT * FROM migrations;
SELECT * FROM users;
```
应该看到 InitialSchema migration 记录 + 刚才注册的测试用户。

> **不需要 commit** — 没有代码改动。

---

### Task 6.5: 部署前端到 Vercel

- [ ] **Step 1: 注册 Vercel 并新建项目**

https://vercel.com → "Add New Project" → import `alldo` repo → Root Directory 填 `frontend`。

- [ ] **Step 2: Framework Preset**

Vercel 应该自动检测到 Vite。Build Command / Output Directory / Install Command 保持默认 (Vercel 会自动用 `pnpm install` + `pnpm build`,output `dist`)。

- [ ] **Step 3: 环境变量**

在 Environment Variables 加:
```
VITE_API_BASE = https://<你的 Railway 后端 URL,Task 6.4 拿到的>
```

- [ ] **Step 4: 部署**

点 Deploy。等到 ✓ 完成,拿到形如 `alldo-xxx.vercel.app` 的 URL。

- [ ] **Step 5: 回 Railway 更新 CORS_ORIGIN**

回 Railway → Variables → 把 `CORS_ORIGIN` 改为 `https://<你的 Vercel URL>`,保存。Railway 会自动 redeploy 后端。

- [ ] **Step 6: 等后端 redeploy 完后做生产端完整验收**

打开 `https://<你的 Vercel URL>` (注意是 https,不是 http)。

走一遍 spec §1.2 (2) + (3) 全部主流程 (注册、登录、CRUD、status filter、登出,以及第二账号越权检查 — 现在用两个隐身窗口)。

**全部通过 = MVP 部署完成,达到 spec §1.2 全部 Done 标准。**

> **不需要 commit** — 没有代码改动。

---

### Task 6.6: 更新 README 加生产链接

**Files:**
- Modify: `D:\2026\alldo\README.md`

- [ ] **Step 1: 在 README 末尾加生产链接**

Modify `D:\2026\alldo\README.md` — 在文件末尾追加:

```markdown

## 在线访问

- **前端**: https://<你的 Vercel URL>
- **后端 API**: https://<你的 Railway URL>
- **数据库**: Neon (alldo 项目)
```

- [ ] **Step 2: Commit + push**

```bash
git add README.md
git commit -m "docs: README 加生产链接"
git push
```

---

## Done — 你完成了第一个全栈项目

按 spec §1.2 的标准全部达标:
- ✅ 本地能跑前后端 + Postgres
- ✅ 主流程跑通
- ✅ 越权防护通过
- ✅ 生产可访问

接下来按 spec §10 选 v2 候选起步。**强烈建议在动 v2 之前先把 e2e 测试补上** (spec §8 的 v2 前置条件)。
