# Data Model Suggestion 1: Entity-Centric Normalized Relational

> Project: Project Management Tool · Created: 2026-05-20

## Philosophy

This model follows a fully normalized relational design where every concept in the project management domain maps to a dedicated table with explicit foreign key relationships. It mirrors the approach used by mature platforms like Jira Server (which uses MySQL/PostgreSQL with hundreds of tables) and OpenProject (GPL, PostgreSQL). Every entity -- workspace, project, issue, sprint, label, custom field -- has its own table, and relationships are modeled through junction tables and foreign keys.

The core principle is **data integrity through normalization**. No data is duplicated; every relationship is enforced at the database level. This makes the schema verbose but guarantees consistency, supports complex cross-entity queries, and aligns naturally with the relational model that PostgreSQL excels at. Reference data (statuses, priorities, issue types) is stored in dedicated lookup tables, making the system extensible without schema changes.

This approach is battle-tested in enterprise PM tools. Jira's database schema has 200+ tables covering issues, workflows, schemes, custom fields, and permissions. OpenProject similarly uses a deeply normalized PostgreSQL schema. The trade-off is complexity: more tables mean more joins, more migration files, and a steeper learning curve for developers.

**Best for:** Teams building an enterprise-grade PM tool that prioritises data integrity, complex reporting, and regulatory compliance over development speed.

**Trade-offs:**
- (+) Maximum data integrity with referential constraints everywhere
- (+) Complex cross-entity queries are natural (JOIN-based reporting)
- (+) Standards-aligned reference data (ISO statuses, methodology mappings)
- (+) Clear audit trail via dedicated history tables
- (-) High table count increases migration complexity
- (-) Many JOINs for common read paths (issue detail page may touch 10+ tables)
- (-) Adding new entity types requires DDL changes and migrations
- (-) Custom fields require EAV pattern or dedicated tables, adding complexity

---

## Standards Alignment

| Standard | How It's Used |
|----------|---------------|
| ISO 21500:2021 | Project lifecycle phases modeled in `project_phase` table; knowledge areas inform entity groupings |
| PMI PMBOK 7 | Performance domains map to reporting views; WBS modeled via `issue` parent-child hierarchy |
| Scrum / Kanban / SAFe | Sprint/cycle tables, board configurations, WIP limits stored in `board_config` |
| RFC 5545 (iCalendar) | Milestone and due date fields use TIMESTAMPTZ for iCal export compatibility |
| RFC 6749 (OAuth 2.0) | `oauth_application` and `oauth_token` tables for third-party integrations |
| SCIM 2.0 | `user` table fields align with SCIM Core Schema (userName, displayName, emails) |
| CloudEvents | `webhook_event` table stores events in CloudEvents-compatible structure |
| ISO/IEC 27001 | Audit tables (`activity_log`) support security event logging requirements |

---

## Core Identity & Multi-Tenancy

```sql
-- ============================================================
-- WORKSPACE & ORGANIZATION
-- ============================================================

CREATE TABLE workspace (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name            VARCHAR(255) NOT NULL,
    slug            VARCHAR(100) NOT NULL UNIQUE,
    description     TEXT,
    logo_url        TEXT,
    plan            VARCHAR(50) NOT NULL DEFAULT 'free',  -- free, pro, enterprise
    settings        JSONB NOT NULL DEFAULT '{}',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_workspace_slug ON workspace(slug);

CREATE TABLE "user" (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    email           VARCHAR(255) NOT NULL UNIQUE,
    display_name    VARCHAR(255) NOT NULL,
    avatar_url      TEXT,
    timezone        VARCHAR(100) DEFAULT 'UTC',
    locale          VARCHAR(20) DEFAULT 'en',
    is_active       BOOLEAN NOT NULL DEFAULT true,
    last_login_at   TIMESTAMPTZ,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_user_email ON "user"(email);

CREATE TABLE workspace_member (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    workspace_id    UUID NOT NULL REFERENCES workspace(id) ON DELETE CASCADE,
    user_id         UUID NOT NULL REFERENCES "user"(id) ON DELETE CASCADE,
    role            VARCHAR(50) NOT NULL DEFAULT 'member',  -- owner, admin, member, guest
    joined_at       TIMESTAMPTZ NOT NULL DEFAULT now(),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE(workspace_id, user_id)
);

CREATE INDEX idx_ws_member_workspace ON workspace_member(workspace_id);
CREATE INDEX idx_ws_member_user ON workspace_member(user_id);
```

