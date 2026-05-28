# Data Model Suggestion 3: Hybrid Relational + JSONB

> Project: Project Management Tool · Created: 2026-05-20

## Philosophy

This model uses a compact relational core for the entities that all project management workflows share (workspaces, projects, issues, users, sprints) while pushing variable, domain-specific, and user-defined data into JSONB columns. Instead of the EAV pattern for custom fields (as in Model 1) or a full event store (as in Model 2), this approach stores custom fields, workflow configurations, view settings, and extensible metadata directly in JSONB columns on the core tables.

The core principle is **pragmatic flexibility**. A project management tool must support wildly different workflows: an engineering team running Scrum sprints, a marketing team tracking campaign launches, a construction company managing field tasks. Rather than modeling every possible field and configuration as separate tables, JSONB columns absorb the variability while relational columns handle the universal attributes (who, when, what status, which project). This is the approach used by Notion (block-based with flexible properties), Plane (Django/PostgreSQL with JSONB for metadata), and ClickUp (which stores custom field values alongside core fields).

PostgreSQL's JSONB support is mature: GIN indexes enable efficient containment queries, `jsonb_path_query` supports SQL/JSON path expressions, and partial indexes on JSONB keys provide targeted performance. This model can ship an MVP faster than Model 1 (fewer tables, fewer migrations) while remaining more queryable than Model 2 (direct SQL on current state, no projection rebuilds).

**Best for:** Teams prioritising rapid development, schema flexibility, and self-hosted deployability where the PM tool must adapt to diverse team workflows without constant schema migrations.

**Trade-offs:**
- (+) Fewer tables (roughly half of Model 1) means simpler migrations and faster development
- (+) Custom fields stored inline -- no EAV joins, no separate value tables
- (+) Workspace-specific configurations live in JSONB without DDL changes
- (+) JSONB partial indexes provide targeted query performance
- (+) Natural fit for API responses (JSONB maps directly to JSON API payloads)
- (-) JSONB columns are harder to enforce at the database level (no FK constraints inside JSON)
- (-) Complex JSONB queries can be slower than indexed relational columns
- (-) Schema documentation requires discipline (JSON shapes must be documented in code)
- (-) Reporting/BI tools may struggle with JSONB columns vs. flat relational tables
- (-) Risk of JSONB columns becoming unstructured "junk drawers" without governance

---

## Standards Alignment

| Standard | How It's Used |
|----------|---------------|
| ISO 21500:2021 | Project phases stored as JSONB array in project.phases rather than a separate table |
| PMI PMBOK 7 | Performance domain templates stored as JSONB templates in workspace settings |
| Scrum / Kanban / SAFe | Board configurations (WIP limits, column mappings) stored in project.board_config JSONB |
| RFC 5545 (iCalendar) | Due dates and milestones in relational columns for easy iCal export |
| RFC 6749 (OAuth 2.0) | Integration credentials in JSONB on integration table |
| CloudEvents 1.0 | Activity events use CloudEvents-compatible JSONB structure |
| SCIM 2.0 | User profile extensions stored in user.profile JSONB |

---

## Core Identity & Multi-Tenancy

