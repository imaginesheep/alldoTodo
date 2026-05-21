# alldo MVP 设计文档

- **创建日期**: 2026-05-19
- **项目**: alldo — 个人 todo / 笔记应用 (用户的第一个全栈项目)
- **本文档范围**: MVP (最小可用版本)
- **下一步**: 通过本文档后,进入 writing-plans 产出可执行的实施计划

## 1. 目标与成功标准

### 1.1 项目目标

用户是一名前端开发者 (Vue / Nuxt 背景),希望通过本项目完成"前端 → 全栈"的转型。
本项目的**学习目标**优先于产品目标:

- 亲手走通一条数据从浏览器表单 → HTTP → NestJS → TypeORM → PostgreSQL → 返回浏览器的完整链路
- 理解后端"分层架构 (Controller / Service / Module / Repository)"心智模型,且这套模型与 Java/Spring 的概念高度对应,便于未来迁移
- 体验一次完整的"本地开发 → 云端部署"流程
- 在受控范围内首次实践 JWT 多用户隔离

### 1.2 MVP 成功标准 (Definition of Done)

满足以下**全部**条件才算 MVP 完成:

1. **本地可运行**: `backend` 与 `frontend` 两个目录各自 `pnpm dev` 启动,本地 PostgreSQL 服务已建库,迁移 / 同步已执行。
2. **主流程可用**: 注册新账号 → 登录 → 看到空列表 → 新建 todo (title + 可选 description) → 列表中能看到 → 勾选切换 done / pending → 切换 filter (all / pending / done) → 删除 → 登出。
3. **越权防护通过**:
   - 浏览器 A 注册账号 A,创建 todo;浏览器 B 注册账号 B,**确认看不到 A 的 todo**。
   - 用 B 的 token 直接 `PATCH /todos/<a-todo-id>` 与 `DELETE /todos/<a-todo-id>`,**必须返回 404** (不能返回 200,也不应返回 403)。
4. **部署到生产**: 前端部署到 Vercel,后端部署到 Railway,数据库使用 Neon。生产 URL 上能完整跑通第 2、3 条所有流程。

**部署是 MVP 的一部分** — 跑不到生产不算练完全栈。

## 2. 技术栈

| 层 | 选型 | 理由 (摘要) |
|---|---|---|
| 前端框架 | Vue 3 + Vite + TypeScript | 用户既有专长,聚焦学习重心在后端 |
| 前端状态 | Pinia | Vue 官方推荐,标准答案,学习投资可复用 |
| 前端样式 | Tailwind CSS | 速度与发挥空间的平衡点;不引 UI 组件库,避免"管理后台脸" |
| HTTP 客户端 | axios | 拦截器机制成熟,JWT / 401 处理简洁 |
| 后端框架 | NestJS (TypeScript) | 提供 Spring 风格分层架构,心智模型可迁移到 Java |
| ORM | TypeORM | 装饰器风格,概念上与 Spring Data JPA 一对一对应 |
| 数据库 | PostgreSQL | 主流关系型数据库,生态完整 |
| 认证 | JWT (无 refresh token) | MVP 简化,v2 再考虑生产级方案 |
| 密码哈希 | bcrypt (cost = 10) | 行业默认 |
| 本地 DB | Windows 本地直装 PostgreSQL | 用户选择;不引 Docker 依赖 |
| 部署 | Vercel (FE) + Railway (BE) + Neon (DB) | 三家都有免费档,昨日会话已确认 |

### 2.1 关键非选项 (明确不做)

- **不引 Docker** (用户偏好本地直装)
- **不引 pnpm workspace / Turborepo** — 用最朴素的 monorepo,等遇到"前后端类型不同步"的真实痛点再升级
- **不引 TanStack Query** — 单列表场景用不上,Pinia 自己管 server state 足够
- **不写自动化测试** — MVP 阶段以手动验收为主 (见 §8)
- **不引自定义全局异常过滤器** — NestJS 默认行为已经足够 (见 §7)

## 3. 项目结构

