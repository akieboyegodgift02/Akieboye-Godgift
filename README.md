# Hi, I'm Akieboye Godgift 👋

I'm a 300-level Software Engineering student at the University of Delta (UNIDEL) focused on backend systems, fintech infrastructure, and security engineering.
I build concurrency-safe APIs in TypeScript and PostgreSQL—designing double-entry ledgers, idempotent workflows, deadlock-free transactions, and audit-ready controls.
Open to paid **backend, fintech, or security engineering internships**.

---

## Featured Projects

### [ledger](https://github.com/akieboyegodgift02/ledger) — Wallet & Payment Ledger API · [Live Demo](https://ledger-beige-alpha.vercel.app)
`TypeScript` · `Fastify` · `PostgreSQL` · `Argon2` · `JWT`
- True **double-entry accounting** with immutable `ledger_entries` summing to zero and `BigInt` balance derivation.
- **Two-layer idempotency** (in-transaction lookup + PostgreSQL `23505` unique-constraint fallback) on deposits and transfers.
- Ordered `SELECT ... FOR UPDATE` row locking to prevent double-spending and deadlocks, plus a PostgreSQL **transactional outbox worker** using `FOR UPDATE SKIP LOCKED`.

### [fintech-wallet-api](https://github.com/akieboyegodgift02/fintech-wallet-api) — Concurrency-Safe Digital Wallet API · [Live Swagger Docs](https://fintech-wallet-api-three.vercel.app/api/docs)
`TypeScript` · `NestJS` · `PostgreSQL` · `TypeORM` · `Swagger` · `Jest`
- Atomic deposits and P2P transfers with pessimistic row locking, deterministic lock ordering, retry on `40P01`/`40001`, whole-cent math, and DB `CHECK` constraints.
- Correlated `DEBIT`/`CREDIT` ledger records with `correlationId` + `balanceAfter` snapshots, `GET /wallet` & paginated `GET /wallet/transactions`, and Swagger UI (`/api/docs`).
- **Lock-serialized rule-based fraud screening** (single-transfer cap, per-minute velocity, 24-hour volume) tested alongside concurrent overspend, opposite-transfer deadlock, and ledger reconciliation tests against PostgreSQL.

### [taskflow-api](https://github.com/akieboyegodgift02/taskflow-api) — Team Project & Task Management API
`TypeScript` · `Node.js` · `Express v5` · `PostgreSQL` · `Zod`
- Layered architecture (`routes → controllers → services`) with runtime Zod schema validation, JWT + bcrypt authentication, and role-based access control (RBAC).

### [nestjs-blogapp](https://github.com/akieboyegodgift02/nestjs-blogapp) — Modular NestJS Blog API
`TypeScript` · `NestJS` · `TypeORM` · `SQLite` · `Jest` · `Supertest`
- Modular RESTful API with DTO request validation and unit + end-to-end test suites.

---

## Core Stack

- **Languages & Runtime:** TypeScript, JavaScript, Node.js, SQL
- **Backend Frameworks:** NestJS, Fastify, Express
- **Data & Integrity:** PostgreSQL (Neon), TypeORM, SQLite, double-entry ledgers, pessimistic locking, transactional outbox
- **Security & Validation:** JWT, Argon2, bcrypt, RBAC, rate limiting, `class-validator`, Zod
- **Testing & Docs:** Jest, Supertest, Swagger / OpenAPI, Mermaid architecture diagrams

---

## What I Focus On

- **Correctness under concurrency:** atomic transactions, row-level locks, ordered locking, idempotency keys, and database invariants.
- **Forensics & auditability:** immutable/correlated ledger trails, live account-status checks, and race-free fraud rules.
- **Readable engineering:** clear architecture diagrams, honest trade-offs, and automated tests covering failure modes—not just happy paths.