```sql
-- ============================================================
-- WORKSPACE & USERS
-- ============================================================

CREATE TABLE workspace (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name            VARCHAR(255) NOT NULL,
    slug            VARCHAR(100) NOT NULL UNIQUE,
    plan            VARCHAR(50) NOT NULL DEFAULT 'free',
    settings        JSONB NOT NULL DEFAULT '{}',
    -- settings example:
    -- {
    --   "default_issue_types": ["task", "bug", "story", "epic"],
    --   "default_priorities": [
    --     {"name": "Urgent", "value": 1, "color": "#ef4444"},
    --     {"name": "High", "value": 2, "color": "#f97316"},
    --     {"name": "Medium", "value": 3, "color": "#eab308"},
    --     {"name": "Low", "value": 4, "color": "#22c55e"}
    --   ],
    --   "default_statuses": [
    --     {"name": "Backlog", "category": "backlog", "color": "#94a3b8"},
    --     {"name": "Todo", "category": "unstarted", "color": "#64748b"},
    --     {"name": "In Progress", "category": "started", "color": "#3b82f6"},
    --     {"name": "Done", "category": "completed", "color": "#22c55e"}
    --   ],
    --   "estimation_type": "fibonacci",
    --   "time_tracking_enabled": true,
    --   "methodology": "scrum"
    -- }
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE "user" (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    email           VARCHAR(255) NOT NULL UNIQUE,
    display_name    VARCHAR(255) NOT NULL,
    avatar_url      TEXT,
    profile         JSONB NOT NULL DEFAULT '{}',
    -- profile example:
    -- {
    --   "timezone": "America/New_York",
    --   "locale": "en-US",
    --   "skills": ["python", "react", "devops"],
    --   "capacity_hours_per_week": 40,
    --   "notification_preferences": {
    --     "email": true, "push": true, "slack": false
    --   }
    -- }
    is_active       BOOLEAN NOT NULL DEFAULT true,
    last_login_at   TIMESTAMPTZ,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE workspace_member (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    workspace_id    UUID NOT NULL REFERENCES workspace(id) ON DELETE CASCADE,
    user_id         UUID NOT NULL REFERENCES "user"(id) ON DELETE CASCADE,
    role            VARCHAR(50) NOT NULL DEFAULT 'member',
    preferences     JSONB NOT NULL DEFAULT '{}',
    -- preferences example:
    -- {
    --   "default_project_id": "proj-uuid",
    --   "sidebar_collapsed": false,
    --   "theme": "dark"
    -- }
    joined_at       TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE(workspace_id, user_id)
);

CREATE INDEX idx_ws_member_workspace ON workspace_member(workspace_id);
```

## Projects & Teams

```sql
CREATE TABLE team (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    workspace_id    UUID NOT NULL REFERENCES workspace(id) ON DELETE CASCADE,
    name            VARCHAR(255) NOT NULL,
    identifier      VARCHAR(10) NOT NULL,
    settings        JSONB NOT NULL DEFAULT '{}',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE(workspace_id, identifier)
);

CREATE TABLE team_member (
    team_id         UUID NOT NULL REFERENCES team(id) ON DELETE CASCADE,
    user_id         UUID NOT NULL REFERENCES "user"(id) ON DELETE CASCADE,
    role            VARCHAR(50) NOT NULL DEFAULT 'member',
    PRIMARY KEY (team_id, user_id)
);

CREATE TABLE project (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    workspace_id    UUID NOT NULL REFERENCES workspace(id) ON DELETE CASCADE,
    team_id         UUID REFERENCES team(id) ON DELETE SET NULL,
    name            VARCHAR(255) NOT NULL,
    identifier      VARCHAR(10) NOT NULL,
    description     TEXT,
    status          VARCHAR(50) NOT NULL DEFAULT 'active',
    lead_id         UUID REFERENCES "user"(id) ON DELETE SET NULL,
    start_date      DATE,
    target_date     DATE,
    issue_sequence  INTEGER NOT NULL DEFAULT 0,  -- counter for issue keys
    config          JSONB NOT NULL DEFAULT '{}',
    -- config example:
    -- {
    --   "board_config": {
    --     "columns": [
    --       {"status": "Backlog", "wip_limit": null, "collapsed": true},
    --       {"status": "Todo", "wip_limit": 10},
    --       {"status": "In Progress", "wip_limit": 5},
    --       {"status": "In Review", "wip_limit": 3},
    --       {"status": "Done", "wip_limit": null}
    --     ]
    --   },
    --   "statuses": [...],           -- project-level status overrides
    --   "issue_types": [...],        -- project-level type overrides
    --   "custom_fields": [
    --     {"key": "customer", "label": "Customer", "type": "text"},
    --     {"key": "severity", "label": "Severity", "type": "select",
    --      "options": ["S1-Critical", "S2-Major", "S3-Minor", "S4-Cosmetic"]},
    --     {"key": "deploy_target", "label": "Deploy Target", "type": "date"},
    --     {"key": "story_points", "label": "Story Points", "type": "number"}
    --   ],
    --   "automations": [
    --     {"trigger": "status_changed_to:done", "action": "set_completed_at"}
    --   ],
    --   "methodology": "kanban",
    --   "default_assignee_id": "user-uuid"
    -- }
    created_by      UUID NOT NULL REFERENCES "user"(id),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE(workspace_id, identifier)
);

CREATE INDEX idx_project_workspace ON project(workspace_id);
CREATE INDEX idx_project_team ON project(team_id);
```