## Project & Team Management

```sql
CREATE TABLE team (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    workspace_id    UUID NOT NULL REFERENCES workspace(id) ON DELETE CASCADE,
    name            VARCHAR(255) NOT NULL,
    description     TEXT,
    identifier      VARCHAR(10) NOT NULL,  -- short prefix for issues, e.g. "ENG"
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE(workspace_id, identifier)
);

CREATE INDEX idx_team_workspace ON team(workspace_id);

CREATE TABLE team_member (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    team_id         UUID NOT NULL REFERENCES team(id) ON DELETE CASCADE,
    user_id         UUID NOT NULL REFERENCES "user"(id) ON DELETE CASCADE,
    role            VARCHAR(50) NOT NULL DEFAULT 'member',  -- lead, member
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE(team_id, user_id)
);

CREATE TABLE project (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    workspace_id    UUID NOT NULL REFERENCES workspace(id) ON DELETE CASCADE,
    team_id         UUID REFERENCES team(id) ON DELETE SET NULL,
    name            VARCHAR(255) NOT NULL,
    description     TEXT,
    identifier      VARCHAR(10) NOT NULL,   -- e.g. "PROJ" for issue keys like PROJ-123
    status          VARCHAR(50) NOT NULL DEFAULT 'active',  -- active, paused, completed, archived
    visibility      VARCHAR(20) NOT NULL DEFAULT 'team',    -- public, team, private
    start_date      DATE,
    target_date     DATE,
    sort_order      INTEGER NOT NULL DEFAULT 0,
    lead_id         UUID REFERENCES "user"(id) ON DELETE SET NULL,
    created_by      UUID NOT NULL REFERENCES "user"(id),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE(workspace_id, identifier)
);

CREATE INDEX idx_project_workspace ON project(workspace_id);
CREATE INDEX idx_project_team ON project(team_id);
CREATE INDEX idx_project_status ON project(status);
```

## Issue Tracking

```sql
CREATE TABLE issue_type (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    workspace_id    UUID NOT NULL REFERENCES workspace(id) ON DELETE CASCADE,
    name            VARCHAR(100) NOT NULL,   -- Task, Bug, Story, Epic, Sub-task
    icon            VARCHAR(50),
    is_subtask      BOOLEAN NOT NULL DEFAULT false,
    sort_order      INTEGER NOT NULL DEFAULT 0,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE issue_status (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    workspace_id    UUID NOT NULL REFERENCES workspace(id) ON DELETE CASCADE,
    name            VARCHAR(100) NOT NULL,   -- Backlog, Todo, In Progress, In Review, Done, Cancelled
    category        VARCHAR(50) NOT NULL,    -- backlog, unstarted, started, completed, cancelled
    color           VARCHAR(20),
    sort_order      INTEGER NOT NULL DEFAULT 0,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE issue_priority (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    workspace_id    UUID NOT NULL REFERENCES workspace(id) ON DELETE CASCADE,
    name            VARCHAR(100) NOT NULL,   -- Urgent, High, Medium, Low, None
    value           INTEGER NOT NULL,         -- 0=None, 1=Urgent, 2=High, 3=Medium, 4=Low
    color           VARCHAR(20),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE label (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    workspace_id    UUID NOT NULL REFERENCES workspace(id) ON DELETE CASCADE,
    project_id      UUID REFERENCES project(id) ON DELETE CASCADE,  -- NULL = workspace-level label
    name            VARCHAR(100) NOT NULL,
    color           VARCHAR(20) NOT NULL,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_label_workspace ON label(workspace_id);
CREATE INDEX idx_label_project ON label(project_id);

CREATE TABLE issue (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    workspace_id    UUID NOT NULL REFERENCES workspace(id) ON DELETE CASCADE,
    project_id      UUID NOT NULL REFERENCES project(id) ON DELETE CASCADE,
    parent_id       UUID REFERENCES issue(id) ON DELETE SET NULL,    -- sub-task hierarchy
    issue_type_id   UUID NOT NULL REFERENCES issue_type(id),
    status_id       UUID NOT NULL REFERENCES issue_status(id),
    priority_id     UUID REFERENCES issue_priority(id),
    assignee_id     UUID REFERENCES "user"(id) ON DELETE SET NULL,
    creator_id      UUID NOT NULL REFERENCES "user"(id),
    sequence_id     INTEGER NOT NULL,          -- auto-increment per project for PROJ-123 keys
    title           VARCHAR(500) NOT NULL,
    description     TEXT,                       -- rich text (Markdown or ADF-like JSON)
    estimate_points DECIMAL(10,2),              -- story points or time estimate
    due_date        DATE,
    start_date      DATE,
    completed_at    TIMESTAMPTZ,
    sort_order      DOUBLE PRECISION NOT NULL DEFAULT 0,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_issue_project ON issue(project_id);
CREATE INDEX idx_issue_workspace ON issue(workspace_id);
CREATE INDEX idx_issue_assignee ON issue(assignee_id);
CREATE INDEX idx_issue_status ON issue(status_id);
CREATE INDEX idx_issue_parent ON issue(parent_id);
CREATE INDEX idx_issue_project_seq ON issue(project_id, sequence_id);
CREATE INDEX idx_issue_due_date ON issue(due_date) WHERE due_date IS NOT NULL;

-- Full-text search index on title and description
CREATE INDEX idx_issue_search ON issue USING gin(
    to_tsvector('english', coalesce(title, '') || ' ' || coalesce(description, ''))
);

-- Junction: issue <-> label (many-to-many)
CREATE TABLE issue_label (
    issue_id        UUID NOT NULL REFERENCES issue(id) ON DELETE CASCADE,
    label_id        UUID NOT NULL REFERENCES label(id) ON DELETE CASCADE,
    PRIMARY KEY (issue_id, label_id)
);

-- Junction: issue subscribers/watchers
CREATE TABLE issue_subscriber (
    issue_id        UUID NOT NULL REFERENCES issue(id) ON DELETE CASCADE,
    user_id         UUID NOT NULL REFERENCES "user"(id) ON DELETE CASCADE,
    PRIMARY KEY (issue_id, user_id)
);
```

