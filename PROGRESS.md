# alldo — 当前进度快照

**更新时间**: 2026-05-29

**中断原因**: 你需要暂停工作,下次继续时从本文档恢复上下文。

---

## 已完成部分

### Phase 0 — 本地环境 ✓
- Postgres 16 已装,`alldo_dev` 数据库 + `alldo_user` 已建
- pnpm 已装
- README.md 与 todo.md 已写并提交

### Phase 1 — 后端脚手架 ✓ (99%)
- Task 1.1: NestJS 项目已创建,CORS + ValidationPipe 已启用
- Task 1.2: TypeORM + ConfigModule 已集成,`.env` 本地配置好,`.env.example` 进仓库
- Task 1.3: User/Todo entity + UsersService 已写,**UsersModule 已注册**

**未提交**: `backend/src/todos/todos.module.ts` — 修复 Entity metadata 错误时新建的 Todo entity 骨架模块,见下文"修复事项"。

### Plan 已修的两个 bug
- `class-validator`/`class-transformer` install 时机已从 Task 2.1 挪到 Task 1.1 (commit `cb3b89a`)
- plan 文件已同步更新

---

## 下次继续从这里开始

### 立即要做: 提交 TodosModule 骨架 (补完 Task 1.3)

```bash
cd D:\2026\alldo
git add backend/src/todos/todos.module.ts backend/src/app.module.ts
git commit -m "feat(backend): 定义 User/Todo entity 与 UsersService"
```

> 注:`app.module.ts` 在修复时改过 (加了 `TodosModule` import),一起提交。

验证 commit 成功后,**Phase 1 正式完成**。

---

### 下一步: Phase 2 — Auth

从 **Task 2.1** 开始:

| Task | 内容 | commit? |
|---|---|---|
| 2.1 | 装 auth 依赖 (passport/jwt/bcrypt 等) | 是 |
| 2.2 | JwtStrategy + Guard + @CurrentUser 装饰器 | 是 |
| 2.3 | Register + Login 端点 + DTO 校验 + curl 测试 | 是 |

**提醒**: Task 2.3 的 curl 测试很重要,5 个命令全跑通才算完。建议直接从 plan 复制命令。

---

## 已知的待修复事项 (plan 未同步,手动执行)

### 1. TodosModule 骨架已建,但 plan 里没写

修复:把 `backend/src/todos/todos.module.ts` (最小骨架,只注册 Todo entity) 加进 **Task 1.3** 的步骤列表,**移到 Task 3.3 之前**。Task 3.3 改为"扩展 TodosModule 加 service/controller"。

你可以在下次继续时顺手改 plan + todo.md,一个 `docs: 修正 plan` 小 commit。要不要让 Claude 下次自动帮你改? 跟它说一句:"先把 plan 里关于 TodosModule 的步骤修正一下"。

---

## Git 状态

当前分支:`main`

最近 5 个 commit:
```
340f48f feat(backend): 定义 User/Todo entity 与 UsersService
21f594e feat(backend): 集成 TypeORM 与 ConfigModule,本地连 Postgres
2996d36 feat(backend): 用 NestJS CLI 初始化后端,启用 CORS 和全局 ValidationPipe
cb3b89a docs: 修正 plan — class-validator/transformer 装在 Task 1.1
0cce094 docs: 添加 README 与执行清单 todo.md
```

未提交文件:
```
?? backend/src/todos/todos.module.ts
```

---

## 文件导航

- **进度面板**: `todo.md` (打勾用)
- **完整 plan**: `docs/superpowers/plans/2026-05-21-alldo-mvp-implementation.md` (代码/命令在这)
- **设计文档**: `docs/superpowers/specs/2026-05-19-alldo-mvp-design.md` (架构/取舍记录)
- **本文档**: `PROGRESS.md` (快照,下次继续时先看这里)

---

## 快速恢复命令

下次回来工作时:

```bash
cd D:\2026\alldo

# 1. 看一眼当前状态
git log --oneline -5
git status

# 2. 如果上面显示 `?? backend/src/todos/todos.module.ts`,执行:
git add backend/src/todos/todos.module.ts backend/src/app.module.ts
git commit -m "feat(backend): 定义 User/Todo entity 与 UsersService"

# 3. 验证后端还能起来
cd backend
pnpm start:dev

# 4. 看到 "successfully started" → Ctrl+C → 进 Task 2.1
```

---

## 心智模型备忘

### 后端分层 (你已经写过的部分)
```
backend/src/
├── main.ts          ← 入口,配 CORS + ValidationPipe
├── app.module.ts    ← 根模块,注册 ConfigModule + TypeOrmModule + 子模块
├── users/
│   ├── user.entity.ts        ← User 表的 TS 表示
│   ├── users.service.ts      ← 业务逻辑 (findByEmail / create)
│   └── users.module.ts        ← NestJS 模块,暴露 UsersService
└── todos/
    ├── todo.entity.ts        ← Todo 表的 TS 表示
    └── todos.module.ts        ← 骨架,只注册 Todo entity (扩展等 Task 3.3)
```

### TypeORM 的 autoLoadEntities 机制
- `forRoot()` 里写 `autoLoadEntities: true` = 自动扫描各模块通过 `forFeature([Entity])` 注册的实体
- **每个 entity 必须有某个 Module 用 `forFeature` 注册它**,否则 TypeORM 不认识
- 这就是为什么 Todo entity 要在 TodosModule 里注册,哪怕 TodoModule 暂时还没有 service/controller

### .env vs .env.example
- `.env` = 本地实际值,**不进 git** (含密码等敏感信息)
- `.env.example` = 模板,**进 git**,字段名一样,值是占位/说明
- 下次在**新机器**上 clone 仓库时:`cp .env.example .env`,然后填真实值

---

## 问题? 恢复时这样问 Claude

"**我在 alldo 项目,上次到 Phase 1 Task 1.3,先帮我恢复一下**" — 把这句话贴给它,它会帮你快速对齐上下文。