```
D:\2026\alldo\
├── frontend\                  # Vue 3 SPA
│   ├── src\
│   │   ├── api\               # axios 实例 + 各资源请求函数
│   │   ├── stores\            # Pinia: auth.ts, todos.ts
│   │   ├── views\             # 路由级页面: LoginView, RegisterView, TodoView
│   │   ├── components\        # 复用组件: TodoItem, TodoForm, StatusFilter, AppHeader
│   │   ├── router\            # Vue Router + 登录守卫
│   │   ├── types\             # 与后端契约一致的 TS 类型 (手动维护)
│   │   └── main.ts
│   ├── tailwind.config.js
│   ├── vite.config.ts
│   └── package.json
│
├── backend\                   # NestJS API
│   ├── src\
│   │   ├── auth\              # AuthController, AuthService, JwtAuthGuard, JwtStrategy, dto
│   │   ├── users\             # User entity, UsersService
│   │   ├── todos\             # Todo entity, TodosController, TodosService, dto
│   │   ├── common\            # @CurrentUser 装饰器等
│   │   ├── app.module.ts      # 根 Module:注册 TypeOrmModule + 子 Module
│   │   └── main.ts            # bootstrap NestJS:全局 ValidationPipe、CORS
│   └── package.json
│
├── docs\
│   └── superpowers\specs\
│       └── 2026-05-19-alldo-mvp-design.md   # 本文档
│
└── README.md
```

### 3.1 一次请求的生命周期 (心智模型)

```
[用户] 点 "新建" 按钮
   ↓
[Vue 组件 onSubmit] → [Pinia todosStore.create()]
   ↓
[axios] POST http://localhost:3000/todos (Authorization: Bearer <jwt>)
   ↓
────── 后端进程 ──────
[NestJS HTTP server]
   ↓
[JwtAuthGuard]   校验 token,把 user 挂到 request 上
   ↓
[ValidationPipe] 用 CreateTodoDto 校验 body
   ↓
[TodosController.create()]
   ↓
[TodosService.create()]   组装 entity,调 repository
   ↓
[TypeORM Repository]      生成 INSERT SQL
   ↓
[PostgreSQL]              落盘,返回新行
   ↓
[Service → Controller]    返回 Todo 对象,序列化为 JSON
   ↓
────── 回到前端 ──────
[axios resolve] → [Pinia store] 把新 todo unshift 进 list
   ↓
[Vue 响应式]   模板自动重渲染
```

## 4. 数据模型

### 4.1 表结构

```sql
-- users
id              uuid          PRIMARY KEY
email           varchar(255)  UNIQUE NOT NULL
password_hash   varchar(255)  NOT NULL
created_at      timestamptz   NOT NULL DEFAULT now()

-- todos
id              uuid          PRIMARY KEY
user_id         uuid          NOT NULL REFERENCES users(id) ON DELETE CASCADE
title           varchar(200)  NOT NULL
description     text          NULL
status          varchar(16)   NOT NULL DEFAULT 'pending'   -- 'pending' | 'done'
created_at      timestamptz   NOT NULL DEFAULT now()
```

### 4.2 设计决策与理由

- **email 作登录凭证 (而非 username)**: email 字段未来可承接邮件提醒、找回密码等功能;username 大概率永远只是登录用,留之无用。MVP 不发邮件,但留下这条路。
- **`password_hash` 命名而非 `password`**: 命名上自我提醒"数据库中绝不存明文",强制走 bcrypt。
- **`status` 用字符串枚举而非 boolean**: 为 v2 留扩展口 (可能加 `in_progress` / `archived`)。代价仅多几字节,但避免未来的字段类型迁移。
- **外键 `ON DELETE CASCADE`**: 用户删号时由数据库自动级联删除其 todos,而非应用代码手动遍历删除。RDBMS 参照完整性的标准实践。
- **UUID 主键而非自增整数**: 避免在 URL 中泄露用户/数据量等业务情报,且为未来分库做准备。代价是索引体积稍大,小项目无感。

### 4.3 TypeORM Entity 形状

```typescript
// users/user.entity.ts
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

// todos/todo.entity.ts
@Entity('todos')
export class Todo {
  @PrimaryGeneratedColumn('uuid')
  id: string;

  @Column({ length: 200 })
  title: string;

  @Column({ type: 'text', nullable: true })
  description: string | null;

  @Column({ default: 'pending' })
  status: 'pending' | 'done';

  @CreateDateColumn({ name: 'created_at' })
  createdAt: Date;

  @ManyToOne(() => User, (user) => user.todos, { onDelete: 'CASCADE' })
  @JoinColumn({ name: 'user_id' })
  user: User;
}
```