## Issues (Core + JSONB Custom Fields)

```sql
CREATE TABLE issue (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    workspace_id    UUID NOT NULL REFERENCES workspace(id) ON DELETE CASCADE,
    project_id      UUID NOT NULL REFERENCES project(id) ON DELETE CASCADE,
    parent_id       UUID REFERENCES issue(id) ON DELETE SET NULL,
    sequence_id     INTEGER NOT NULL,
    title           VARCHAR(500) NOT NULL,
    description     TEXT,
    issue_type      VARCHAR(100) NOT NULL DEFAULT 'task',
    status          VARCHAR(100) NOT NULL DEFAULT 'backlog',
    status_category VARCHAR(50) NOT NULL DEFAULT 'backlog',
    priority        VARCHAR(50) DEFAULT 'medium',
    assignee_id     UUID REFERENCES "user"(id) ON DELETE SET NULL,
    creator_id      UUID NOT NULL REFERENCES "user"(id),
    estimate_points DECIMAL(10,2),
    due_date        DATE,
    start_date      DATE,
    completed_at    TIMESTAMPTZ,
    sprint_id       UUID,  -- FK added after sprint table creation
    section_id      UUID,  -- FK added after section table creation
    labels          TEXT[] NOT NULL DEFAULT '{}',
    sort_order      DOUBLE PRECISION NOT NULL DEFAULT 0,
    custom_fields   JSONB NOT NULL DEFAULT '{}',
    -- custom_fields example (keys match project.config.custom_fields[].key):
    -- {
    --   "customer": "Acme Corp",
    --   "severity": "S2-Major",
    --   "deploy_target": "2026-06-15",
    --   "story_points": 8,
    --   "browser": "Chrome 120",
    --   "regression": true
    -- }
    metadata        JSONB NOT NULL DEFAULT '{}',
    -- metadata example:
    -- {
    --   "source": "slack",              -- where the issue was created from
    --   "github_pr": "https://...",     -- linked PR
    --   "ai_summary": "...",            -- AI-generated summary
    --   "risk_score": 0.72,             -- AI-computed deadline risk
    --   "imported_from": {"tool": "jira", "key": "OLD-456"}
    -- }
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE(project_id, sequence_id)
);

CREATE INDEX idx_issue_workspace ON issue(workspace_id);
CREATE INDEX idx_issue_project ON issue(project_id);
CREATE INDEX idx_issue_assignee ON issue(assignee_id) WHERE assignee_id IS NOT NULL;
CREATE INDEX idx_issue_status ON issue(status_category);
CREATE INDEX idx_issue_sprint ON issue(sprint_id) WHERE sprint_id IS NOT NULL;
CREATE INDEX idx_issue_parent ON issue(parent_id) WHERE parent_id IS NOT NULL;
CREATE INDEX idx_issue_due ON issue(due_date) WHERE due_date IS NOT NULL;
CREATE INDEX idx_issue_labels ON issue USING gin(labels);

-- GIN index on custom_fields for containment queries
CREATE INDEX idx_issue_custom_fields ON issue USING gin(custom_fields);

-- Partial index example: issues assigned to a specific customer
-- CREATE INDEX idx_issue_customer ON issue((custom_fields->>'customer'))
--     WHERE custom_fields ? 'customer';

-- Full-text search
CREATE INDEX idx_issue_search ON issue USING gin(
    to_tsvector('english', coalesce(title, '') || ' ' || coalesce(description, ''))
);
```

### Example: Querying Custom Fields

```sql
-- Find all issues for customer "Acme Corp" with severity S1 or S2
SELECT id, title, status, custom_fields
FROM issue
WHERE workspace_id = '<ws-id>'
  AND custom_fields @> '{"customer": "Acme Corp"}'
  AND custom_fields->>'severity' IN ('S1-Critical', 'S2-Major');

-- Find all issues with a risk score above 0.7
SELECT id, title, status, (metadata->>'risk_score')::DECIMAL AS risk
FROM issue
WHERE workspace_id = '<ws-id>'
  AND (metadata->>'risk_score')::DECIMAL > 0.7
ORDER BY risk DESC;

-- Aggregate: count issues by custom severity field
SELECT custom_fields->>'severity' AS severity, COUNT(*)
FROM issue
WHERE project_id = '<proj-id>'
  AND custom_fields ? 'severity'
GROUP BY custom_fields->>'severity';
```

