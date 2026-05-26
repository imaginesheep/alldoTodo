# alldo MVP — 执行清单

> 这是**进度面板**,每完成一项打勾。
> 详细代码 / 完整命令在 → [`docs/superpowers/plans/2026-05-21-alldo-mvp-implementation.md`](docs/superpowers/plans/2026-05-21-alldo-mvp-implementation.md)
> 整体设计在 → [`docs/superpowers/specs/2026-05-19-alldo-mvp-design.md`](docs/superpowers/specs/2026-05-19-alldo-mvp-design.md)

**使用方式**:照本清单顺序走;遇到不知道怎么写 / 命令记不清 → 翻 plan 对应 Task。
每个 Task 末尾标了是否需要 commit,**严格按 Task 粒度提交**。

---

## Phase 0 — 本地环境

### Task 0.1 — 安装 Postgres + pnpm  *(无 commit)*
- [x] Node 20+
- [x] pnpm
- [x] PostgreSQL 16 (Windows installer)
- [x] 创建 `alldo_user` 和 `alldo_dev` 数据库
- [x] 用 alldo_user 登录验证

### Task 0.2 — 写 README  *(commit)*
- [ ] `D:\2026\alldo\README.md`
- [ ] `git commit -m "docs: 添加项目 README"`

---

## Phase 1 — 后端脚手架

### Task 1.1 — 创建 NestJS 项目  *(commit)*
- [ ] `pnpm dlx @nestjs/cli new backend --package-manager pnpm --strict`
- [ ] 删 `backend/.git`
- [ ] 启动 `pnpm start:dev` 看 Hello World
- [ ] `pnpm add class-validator class-transformer` (ValidationPipe 运行时依赖)
- [ ] `main.ts` 加 CORS + 全局 `ValidationPipe`
- [ ] 再启动一次确认 (无 `class-validator package is missing` 错误)
- [ ] commit

### Task 1.2 — 接入 TypeORM + 环境变量  *(commit)*
- [ ] 安装 `@nestjs/typeorm typeorm pg @nestjs/config`
- [ ] 写 `backend/.env` (本地凭据,**不进 git**)
- [ ] 写 `backend/.env.example` (进 git)
- [ ] 改 `app.module.ts` 加载 ConfigModule + TypeOrmModule
- [ ] 启动验证能连 Postgres
- [ ] commit (注意 **不要 add `.env`**)

### Task 1.3 — User / Todo entity  *(commit)*
- [ ] `users/user.entity.ts`
- [ ] `todos/todo.entity.ts`
- [ ] `users/users.service.ts` + `users/users.module.ts`
- [ ] AppModule 里注册 UsersModule
- [ ] 启动,用 psql 确认 `users` / `todos` 两张表自动建好
- [ ] commit

---

## Phase 2 — Auth

### Task 2.1 — 装 auth 依赖  *(commit)*
- [ ] `pnpm add @nestjs/passport @nestjs/jwt passport passport-jwt bcrypt`
- [ ] `pnpm add -D @types/passport-jwt @types/bcrypt`
- [ ] commit

### Task 2.2 — JwtStrategy + Guard + @CurrentUser  *(commit)*
- [ ] `auth/jwt.strategy.ts`
- [ ] `auth/jwt-auth.guard.ts`
- [ ] `common/current-user.decorator.ts`
- [ ] `auth/auth.module.ts` 骨架
- [ ] AppModule 里注册 AuthModule
- [ ] 启动不报错
- [ ] commit

### Task 2.3 — Register + Login 端点  *(commit)*
- [ ] `auth/dto/register.dto.ts` + `auth/dto/login.dto.ts`
- [ ] `auth/auth.service.ts` (bcrypt + jwt.sign)
- [ ] `auth/auth.controller.ts`
- [ ] AuthModule 注册 controller + service
- [ ] 用 curl 跑 5 个测试:正常注册、重复 409、正常登录、错密码 401、短密码 400
- [ ] commit

---

## Phase 3 — Todos CRUD

### Task 3.1 — Todo DTOs  *(commit)*
- [ ] `CreateTodoDto` / `UpdateTodoDto` / `ListTodosQuery`
- [ ] 装 `@nestjs/mapped-types`
- [ ] commit

### Task 3.2 — TodosService (用户隔离)  *(commit)*
- [ ] `todos/todos.service.ts`
- [ ] **每个方法都带 `where: { user: { id: userId } }`** ← 越权防护核心
- [ ] commit

### Task 3.3 — TodosController + Module  *(commit)*
- [ ] `todos/todos.controller.ts` (5 个端点,`@UseGuards(JwtAuthGuard)`)
- [ ] `todos/todos.module.ts`
- [ ] AppModule 注册 TodosModule
- [ ] curl 跑 CRUD 主流程 (列表、新建、切 done、按 status 筛、删除、删两次 404、无 token 401)
- [ ] **越权测试**:用 A 的 token 访问 B 的 todo,必须 404 (PATCH / DELETE / GET 都测)
- [ ] commit

---

## Phase 4 — 前端脚手架

### Task 4.1 — Vue 3 项目  *(commit)*
- [ ] `pnpm create vue@latest` → 选 `frontend`、TS、Router、Pinia、ESLint、Prettier;不要 Vitest / E2E / JSX
- [ ] `pnpm install` + `pnpm dev` 验证欢迎页
- [ ] commit