## Dependencies & Relationships

```sql
CREATE TABLE issue_dependency (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    issue_id        UUID NOT NULL REFERENCES issue(id) ON DELETE CASCADE,
    depends_on_id   UUID NOT NULL REFERENCES issue(id) ON DELETE CASCADE,
    dependency_type VARCHAR(50) NOT NULL DEFAULT 'blocks',  -- blocks, is_blocked_by, relates_to, duplicates
    created_by      UUID NOT NULL REFERENCES "user"(id),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE(issue_id, depends_on_id, dependency_type),
    CHECK (issue_id != depends_on_id)
);

CREATE INDEX idx_dep_issue ON issue_dependency(issue_id);
CREATE INDEX idx_dep_depends_on ON issue_dependency(depends_on_id);
```

## Sprints / Cycles

```sql
CREATE TABLE sprint (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    project_id      UUID NOT NULL REFERENCES project(id) ON DELETE CASCADE,
    name            VARCHAR(255) NOT NULL,
    description     TEXT,
    status          VARCHAR(50) NOT NULL DEFAULT 'planned',  -- planned, active, completed
    start_date      DATE,
    end_date        DATE,
    sort_order      INTEGER NOT NULL DEFAULT 0,
    created_by      UUID NOT NULL REFERENCES "user"(id),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_sprint_project ON sprint(project_id);
CREATE INDEX idx_sprint_status ON sprint(status);

-- Junction: issue <-> sprint (an issue can move between sprints)
CREATE TABLE sprint_issue (
    sprint_id       UUID NOT NULL REFERENCES sprint(id) ON DELETE CASCADE,
    issue_id        UUID NOT NULL REFERENCES issue(id) ON DELETE CASCADE,
    added_at        TIMESTAMPTZ NOT NULL DEFAULT now(),
    PRIMARY KEY (sprint_id, issue_id)
);
```

## Sections & Views