### 4.4 Schema 同步方式 (MVP)

MVP 阶段使用 TypeORM 的 `synchronize: true` (仅在本地开发环境),让 entity 改动自动反映到数据库,降低学习曲线。

**生产部署前必须切换为 migration 模式** (`synchronize: false`),并生成首份 migration 提交到仓库。这是部署任务的一部分。

## 5. API 设计

### 5.1 端点清单

```
认证 (无需 token)
─────────────────────────────────────────────────────────────
POST  /auth/register     body: { email, password }     → { accessToken }
POST  /auth/login        body: { email, password }     → { accessToken }

Todo (需要 token,由 JwtAuthGuard 保护)
─────────────────────────────────────────────────────────────
GET    /todos?status=pending|done|all   → Todo[]
POST   /todos                            body: { title, description? }              → Todo
GET    /todos/:id                                                                     → Todo
PATCH  /todos/:id                        body: { title?, description?, status? }    → Todo
DELETE /todos/:id                                                                     → 204 No Content
```

`status` 查询参数省略时默认为 `all`。

### 5.2 关键约定

- **PATCH 而非 PUT**: 客户端只发"想改的字段",NestJS 用 `PartialType(CreateTodoDto)` 派生 UpdateDto。
- **用户隔离**: 所有 `/todos` 查询在 Service 层强制带 `where: { user: { id: currentUserId } }`。**单条访问也走这条约束** — 即使 todo id 是已知的,B 用户访问 A 的 todo 也返回 404 (不返回 403,避免泄露"此 id 存在"的信息)。
- **错误响应统一形状** (NestJS 默认):
  ```json
  { "statusCode": 404, "message": "Todo not found", "error": "Not Found" }
  ```

### 5.3 认证流程

```
POST /auth/register { email, password }
  ↓
AuthService.register
  ↓ 检查 email 是否已存在 → 重复抛 ConflictException (409)
  ↓ bcrypt.hash(password, 10)
  ↓ usersRepo.save({ email, passwordHash })
  ↓ jwt.sign({ sub: user.id }, JWT_SECRET, { expiresIn: '7d' })
  ↓
返回 { accessToken: "eyJ..." }

POST /auth/login { email, password }
  ↓
AuthService.login
  ↓ 按 email 查 user,找不到抛 UnauthorizedException (401)
  ↓ bcrypt.compare,失败抛 UnauthorizedException (401)
  ↓ 同上签发 JWT
  ↓
返回 { accessToken }
```

**注意**: 登录失败统一返 401 "Invalid credentials",**不区分** "email 不存在" 与 "密码错误",防止枚举攻击。

### 5.4 DTO 校验 (class-validator)

```typescript
// auth/dto/register.dto.ts
export class RegisterDto {
  @IsEmail()
  email: string;

  @IsString()
  @MinLength(8)
  @MaxLength(72)        // bcrypt 输入上限
  password: string;
}

// todos/dto/create-todo.dto.ts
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

// todos/dto/update-todo.dto.ts
export class UpdateTodoDto extends PartialType(CreateTodoDto) {
  @IsOptional()
  @IsIn(['pending', 'done'])
  status?: 'pending' | 'done';
}
```

`main.ts` 注册 `app.useGlobalPipes(new ValidationPipe({ whitelist: true, transform: true }))` — DTO 校验由框架统一处理,Controller / Service 内不再做参数校验。

### 5.5 JWT 存储 (前端)

- MVP: `localStorage` (实现简单,可被同域 XSS 偷走,但 MVP 无第三方脚本接入,风险可控)
- v2 候选: 切换为 httpOnly cookie + CSRF token

## 6. 前端结构

### 6.1 路由

| 路径 | 组件 | 访问规则 |
|---|---|---|
| `/login` | LoginView | 未登录;已登录访问会重定向到 `/` |
| `/register` | RegisterView | 同上 |
| `/` | TodoView | 需登录;未登录重定向到 `/login` |
| `/*` | (兜底) | 按登录态走 `/` 或 `/login` |