### Task 4.2 — Tailwind CSS v3  *(commit)*
- [ ] `pnpm add -D tailwindcss@^3 postcss autoprefixer` + `tailwindcss init -p`
- [ ] 配 `tailwind.config.js` content paths
- [ ] `src/assets/main.css` 写 `@tailwind base/components/utilities`
- [ ] 清空 `base.css`
- [ ] 临时加个 `class="text-red-500"` 看变红;撤回
- [ ] commit

### Task 4.3 — axios + 环境变量  *(commit)*
- [ ] `pnpm add axios`
- [ ] `frontend/.env` + `frontend/.env.example`
- [ ] `src/api/index.ts` (axios 实例 + 请求拦截器 + `extractErrorMessage`)
- [ ] commit

### Task 4.4 — Auth Store + 401 拦截器  *(commit)*
- [ ] `src/types/user.ts` + `src/types/todo.ts`
- [ ] `src/stores/auth.ts` (token + user 都持久化到 localStorage)
- [ ] `src/main.ts` 挂 401 响应拦截器 (在 Pinia install 之后)
- [ ] commit

### Task 4.5 — Todos Store  *(commit)*
- [ ] `src/stores/todos.ts` (list / filter / fetchAll / create / update / toggleStatus / remove / reset)
- [ ] commit

---

## Phase 5 — 页面与组件

### Task 5.1 — Router + 守卫 + 清 demo  *(commit)*
- [ ] 重写 `src/router/index.ts`,加 `beforeEach` 守卫
- [ ] 删默认 `HomeView` / `AboutView` / `icons` / `HelloWorld` 等
- [ ] 清空 `App.vue` 为最小 `<RouterView />` 骨架
- [ ] commit

### Task 5.2 — Login + Register 页面  *(commit)*
- [ ] `views/LoginView.vue`
- [ ] `views/RegisterView.vue` (含两次密码确认校验)
- [ ] commit

### Task 5.3 — 4 个组件  *(commit)*
- [ ] `components/AppHeader.vue` (email + 登出)
- [ ] `components/StatusFilter.vue` (all/pending/done 三按钮)
- [ ] `components/TodoForm.vue`
- [ ] `components/TodoItem.vue` (勾选 + 删除 + confirm)
- [ ] commit

### Task 5.4 — TodoView 整合 + 完整验收  *(commit)*
- [ ] `views/TodoView.vue` (`onMounted` 调 `fetchAll`)
- [ ] 终端 1 跑后端,终端 2 跑前端 `pnpm dev`
- [ ] **主流程**:注册 → 登录 → 新建 → 切 done → filter 切换 → 删除 → 登出
- [ ] **越权**:新隐身窗口注册账号 B,在 A 浏览器 devtools console 用 A 的 token PATCH B 的 todo → 必须 404
- [ ] **两个都过了才** commit

---

## Phase 6 — 部署

### Task 6.1 — 切 Migration 模式  *(commit)*
- [ ] `src/data-source.ts` (TypeORM CLI 用)
- [ ] `package.json` 加 `migration:generate / run / revert` 三条 scripts
- [ ] 装 `dotenv` + `ts-node` (-D)
- [ ] DROP 本地表 → `pnpm migration:generate src/migrations/InitialSchema`
- [ ] `pnpm migration:run`,psql 看到 migrations 表
- [ ] `app.module.ts` 把 `synchronize` 永久关掉,改用 `migrationsRun`
- [ ] 本地重启验证一切正常
- [ ] commit

### Task 6.2 — 推 GitHub  *(无 commit)*
- [ ] GitHub 网页新建 `alldo` 仓库 (**不要勾**默认文件)
- [ ] `git remote add origin ...` + `git push -u origin main`

### Task 6.3 — Neon 数据库  *(无 commit)*
- [ ] neon.tech 注册 + 新项目 `alldo`,Region Singapore
- [ ] 拷 connection string 保存好
- [ ] (可选) psql 连一下验证

### Task 6.4 — Railway 部署后端  *(无 commit)*
- [ ] New Project → from GitHub `alldo` → Root Directory = `backend`
- [ ] 配 env 变量:`DATABASE_URL` (Neon) / `JWT_SECRET` (新生成的) / `JWT_EXPIRES_IN` / `NODE_ENV=production` / `CORS_ORIGIN` (**先填占位**) / `PORT=3000`
- [ ] 等 Active → Generate Domain 拿 URL
- [ ] curl POST `/auth/register` 验证后端在线 + Neon 看到 migration 已跑

### Task 6.5 — Vercel 部署前端 + 回填 CORS  *(无 commit)*
- [ ] Add New Project → import `alldo` → Root Directory = `frontend`
- [ ] env 变量:`VITE_API_BASE = <Railway URL>`
- [ ] Deploy 拿 Vercel URL
- [ ] 回 Railway 把 `CORS_ORIGIN` 改成 Vercel URL,等 redeploy
- [ ] 浏览器开 Vercel URL,走一遍**主流程 + 越权**

### Task 6.6 — README 加生产链接  *(commit + push)*
- [ ] 在 README 末尾追加 Vercel / Railway / Neon 链接
- [ ] `git commit -m "docs: README 加生产链接"` + `git push`

---

## 完成标准

全部打勾,且 spec §1.2 的四条 Done 标准全部命中:
1. 本地 `backend` + `frontend` 双 dev server 能跑
2. 主流程走通 (注册 / 登录 / CRUD / filter / 登出)
3. 越权返 404 (不 200 不 403)
4. Vercel 生产 URL 上以上三条都能复现

完成后 → 看 spec §10 v2 候选,**动 v2 前先补 e2e 测试**。
