# alldo

个人 todo / 笔记应用 — 第一个全栈练手项目。

- **执行清单**: [todo.md](todo.md)
- **设计文档**: [docs/superpowers/specs/2026-05-19-alldo-mvp-design.md](docs/superpowers/specs/2026-05-19-alldo-mvp-design.md)
- **实施计划**: [docs/superpowers/plans/2026-05-21-alldo-mvp-implementation.md](docs/superpowers/plans/2026-05-21-alldo-mvp-implementation.md)

## 技术栈

- **前端**: Vue 3 + Vite + TypeScript + Pinia + Vue Router + Tailwind CSS + axios
- **后端**: NestJS + TypeORM
- **数据库**: PostgreSQL 16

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