## Sprints, Sections & Dependencies

```sql
CREATE TABLE sprint (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    project_id      UUID NOT NULL REFERENCES project(id) ON DELETE CASCADE,
    name            VARCHAR(255) NOT NULL,
    status          VARCHAR(50) NOT NULL DEFAULT 'planned',
    start_date      DATE,
    end_date        DATE,
    config          JSONB NOT NULL DEFAULT '{}',
    -- config example:
    -- {
    --   "goal": "Complete OAuth integration and user onboarding flow",
    --   "retrospective_notes": "...",
    --   "velocity_target": 40
    -- }
    created_by      UUID NOT NULL REFERENCES "user"(id),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

ALTER TABLE issue ADD CONSTRAINT fk_issue_sprint
    FOREIGN KEY (sprint_id) REFERENCES sprint(id) ON DELETE SET NULL;

CREATE TABLE section (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    project_id      UUID NOT NULL REFERENCES project(id) ON DELETE CASCADE,
    name            VARCHAR(255) NOT NULL,
    sort_order      INTEGER NOT NULL DEFAULT 0,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

ALTER TABLE issue ADD CONSTRAINT fk_issue_section
    FOREIGN KEY (section_id) REFERENCES section(id) ON DELETE SET NULL;

CREATE TABLE issue_dependency (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    issue_id        UUID NOT NULL REFERENCES issue(id) ON DELETE CASCADE,
    depends_on_id   UUID NOT NULL REFERENCES issue(id) ON DELETE CASCADE,
    dependency_type VARCHAR(50) NOT NULL DEFAULT 'blocks',
    created_by      UUID NOT NULL REFERENCES "user"(id),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE(issue_id, depends_on_id, dependency_type),
    CHECK (issue_id != depends_on_id)
);
```

## Comments, Attachments & Reactions

```sql
CREATE TABLE comment (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    issue_id        UUID NOT NULL REFERENCES issue(id) ON DELETE CASCADE,
    author_id       UUID NOT NULL REFERENCES "user"(id),
    parent_id       UUID REFERENCES comment(id) ON DELETE CASCADE,
    body            TEXT NOT NULL,
    reactions       JSONB NOT NULL DEFAULT '{}',
    -- reactions example:
    -- {
    --   "thumbsup": ["user-uuid-1", "user-uuid-2"],
    --   "heart": ["user-uuid-3"]
    -- }
    metadata        JSONB NOT NULL DEFAULT '{}',
    -- metadata example:
    -- {
    --   "edited": true,
    --   "ai_generated": false,
    --   "mentions": ["user-uuid-1"]
    -- }
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_comment_issue ON comment(issue_id, created_at);

CREATE TABLE attachment (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    issue_id        UUID NOT NULL REFERENCES issue(id) ON DELETE CASCADE,
    comment_id      UUID REFERENCES comment(id) ON DELETE SET NULL,
    uploaded_by     UUID NOT NULL REFERENCES "user"(id),
    file_name       VARCHAR(500) NOT NULL,
    file_size       BIGINT NOT NULL,
    mime_type       VARCHAR(255) NOT NULL,
    storage_url     TEXT NOT NULL,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_attachment_issue ON attachment(issue_id);
```

## Portfolio, Goals & Views