```typescript
// router/index.ts
router.beforeEach((to) => {
  const auth = useAuthStore();
  const requiresAuth = to.meta.requiresAuth ?? true;
  if (requiresAuth && !auth.isLoggedIn) return '/login';
  if (!requiresAuth && auth.isLoggedIn) return '/';
});
```

### 6.2 Pinia Stores

**`stores/auth.ts`**

```typescript
export const useAuthStore = defineStore('auth', () => {
  const token = ref<string | null>(localStorage.getItem('token'));
  const user = ref<{ id: string; email: string } | null>(null);

  const isLoggedIn = computed(() => !!token.value);

  async function login(email: string, password: string) {
    const { data } = await api.post('/auth/login', { email, password });
    token.value = data.accessToken;
    localStorage.setItem('token', data.accessToken);
  }

  async function register(email: string, password: string) {
    const { data } = await api.post('/auth/register', { email, password });
    token.value = data.accessToken;
    localStorage.setItem('token', data.accessToken);
  }

  function logout() {
    token.value = null;
    user.value = null;
    localStorage.removeItem('token');
  }

  return { token, user, isLoggedIn, login, register, logout };
});
```

**`stores/todos.ts`**

```typescript
export const useTodosStore = defineStore('todos', () => {
  const list = ref<Todo[]>([]);
  const filter = ref<'all' | 'pending' | 'done'>('all');
  const loading = ref(false);

  async function fetchAll() {
    loading.value = true;
    try {
      const { data } = await api.get('/todos', { params: { status: filter.value } });
      list.value = data;
    } finally { loading.value = false; }
  }

  async function create(payload: { title: string; description?: string }) {
    const { data } = await api.post('/todos', payload);
    list.value.unshift(data);
  }

  async function toggleStatus(id: string) {
    const todo = list.value.find((t) => t.id === id);
    if (!todo) return;
    const next = todo.status === 'pending' ? 'done' : 'pending';
    const { data } = await api.patch(`/todos/${id}`, { status: next });
    Object.assign(todo, data);
  }

  async function remove(id: string) {
    await api.delete(`/todos/${id}`);
    list.value = list.value.filter((t) => t.id !== id);
  }

  watch(filter, fetchAll);

  return { list, filter, loading, fetchAll, create, toggleStatus, remove };
});
```

### 6.3 axios 实例

```typescript
// api/index.ts
export const api = axios.create({ baseURL: import.meta.env.VITE_API_BASE });

api.interceptors.request.use((cfg) => {
  const token = localStorage.getItem('token');
  if (token) cfg.headers.Authorization = `Bearer ${token}`;
  return cfg;
});

api.interceptors.response.use(
  (res) => res,
  (err) => {
    if (err.response?.status === 401) {
      useAuthStore().logout();
      router.push('/login');
    }
    return Promise.reject(err);
  },
);
```

### 6.4 组件粒度

```
views/
├── LoginView.vue       email + password 表单,链接切到 /register
├── RegisterView.vue    email + password + 确认密码,链接切到 /login
└── TodoView.vue        主页面;组合以下:
    ├── AppHeader      显示当前 email + 登出按钮
    ├── TodoForm       新建 (title + description) 输入框 + 提交
    ├── StatusFilter   三按钮 (all / pending / done)
    └── TodoList       v-for 渲染多个 TodoItem
        └── TodoItem  显示 title + description 摘要 + 状态勾选框 + 删除按钮
```

### 6.5 共享类型 (MVP 不做共享包,两端手动维护)

```typescript
// frontend/src/types/todo.ts
export interface Todo {
  id: string;
  title: string;
  description: string | null;
  status: 'pending' | 'done';
  createdAt: string;     // ISO 8601 字符串 (JSON 序列化后)
}
```

后端 entity 字段保持一致。MVP 阶段双方各抄一份,感受过"两边类型可能漂移"的痛点后,v2 再升级到 pnpm workspace 共享 types。

## 7. 错误处理

### 7.1 后端

- 业务异常使用框架内置 HTTP 异常类:`NotFoundException`、`UnauthorizedException`、`ConflictException`、`BadRequestException` 等。
- DTO 校验失败由全局 `ValidationPipe` 自动转 400 + 字段级错误描述。
- 未捕获异常由框架默认处理,返 500 + 写堆栈到 stdout。
- **不写自定义全局异常过滤器** (过早工程化)。