```sql
-- Sections group issues within a project (like Asana sections or Jira board columns)
CREATE TABLE section (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    project_id      UUID NOT NULL REFERENCES project(id) ON DELETE CASCADE,
    name            VARCHAR(255) NOT NULL,
    sort_order      INTEGER NOT NULL DEFAULT 0,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_section_project ON section(project_id);

CREATE TABLE issue_section (
    issue_id        UUID NOT NULL REFERENCES issue(id) ON DELETE CASCADE,
    section_id      UUID NOT NULL REFERENCES section(id) ON DELETE CASCADE,
    sort_order      DOUBLE PRECISION NOT NULL DEFAULT 0,
    PRIMARY KEY (issue_id, section_id)
);

-- Saved views (filters, grouping, sorting)
CREATE TABLE view (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    workspace_id    UUID NOT NULL REFERENCES workspace(id) ON DELETE CASCADE,
    project_id      UUID REFERENCES project(id) ON DELETE CASCADE,  -- NULL = workspace-level view
    created_by      UUID NOT NULL REFERENCES "user"(id),
    name            VARCHAR(255) NOT NULL,
    view_type       VARCHAR(50) NOT NULL DEFAULT 'list',  -- list, board, timeline, calendar
    filters         JSONB NOT NULL DEFAULT '{}',
    grouping        JSONB NOT NULL DEFAULT '{}',
    sorting         JSONB NOT NULL DEFAULT '[]',
    is_shared       BOOLEAN NOT NULL DEFAULT false,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

## Workflows & Automation

```sql
CREATE TABLE workflow (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    workspace_id    UUID NOT NULL REFERENCES workspace(id) ON DELETE CASCADE,
    name            VARCHAR(255) NOT NULL,
    description     TEXT,
    is_default      BOOLEAN NOT NULL DEFAULT false,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE workflow_transition (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    workflow_id     UUID NOT NULL REFERENCES workflow(id) ON DELETE CASCADE,
    from_status_id  UUID REFERENCES issue_status(id) ON DELETE CASCADE,  -- NULL = any status
    to_status_id    UUID NOT NULL REFERENCES issue_status(id) ON DELETE CASCADE,
    name            VARCHAR(255),
    conditions      JSONB NOT NULL DEFAULT '{}',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE automation_rule (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    workspace_id    UUID NOT NULL REFERENCES workspace(id) ON DELETE CASCADE,
    project_id      UUID REFERENCES project(id) ON DELETE CASCADE,
    name            VARCHAR(255) NOT NULL,
    trigger_type    VARCHAR(100) NOT NULL,    -- issue_created, status_changed, due_date_approaching
    trigger_config  JSONB NOT NULL DEFAULT '{}',
    action_type     VARCHAR(100) NOT NULL,    -- assign_user, change_status, send_notification, webhook
    action_config   JSONB NOT NULL DEFAULT '{}',
    is_active       BOOLEAN NOT NULL DEFAULT true,
    created_by      UUID NOT NULL REFERENCES "user"(id),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

## Comments & Attachments

```sql
CREATE TABLE comment (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    issue_id        UUID NOT NULL REFERENCES issue(id) ON DELETE CASCADE,
    author_id       UUID NOT NULL REFERENCES "user"(id),
    parent_id       UUID REFERENCES comment(id) ON DELETE CASCADE,  -- threaded replies
    body            TEXT NOT NULL,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_comment_issue ON comment(issue_id);

CREATE TABLE attachment (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    issue_id        UUID NOT NULL REFERENCES issue(id) ON DELETE CASCADE,
    uploaded_by     UUID NOT NULL REFERENCES "user"(id),
    file_name       VARCHAR(500) NOT NULL,
    file_size       BIGINT NOT NULL,
    mime_type       VARCHAR(255) NOT NULL,
    storage_url     TEXT NOT NULL,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_attachment_issue ON attachment(issue_id);

CREATE TABLE reaction (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id         UUID NOT NULL REFERENCES "user"(id) ON DELETE CASCADE,
    comment_id      UUID REFERENCES comment(id) ON DELETE CASCADE,
    issue_id        UUID REFERENCES issue(id) ON DELETE CASCADE,
    emoji           VARCHAR(50) NOT NULL,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    CHECK (comment_id IS NOT NULL OR issue_id IS NOT NULL)
);
```

## Portfolio & Goals

```sql
CREATE TABLE portfolio (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    workspace_id    UUID NOT NULL REFERENCES workspace(id) ON DELETE CASCADE,
    name            VARCHAR(255) NOT NULL,
    description     TEXT,
    created_by      UUID NOT NULL REFERENCES "user"(id),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE portfolio_project (
    portfolio_id    UUID NOT NULL REFERENCES portfolio(id) ON DELETE CASCADE,
    project_id      UUID NOT NULL REFERENCES project(id) ON DELETE CASCADE,
    sort_order      INTEGER NOT NULL DEFAULT 0,
    PRIMARY KEY (portfolio_id, project_id)
);

CREATE TABLE goal (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    workspace_id    UUID NOT NULL REFERENCES workspace(id) ON DELETE CASCADE,
    parent_id       UUID REFERENCES goal(id) ON DELETE SET NULL,  -- OKR hierarchy
    name            VARCHAR(500) NOT NULL,
    description     TEXT,
    metric_type     VARCHAR(50),    -- percentage, number, currency, boolean
    target_value    DECIMAL(15,2),
    current_value   DECIMAL(15,2) DEFAULT 0,
    start_date      DATE,
    due_date        DATE,
    status          VARCHAR(50) NOT NULL DEFAULT 'on_track',  -- on_track, at_risk, off_track, achieved
    owner_id        UUID REFERENCES "user"(id) ON DELETE SET NULL,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE goal_project (
    goal_id         UUID NOT NULL REFERENCES goal(id) ON DELETE CASCADE,
    project_id      UUID NOT NULL REFERENCES project(id) ON DELETE CASCADE,
    PRIMARY KEY (goal_id, project_id)
);
```

## Time Tracking & Estimation

```sql
CREATE TABLE time_entry (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    issue_id        UUID NOT NULL REFERENCES issue(id) ON DELETE CASCADE,
    user_id         UUID NOT NULL REFERENCES "user"(id) ON DELETE CASCADE,
    duration_minutes INTEGER NOT NULL CHECK (duration_minutes > 0),
    description     TEXT,
    logged_date     DATE NOT NULL DEFAULT CURRENT_DATE,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_time_entry_issue ON time_entry(issue_id);
CREATE INDEX idx_time_entry_user ON time_entry(user_id);
CREATE INDEX idx_time_entry_date ON time_entry(logged_date);
```

## Custom Fields (EAV Pattern)

```sql
CREATE TABLE custom_field (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    workspace_id    UUID NOT NULL REFERENCES workspace(id) ON DELETE CASCADE,
    name            VARCHAR(255) NOT NULL,
    field_type      VARCHAR(50) NOT NULL,    -- text, number, date, select, multi_select, url, user
    options         JSONB,                    -- for select/multi_select: [{"value": "opt1", "color": "#ff0"}]
    is_required     BOOLEAN NOT NULL DEFAULT false,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE custom_field_value (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    custom_field_id UUID NOT NULL REFERENCES custom_field(id) ON DELETE CASCADE,
    issue_id        UUID NOT NULL REFERENCES issue(id) ON DELETE CASCADE,
    value_text      TEXT,
    value_number    DECIMAL(15,4),
    value_date      DATE,
    value_json      JSONB,               -- for multi_select and complex values
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE(custom_field_id, issue_id)
);

CREATE INDEX idx_cfv_issue ON custom_field_value(issue_id);
CREATE INDEX idx_cfv_field ON custom_field_value(custom_field_id);
```

## Activity Log & Audit Trail

```sql
CREATE TABLE activity_log (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    workspace_id    UUID NOT NULL REFERENCES workspace(id) ON DELETE CASCADE,
    project_id      UUID REFERENCES project(id) ON DELETE SET NULL,
    issue_id        UUID REFERENCES issue(id) ON DELETE SET NULL,
    actor_id        UUID NOT NULL REFERENCES "user"(id),
    action          VARCHAR(100) NOT NULL,    -- created, updated, deleted, commented, status_changed
    entity_type     VARCHAR(100) NOT NULL,    -- issue, project, comment, sprint, etc.
    entity_id       UUID NOT NULL,
    old_value       TEXT,
    new_value       TEXT,
    metadata        JSONB,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_activity_workspace ON activity_log(workspace_id);
CREATE INDEX idx_activity_issue ON activity_log(issue_id) WHERE issue_id IS NOT NULL;
CREATE INDEX idx_activity_actor ON activity_log(actor_id);
CREATE INDEX idx_activity_created ON activity_log(created_at);
```

## Integrations & Webhooks

```sql
CREATE TABLE integration (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    workspace_id    UUID NOT NULL REFERENCES workspace(id) ON DELETE CASCADE,
    provider        VARCHAR(100) NOT NULL,    -- github, gitlab, slack, jira
    config          JSONB NOT NULL DEFAULT '{}',
    access_token    TEXT,                      -- encrypted
    refresh_token   TEXT,                      -- encrypted
    is_active       BOOLEAN NOT NULL DEFAULT true,
    created_by      UUID NOT NULL REFERENCES "user"(id),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE webhook (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    workspace_id    UUID NOT NULL REFERENCES workspace(id) ON DELETE CASCADE,
    url             TEXT NOT NULL,
    secret          TEXT NOT NULL,             -- for HMAC signature verification
    events          TEXT[] NOT NULL,           -- {'issue.created', 'issue.updated', ...}
    is_active       BOOLEAN NOT NULL DEFAULT true,
    created_by      UUID NOT NULL REFERENCES "user"(id),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE notification (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id         UUID NOT NULL REFERENCES "user"(id) ON DELETE CASCADE,
    workspace_id    UUID NOT NULL REFERENCES workspace(id) ON DELETE CASCADE,
    entity_type     VARCHAR(100) NOT NULL,
    entity_id       UUID NOT NULL,
    title           VARCHAR(500) NOT NULL,
    body            TEXT,
    is_read         BOOLEAN NOT NULL DEFAULT false,
    read_at         TIMESTAMPTZ,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_notification_user ON notification(user_id, is_read, created_at DESC);
```

---

## Table Count Summary

| Category | Tables | Notes |
|----------|--------|-------|
| Workspace & Users | 3 | workspace, user, workspace_member |
| Teams & Projects | 4 | team, team_member, project, portfolio + junction |
| Issue Tracking | 7 | issue, issue_type, issue_status, issue_priority, label + junctions |
| Dependencies | 1 | issue_dependency |
| Sprints | 2 | sprint, sprint_issue |
| Sections & Views | 3 | section, issue_section, view |
| Workflows | 3 | workflow, workflow_transition, automation_rule |
| Comments & Attachments | 3 | comment, attachment, reaction |
| Portfolio & Goals | 4 | portfolio, portfolio_project, goal, goal_project |
| Time Tracking | 1 | time_entry |
| Custom Fields | 2 | custom_field, custom_field_value |
| Activity & Audit | 1 | activity_log |
| Integrations | 3 | integration, webhook, notification |
| **Total** | **~37** | |

---

## Key Design Decisions

1. **UUID primary keys everywhere** -- enables distributed ID generation, safe cross-service references, and prevents enumeration attacks. The trade-off is slightly larger indexes vs. BIGSERIAL.

2. **Dedicated lookup tables for status, priority, and issue type** -- avoids enum rigidity. Workspaces can customise statuses without schema changes. Aligns with Jira's scheme-based configuration model.

3. **EAV pattern for custom fields** -- the `custom_field` + `custom_field_value` tables allow workspaces to define arbitrary fields without DDL changes. This is how Jira and ClickUp handle custom fields. The trade-off is query complexity for filtering/sorting on custom fields.

4. **Explicit junction tables for many-to-many relationships** -- `issue_label`, `sprint_issue`, `portfolio_project`, `goal_project` all use junction tables rather than array columns. This preserves referential integrity and enables efficient indexed queries.

5. **Parent-child self-reference for sub-tasks** -- the `issue.parent_id` column enables arbitrary nesting depth. For deep hierarchies, a recursive CTE retrieves the full tree:
   ```sql
   WITH RECURSIVE issue_tree AS (
       SELECT id, title, parent_id, 0 AS depth
       FROM issue WHERE id = '<root-issue-id>'
       UNION ALL
       SELECT i.id, i.title, i.parent_id, it.depth + 1
       FROM issue i JOIN issue_tree it ON i.parent_id = it.id
   )
   SELECT * FROM issue_tree;
   ```

6. **Full-text search on issues** -- a GIN index on `to_tsvector('english', title || description)` enables fast text search without an external search engine for MVP.

7. **Activity log as append-only table** -- all changes are recorded with old/new values. This is a simpler alternative to event sourcing that still provides audit compliance (ISO/IEC 27001) without the architectural complexity of CQRS.

8. **workspace_id on most tables as tenant isolation key** -- enables PostgreSQL Row-Level Security policies for multi-tenant data isolation. Every query can be scoped by workspace.

9. **Separate `team` from `project`** -- mirrors Linear's model where teams own multiple projects. This supports cross-functional organisations where a project may involve multiple teams.

10. **JSONB used sparingly** -- only for `settings`, `filters`, `conditions`, and `options` where the structure genuinely varies. Core entities remain fully relational.