```sql
CREATE TABLE portfolio (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    workspace_id    UUID NOT NULL REFERENCES workspace(id) ON DELETE CASCADE,
    name            VARCHAR(255) NOT NULL,
    description     TEXT,
    project_ids     UUID[] NOT NULL DEFAULT '{}',   -- ordered list of project IDs
    config          JSONB NOT NULL DEFAULT '{}',
    created_by      UUID NOT NULL REFERENCES "user"(id),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE goal (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    workspace_id    UUID NOT NULL REFERENCES workspace(id) ON DELETE CASCADE,
    parent_id       UUID REFERENCES goal(id) ON DELETE SET NULL,
    name            VARCHAR(500) NOT NULL,
    description     TEXT,
    owner_id        UUID REFERENCES "user"(id) ON DELETE SET NULL,
    status          VARCHAR(50) NOT NULL DEFAULT 'on_track',
    progress        JSONB NOT NULL DEFAULT '{}',
    -- progress example:
    -- {
    --   "metric_type": "percentage",
    --   "target_value": 100,
    --   "current_value": 65,
    --   "linked_project_ids": ["proj-uuid-1", "proj-uuid-2"],
    --   "auto_calculate": true
    -- }
    start_date      DATE,
    due_date        DATE,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE saved_view (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    workspace_id    UUID NOT NULL REFERENCES workspace(id) ON DELETE CASCADE,
    project_id      UUID REFERENCES project(id) ON DELETE CASCADE,
    created_by      UUID NOT NULL REFERENCES "user"(id),
    name            VARCHAR(255) NOT NULL,
    view_type       VARCHAR(50) NOT NULL DEFAULT 'list',
    config          JSONB NOT NULL DEFAULT '{}',
    -- config example:
    -- {
    --   "filters": [
    --     {"field": "status_category", "op": "in", "value": ["started", "unstarted"]},
    --     {"field": "assignee_id", "op": "eq", "value": "me"},
    --     {"field": "custom_fields.severity", "op": "in", "value": ["S1-Critical", "S2-Major"]}
    --   ],
    --   "grouping": {"field": "status", "direction": "asc"},
    --   "sorting": [{"field": "priority", "direction": "asc"}],
    --   "visible_columns": ["title", "status", "priority", "assignee", "due_date", "custom_fields.severity"]
    -- }
    is_shared       BOOLEAN NOT NULL DEFAULT false,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

## Activity Log & Time Tracking

```sql
CREATE TABLE activity (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    workspace_id    UUID NOT NULL REFERENCES workspace(id) ON DELETE CASCADE,
    issue_id        UUID REFERENCES issue(id) ON DELETE SET NULL,
    project_id      UUID REFERENCES project(id) ON DELETE SET NULL,
    actor_id        UUID NOT NULL REFERENCES "user"(id),
    action          VARCHAR(100) NOT NULL,
    entity_type     VARCHAR(100) NOT NULL,
    entity_id       UUID NOT NULL,
    changes         JSONB NOT NULL DEFAULT '{}',
    -- changes example:
    -- {
    --   "status": {"from": "todo", "to": "in_progress"},
    --   "assignee_id": {"from": null, "to": "user-uuid"},
    --   "priority": {"from": "medium", "to": "high"}
    -- }
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_activity_issue ON activity(issue_id) WHERE issue_id IS NOT NULL;
CREATE INDEX idx_activity_workspace ON activity(workspace_id, created_at DESC);
CREATE INDEX idx_activity_actor ON activity(actor_id, created_at DESC);

CREATE TABLE time_entry (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    issue_id        UUID NOT NULL REFERENCES issue(id) ON DELETE CASCADE,
    user_id         UUID NOT NULL REFERENCES "user"(id),
    duration_minutes INTEGER NOT NULL CHECK (duration_minutes > 0),
    description     TEXT,
    logged_date     DATE NOT NULL DEFAULT CURRENT_DATE,
    metadata        JSONB NOT NULL DEFAULT '{}',
    -- metadata example: {"billable": true, "rate_per_hour": 150.00}
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_time_entry_issue ON time_entry(issue_id);
CREATE INDEX idx_time_entry_user ON time_entry(user_id, logged_date);
```

## Integrations & Webhooks

```sql
CREATE TABLE integration (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    workspace_id    UUID NOT NULL REFERENCES workspace(id) ON DELETE CASCADE,
    provider        VARCHAR(100) NOT NULL,
    config          JSONB NOT NULL DEFAULT '{}',
    -- config varies by provider:
    -- GitHub: {"org": "myorg", "repos": ["repo1"], "sync_prs": true}
    -- Slack:  {"team_id": "T123", "channel_id": "C456", "notify_on": ["issue.created"]}
    -- Jira:   {"cloud_id": "...", "project_key": "OLD", "import_status": "completed"}
    credentials     JSONB NOT NULL DEFAULT '{}',  -- encrypted at application layer
    is_active       BOOLEAN NOT NULL DEFAULT true,
    created_by      UUID NOT NULL REFERENCES "user"(id),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE webhook (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    workspace_id    UUID NOT NULL REFERENCES workspace(id) ON DELETE CASCADE,
    url             TEXT NOT NULL,
    secret          TEXT NOT NULL,
    events          TEXT[] NOT NULL,
    is_active       BOOLEAN NOT NULL DEFAULT true,
    config          JSONB NOT NULL DEFAULT '{}',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE notification (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id         UUID NOT NULL REFERENCES "user"(id) ON DELETE CASCADE,
    workspace_id    UUID NOT NULL REFERENCES workspace(id) ON DELETE CASCADE,
    title           VARCHAR(500) NOT NULL,
    body            TEXT,
    entity_type     VARCHAR(100) NOT NULL,
    entity_id       UUID NOT NULL,
    is_read         BOOLEAN NOT NULL DEFAULT false,
    data            JSONB NOT NULL DEFAULT '{}',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_notification_user ON notification(user_id, is_read, created_at DESC);
```

---

## Table Count Summary

| Category | Tables | Notes |
|----------|--------|-------|
| Workspace & Users | 3 | workspace, user, workspace_member |
| Teams & Projects | 3 | team, team_member, project |
| Issues | 1 | issue (custom fields inline via JSONB) |
| Dependencies | 1 | issue_dependency |
| Sprints & Sections | 2 | sprint, section |
| Comments & Attachments | 2 | comment, attachment |
| Portfolio & Goals | 2 | portfolio, goal |
| Views | 1 | saved_view |
| Activity & Time | 2 | activity, time_entry |
| Integrations | 3 | integration, webhook, notification |
| **Total** | **~20** | ~45% fewer tables than Model 1 |

---

## Key Design Decisions

1. **Custom fields inline on issue table** -- instead of the EAV pattern (Model 1's `custom_field` + `custom_field_value` = 2 tables + JOINs), custom field values live in `issue.custom_fields` JSONB. The field definitions live in `project.config.custom_fields`. This eliminates JOIN overhead for the most common read path (issue list/detail).

2. **Configuration in JSONB, not tables** -- board configs, workflow automations, status definitions, and methodology settings live in `workspace.settings` and `project.config` JSONB. This means adding a new configuration option requires zero DDL. The trade-off is that these configs cannot have FK constraints.

3. **Reactions inline on comments** -- instead of a separate `reaction` table (as in Model 1), reactions are stored as a JSONB object on the comment. This saves a table and a JOIN for the comment-list read path. The trade-off is that "which comments did user X react to?" is harder to query.

4. **Portfolio uses UUID array for project ordering** -- instead of a junction table (`portfolio_project`), the ordered list of project IDs is stored in `portfolio.project_ids UUID[]`. This preserves display order natively. The trade-off is no FK enforcement on the array elements.

5. **Activity log with JSONB changes** -- the `activity.changes` column stores a diff-like structure (`{"field": {"from": old, "to": new}}`). This is more compact than Model 1's separate `old_value`/`new_value` text columns and supports multi-field changes in a single activity record.

6. **Labels as TEXT array on issue** -- instead of a junction table (`issue_label` in Model 1), labels are stored as `issue.labels TEXT[]` with a GIN index. This simplifies the issue read path. The trade-off is no referential integrity on label names (deletion of a label requires updating all issues).

7. **Metadata column for AI features** -- `issue.metadata` stores AI-computed values (risk scores, summaries, import sources) without polluting the core schema. New AI features can write new keys without migrations.

8. **workspace_id on core tables** -- consistent with all models, enables Row-Level Security. Combined with GIN indexes on JSONB, queries remain fast when filtered by workspace.

9. **Sprint ID directly on issue** -- instead of a junction table (`sprint_issue` in Model 1), the current sprint is stored as `issue.sprint_id`. This means an issue can only be in one sprint at a time (which is the common case). Sprint history is captured in the `activity` table.

10. **Goal progress as JSONB** -- instead of separate `metric_type`, `target_value`, `current_value` columns (Model 1), the `goal.progress` JSONB column handles different metric types flexibly. A percentage goal, a currency goal, and a boolean goal all use the same column with different JSON shapes.