### 7.2 前端

- 401 响应在 axios 响应拦截器统一处理:清 token + 跳 `/login`。
- 表单提交错误由组件局部 `try/catch` 捕获,在表单下方用 `<p v-if="error">{{ error }}</p>` 显示。
- **不引全局 toast / 通知组件** (MVP 用最朴素的红字提示就够)。

## 8. 测试策略

**MVP 不写自动化测试。**

理由:
- 用户为首次接触后端业务代码;同时引入 Jest + supertest + Vitest 学习负担过重,会稀释主线学习目标。
- TypeScript + DTO 校验 + NestJS 框架约束已经挡掉了大部分低级错。
- MVP 体量小,手动验收 (走一遍 §1.2 的成功标准) 反馈更快、成本更低。

**手动验收脚本** (取代自动化测试):
执行 §1.2 中的 (2) 主流程与 (3) 越权防护两项,通过 = MVP 完成。

**v2 前置条件**: 在 categories / due_date / priority 任何 v2 特性开始之前,必须先补:
- 至少 1 个 e2e 测试,覆盖"注册 → 登录 → CRUD → 登出"主流程
- 至少 1 个针对越权防护的集成测试

## 9. 范围外 (MVP 不做)

以下项目**有意**不做,避免无意识 scope creep:

- 邮箱验证、密码找回、OAuth (Google / GitHub 登录)
- 任何邮件 / 短信 / 推送通知
- 密码修改、改 email、删账号的 UI (DB 上 `ON DELETE CASCADE` 已就位,但 UI 不暴露)
- 子任务、标签 (永久砍掉,昨日决定)
- Refresh token / token 撤销 / 多设备登录管理
- 国际化、暗色模式、移动端响应式优化
- Docker 化、CI/CD 流水线、监控、日志聚合
- 自动化测试

## 10. v2 候选清单 (按建议顺序)

1. **Categories** — 新增表与外键 (User → Categories → Todos),前端引入分类侧栏
2. **Due date + 列表排序** — 顺便引入 `updated_at` 字段,**借此体验一次 TypeORM migration 流程**
3. **Priority** (low / medium / high 枚举)
4. **共享 types 包** — 升级到 pnpm workspace,前后端类型同源
5. **生产级 JWT** — 切 httpOnly cookie + CSRF token + refresh token
6. **首批 e2e 测试** — Playwright

## 11. 部署目标 (在 MVP 完成的定义内)

| 层 | 平台 | 说明 |
|---|---|---|
| 前端 | Vercel | 直接关联 GitHub 仓库,从 `frontend` 子目录构建。环境变量 `VITE_API_BASE` 指向后端 URL。 |
| 后端 | Railway | 同样从 `backend` 子目录部署。环境变量:`DATABASE_URL`、`JWT_SECRET`、`CORS_ORIGIN` (= Vercel URL)。 |
| 数据库 | Neon | 创建项目 → 拿 connection string 填到 Railway 的 `DATABASE_URL`。 |
| 数据库初始化 | TypeORM migration | 部署前生成首份 migration,Railway 启动脚本中执行 `migration:run`。 |

CORS:后端 `main.ts` 启用 `app.enableCors({ origin: process.env.CORS_ORIGIN, credentials: false })`。

## 12. 风险与已知未决

- **CORS 与 cookie**: MVP 用 `Bearer` token + `localStorage`,所以 `credentials: false` 即可。如果 v2 改用 httpOnly cookie,CORS 配置需要重做。
- **bcrypt 在 Railway 免费档的冷启动开销**: 单次哈希 ~100ms,影响 register / login 响应,但对低 QPS 个人项目无感。
- **Neon 免费档自动休眠**: 数据库空闲超时后会冷启动,首次请求可能 1-2 秒延迟。这是个人项目可接受的代价。
- **JWT_SECRET 管理**: 本地用 `.env` (加入 `.gitignore`),生产用 Railway 环境变量。**不能** commit 到仓库。

---

**本文档完。** 通过审阅后,进入 writing-plans 产出可执行的实施步骤计划。
