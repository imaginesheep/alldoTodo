# alldo — 当前进度快照

**更新时间**: 2026-05-29

**中断原因**: 暂停工作,下次继续时从本文档恢复上下文。

---

## 已完成部分

### Phase 0 — 本地环境 ✓
- Postgres 16 已装,`alldo_dev` 数据库 + `alldo_user` 已建
- pnpm 已装
- README.md 与 todo.md 已写并提交

### Phase 1 — 后端脚手架 ✓
- Task 1.1: NestJS 项目已创建,CORS + ValidationPipe 已启用
- Task 1.2: TypeORM + ConfigModule 已集成,`.env` 本地配置好,`.env.example` 进仓库
- Task 1.3: User/Todo entity + UsersService + TodosModule 骨架全部完成并提交

### Plan 已修的两个 bug
- `class-validator`/`class-transformer` install 时机已从 Task 2.1 挪到 Task 1.1 (commit `cb3b89a`)
- plan 文件已同步更新

---

## 下一步: Phase 2 — Auth

从 **Task 2.1** 开始:

| Task | 内容 | commit? |
|---|---|---|
| 2.1 | 装 auth 依赖 (passport/jwt/bcrypt 等) | 是 |
| 2.2 | JwtStrategy + Guard + @CurrentUser 装饰器 | 是 |
| 2.3 | Register + Login 端点 + DTO 校验 + curl 测试 | 是 |

**提醒**: Task 2.3 的 curl 测试很重要,5 个命令全跑通才算完。建议直接从 plan 复制命令。

---

## Git 状态

当前分支:`main`

最近 5 个 commit:
```
4251afe fix(backend): 补充 TodosModule 骨架注册 Todo entity
b2d0b77 docs: 添加进度快照 PROGRESS.md
340f48f feat(backend): 定义 User/Todo entity 与 UsersService
21f594e feat(backend): 集成 TypeORM 与 ConfigModule,本地连 Postgres
2996d36 feat(backend): 用 NestJS CLI 初始化后端,启用 CORS 和 全局 ValidationPipe
```

工作区: 干净 (无未提交文件)

---

## 文件导航

- **进度面板**: `todo.md` (打勾用)
- **完整 plan**: `docs/superpowers/plans/2026-05-21-alldo-mvp-implementation.md` (代码/命令在这)
- **设计文档**: `docs/superpowers/specs/2026-05-19-alldo-mvp-design.md` (架构/取舍记录)
- **本文档**: `PROGRESS.md` (快照,下次继续时先看这里)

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

### .env vs .env.example
- `.env` = 本地实际值,**不进 git** (含密码等敏感信息)
- `.env.example` = 模板,**进 git**,字段名一样,值是占位/说明

---

## 下次回来执行

```bash
cd D:\2026\alldo
# 1. 看一眼 PROGRESS.md
cat PROGRESS.md

# 2. 进 Phase 2,从 Task 2.1 开始
# 照 plan 或 todo.md 走就行
```

**走好。下次回来直接说 "继续 alldo,Phase 2" 就行。**
