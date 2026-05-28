# Project Management Tool — Phased Development Plan

> Project: 158-project-management-tool · Created: 2026-05-25
> Purpose: Provide sufficient detail for Claude Code (Opus) to implement each phase end-to-end.

---

## Technology Decisions

| Concern | Choice | Rationale |
|---------|--------|-----------|
| Language (backend) | TypeScript (Node.js) | Full-stack unification with the frontend; strong async I/O for webhook/event handling; mature ecosystem for REST/GraphQL APIs; first-class PostgreSQL drivers (pg, Drizzle ORM) |
| Language (frontend) | TypeScript | Type safety across the stack; shared type definitions between API and UI eliminate serialization drift |
| API framework | Hono | Lightweight, edge-compatible, OpenAPI schema generation via `@hono/zod-openapi`; faster startup than Express/Fastify; middleware-first architecture suits auth, tenant isolation, and rate limiting |
| API style | REST (primary) + GraphQL (secondary) | REST for CRUD operations and webhook integrations (aligns with Jira/Asana patterns); GraphQL for flexible frontend queries on issue hierarchies and cross-entity relationships (aligns with Linear's approach) |
| Database | PostgreSQL 16 | JSONB for custom fields (Model 3 hybrid approach); GIN indexes for full-text search and JSON containment; Row-Level Security for multi-tenant isolation; recursive CTEs for dependency chains; mature, self-hostable |
| ORM / query builder | Drizzle ORM | Type-safe schema definitions; generates SQL migrations; supports JSONB columns and PostgreSQL-specific features; lightweight compared to Prisma |
| Migrations | Drizzle Kit | Integrated with Drizzle ORM; generates SQL migration files from schema changes; supports diffing and rollback |
| Task queue | BullMQ (Redis-backed) | Async processing for webhook delivery, AI pipeline jobs, notification fanout, and iCal export generation; retry with backoff; priority queues |
| Cache / sessions | Redis 7 | Session storage, rate limiting counters, real-time pub/sub for live updates, BullMQ backend |
| Frontend framework | Next.js 15 (App Router) | Server components for initial page loads; client components for interactive views (boards, Gantt); API route co-location; built-in image optimization for avatars/attachments |
| UI component library | shadcn/ui + Tailwind CSS 4 | Accessible, composable components; no runtime CSS overhead; consistent design tokens; copy-paste ownership avoids dependency lock-in |
| Drag-and-drop | dnd kit | Framework-agnostic, accessible drag-and-drop for board columns, Gantt bars, and backlog reordering |
| Gantt / timeline | Custom (Canvas API) | No mature open-source Gantt library matches the performance requirements; Canvas-based rendering for hundreds of tasks; integrates with dnd kit for drag-to-reschedule |
| Real-time | Server-Sent Events (SSE) | Simpler than WebSockets for unidirectional server-to-client updates (issue changes, notifications); works through proxies; falls back to polling |
| Authentication | Lucia Auth + Oslo | Lightweight session-based auth; supports email/password, OAuth 2.0 (GitHub, Google, SAML via Oslo); no external auth provider dependency for self-hosted |
| File storage | S3-compatible (MinIO for self-hosted) | Presigned upload URLs; attachment storage decoupled from application server; MinIO provides self-hosted S3 API |
| AI / LLM | Anthropic Claude API (primary), OpenAI-compatible fallback | Task generation from natural language; status summaries; risk scoring; natural-language queries. Provider-agnostic interface allows self-hosted LLM swap |
| Containerization | Docker + Docker Compose | Single `docker compose up` for self-hosted deployment (app, PostgreSQL, Redis, MinIO); production Kubernetes via Helm chart |
| Testing | Vitest (unit/integration) + Playwright (E2E) | Vitest for fast TypeScript unit and integration tests; Playwright for browser-based E2E tests of board, Gantt, and workflow interactions |
| Linter / formatter | Biome | Single tool replacing ESLint + Prettier; fast Rust-based execution; TypeScript-aware |
| Type checking | TypeScript `tsc --noEmit` | Strict mode enabled; catches type errors before runtime |
| Package manager | pnpm | Workspace support for monorepo; faster installs with content-addressable storage; strict dependency isolation |
| Monorepo structure | pnpm workspaces + Turborepo | Shared types between API and frontend; parallel build/test execution; caching for CI speed |

### Project Structure

```
project-management-tool/
├── pnpm-workspace.yaml
├── turbo.json
├── docker-compose.yml
├── Dockerfile
├── .env.example
├── biome.json
├── packages/
│   └── shared/                       # Shared types, constants, validation schemas
│       ├── package.json
│       └── src/
│           ├── types/
│           │   ├── workspace.ts
│           │   ├── project.ts
│           │   ├── issue.ts
│           │   ├── sprint.ts
│           │   ├── user.ts
│           │   ├── comment.ts
│           │   ├── activity.ts
│           │   ├── integration.ts
│           │   └── index.ts
│           ├── validation/
│           │   ├── issue.ts
│           │   └── project.ts
│           └── constants/
│               ├── statuses.ts
│               ├── priorities.ts
│               └── permissions.ts
├── apps/
│   ├── api/                          # Hono REST + GraphQL API server
│   │   ├── package.json
│   │   ├── tsconfig.json
│   │   └── src/
│   │       ├── index.ts              # Hono app entrypoint
│   │       ├── db/
│   │       │   ├── schema.ts         # Drizzle schema (all tables)
│   │       │   ├── migrate.ts        # Migration runner
│   │       │   └── seed.ts           # Dev seed data
│   │       ├── routes/
│   │       │   ├── auth.ts
│   │       │   ├── workspaces.ts
│   │       │   ├── projects.ts
│   │       │   ├── issues.ts
│   │       │   ├── sprints.ts
│   │       │   ├── comments.ts
│   │       │   ├── views.ts
│   │       │   ├── integrations.ts
│   │       │   ├── webhooks.ts
│   │       │   ├── ai.ts
│   │       │   └── notifications.ts
│   │       ├── middleware/
│   │       │   ├── auth.ts
│   │       │   ├── tenant.ts         # Workspace scoping
│   │       │   ├── rate-limit.ts
│   │       │   └── error-handler.ts
│   │       ├── services/
│   │       │   ├── issue-service.ts
│   │       │   ├── project-service.ts
│   │       │   ├── sprint-service.ts
│   │       │   ├── activity-service.ts
│   │       │   ├── notification-service.ts
│   │       │   ├── search-service.ts
│   │       │   └── ai/
│   │       │       ├── scoping.ts     # AI project scoping
│   │       │       ├── risk.ts        # Deadline risk prediction
│   │       │       ├── summary.ts     # Status report generation
│   │       │       └── query.ts       # Natural language queries
│   │       ├── workers/
│   │       │   ├── webhook-worker.ts
│   │       │   ├── notification-worker.ts
│   │       │   ├── ai-worker.ts
│   │       │   └── snapshot-worker.ts
│   │       └── graphql/
│   │           ├── schema.ts
│   │           ├── resolvers/
│   │           └── types/
│   └── web/                          # Next.js frontend
│       ├── package.json
│       ├── tsconfig.json
│       ├── next.config.ts
│       └── src/
│           ├── app/
│           │   ├── layout.tsx
│           │   ├── page.tsx
│           │   ├── (auth)/
│           │   │   ├── login/
│           │   │   └── register/
│           │   └── (workspace)/
│           │       ├── [workspaceSlug]/
│           │       │   ├── layout.tsx     # Workspace shell, sidebar
│           │       │   ├── page.tsx       # Dashboard
│           │       │   ├── projects/
│           │       │   ├── issues/
│           │       │   ├── sprints/
│           │       │   ├── settings/
│           │       │   └── [projectId]/
│           │       │       ├── board/
│           │       │       ├── list/
│           │       │       ├── timeline/
│           │       │       └── backlog/
│           │       └── settings/
│           ├── components/
│           │   ├── ui/                # shadcn/ui components
│           │   ├── issues/
│           │   │   ├── issue-card.tsx
│           │   │   ├── issue-detail.tsx
│           │   │   ├── issue-form.tsx
│           │   │   └── issue-filters.tsx
│           │   ├── board/
│           │   │   ├── board-view.tsx
│           │   │   └── board-column.tsx
│           │   ├── timeline/
│           │   │   ├── gantt-chart.tsx
│           │   │   └── timeline-bar.tsx
│           │   ├── sprint/
│           │   ├── project/
│           │   └── layout/
│           │       ├── sidebar.tsx
│           │       ├── header.tsx
│           │       └── command-palette.tsx
│           ├── hooks/
│           │   ├── use-issues.ts
│           │   ├── use-projects.ts
│           │   ├── use-realtime.ts
│           │   └── use-keyboard.ts
│           ├── lib/
│           │   ├── api-client.ts
│           │   ├── auth.ts
│           │   └── utils.ts
│           └── stores/
│               ├── issue-store.ts
│               └── workspace-store.ts
├── drizzle/
│   └── migrations/                   # SQL migration files
└── tests/
    ├── fixtures/
    │   ├── issues.json
    │   ├── projects.json
    │   └── workspaces.json
    └── e2e/
        ├── auth.spec.ts
        ├── board.spec.ts
        ├── issue-crud.spec.ts
        └── timeline.spec.ts
```

---

## Phase 1: Foundation & Project Scaffolding

### Purpose
Establish the monorepo structure, database schema, authentication system, and development toolchain. After this phase, developers can register, log in, create workspaces, and the entire CI pipeline (lint, typecheck, test, build, Docker) works end-to-end. No PM features yet — this is pure infrastructure.

### Tasks

#### 1.1 — Monorepo Scaffolding & Toolchain

**What**: Initialize the pnpm workspace with Turborepo, configure Biome, TypeScript, and Docker.

**Design**:

Root `pnpm-workspace.yaml`:
```yaml
packages:
  - "packages/*"
  - "apps/*"
```

Root `turbo.json`:
```json
{
  "$schema": "https://turbo.build/schema.json",
  "tasks": {
    "build": { "dependsOn": ["^build"], "outputs": ["dist/**", ".next/**"] },
    "dev": { "cache": false, "persistent": true },
    "lint": {},
    "typecheck": {},
    "test": { "dependsOn": ["^build"] }
  }
}
```

`biome.json`:
```json
{
  "$schema": "https://biomejs.dev/schemas/2.0/schema.json",
  "organizeImports": { "enabled": true },
  "linter": { "enabled": true, "rules": { "recommended": true } },
  "formatter": { "indentStyle": "space", "indentWidth": 2 }
}
```

`docker-compose.yml` services:
```yaml
services:
  postgres:
    image: postgres:16-alpine
    environment:
      POSTGRES_DB: pmtool
      POSTGRES_USER: pmtool
      POSTGRES_PASSWORD: pmtool_dev
    ports: ["5432:5432"]
    volumes: ["pgdata:/var/lib/postgresql/data"]
  redis:
    image: redis:7-alpine
    ports: ["6379:6379"]
  minio:
    image: minio/minio:latest
    command: server /data --console-address ":9001"
    environment:
      MINIO_ROOT_USER: minioadmin
      MINIO_ROOT_PASSWORD: minioadmin
    ports: ["9000:9000", "9001:9001"]
volumes:
  pgdata:
```

`.env.example`:
```env
DATABASE_URL=postgresql://pmtool:pmtool_dev@localhost:5432/pmtool
REDIS_URL=redis://localhost:6379
S3_ENDPOINT=http://localhost:9000
S3_ACCESS_KEY=minioadmin
S3_SECRET_KEY=minioadmin
S3_BUCKET=pmtool-uploads
SESSION_SECRET=change-me-in-production
ANTHROPIC_API_KEY=
```

**Testing**:
- `Unit: pnpm install succeeds without errors`
- `Unit: pnpm run build completes for all packages`
- `Unit: pnpm run lint passes with zero violations`
- `Unit: pnpm run typecheck passes with zero errors`
- `Integration: docker compose up starts postgres, redis, minio without errors`
- `Integration: postgres healthcheck query SELECT 1 succeeds`

#### 1.2 — Database Schema & Migrations

**What**: Define the full Drizzle ORM schema matching Data Model Suggestion 3 (Hybrid Relational + JSONB) and generate initial migrations.

**Design**:

Chosen data model: **Model 3 (Hybrid Relational + JSONB)**. Rationale: ~20 tables (half of Model 1), custom fields stored inline via JSONB (no EAV joins), workspace configurations in JSONB (no DDL changes for new settings), and a pragmatic balance of data integrity and development speed. Event-sourcing (Model 2) complexity is deferred — activity logging captures change history without CQRS overhead. Graph layer (Model 4) deferred to Phase 10 for dependency analysis.

Core Drizzle schema (`apps/api/src/db/schema.ts`):

```typescript
import { pgTable, uuid, varchar, text, boolean, integer, decimal,
         date, timestamp, jsonb, uniqueIndex, index, doublePrecision } from "drizzle-orm/pg-core";

// ── Workspace & Users ──────────────────────────────────
export const workspace = pgTable("workspace", {
  id: uuid("id").primaryKey().defaultRandom(),
  name: varchar("name", { length: 255 }).notNull(),
  slug: varchar("slug", { length: 100 }).notNull().unique(),
  plan: varchar("plan", { length: 50 }).notNull().default("free"),
  settings: jsonb("settings").notNull().default({}),
  createdAt: timestamp("created_at", { withTimezone: true }).notNull().defaultNow(),
  updatedAt: timestamp("updated_at", { withTimezone: true }).notNull().defaultNow(),
});

export const user = pgTable("user", {
  id: uuid("id").primaryKey().defaultRandom(),
  email: varchar("email", { length: 255 }).notNull().unique(),
  displayName: varchar("display_name", { length: 255 }).notNull(),
  passwordHash: text("password_hash"),
  avatarUrl: text("avatar_url"),
  profile: jsonb("profile").notNull().default({}),
  isActive: boolean("is_active").notNull().default(true),
  lastLoginAt: timestamp("last_login_at", { withTimezone: true }),
  createdAt: timestamp("created_at", { withTimezone: true }).notNull().defaultNow(),
  updatedAt: timestamp("updated_at", { withTimezone: true }).notNull().defaultNow(),
});

export const workspaceMember = pgTable("workspace_member", {
  id: uuid("id").primaryKey().defaultRandom(),
  workspaceId: uuid("workspace_id").notNull().references(() => workspace.id, { onDelete: "cascade" }),
  userId: uuid("user_id").notNull().references(() => user.id, { onDelete: "cascade" }),
  role: varchar("role", { length: 50 }).notNull().default("member"),
  preferences: jsonb("preferences").notNull().default({}),
  joinedAt: timestamp("joined_at", { withTimezone: true }).notNull().defaultNow(),
}, (t) => [
  uniqueIndex("uq_ws_member").on(t.workspaceId, t.userId),
]);

// ── Teams & Projects ───────────────────────────────────
export const team = pgTable("team", {
  id: uuid("id").primaryKey().defaultRandom(),
  workspaceId: uuid("workspace_id").notNull().references(() => workspace.id, { onDelete: "cascade" }),
  name: varchar("name", { length: 255 }).notNull(),
  identifier: varchar("identifier", { length: 10 }).notNull(),
  settings: jsonb("settings").notNull().default({}),
  createdAt: timestamp("created_at", { withTimezone: true }).notNull().defaultNow(),
  updatedAt: timestamp("updated_at", { withTimezone: true }).notNull().defaultNow(),
}, (t) => [
  uniqueIndex("uq_team_identifier").on(t.workspaceId, t.identifier),
]);

export const teamMember = pgTable("team_member", {
  teamId: uuid("team_id").notNull().references(() => team.id, { onDelete: "cascade" }),
  userId: uuid("user_id").notNull().references(() => user.id, { onDelete: "cascade" }),
  role: varchar("role", { length: 50 }).notNull().default("member"),
}, (t) => [
  uniqueIndex("pk_team_member").on(t.teamId, t.userId),
]);

export const project = pgTable("project", {
  id: uuid("id").primaryKey().defaultRandom(),
  workspaceId: uuid("workspace_id").notNull().references(() => workspace.id, { onDelete: "cascade" }),
  teamId: uuid("team_id").references(() => team.id, { onDelete: "set null" }),
  name: varchar("name", { length: 255 }).notNull(),
  identifier: varchar("identifier", { length: 10 }).notNull(),
  description: text("description"),
  status: varchar("status", { length: 50 }).notNull().default("active"),
  leadId: uuid("lead_id").references(() => user.id, { onDelete: "set null" }),
  startDate: date("start_date"),
  targetDate: date("target_date"),
  issueSequence: integer("issue_sequence").notNull().default(0),
  config: jsonb("config").notNull().default({}),
  createdBy: uuid("created_by").notNull().references(() => user.id),
  createdAt: timestamp("created_at", { withTimezone: true }).notNull().defaultNow(),
  updatedAt: timestamp("updated_at", { withTimezone: true }).notNull().defaultNow(),
}, (t) => [
  uniqueIndex("uq_project_identifier").on(t.workspaceId, t.identifier),
  index("idx_project_workspace").on(t.workspaceId),
  index("idx_project_team").on(t.teamId),
]);

// ── Issues ─────────────────────────────────────────────
export const issue = pgTable("issue", {
  id: uuid("id").primaryKey().defaultRandom(),
  workspaceId: uuid("workspace_id").notNull().references(() => workspace.id, { onDelete: "cascade" }),
  projectId: uuid("project_id").notNull().references(() => project.id, { onDelete: "cascade" }),
  parentId: uuid("parent_id").references((): any => issue.id, { onDelete: "set null" }),
  sequenceId: integer("sequence_id").notNull(),
  title: varchar("title", { length: 500 }).notNull(),
  description: text("description"),
  issueType: varchar("issue_type", { length: 100 }).notNull().default("task"),
  status: varchar("status", { length: 100 }).notNull().default("backlog"),
  statusCategory: varchar("status_category", { length: 50 }).notNull().default("backlog"),
  priority: varchar("priority", { length: 50 }).default("medium"),
  assigneeId: uuid("assignee_id").references(() => user.id, { onDelete: "set null" }),
  creatorId: uuid("creator_id").notNull().references(() => user.id),
  estimatePoints: decimal("estimate_points", { precision: 10, scale: 2 }),
  dueDate: date("due_date"),
  startDate: date("start_date"),
  completedAt: timestamp("completed_at", { withTimezone: true }),
  sprintId: uuid("sprint_id"),  // FK added after sprint table
  sectionId: uuid("section_id"),
  labels: text("labels").array().notNull().default([]),
  sortOrder: doublePrecision("sort_order").notNull().default(0),
  customFields: jsonb("custom_fields").notNull().default({}),
  metadata: jsonb("metadata").notNull().default({}),
  createdAt: timestamp("created_at", { withTimezone: true }).notNull().defaultNow(),
  updatedAt: timestamp("updated_at", { withTimezone: true }).notNull().defaultNow(),
}, (t) => [
  uniqueIndex("uq_issue_seq").on(t.projectId, t.sequenceId),
  index("idx_issue_workspace").on(t.workspaceId),
  index("idx_issue_project").on(t.projectId),
  index("idx_issue_assignee").on(t.assigneeId),
  index("idx_issue_status_cat").on(t.statusCategory),
]);

// Remaining tables: sprint, section, issue_dependency, comment,
// attachment, activity, time_entry, portfolio, goal, saved_view,
// integration, webhook, notification — follow same pattern from Model 3
```

Shared types (`packages/shared/src/types/issue.ts`):
```typescript
export type StatusCategory = "backlog" | "unstarted" | "started" | "completed" | "cancelled";
export type Priority = "urgent" | "high" | "medium" | "low" | "none";
export type IssueType = "task" | "bug" | "story" | "epic" | "subtask";

export interface Issue {
  id: string;
  workspaceId: string;
  projectId: string;
  parentId: string | null;
  sequenceId: number;
  issueKey: string;           // computed: "{project.identifier}-{sequenceId}"
  title: string;
  description: string | null;
  issueType: IssueType;
  status: string;
  statusCategory: StatusCategory;
  priority: Priority;
  assigneeId: string | null;
  creatorId: string;
  estimatePoints: number | null;
  dueDate: string | null;     // ISO date string
  startDate: string | null;
  completedAt: string | null;
  sprintId: string | null;
  labels: string[];
  customFields: Record<string, unknown>;
  metadata: Record<string, unknown>;
  createdAt: string;
  updatedAt: string;
}
```

**Testing**:
- `Unit: Drizzle schema compiles without type errors`
- `Unit: all table names match expected snake_case convention`
- `Integration: drizzle-kit generate produces valid SQL migration files`
- `Integration: migration runs against fresh PostgreSQL instance without errors`
- `Integration: seed script inserts test workspace, user, project, and issues`
- `Integration: full-text search index on issue(title, description) returns results for keyword query`

#### 1.3 — Authentication & Session Management

**What**: Implement email/password registration, login, session management, and workspace-scoped authorization middleware.

**Design**:

Auth service (`apps/api/src/services/auth-service.ts`):
```typescript
import { Argon2id } from "oslo/password";
import { generateSessionToken, createSession, validateSession } from "./session";

interface RegisterInput {
  email: string;
  password: string;
  displayName: string;
}

interface LoginInput {
  email: string;
  password: string;
}

interface AuthResult {
  user: { id: string; email: string; displayName: string };
  sessionToken: string;
}

export async function register(input: RegisterInput): Promise<AuthResult>;
export async function login(input: LoginInput): Promise<AuthResult>;
export async function logout(sessionToken: string): Promise<void>;
```

Session storage in PostgreSQL (via Lucia):
```typescript
export const session = pgTable("session", {
  id: text("id").primaryKey(),
  userId: uuid("user_id").notNull().references(() => user.id, { onDelete: "cascade" }),
  expiresAt: timestamp("expires_at", { withTimezone: true }).notNull(),
});
```

Auth middleware (`apps/api/src/middleware/auth.ts`):
```typescript
import { createMiddleware } from "hono/factory";

interface AuthContext {
  userId: string;
  sessionId: string;
}

export const requireAuth = createMiddleware<{ Variables: { auth: AuthContext } }>(
  async (c, next) => {
    const token = c.req.header("Authorization")?.replace("Bearer ", "")
                  ?? c.req.cookie("session");
    if (!token) return c.json({ error: "Unauthorized" }, 401);
    const session = await validateSession(token);
    if (!session) return c.json({ error: "Session expired" }, 401);
    c.set("auth", { userId: session.userId, sessionId: session.id });
    await next();
  }
);
```

Tenant middleware (`apps/api/src/middleware/tenant.ts`):
```typescript
export const requireWorkspace = createMiddleware<{
  Variables: { auth: AuthContext; workspaceId: string; memberRole: string }
}>(async (c, next) => {
  const workspaceSlug = c.req.param("workspaceSlug");
  const { userId } = c.get("auth");
  const member = await findWorkspaceMember(workspaceSlug, userId);
  if (!member) return c.json({ error: "Not a workspace member" }, 403);
  c.set("workspaceId", member.workspaceId);
  c.set("memberRole", member.role);
  await next();
});
```

API routes for auth:
- `POST /api/auth/register` — create user + session, return token
- `POST /api/auth/login` — verify credentials, create session, return token
- `POST /api/auth/logout` — invalidate session
- `GET /api/auth/me` — return current user from session

Error format (RFC 7807):
```typescript
interface ProblemDetail {
  type: string;        // URI reference
  title: string;       // human-readable summary
  status: number;      // HTTP status code
  detail?: string;     // specific explanation
  instance?: string;   // URI of the request
}
```

**Testing**:
- `Unit: register with valid email/password creates user with hashed password`
- `Unit: register with duplicate email returns 409 Conflict`
- `Unit: register with weak password (<8 chars) returns 400 with validation error`
- `Unit: login with correct credentials returns session token`
- `Unit: login with wrong password returns 401`
- `Unit: login with non-existent email returns 401 (no user enumeration)`
- `Integration: session token in Authorization header authenticates request`
- `Integration: expired session returns 401`
- `Integration: logout invalidates session token`
- `Integration: tenant middleware returns 403 for non-member accessing workspace`
- `Integration: tenant middleware sets workspaceId for valid member`

#### 1.4 — Workspace & User CRUD

**What**: API endpoints for creating workspaces, inviting members, and managing user profiles.

**Design**:

API routes:
- `POST /api/workspaces` — create workspace (creator becomes owner)
- `GET /api/workspaces` — list workspaces for authenticated user
- `GET /api/workspaces/:workspaceSlug` — get workspace details
- `PATCH /api/workspaces/:workspaceSlug` — update workspace settings
- `POST /api/workspaces/:workspaceSlug/members` — invite member by email
- `GET /api/workspaces/:workspaceSlug/members` — list members
- `PATCH /api/workspaces/:workspaceSlug/members/:userId` — change member role
- `DELETE /api/workspaces/:workspaceSlug/members/:userId` — remove member
- `GET /api/users/me` — current user profile
- `PATCH /api/users/me` — update profile (display name, avatar, timezone)

Workspace creation input:
```typescript
import { z } from "zod";

export const createWorkspaceSchema = z.object({
  name: z.string().min(1).max(255),
  slug: z.string().min(2).max(100).regex(/^[a-z0-9-]+$/),
});

export const inviteMemberSchema = z.object({
  email: z.string().email(),
  role: z.enum(["admin", "member", "guest"]).default("member"),
});
```

Permission model:
```typescript
type WorkspaceRole = "owner" | "admin" | "member" | "guest";

const PERMISSIONS: Record<WorkspaceRole, string[]> = {
  owner:  ["*"],
  admin:  ["workspace.update", "members.manage", "projects.manage", "issues.*"],
  member: ["projects.read", "projects.create", "issues.*", "comments.*"],
  guest:  ["projects.read", "issues.read", "comments.read"],
};
```

**Testing**:
- `Unit: create workspace generates valid slug, sets creator as owner`
- `Unit: create workspace with duplicate slug returns 409`
- `Unit: list workspaces returns only workspaces where user is member`
- `Unit: invite member with valid email creates workspace_member row`
- `Unit: invite already-existing member returns 409`
- `Integration: guest cannot update workspace settings (403)`
- `Integration: owner can change member role`
- `Integration: removing last owner is prevented (400)`
- `E2E: register → create workspace → invite member → member sees workspace in list`

---

## Phase 2: Core Issue Management

### Purpose
Implement the heart of the product: creating, reading, updating, and deleting issues within projects. After this phase, users can create projects, manage issues with custom fields, filter and search, and view an activity log. This is the minimum viable interaction loop.

### Tasks

#### 2.1 — Project CRUD

**What**: API and UI for creating and managing projects within a workspace.

**Design**:

API routes:
- `POST /api/workspaces/:slug/projects` — create project
- `GET /api/workspaces/:slug/projects` — list projects
- `GET /api/workspaces/:slug/projects/:projectId` — get project
- `PATCH /api/workspaces/:slug/projects/:projectId` — update project
- `DELETE /api/workspaces/:slug/projects/:projectId` — archive project (soft delete via status)

```typescript
export const createProjectSchema = z.object({
  name: z.string().min(1).max(255),
  identifier: z.string().min(2).max(10).regex(/^[A-Z][A-Z0-9]*$/),
  description: z.string().optional(),
  teamId: z.string().uuid().optional(),
  leadId: z.string().uuid().optional(),
  startDate: z.string().date().optional(),
  targetDate: z.string().date().optional(),
  methodology: z.enum(["scrum", "kanban", "custom"]).default("kanban"),
});
```

Project config (JSONB) defaults per methodology:
```typescript
const KANBAN_DEFAULTS = {
  statuses: [
    { name: "Backlog", category: "backlog", color: "#94a3b8" },
    { name: "Todo", category: "unstarted", color: "#64748b" },
    { name: "In Progress", category: "started", color: "#3b82f6" },
    { name: "In Review", category: "started", color: "#8b5cf6" },
    { name: "Done", category: "completed", color: "#22c55e" },
    { name: "Cancelled", category: "cancelled", color: "#ef4444" },
  ],
  boardConfig: {
    columns: [
      { status: "Backlog", wipLimit: null, collapsed: true },
      { status: "Todo", wipLimit: 10 },
      { status: "In Progress", wipLimit: 5 },
      { status: "In Review", wipLimit: 3 },
      { status: "Done", wipLimit: null },
    ],
  },
  issueTypes: ["task", "bug", "story", "epic"],
  estimationType: "fibonacci",
};
```

**Testing**:
- `Unit: create project with valid identifier stores config with methodology defaults`
- `Unit: create project with duplicate identifier in same workspace returns 409`
- `Unit: create project with identifier "abc" (lowercase) returns 400`
- `Unit: delete project sets status to "archived", does not delete rows`
- `Integration: list projects returns only projects in the specified workspace`
- `Integration: project.config contains default statuses matching selected methodology`

#### 2.2 — Issue CRUD with Custom Fields

**What**: Full issue lifecycle — create, read, update, delete, assign, change status, set custom fields.

**Design**:

API routes:
- `POST /api/workspaces/:slug/projects/:projectId/issues` — create issue
- `GET /api/workspaces/:slug/projects/:projectId/issues` — list issues (paginated, filtered)
- `GET /api/workspaces/:slug/issues/:issueId` — get issue detail
- `PATCH /api/workspaces/:slug/issues/:issueId` — update issue fields
- `DELETE /api/workspaces/:slug/issues/:issueId` — soft-delete issue
- `POST /api/workspaces/:slug/issues/:issueId/sub-issues` — create sub-issue

```typescript
export const createIssueSchema = z.object({
  title: z.string().min(1).max(500),
  description: z.string().optional(),
  issueType: z.enum(["task", "bug", "story", "epic", "subtask"]).default("task"),
  status: z.string().optional(),           // validated against project.config.statuses
  priority: z.enum(["urgent", "high", "medium", "low", "none"]).default("medium"),
  assigneeId: z.string().uuid().optional(),
  estimatePoints: z.number().optional(),
  dueDate: z.string().date().optional(),
  startDate: z.string().date().optional(),
  labels: z.array(z.string()).default([]),
  parentId: z.string().uuid().optional(),
  customFields: z.record(z.unknown()).default({}),
});

export const updateIssueSchema = createIssueSchema.partial();
```

Issue sequence ID generation (atomic):
```typescript
async function nextSequenceId(projectId: string): Promise<number> {
  const [result] = await db
    .update(project)
    .set({ issueSequence: sql`issue_sequence + 1` })
    .where(eq(project.id, projectId))
    .returning({ seq: project.issueSequence });
  return result.seq;
}
```

Issue list query with filters:
```typescript
interface IssueListParams {
  projectId?: string;
  statusCategory?: StatusCategory[];
  priority?: Priority[];
  assigneeId?: string | "unassigned";
  labels?: string[];
  search?: string;
  sortBy?: "created_at" | "updated_at" | "priority" | "due_date" | "sort_order";
  sortDir?: "asc" | "desc";
  cursor?: string;
  limit?: number;  // default 50, max 200
}
```

**Testing**:
- `Unit: create issue auto-generates sequenceId (1, 2, 3...) per project`
- `Unit: issue key computed as "{identifier}-{sequenceId}" (e.g., AUTH-42)`
- `Unit: create issue with invalid status (not in project.config.statuses) returns 400`
- `Unit: update issue status sets statusCategory from project config mapping`
- `Unit: custom fields stored in JSONB column unchanged`
- `Unit: create sub-issue sets parentId and issueType to "subtask"`
- `Integration: filter by statusCategory=["started"] returns only in-progress and in-review issues`
- `Integration: filter by labels=["frontend"] uses GIN index, returns matching issues`
- `Integration: search for "oauth" matches issues with "OAuth" in title or description`
- `Integration: cursor-based pagination returns consistent results across pages`
- `Integration (concurrent): two simultaneous issue creations get distinct sequence IDs`

#### 2.3 — Activity Logging

**What**: Automatically record all issue and project changes in the activity table with JSONB diffs.

**Design**:

Activity service:
```typescript
interface ActivityEntry {
  workspaceId: string;
  issueId?: string;
  projectId?: string;
  actorId: string;
  action: "created" | "updated" | "deleted" | "commented" | "assigned" | "status_changed";
  entityType: "issue" | "project" | "comment" | "sprint";
  entityId: string;
  changes: Record<string, { from: unknown; to: unknown }>;
}

export async function recordActivity(entry: ActivityEntry): Promise<void>;
export async function getActivityFeed(params: {
  workspaceId: string;
  issueId?: string;
  projectId?: string;
  limit?: number;
  cursor?: string;
}): Promise<ActivityEntry[]>;
```

Change detection (computed before persist):
```typescript
function computeChanges(
  before: Record<string, unknown>,
  after: Record<string, unknown>,
  trackedFields: string[]
): Record<string, { from: unknown; to: unknown }> {
  const changes: Record<string, { from: unknown; to: unknown }> = {};
  for (const field of trackedFields) {
    if (before[field] !== after[field]) {
      changes[field] = { from: before[field], to: after[field] };
    }
  }
  return changes;
}
```

Tracked fields for issues: `title`, `description`, `status`, `priority`, `assigneeId`, `estimatePoints`, `dueDate`, `startDate`, `labels`, `sprintId`, `parentId`.

API routes:
- `GET /api/workspaces/:slug/issues/:issueId/activity` — issue activity feed
- `GET /api/workspaces/:slug/projects/:projectId/activity` — project activity feed
- `GET /api/workspaces/:slug/activity` — workspace activity feed

**Testing**:
- `Unit: creating an issue generates activity with action="created" and full field snapshot`
- `Unit: changing issue status generates activity with changes={"status": {"from": "todo", "to": "in_progress"}}`
- `Unit: updating multiple fields in one PATCH generates one activity with all changes`
- `Unit: fields not in trackedFields are not recorded (e.g., sortOrder)`
- `Integration: activity feed for issue returns entries in reverse chronological order`
- `Integration: activity feed for project includes all issue activities within that project`
- `Fixture: activity feed response matches expected JSON structure from fixtures/activity.json`

#### 2.4 — Comments & Reactions

**What**: Threaded comments on issues with inline reactions stored as JSONB.

**Design**:

API routes:
- `POST /api/workspaces/:slug/issues/:issueId/comments` — add comment
- `GET /api/workspaces/:slug/issues/:issueId/comments` — list comments (threaded)
- `PATCH /api/workspaces/:slug/comments/:commentId` — edit comment body
- `DELETE /api/workspaces/:slug/comments/:commentId` — delete comment
- `POST /api/workspaces/:slug/comments/:commentId/reactions` — add reaction
- `DELETE /api/workspaces/:slug/comments/:commentId/reactions/:emoji` — remove reaction

```typescript
export const createCommentSchema = z.object({
  body: z.string().min(1).max(10000),
  parentId: z.string().uuid().optional(),   // for threaded replies
});

// Reaction stored inline on comment.reactions JSONB:
// { "thumbsup": ["user-uuid-1", "user-uuid-2"], "heart": ["user-uuid-3"] }
export async function addReaction(commentId: string, userId: string, emoji: string): Promise<void> {
  await db.execute(sql`
    UPDATE comment
    SET reactions = jsonb_set(
      reactions,
      ${`{${emoji}}`}::text[],
      COALESCE(reactions->${emoji}, '[]'::jsonb) || ${JSON.stringify([userId])}::jsonb
    )
    WHERE id = ${commentId}
  `);
}
```

**Testing**:
- `Unit: create comment on issue increments comment count in metadata`
- `Unit: threaded reply sets parentId, appears nested in response`
- `Unit: edit comment updates body and sets updatedAt`
- `Unit: delete comment removes it and its child replies (CASCADE)`
- `Unit: add reaction appends userId to emoji array in JSONB`
- `Unit: add duplicate reaction (same user + emoji) is idempotent`
- `Unit: remove reaction removes userId from emoji array`
- `Integration: list comments returns flat list with parentId for client-side threading`

---

## Phase 3: Views — Board, List, Timeline

### Purpose
Deliver the three primary visual interfaces that users interact with daily: kanban board, sortable list, and Gantt timeline. After this phase, the product is usable as a basic project management tool with multiple perspectives on the same data.

### Tasks

#### 3.1 — List View

**What**: Sortable, filterable table of issues with inline editing.

**Design**:

Frontend component tree:
```
ListView
├── ListToolbar (filters, sort, grouping, search)
├── ListHeader (column headers with sort indicators)
└── ListBody
    └── ListRow[] (one per issue)
        ├── StatusBadge
        ├── PriorityIcon
        ├── TitleCell (inline editable)
        ├── AssigneeAvatar
        ├── DueDateCell
        └── LabelsCell
```

State management:
```typescript
interface ListViewState {
  filters: IssueListParams;
  sorting: { field: string; direction: "asc" | "desc" }[];
  grouping: { field: string } | null;   // group by status, priority, assignee
  selectedIssueIds: Set<string>;
}
```

Grouping: when grouping is active, issues are fetched with the group field and rendered under collapsible section headers with counts.

Inline editing: clicking a cell switches it to an input; on blur or Enter, a PATCH request updates the issue.

**Testing**:
- `Unit: ListRow renders title, status badge, priority icon, assignee avatar, due date`
- `Unit: clicking column header toggles sort direction and re-fetches`
- `Unit: grouping by status renders collapsible sections with issue counts`
- `Integration: filter by priority="high" shows only high-priority issues`
- `Integration: inline edit of title fires PATCH and updates issue in list without re-fetch`
- `E2E: navigate to list view → create issue → issue appears at top of list`
- `E2E: select 3 issues → bulk change status → all 3 reflect new status`

#### 3.2 — Board (Kanban) View

**What**: Drag-and-drop kanban board with columns mapped to project statuses and WIP limits.

**Design**:

Board component tree:
```
BoardView
├── BoardToolbar (filters, swimlane toggle)
└── BoardCanvas
    └── BoardColumn[] (one per status from project.config.boardConfig)
        ├── ColumnHeader (status name, issue count, WIP indicator)
        └── IssueCard[] (draggable via dnd kit)
            ├── IssueTypeBadge
            ├── Title
            ├── PriorityDot
            ├── AssigneeAvatar
            └── DueDateChip
```

Drag-and-drop behavior:
```typescript
interface DragEndEvent {
  issueId: string;
  fromColumnStatus: string;
  toColumnStatus: string;
  newIndex: number;          // position within destination column
}

async function handleDragEnd(event: DragEndEvent): Promise<void> {
  // 1. Optimistically update local state
  // 2. PATCH /issues/:id with { status, sortOrder }
  // 3. Revert on error
}
```

Sort order calculation (fractional indexing):
```typescript
function computeSortOrder(aboveOrder: number | null, belowOrder: number | null): number {
  if (aboveOrder === null && belowOrder === null) return 1000;
  if (aboveOrder === null) return belowOrder! - 1000;
  if (belowOrder === null) return aboveOrder + 1000;
  return (aboveOrder + belowOrder) / 2;
}
```

WIP limit enforcement: when a column reaches its WIP limit, the column header turns amber. Dropping an issue into an at-limit column shows a confirmation dialog. No hard block — WIP limits are advisory.

**Testing**:
- `Unit: BoardColumn renders correct number of IssueCards per status`
- `Unit: WIP limit indicator shows amber when count equals limit`
- `Unit: computeSortOrder(1000, 2000) returns 1500`
- `Unit: computeSortOrder(null, 2000) returns 1000`
- `Unit: computeSortOrder(5000, null) returns 6000`
- `Integration: drag issue from "Todo" to "In Progress" fires PATCH with new status`
- `Integration: optimistic update shows card in new column immediately before API response`
- `Integration: API error on drag reverts card to original column`
- `E2E: drag issue card from Todo to Done → status badge updates → activity log shows status_changed`

#### 3.3 — Timeline (Gantt) View

**What**: Canvas-based Gantt chart showing issues as horizontal bars on a time axis, with drag-to-reschedule and dependency arrows.

**Design**:

Timeline component:
```typescript
interface GanttConfig {
  startDate: Date;
  endDate: Date;
  zoomLevel: "day" | "week" | "month" | "quarter";
  rowHeight: number;      // default 36px
  headerHeight: number;   // default 48px
}

interface GanttRow {
  issue: Issue;
  bar: {
    x: number;            // pixel offset from left
    width: number;        // bar width in pixels
    color: string;        // derived from status category
  };
  dependencies: {
    fromIssueId: string;
    toIssueId: string;
    type: "blocks";
  }[];
}
```

Canvas rendering approach:
1. Virtual scrolling: only render visible rows (viewport + buffer).
2. Time axis: horizontal header with date labels at zoom-level granularity.
3. Bars: colored rectangles positioned by `startDate` and `dueDate`; drag handles on left/right edges for resizing.
4. Dependency arrows: Bezier curves from the right edge of a blocking issue to the left edge of the blocked issue.
5. Today marker: vertical red line at current date.

Drag interactions:
- **Move bar**: drag the bar body to shift both startDate and dueDate.
- **Resize bar**: drag left/right handles to change startDate or dueDate independently.
- **On drop**: fire PATCH with updated dates.

**Testing**:
- `Unit: GanttRow bar.x computed correctly for issue starting on zoom-level day 5`
- `Unit: bar.width computed correctly for issue spanning 3 days at day zoom`
- `Unit: dependency arrow coordinates connect right edge of blocker to left edge of blocked`
- `Unit: zoom level "week" groups dates into 7-day columns`
- `Integration: drag bar right by 2 days fires PATCH with dueDate += 2 days`
- `Integration: resize left handle changes startDate without affecting dueDate`
- `E2E: create two issues with dependency → arrows visible in timeline`
- `E2E: drag issue bar to new dates → dates update in issue detail panel`

#### 3.4 — Saved Views

**What**: Allow users to save filter/sort/grouping configurations as named views.

**Design**:

API routes:
- `POST /api/workspaces/:slug/views` — create saved view
- `GET /api/workspaces/:slug/views` — list saved views (personal + shared)
- `PATCH /api/workspaces/:slug/views/:viewId` — update view config
- `DELETE /api/workspaces/:slug/views/:viewId` — delete view

```typescript
export const createViewSchema = z.object({
  name: z.string().min(1).max(255),
  viewType: z.enum(["list", "board", "timeline", "calendar"]),
  projectId: z.string().uuid().optional(),
  config: z.object({
    filters: z.array(z.object({
      field: z.string(),
      op: z.enum(["eq", "neq", "in", "not_in", "gt", "lt", "contains", "is_null", "is_not_null"]),
      value: z.unknown(),
    })).default([]),
    sorting: z.array(z.object({
      field: z.string(),
      direction: z.enum(["asc", "desc"]),
    })).default([]),
    grouping: z.object({ field: z.string() }).optional(),
    visibleColumns: z.array(z.string()).optional(),
  }),
  isShared: z.boolean().default(false),
});
```

**Testing**:
- `Unit: create view stores config JSONB with filters, sorting, grouping`
- `Unit: list views returns personal views + shared views, excludes others' personal views`
- `Unit: shared view is visible to all workspace members`
- `Integration: loading a saved view applies filters to issue list and returns correct results`
- `E2E: create view "My Bugs" with filter priority=high, type=bug → saved → reload → filters applied`

---

## Phase 4: Sprint Management & Reporting

### Purpose
Add sprint/cycle planning workflows and basic analytics dashboards (burndown, velocity). After this phase, teams can run Scrum sprints or Kanban cycles with measurable progress tracking.

### Tasks

#### 4.1 — Sprint CRUD & Issue Assignment

**What**: Create, start, complete sprints; assign and unassign issues to sprints.

**Design**:

Sprint lifecycle states:
```
planned → active → completed
```
Only one sprint per project can be `active` at a time.

API routes:
- `POST /api/workspaces/:slug/projects/:projectId/sprints` — create sprint
- `GET /api/workspaces/:slug/projects/:projectId/sprints` — list sprints
- `PATCH /api/workspaces/:slug/sprints/:sprintId` — update sprint (name, dates)
- `POST /api/workspaces/:slug/sprints/:sprintId/start` — start sprint (set status=active)
- `POST /api/workspaces/:slug/sprints/:sprintId/complete` — complete sprint, optionally move incomplete issues to next sprint
- `POST /api/workspaces/:slug/sprints/:sprintId/issues` — add issues to sprint
- `DELETE /api/workspaces/:slug/sprints/:sprintId/issues/:issueId` — remove issue from sprint

```typescript
export const createSprintSchema = z.object({
  name: z.string().min(1).max(255),
  startDate: z.string().date().optional(),
  endDate: z.string().date().optional(),
  goal: z.string().optional(),
});

interface CompleteSprintInput {
  moveIncompleteTo: string | "backlog";  // sprint ID or "backlog"
}
```

Sprint start validation:
```typescript
async function startSprint(sprintId: string, projectId: string): Promise<void> {
  const activeSprint = await findActiveSprintByProject(projectId);
  if (activeSprint) throw new ConflictError("Another sprint is already active");
  await db.update(sprint).set({ status: "active" }).where(eq(sprint.id, sprintId));
}
```

**Testing**:
- `Unit: create sprint defaults to status="planned"`
- `Unit: start sprint when another is active returns 409`
- `Unit: complete sprint moves incomplete issues to specified target`
- `Unit: complete sprint with moveIncompleteTo="backlog" sets sprintId=null on issues`
- `Integration: add issue to sprint sets issue.sprintId`
- `Integration: remove issue from sprint sets issue.sprintId=null`
- `E2E: create sprint → add 5 issues → start sprint → complete 3 → complete sprint → 2 move to backlog`

#### 4.2 — Backlog Management

**What**: A dedicated backlog view showing unassigned issues ordered by priority, with drag-to-sprint.

**Design**:

Backlog component:
```
BacklogView
├── BacklogToolbar (filters, estimation toggle)
├── BacklogList (issues where sprintId IS NULL, ordered by sortOrder)
│   └── DraggableIssueRow[]
└── SprintPanel (current/upcoming sprints)
    └── SprintSection[]
        ├── SprintHeader (name, date range, point total)
        └── DraggableIssueRow[]
```

Drag from backlog to sprint: sets `issue.sprintId` via PATCH.
Drag within backlog: updates `issue.sortOrder`.

Estimation summary:
```typescript
interface SprintEstimation {
  totalPoints: number;
  issueCount: number;
  estimatedCount: number;    // issues with estimate_points set
  unestimatedCount: number;
}
```

**Testing**:
- `Unit: backlog shows only issues with sprintId=null`
- `Unit: sprint panel shows point totals for estimated issues`
- `Integration: drag issue from backlog to sprint fires PATCH with sprintId`
- `Integration: drag issue within backlog updates sortOrder`
- `E2E: create 10 issues → assign 5 to sprint → backlog shows 5, sprint shows 5`

#### 4.3 — Burndown & Velocity Charts

**What**: Sprint burndown chart and team velocity chart computed from activity data.

**Design**:

Data aggregation queries:

Burndown (daily snapshot):
```typescript
interface BurndownDataPoint {
  date: string;           // ISO date
  totalScope: number;     // total points in sprint at that date
  completedScope: number; // completed points at that date
  idealBurndown: number;  // linear ideal line
}

async function computeBurndown(sprintId: string): Promise<BurndownDataPoint[]> {
  // 1. Get sprint start/end dates
  // 2. For each day, count total points (from activity log: issues added/removed)
  // 3. For each day, count completed points (status_category = "completed")
  // 4. Compute ideal line: totalScope * (daysRemaining / totalDays)
}
```

Velocity (per-sprint summary):
```typescript
interface VelocityDataPoint {
  sprintId: string;
  sprintName: string;
  committedPoints: number;    // points at sprint start
  completedPoints: number;    // points at sprint end
  issuesCommitted: number;
  issuesCompleted: number;
}

async function computeVelocity(projectId: string, sprintCount: number): Promise<VelocityDataPoint[]>;
```

Chart rendering: use Recharts (React charting library) for burndown line chart and velocity bar chart.

API routes:
- `GET /api/workspaces/:slug/sprints/:sprintId/burndown` — burndown data
- `GET /api/workspaces/:slug/projects/:projectId/velocity?sprints=6` — velocity data

**Testing**:
- `Unit: burndown computation returns one data point per day in sprint range`
- `Unit: burndown ideal line starts at totalScope and ends at 0`
- `Unit: velocity returns one entry per completed sprint`
- `Unit: committedPoints counts points at sprint start (from activity log)`
- `Integration: complete 2 issues mid-sprint → burndown completedScope increases`
- `Fixture: burndown with known test data matches expected output from fixtures/burndown.json`

#### 4.4 — Basic Reporting Dashboard

**What**: A project dashboard showing key metrics: open issues by status, issues by priority, cycle time distribution, and recent activity.

**Design**:

Dashboard metrics:
```typescript
interface ProjectDashboard {
  issuesByStatusCategory: { category: StatusCategory; count: number }[];
  issuesByPriority: { priority: Priority; count: number }[];
  issuesCreatedLast30Days: { date: string; count: number }[];
  issuesCompletedLast30Days: { date: string; count: number }[];
  averageCycleTimeHours: number;     // mean time from "started" to "completed"
  overdueIssueCount: number;         // due_date < today AND status_category != "completed"
  recentActivity: ActivityEntry[];
}
```

Cycle time query:
```sql
SELECT AVG(EXTRACT(EPOCH FROM (
  (a2.created_at - a1.created_at)
)) / 3600) AS avg_cycle_time_hours
FROM activity a1
JOIN activity a2 ON a1.entity_id = a2.entity_id
WHERE a1.action = 'status_changed'
  AND a1.changes->>'status'->>'to' IN (SELECT name FROM ... WHERE category = 'started')
  AND a2.action = 'status_changed'
  AND a2.changes->>'status'->>'to' IN (SELECT name FROM ... WHERE category = 'completed')
  AND a2.created_at > a1.created_at
  AND a1.project_id = $projectId;
```

API route:
- `GET /api/workspaces/:slug/projects/:projectId/dashboard` — project dashboard metrics

**Testing**:
- `Unit: issuesByStatusCategory sums correctly across all project issues`
- `Unit: overdueIssueCount excludes completed and cancelled issues`
- `Unit: averageCycleTimeHours computed from activity log status transitions`
- `Integration: creating and completing issues changes dashboard metrics`
- `E2E: navigate to project dashboard → all metric cards render with correct values`

---

## Phase 5: Dependencies, Sections & Search

### Purpose
Add issue dependency tracking (blocks/is-blocked-by), sections for organizing issues within projects, and full-text search. These are essential for teams coordinating complex work with many interrelated tasks.

### Tasks

#### 5.1 — Issue Dependencies

**What**: Create and manage blocking/related relationships between issues.

**Design**:

API routes:
- `POST /api/workspaces/:slug/issues/:issueId/dependencies` — create dependency
- `GET /api/workspaces/:slug/issues/:issueId/dependencies` — list dependencies (both directions)
- `DELETE /api/workspaces/:slug/dependencies/:depId` — remove dependency

```typescript
export const createDependencySchema = z.object({
  dependsOnId: z.string().uuid(),
  dependencyType: z.enum(["blocks", "is_blocked_by", "relates_to", "duplicates"]),
});
```

Cycle detection (prevent circular blocking):
```typescript
async function wouldCreateCycle(issueId: string, dependsOnId: string): Promise<boolean> {
  // Recursive CTE: traverse from dependsOnId following "blocks" edges
  // If we reach issueId, there would be a cycle
  const result = await db.execute(sql`
    WITH RECURSIVE chain AS (
      SELECT depends_on_id AS id FROM issue_dependency
      WHERE issue_id = ${dependsOnId} AND dependency_type = 'blocks'
      UNION ALL
      SELECT d.depends_on_id FROM issue_dependency d
      JOIN chain c ON d.issue_id = c.id
      WHERE d.dependency_type = 'blocks'
    )
    SELECT 1 FROM chain WHERE id = ${issueId} LIMIT 1
  `);
  return result.length > 0;
}
```

**Testing**:
- `Unit: create dependency stores row in issue_dependency`
- `Unit: create dependency with same issue as both sides returns 400`
- `Unit: create duplicate dependency returns 409`
- `Unit: cycle detection prevents A blocks B, B blocks A`
- `Unit: cycle detection prevents A→B→C→A cycle`
- `Integration: list dependencies returns both "blocks" and "is_blocked_by" perspectives`
- `Integration: dependency arrows render in timeline view`

#### 5.2 — Sections

**What**: Sections group issues within a project (like Asana sections or Linear's grouping).

**Design**:

API routes:
- `POST /api/workspaces/:slug/projects/:projectId/sections` — create section
- `GET /api/workspaces/:slug/projects/:projectId/sections` — list sections with issue counts
- `PATCH /api/workspaces/:slug/sections/:sectionId` — rename section
- `DELETE /api/workspaces/:slug/sections/:sectionId` — delete section (moves issues to "unsectioned")
- `PATCH /api/workspaces/:slug/issues/:issueId` — set `sectionId` on issue

**Testing**:
- `Unit: create section with name and sortOrder`
- `Unit: delete section sets sectionId=null on associated issues`
- `Integration: list view groups issues by section when grouping is set`
- `E2E: create section "API Work" → drag 3 issues into it → section header shows count 3`

#### 5.3 — Full-Text Search

**What**: Workspace-wide search across issue titles, descriptions, and comments.

**Design**:

API route:
- `GET /api/workspaces/:slug/search?q=oauth&type=issue,comment&limit=20`

Search service:
```typescript
interface SearchResult {
  type: "issue" | "comment" | "project";
  id: string;
  issueKey?: string;
  title: string;
  snippet: string;         // highlighted text fragment
  projectName: string;
  rank: number;
}

async function search(workspaceId: string, query: string, types: string[]): Promise<SearchResult[]> {
  // Uses PostgreSQL ts_rank and ts_headline for ranking and snippets
  const results = await db.execute(sql`
    SELECT id, title,
      ts_rank(to_tsvector('english', coalesce(title, '') || ' ' || coalesce(description, '')),
              plainto_tsquery('english', ${query})) AS rank,
      ts_headline('english', coalesce(description, ''),
                  plainto_tsquery('english', ${query}),
                  'StartSel=<mark>, StopSel=</mark>, MaxWords=30') AS snippet
    FROM issue
    WHERE workspace_id = ${workspaceId}
      AND to_tsvector('english', coalesce(title, '') || ' ' || coalesce(description, ''))
          @@ plainto_tsquery('english', ${query})
    ORDER BY rank DESC
    LIMIT 20
  `);
  return results;
}
```

Frontend: Command palette (Cmd+K) with search input that queries this endpoint.

**Testing**:
- `Unit: search for "authentication" matches issue with title "Implement authentication flow"`
- `Unit: search returns highlighted snippet with <mark> tags`
- `Unit: search results ranked by relevance (title match ranks higher than description match)`
- `Unit: search scoped to workspace (no cross-workspace leakage)`
- `Integration: search across issues and comments returns unified results`
- `E2E: press Cmd+K → type "oauth" → results appear → click result → navigates to issue`

---

## Phase 6: Real-Time Updates & Notifications

### Purpose
Add live updates via Server-Sent Events so multiple users see changes in real time, and a notification system for assignments, mentions, and status changes. After this phase, the tool supports team collaboration without manual page refreshes.

### Tasks

#### 6.1 — Server-Sent Events (SSE) Infrastructure

**What**: SSE endpoint that streams issue/project changes to connected clients.

**Design**:

SSE endpoint: `GET /api/workspaces/:slug/events`

Event types:
```typescript
type SSEEvent =
  | { type: "issue.created"; data: Issue }
  | { type: "issue.updated"; data: { id: string; changes: Record<string, unknown> } }
  | { type: "issue.deleted"; data: { id: string } }
  | { type: "comment.created"; data: Comment }
  | { type: "sprint.updated"; data: Sprint }
  | { type: "notification"; data: Notification };
```

Architecture:
1. API server publishes events to Redis Pub/Sub channel `workspace:{workspaceId}:events`.
2. SSE endpoint subscribes to the Redis channel and forwards events to the HTTP stream.
3. Client-side hook reconnects on disconnect with exponential backoff.

```typescript
// Client-side hook
function useRealtimeEvents(workspaceSlug: string) {
  useEffect(() => {
    const eventSource = new EventSource(`/api/workspaces/${workspaceSlug}/events`);
    eventSource.onmessage = (event) => {
      const parsed = JSON.parse(event.data);
      // Update local stores based on event type
    };
    return () => eventSource.close();
  }, [workspaceSlug]);
}
```

**Testing**:
- `Unit: SSE endpoint returns Content-Type: text/event-stream`
- `Unit: publishing event to Redis channel delivers it to connected SSE client`
- `Integration: user A updates issue → user B's board view reflects change without refresh`
- `Integration: SSE reconnects after disconnect with 1s → 2s → 4s backoff`
- `Integration: SSE events scoped to workspace (no cross-workspace leakage)`

#### 6.2 — Notification System

**What**: In-app notifications for assignments, mentions, and watched issue updates.

**Design**:

Notification triggers:
```typescript
const NOTIFICATION_TRIGGERS = {
  "issue.assigned": { recipients: "assignee", template: "{actor} assigned {issueKey} to you" },
  "issue.mentioned": { recipients: "mentioned", template: "{actor} mentioned you in {issueKey}" },
  "issue.status_changed": { recipients: "watchers", template: "{actor} changed {issueKey} to {newStatus}" },
  "comment.created": { recipients: "watchers", template: "{actor} commented on {issueKey}" },
  "sprint.started": { recipients: "team", template: "Sprint {sprintName} has started" },
};
```

API routes:
- `GET /api/workspaces/:slug/notifications` — list notifications (paginated, unread first)
- `POST /api/workspaces/:slug/notifications/mark-read` — mark specific notifications as read
- `POST /api/workspaces/:slug/notifications/mark-all-read` — mark all as read

Notification delivery pipeline:
1. Activity service emits event to BullMQ `notification` queue.
2. Notification worker resolves recipients (assignee, watchers, mentioned users).
3. Worker creates notification rows in database.
4. Worker publishes SSE event for real-time delivery.

```typescript
interface Notification {
  id: string;
  userId: string;
  workspaceId: string;
  title: string;
  body: string | null;
  entityType: string;
  entityId: string;
  isRead: boolean;
  createdAt: string;
}
```

**Testing**:
- `Unit: assigning issue creates notification for assignee`
- `Unit: @mentioning user in comment creates notification for mentioned user`
- `Unit: notification not created for the actor themselves`
- `Unit: mark-read updates isRead=true and sets readAt`
- `Integration: notification appears in real-time via SSE`
- `Integration: notification count badge updates without page refresh`
- `E2E: user A assigns issue to user B → user B sees notification bell with count 1`

---

## Phase 7: Time Tracking & Resource Management

### Purpose
Add time logging, estimation tracking, and workload views. After this phase, managers can see who is overloaded, track time against estimates, and plan capacity for upcoming sprints.

### Tasks

#### 7.1 — Time Entry CRUD

**What**: Log time against issues with optional billability flag.

**Design**:

API routes:
- `POST /api/workspaces/:slug/issues/:issueId/time-entries` — log time
- `GET /api/workspaces/:slug/issues/:issueId/time-entries` — list time entries for issue
- `GET /api/workspaces/:slug/time-entries?userId=...&from=...&to=...` — list time entries (filtered)
- `PATCH /api/workspaces/:slug/time-entries/:entryId` — update time entry
- `DELETE /api/workspaces/:slug/time-entries/:entryId` — delete time entry

```typescript
export const createTimeEntrySchema = z.object({
  durationMinutes: z.number().int().positive().max(1440),  // max 24 hours
  description: z.string().optional(),
  loggedDate: z.string().date().default(() => new Date().toISOString().split("T")[0]),
  metadata: z.object({
    billable: z.boolean().default(true),
    ratePerHour: z.number().optional(),
  }).default({}),
});
```

**Testing**:
- `Unit: create time entry with 120 minutes stores correctly`
- `Unit: time entry with durationMinutes=0 returns 400`
- `Unit: time entry with durationMinutes > 1440 returns 400`
- `Integration: total time logged for issue computed by SUM(duration_minutes)`
- `Integration: time entries filtered by date range return correct subset`

#### 7.2 — Workload View

**What**: A team workload heatmap showing each member's assigned issues and logged hours.

**Design**:

API route:
- `GET /api/workspaces/:slug/workload?teamId=...&from=...&to=...`

```typescript
interface WorkloadEntry {
  userId: string;
  displayName: string;
  avatarUrl: string;
  capacityHoursPerWeek: number;   // from user.profile.capacity_hours_per_week
  assignedIssueCount: number;
  assignedPoints: number;
  loggedHoursThisWeek: number;
  utilizationPercent: number;      // loggedHours / capacity * 100
}
```

Frontend: horizontal bar chart per team member with capacity line.

**Testing**:
- `Unit: workload computation sums assigned issues and points correctly`
- `Unit: utilization percent computed as loggedHours / capacity * 100`
- `Unit: user with no capacity set defaults to 40 hours/week`
- `Integration: assigning more issues increases assignedIssueCount`
- `E2E: workload view shows all team members with correct bar widths`

---

## Phase 8: Integrations — Slack, GitHub, Webhooks

### Purpose
Connect the PM tool to the external tools teams already use. After this phase, issue updates appear in Slack, GitHub PRs link to issues, and external systems can subscribe to webhooks.

### Tasks

#### 8.1 — Webhook System

**What**: Outbound webhooks that fire on configurable events with HMAC signature verification.

**Design**:

API routes:
- `POST /api/workspaces/:slug/webhooks` — create webhook
- `GET /api/workspaces/:slug/webhooks` — list webhooks
- `PATCH /api/workspaces/:slug/webhooks/:webhookId` — update webhook
- `DELETE /api/workspaces/:slug/webhooks/:webhookId` — delete webhook

```typescript
export const createWebhookSchema = z.object({
  url: z.string().url(),
  events: z.array(z.enum([
    "issue.created", "issue.updated", "issue.deleted",
    "comment.created", "sprint.started", "sprint.completed",
  ])).min(1),
});
```

Webhook delivery (BullMQ worker):
```typescript
async function deliverWebhook(payload: WebhookPayload): Promise<void> {
  const signature = createHmac("sha256", webhook.secret)
    .update(JSON.stringify(payload))
    .digest("hex");

  const response = await fetch(webhook.url, {
    method: "POST",
    headers: {
      "Content-Type": "application/json",
      "X-Webhook-Signature": `sha256=${signature}`,
      "X-Webhook-Event": payload.eventType,
    },
    body: JSON.stringify(payload),
    signal: AbortSignal.timeout(10000),
  });

  if (!response.ok) throw new Error(`Webhook failed: ${response.status}`);
}
```

Retry policy: 3 attempts with exponential backoff (1s, 10s, 60s). After 3 failures, mark as `dead_letter`.

**Testing**:
- `Unit: webhook HMAC signature matches expected value for known payload + secret`
- `Unit: webhook delivery includes X-Webhook-Signature and X-Webhook-Event headers`
- `Unit: failed delivery retries 3 times with exponential backoff`
- `Unit: after 3 failures, webhook marked as dead_letter`
- `Integration (mocked): issue.created event triggers webhook delivery to mock server`
- `Integration (mocked): webhook with invalid URL fails gracefully without crashing worker`

#### 8.2 — GitHub Integration

**What**: Link GitHub PRs to issues, auto-update issue status when PR is merged.

**Design**:

OAuth flow:
1. User initiates GitHub connection from workspace settings.
2. OAuth 2.0 authorization code flow → store access token in `integration.credentials` (encrypted).
3. Register webhook on GitHub repo for `pull_request` events.

Inbound webhook handler:
```typescript
// POST /api/webhooks/github
async function handleGitHubWebhook(event: string, payload: GitHubWebhookPayload) {
  if (event === "pull_request" && payload.action === "opened") {
    // Parse issue key from PR title or branch name (e.g., "AUTH-42-implement-oauth")
    const issueKey = extractIssueKey(payload.pull_request.title, payload.pull_request.head.ref);
    if (issueKey) {
      await updateIssueMetadata(issueKey, {
        github_pr: payload.pull_request.html_url,
        github_pr_status: "open",
      });
    }
  }
  if (event === "pull_request" && payload.action === "closed" && payload.pull_request.merged) {
    const issueKey = extractIssueKey(payload.pull_request.title, payload.pull_request.head.ref);
    if (issueKey) {
      await updateIssueStatus(issueKey, "done");
      await updateIssueMetadata(issueKey, { github_pr_status: "merged" });
    }
  }
}
```

Issue key extraction:
```typescript
function extractIssueKey(title: string, branch: string): string | null {
  const pattern = /([A-Z]+-\d+)/;
  return title.match(pattern)?.[1] ?? branch.match(pattern)?.[1] ?? null;
}
```

**Testing**:
- `Unit: extractIssueKey("AUTH-42 implement oauth") returns "AUTH-42"`
- `Unit: extractIssueKey("feat: add login", "feature/AUTH-42-login") returns "AUTH-42"`
- `Unit: extractIssueKey("random title", "main") returns null`
- `Integration (mocked): GitHub PR opened with issue key in title links PR URL to issue metadata`
- `Integration (mocked): GitHub PR merged auto-transitions issue to "done" status`
- `Integration (mocked): GitHub webhook with invalid signature returns 401`

#### 8.3 — Slack Integration

**What**: Send issue notifications to Slack channels; create issues from Slack messages.

**Design**:

Outbound: issue events → Slack message via Slack Incoming Webhook or Slack API.

```typescript
interface SlackNotification {
  channel: string;
  blocks: SlackBlock[];
}

function formatIssueCreatedSlack(issue: Issue, project: Project): SlackNotification {
  return {
    channel: integration.config.channelId,
    blocks: [
      { type: "section", text: { type: "mrkdwn",
        text: `*New issue:* <${appUrl}/issues/${issue.id}|${issue.issueKey} ${issue.title}>\n` +
              `Priority: ${issue.priority} | Assignee: ${issue.assigneeName ?? "Unassigned"}` }},
    ],
  };
}
```

Inbound: Slack slash command `/pmtool create [title]` creates an issue.

**Testing**:
- `Unit: Slack message format includes issue key, title, priority, and link`
- `Integration (mocked Slack API): issue creation sends message to configured channel`
- `Integration (mocked): Slack slash command creates issue and responds with confirmation`

---

## Phase 9: Portfolio, Goals & Advanced Workflows

### Purpose
Add portfolio management across multiple projects, OKR/goal tracking, and custom workflow automation. These features target managers and PMOs who coordinate work across teams.

### Tasks

#### 9.1 — Portfolio Management

**What**: Group projects into portfolios with rollup progress metrics.

**Design**:

API routes:
- `POST /api/workspaces/:slug/portfolios` — create portfolio
- `GET /api/workspaces/:slug/portfolios` — list portfolios
- `GET /api/workspaces/:slug/portfolios/:portfolioId` — portfolio with project rollups
- `PATCH /api/workspaces/:slug/portfolios/:portfolioId` — update portfolio (add/remove projects)

```typescript
interface PortfolioRollup {
  portfolioId: string;
  name: string;
  projects: {
    projectId: string;
    name: string;
    status: string;
    totalIssues: number;
    completedIssues: number;
    completionPercent: number;
    overdueCount: number;
    activeSprintName: string | null;
  }[];
  aggregates: {
    totalIssues: number;
    completedIssues: number;
    overallCompletionPercent: number;
    totalOverdue: number;
  };
}
```

**Testing**:
- `Unit: portfolio rollup computes completionPercent per project`
- `Unit: portfolio aggregates sum across all projects`
- `Integration: adding project to portfolio includes it in rollup`
- `E2E: portfolio view shows all projects with progress bars and overdue counts`

#### 9.2 — Goals & OKR Tracking

**What**: Hierarchical goals with progress tracking linked to projects and issues.

**Design**:

API routes:
- `POST /api/workspaces/:slug/goals` — create goal
- `GET /api/workspaces/:slug/goals` — list goals (tree structure)
- `PATCH /api/workspaces/:slug/goals/:goalId` — update goal progress
- `DELETE /api/workspaces/:slug/goals/:goalId` — delete goal

```typescript
export const createGoalSchema = z.object({
  name: z.string().min(1).max(500),
  description: z.string().optional(),
  parentId: z.string().uuid().optional(),
  ownerId: z.string().uuid().optional(),
  dueDate: z.string().date().optional(),
  progress: z.object({
    metricType: z.enum(["percentage", "number", "currency", "boolean"]),
    targetValue: z.number(),
    currentValue: z.number().default(0),
    linkedProjectIds: z.array(z.string().uuid()).default([]),
    autoCalculate: z.boolean().default(false),
  }),
});
```

Auto-calculation: when `autoCalculate=true`, goal progress is computed from linked projects' completion percentages.

**Testing**:
- `Unit: auto-calculated goal progress equals avg completion of linked projects`
- `Unit: nested goals form a tree with parent_id self-reference`
- `Integration: completing issues in linked project updates goal progress`
- `E2E: create goal "Q3 Launch" → link 3 projects → progress bar shows aggregate`

#### 9.3 — Custom Workflow Automation

**What**: No-code automation rules: "when status changes to Done, assign to QA lead" or "when due date is tomorrow, send notification."

**Design**:

Automation rule stored in `project.config.automations` (JSONB):
```typescript
interface AutomationRule {
  id: string;
  name: string;
  trigger: {
    type: "status_changed" | "issue_created" | "due_date_approaching" | "assignee_changed";
    config: Record<string, unknown>;  // e.g., { toStatus: "done" } or { daysBefore: 1 }
  };
  conditions: {
    field: string;
    op: "eq" | "neq" | "in";
    value: unknown;
  }[];
  action: {
    type: "change_status" | "assign_user" | "add_label" | "send_notification" | "webhook";
    config: Record<string, unknown>;
  };
  isActive: boolean;
}
```

Automation engine:
```typescript
async function evaluateAutomations(
  event: ActivityEntry,
  projectConfig: ProjectConfig
): Promise<void> {
  for (const rule of projectConfig.automations) {
    if (!rule.isActive) continue;
    if (!matchesTrigger(rule.trigger, event)) continue;
    if (!matchesConditions(rule.conditions, event)) continue;
    await executeAction(rule.action, event);
  }
}
```

**Testing**:
- `Unit: trigger "status_changed" with config { toStatus: "done" } matches status change to done`
- `Unit: condition { field: "priority", op: "eq", value: "urgent" } matches urgent issues only`
- `Unit: action "assign_user" sets assigneeId on the issue`
- `Unit: action "add_label" appends label to issue.labels array`
- `Integration: issue status change to "done" triggers automation to assign QA lead`
- `Integration: automation with condition filters only matching issues`

---

## Phase 10: AI Capabilities

### Purpose
Implement the AI-native differentiators: task generation from natural language, deadline risk prediction, automated status reports, and natural-language project queries. This is the core competitive advantage over incumbents.

### Tasks

#### 10.1 — AI Task Generation from Natural Language

**What**: Convert a natural-language project brief into a structured task breakdown with estimates and dependencies.

**Design**:

API route:
- `POST /api/workspaces/:slug/ai/generate-tasks`

```typescript
export const generateTasksSchema = z.object({
  brief: z.string().min(10).max(5000),
  projectId: z.string().uuid(),
  options: z.object({
    estimationType: z.enum(["fibonacci", "hours", "tshirt"]).default("fibonacci"),
    maxDepth: z.number().int().min(1).max(3).default(2),  // epic → story → task
    includeAcceptanceCriteria: z.boolean().default(true),
  }).default({}),
});

interface GeneratedTaskPlan {
  tasks: {
    title: string;
    description: string;
    issueType: IssueType;
    estimatePoints: number | null;
    priority: Priority;
    parentTitle: string | null;   // for hierarchy
    dependsOn: string[];          // titles of blocking tasks
    acceptanceCriteria: string[];
  }[];
  suggestedTimeline: {
    totalPoints: number;
    estimatedSprints: number;     // based on project's average velocity
  };
}
```

LLM prompt structure:
```typescript
const SYSTEM_PROMPT = `You are a project planning assistant. Given a project brief,
generate a structured task breakdown following these rules:
1. Create a hierarchy: Epics contain Stories, Stories contain Tasks
2. Each task has a clear, actionable title starting with a verb
3. Estimate in Fibonacci points (1, 2, 3, 5, 8, 13)
4. Identify blocking dependencies between tasks
5. Add acceptance criteria for each story/task
6. Prioritize tasks that unblock others as "high"

Output valid JSON matching the GeneratedTaskPlan schema.`;
```

**Testing**:
- `Unit: LLM response parsed into GeneratedTaskPlan structure`
- `Unit: invalid LLM JSON response triggers retry with structured format reminder`
- `Unit: generated tasks have unique titles (no duplicates)`
- `Unit: dependency references resolve to valid task titles`
- `Integration: generated tasks can be batch-created in a project`
- `Integration (mocked LLM): brief "Build a user authentication system" generates tasks for registration, login, password reset, session management`

#### 10.2 — Predictive Deadline Risk Detection

**What**: Score each issue and sprint for deadline risk based on historical velocity, team capacity, and task complexity.

**Design**:

Risk scoring runs as a background job (BullMQ, scheduled every 6 hours).

```typescript
interface RiskScore {
  issueId: string;
  score: number;           // 0.0 (no risk) to 1.0 (certain miss)
  factors: {
    velocityTrend: number;    // declining velocity increases risk
    estimateAccuracy: number; // history of underestimation increases risk
    dependencyRisk: number;   // blocked by at-risk issues increases risk
    capacityRisk: number;     // assignee overloaded increases risk
    timeRemaining: number;    // days until due date
  };
  explanation: string;       // human-readable risk summary
}

async function computeRiskScores(projectId: string): Promise<RiskScore[]> {
  // 1. Gather velocity data (points completed per sprint, last 6 sprints)
  // 2. For each issue with a due date and status_category != "completed":
  //    a. Estimate remaining effort from estimate_points
  //    b. Compare against team velocity trend
  //    c. Check if blocking issues are themselves at risk
  //    d. Check assignee workload
  //    e. Calculate days remaining vs. estimated days needed
  // 3. Combine factors into weighted score
  // 4. Store score in issue.metadata.risk_score
}
```

Risk factor weights:
```typescript
const RISK_WEIGHTS = {
  velocityTrend: 0.25,
  estimateAccuracy: 0.20,
  dependencyRisk: 0.20,
  capacityRisk: 0.15,
  timeRemaining: 0.20,
};
```

API route:
- `GET /api/workspaces/:slug/projects/:projectId/risk` — list at-risk issues sorted by score

**Testing**:
- `Unit: issue with 0 days remaining and 5 points remaining scores > 0.8`
- `Unit: issue with no due date has risk score 0`
- `Unit: issue blocked by at-risk issue inherits dependency risk`
- `Unit: declining velocity trend (3 consecutive sprints) increases velocityTrend factor`
- `Fixture: project with known velocity data produces expected risk scores from fixtures/risk-scores.json`
- `Integration: risk scores written to issue.metadata.risk_score`

#### 10.3 — Automated Status Reports

**What**: Generate executive-style progress reports from live project data.

**Design**:

API route:
- `POST /api/workspaces/:slug/projects/:projectId/ai/status-report`

```typescript
export const statusReportSchema = z.object({
  period: z.enum(["daily", "weekly", "sprint"]),
  audience: z.enum(["team", "executive", "stakeholder"]).default("team"),
});

interface StatusReport {
  title: string;
  period: { from: string; to: string };
  summary: string;                         // 2-3 sentence executive summary
  highlights: string[];                    // key achievements
  blockers: { issueKey: string; title: string; reason: string }[];
  metrics: {
    issuesCompleted: number;
    issuesCreated: number;
    pointsCompleted: number;
    velocityVsPrevious: string;             // "+12%" or "-8%"
  };
  risksAndConcerns: string[];
  nextPeriodFocus: string[];
}
```

Data gathering before LLM call:
1. Query completed issues in period.
2. Query created issues in period.
3. Query blocked issues.
4. Query sprint burndown if sprint-based.
5. Package as context for LLM.

**Testing**:
- `Unit: data gathering collects correct issues for weekly period`
- `Unit: LLM response parsed into StatusReport structure`
- `Integration (mocked LLM): weekly report for project with 10 completed issues includes them in highlights`
- `Integration: executive audience report is shorter and higher-level than team report`

#### 10.4 — Natural-Language Project Queries

**What**: Answer questions like "what is blocking the Q3 launch?" by querying project data.

**Design**:

API route:
- `POST /api/workspaces/:slug/ai/query`

```typescript
export const querySchema = z.object({
  question: z.string().min(5).max(500),
  projectId: z.string().uuid().optional(),  // scope to specific project
});

interface QueryResponse {
  answer: string;
  sources: {
    type: "issue" | "comment" | "sprint";
    id: string;
    title: string;
    relevance: string;
  }[];
}
```

Query pipeline:
1. Parse question to identify intent (blockers, status, timeline, assignment).
2. Execute relevant database queries (dependency chains, status filters, timeline data).
3. Pass structured data + question to LLM for natural-language synthesis.
4. Return answer with source references.

**Testing**:
- `Unit: question "what is blocking AUTH-42?" queries dependencies for AUTH-42`
- `Unit: question "who is working on authentication?" queries issues with "auth" label or keyword`
- `Integration (mocked LLM): response includes source issue references`
- `E2E: ask "what is the sprint progress?" → response includes burndown metrics`

---

## Phase 11: OAuth, SSO & Enterprise Security

### Purpose
Add OAuth 2.0 provider support (login with GitHub/Google), SAML SSO for enterprise customers, and API token management. These are prerequisites for enterprise adoption and comply with OWASP API Security Top 10 and ISO/IEC 27001 requirements.

### Tasks

#### 11.1 — OAuth 2.0 Login (GitHub, Google)

**What**: Allow users to register and log in via GitHub or Google OAuth.

**Design**:

OAuth flow using Oslo:
```typescript
import { GitHub, Google } from "oslo/oauth2";

const githubAuth = new GitHub(GITHUB_CLIENT_ID, GITHUB_CLIENT_SECRET);
const googleAuth = new Google(GOOGLE_CLIENT_ID, GOOGLE_CLIENT_SECRET, REDIRECT_URI);

// GET /api/auth/github → redirect to GitHub authorize URL
// GET /api/auth/github/callback → exchange code for token, create/link user
// GET /api/auth/google → redirect to Google authorize URL
// GET /api/auth/google/callback → exchange code for token, create/link user
```

Account linking: if OAuth email matches existing user, link the OAuth identity. Otherwise, create new user.

**Testing**:
- `Unit: OAuth redirect URL includes correct scopes and state parameter`
- `Unit: callback with valid code creates user and session`
- `Unit: callback with existing email links OAuth identity to existing account`
- `Unit: callback with invalid state parameter returns 400`
- `Integration (mocked OAuth): full login flow from redirect to session creation`

#### 11.2 — API Token Management

**What**: Personal API tokens for programmatic access (CI/CD, scripts).

**Design**:

API routes:
- `POST /api/auth/tokens` — create API token
- `GET /api/auth/tokens` — list tokens (without revealing values)
- `DELETE /api/auth/tokens/:tokenId` — revoke token

```typescript
export const createTokenSchema = z.object({
  name: z.string().min(1).max(255),
  expiresAt: z.string().datetime().optional(),
  scopes: z.array(z.enum(["read", "write", "admin"])).default(["read", "write"]),
});
```

Token format: `pmtool_` prefix + 32 random bytes (base64url encoded). Stored as SHA-256 hash.

**Testing**:
- `Unit: created token starts with "pmtool_" prefix`
- `Unit: token stored as SHA-256 hash, not plaintext`
- `Unit: API request with valid token authenticates`
- `Unit: revoked token returns 401`
- `Unit: expired token returns 401`

#### 11.3 — SCIM 2.0 User Provisioning

**What**: Automated user provisioning/deprovisioning from identity providers (Okta, Azure AD).

**Design**:

SCIM endpoints (RFC 7643/7644):
- `GET /api/scim/v2/Users` — list users
- `GET /api/scim/v2/Users/:id` — get user
- `POST /api/scim/v2/Users` — create user
- `PATCH /api/scim/v2/Users/:id` — update user
- `DELETE /api/scim/v2/Users/:id` — deactivate user

```typescript
interface SCIMUser {
  schemas: ["urn:ietf:params:scim:schemas:core:2.0:User"];
  id: string;
  userName: string;
  displayName: string;
  emails: { value: string; primary: boolean }[];
  active: boolean;
}
```

**Testing**:
- `Unit: SCIM create user maps to local user table`
- `Unit: SCIM deactivate user sets isActive=false`
- `Unit: SCIM list users supports pagination (startIndex, count)`
- `Integration: Okta-style provisioning request creates workspace member`

---

## Phase 12: iCalendar Export, MCP Server & Polish

### Purpose
Final integrations and production polish: iCalendar export for calendar sync (RFC 5545), MCP server for AI agent interoperability, Docker production image, and performance optimization.

### Tasks

#### 12.1 — iCalendar Export

**What**: Export project milestones and issue due dates as iCalendar (.ics) feeds.

**Design**:

API routes:
- `GET /api/workspaces/:slug/projects/:projectId/calendar.ics` — project calendar feed
- `GET /api/workspaces/:slug/sprints/:sprintId/calendar.ics` — sprint calendar feed

```typescript
function issueToVTODO(issue: Issue, projectName: string): string {
  return [
    "BEGIN:VTODO",
    `UID:${issue.id}@pmtool`,
    `DTSTAMP:${formatICalDate(issue.updatedAt)}`,
    issue.dueDate ? `DUE;VALUE=DATE:${issue.dueDate.replace(/-/g, "")}` : "",
    `SUMMARY:[${issue.issueKey}] ${issue.title}`,
    `DESCRIPTION:${escapeICalText(issue.description ?? "")}`,
    `STATUS:${mapStatusToICalStatus(issue.statusCategory)}`,
    `PRIORITY:${mapPriorityToICalPriority(issue.priority)}`,
    "END:VTODO",
  ].filter(Boolean).join("\r\n");
}

function mapStatusToICalStatus(category: StatusCategory): string {
  switch (category) {
    case "completed": return "COMPLETED";
    case "started": return "IN-PROCESS";
    case "cancelled": return "CANCELLED";
    default: return "NEEDS-ACTION";
  }
}
```

**Testing**:
- `Unit: iCal output contains valid VCALENDAR envelope`
- `Unit: issue with due date generates VTODO with DUE field`
- `Unit: completed issue maps to STATUS:COMPLETED`
- `Unit: iCal text properly escaped (newlines, commas, semicolons)`
- `Integration: Google Calendar imports .ics feed without errors`

#### 12.2 — MCP Server

**What**: Model Context Protocol server enabling AI agents to manage issues, query project state, and generate reports.

**Design**:

MCP tools exposed:
```typescript
const MCP_TOOLS = [
  {
    name: "list_issues",
    description: "List issues in a project with optional filters",
    parameters: { projectId: "string", status: "string?", assignee: "string?", limit: "number?" },
  },
  {
    name: "create_issue",
    description: "Create a new issue in a project",
    parameters: { projectId: "string", title: "string", description: "string?", priority: "string?" },
  },
  {
    name: "update_issue",
    description: "Update an existing issue's fields",
    parameters: { issueId: "string", status: "string?", assignee: "string?", priority: "string?" },
  },
  {
    name: "get_project_status",
    description: "Get project progress metrics and sprint status",
    parameters: { projectId: "string" },
  },
  {
    name: "search_issues",
    description: "Full-text search across issues",
    parameters: { query: "string", projectId: "string?" },
  },
];
```

Transport: Streamable HTTP (2026 MCP standard, replacing deprecated SSE transport).

**Testing**:
- `Unit: MCP tool list_issues returns issues matching filters`
- `Unit: MCP tool create_issue creates issue and returns issue key`
- `Unit: MCP tool update_issue changes status and records activity`
- `Integration: MCP client connects via Streamable HTTP and invokes tools`

#### 12.3 — Docker Production Image & Performance

**What**: Multi-stage Docker build, production configuration, and performance optimization.

**Design**:

```dockerfile
# Stage 1: Build
FROM node:22-alpine AS builder
WORKDIR /app
COPY pnpm-lock.yaml pnpm-workspace.yaml turbo.json ./
COPY packages/ packages/
COPY apps/ apps/
RUN corepack enable && pnpm install --frozen-lockfile && pnpm turbo build

# Stage 2: Production
FROM node:22-alpine AS runner
WORKDIR /app
COPY --from=builder /app/apps/api/dist ./api/
COPY --from=builder /app/apps/web/.next ./.next/
COPY --from=builder /app/node_modules ./node_modules/
ENV NODE_ENV=production
EXPOSE 3000
CMD ["node", "api/index.js"]
```

Performance optimizations:
- PostgreSQL connection pooling (pg-pool, max 20 connections per instance).
- Redis caching for issue counts, dashboard metrics (60s TTL).
- Next.js ISR for dashboard pages.
- Database query EXPLAIN ANALYZE on all list endpoints; add composite indexes where needed.

**Testing**:
- `Unit: Docker build completes without errors`
- `Integration: docker compose up -d starts all services and healthchecks pass`
- `Integration: API response times < 200ms for issue list (100 issues)`
- `Integration: API response times < 500ms for dashboard metrics`
- `E2E: full workflow (register → create workspace → create project → create issues → board view) works in Docker`

---

## Phase Summary & Dependencies

```
Phase 1: Foundation                ─── required by everything
    │
Phase 2: Core Issue Management     ─── requires Phase 1
    │
Phase 3: Views (Board/List/Timeline) ─── requires Phase 2
    │
Phase 4: Sprint & Reporting        ─── requires Phase 2
    │
Phase 5: Dependencies & Search     ─── requires Phase 2
    │
    ├── Phase 6: Real-Time & Notifications ─── requires Phase 2; can parallel with 3, 4, 5
    │
    ├── Phase 7: Time Tracking & Resources ─── requires Phase 4; can parallel with 5, 6
    │
    └── Phase 8: Integrations (Slack/GitHub/Webhooks) ─── requires Phase 6; can parallel with 7
         │
Phase 9: Portfolio, Goals & Workflows ─── requires Phase 4; can parallel with 8
    │
Phase 10: AI Capabilities          ─── requires Phases 4, 5 (needs velocity data + dependencies)
    │
Phase 11: OAuth, SSO & Enterprise  ─── requires Phase 1; can parallel with 8-10
    │
Phase 12: iCal, MCP & Polish      ─── requires Phases 2-10 complete
```

Parallelism opportunities:
- Phases 3, 4, 5 can be developed concurrently after Phase 2
- Phase 6 can begin as soon as Phase 2 is complete
- Phase 7 can parallel with Phases 5, 6 after Phase 4
- Phase 8 can parallel with Phase 7 after Phase 6
- Phase 9 can parallel with Phase 8 after Phase 4
- Phase 11 can be developed in parallel with Phases 8-10

---

## Definition of Done (per phase)

1. All tasks implemented and code reviewed.
2. All unit tests pass (`pnpm test`).
3. All integration tests pass (mocked external dependencies).
4. Linting passes (`pnpm lint` via Biome, zero violations).
5. Type checking passes (`pnpm typecheck`, zero errors).
6. Docker build succeeds (`docker build .`).
7. Feature works end-to-end in the browser (manual verification).
8. New API endpoints documented in OpenAPI spec (auto-generated via `@hono/zod-openapi`).
9. Database migrations created for any schema changes (`drizzle-kit generate`).
10. Activity logging covers all new write operations.
11. New configuration options documented in `.env.example`.
12. No regressions in existing E2E test suite.
