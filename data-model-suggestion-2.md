# Data Model Suggestion 2: Event-Sourced / Audit-First (CQRS)

> Project: Project Management Tool · Created: 2026-05-20

## Philosophy

This model treats every change in the system as an immutable event stored in an append-only event store. The event store is the single source of truth; all readable state (current issue status, project summaries, sprint burndowns) is derived by replaying or projecting events into materialised read models. This is the Command Query Responsibility Segregation (CQRS) pattern combined with Event Sourcing.

The core principle is **auditability as architecture, not afterthought**. In a project management tool, every status change, assignment, re-prioritisation, and comment is a meaningful business event. Traditional PM tools bolt audit logs onto mutable tables; event sourcing makes the audit trail the foundation. This is especially powerful for AI features like predictive deadline risk detection (which needs historical velocity patterns), automated status reporting (which needs change frequency data), and temporal queries ("what was the sprint backlog on March 1st?").

Real-world systems using this pattern include financial trading platforms, healthcare record systems, and version control systems (Git is fundamentally an event-sourced model). In the PM space, tools like Linear store issue history as a sequence of changes, and Jira maintains a changelog per issue -- both are partial implementations of this pattern. A full event-sourced design takes this to its logical conclusion.

**Best for:** Teams building an AI-native PM tool where historical analytics, temporal queries, full audit compliance, and change-pattern analysis are first-class requirements.

**Trade-offs:**
- (+) Complete, immutable audit trail -- every change is recorded forever
- (+) Temporal queries are trivial: reconstruct state at any point in time
- (+) AI/ML pipelines can consume the event stream directly for velocity prediction, risk detection
- (+) Natural fit for real-time features (live updates, notifications) via event streaming
- (+) Event replay enables schema evolution without data migration
- (-) Higher storage costs (events accumulate, never deleted)
- (-) Read model complexity: must build and maintain projections
- (-) Eventually consistent reads (materialised views may lag behind writes)
- (-) Steeper learning curve for developers unfamiliar with CQRS
- (-) Debugging requires understanding event replay, not just inspecting rows

---

## Standards Alignment

| Standard | How It's Used |
|----------|---------------|
| CloudEvents 1.0 | Event envelope format (type, source, subject, time, data) for all domain events |
| ISO 21500:2021 | Project lifecycle events map to event types (project.created, phase.transitioned) |
| PMI PMBOK 7 | Performance domain metrics computed from event projections (earned value from status events) |
| RFC 5545 (iCalendar) | Milestone events exported as VEVENT/VTODO for calendar sync |
| RFC 6749 (OAuth 2.0) | Authentication events in the event store for security audit |
| ISO/IEC 27001 | Immutable event log satisfies security event logging and non-repudiation requirements |
| OWASP API Security | Command validation layer prevents unauthorized state changes before event emission |

---

## Event Store (Source of Truth)

```sql
-- ============================================================
-- IMMUTABLE EVENT STORE
-- ============================================================

CREATE TABLE event_store (
    event_id        UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    stream_id       UUID NOT NULL,              -- aggregate ID (e.g., issue ID, project ID)
    stream_type     VARCHAR(100) NOT NULL,       -- issue, project, sprint, comment, user, etc.
    event_type      VARCHAR(200) NOT NULL,        -- issue.created, issue.status_changed, etc.
    event_version   INTEGER NOT NULL,             -- monotonic per stream for ordering
    actor_id        UUID NOT NULL,                -- who caused the event
    workspace_id    UUID NOT NULL,                -- tenant isolation
    occurred_at     TIMESTAMPTZ NOT NULL DEFAULT now(),
    data            JSONB NOT NULL,               -- event payload (new state or delta)
    metadata        JSONB NOT NULL DEFAULT '{}',  -- correlation_id, causation_id, source IP, user_agent
    UNIQUE(stream_id, event_version)              -- ensures ordering within a stream
);

-- Partitioned by month for performance at scale
-- In production, use PostgreSQL declarative partitioning:
-- CREATE TABLE event_store (...) PARTITION BY RANGE (occurred_at);

CREATE INDEX idx_event_stream ON event_store(stream_id, event_version);
CREATE INDEX idx_event_type ON event_store(event_type);
CREATE INDEX idx_event_workspace ON event_store(workspace_id, occurred_at);
CREATE INDEX idx_event_actor ON event_store(actor_id, occurred_at);
CREATE INDEX idx_event_occurred ON event_store(occurred_at);

-- Example events stored in event_store.data:
--
-- event_type: "issue.created"
-- data: {
--   "title": "Implement OAuth2 flow",
--   "project_id": "proj-uuid",
--   "issue_type": "task",
--   "priority": "high",
--   "assignee_id": "user-uuid",
--   "estimate_points": 5
-- }
--
-- event_type: "issue.status_changed"
-- data: {
--   "from_status": "todo",
--   "to_status": "in_progress"
-- }
--
-- event_type: "issue.assigned"
-- data: {
--   "from_assignee_id": null,
--   "to_assignee_id": "user-uuid"
-- }
--
-- event_type: "sprint.issue_added"
-- data: {
--   "sprint_id": "sprint-uuid",
--   "issue_id": "issue-uuid"
-- }
```

## Command Validation (Write Side)

```sql
-- ============================================================
-- COMMAND LOG (optional -- for debugging and replay)
-- ============================================================

CREATE TABLE command_log (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    workspace_id    UUID NOT NULL,
    command_type    VARCHAR(200) NOT NULL,       -- CreateIssue, UpdateIssueStatus, AssignIssue
    payload         JSONB NOT NULL,
    actor_id        UUID NOT NULL,
    status          VARCHAR(50) NOT NULL DEFAULT 'processed', -- processed, rejected, failed
    rejection_reason TEXT,
    correlation_id  UUID NOT NULL,               -- links command to resulting events
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_command_correlation ON command_log(correlation_id);
CREATE INDEX idx_command_workspace ON command_log(workspace_id, created_at);
```

## Read Models (Materialised Projections)

```sql
-- ============================================================
-- PROJECTION: CURRENT ISSUE STATE
-- Rebuilt from events; can be dropped and replayed at any time
-- ============================================================

CREATE TABLE proj_issue (
    id              UUID PRIMARY KEY,
    workspace_id    UUID NOT NULL,
    project_id      UUID NOT NULL,
    parent_id       UUID,
    issue_key       VARCHAR(50) NOT NULL,        -- e.g., "PROJ-123"
    title           VARCHAR(500) NOT NULL,
    description     TEXT,
    issue_type      VARCHAR(100) NOT NULL,
    status          VARCHAR(100) NOT NULL,
    status_category VARCHAR(50) NOT NULL,         -- backlog, unstarted, started, completed, cancelled
    priority        VARCHAR(50),
    assignee_id     UUID,
    creator_id      UUID NOT NULL,
    labels          TEXT[] NOT NULL DEFAULT '{}',
    estimate_points DECIMAL(10,2),
    due_date        DATE,
    start_date      DATE,
    completed_at    TIMESTAMPTZ,
    sprint_id       UUID,
    section_id      UUID,
    comment_count   INTEGER NOT NULL DEFAULT 0,
    attachment_count INTEGER NOT NULL DEFAULT 0,
    sort_order      DOUBLE PRECISION NOT NULL DEFAULT 0,
    last_event_version INTEGER NOT NULL,          -- tracks which event this projection is up to
    created_at      TIMESTAMPTZ NOT NULL,
    updated_at      TIMESTAMPTZ NOT NULL
);

CREATE INDEX idx_proj_issue_workspace ON proj_issue(workspace_id);
CREATE INDEX idx_proj_issue_project ON proj_issue(project_id);
CREATE INDEX idx_proj_issue_assignee ON proj_issue(assignee_id);
CREATE INDEX idx_proj_issue_status ON proj_issue(status_category);
CREATE INDEX idx_proj_issue_sprint ON proj_issue(sprint_id);
CREATE INDEX idx_proj_issue_search ON proj_issue USING gin(
    to_tsvector('english', coalesce(title, '') || ' ' || coalesce(description, ''))
);

-- ============================================================
-- PROJECTION: CURRENT PROJECT STATE
-- ============================================================

CREATE TABLE proj_project (
    id              UUID PRIMARY KEY,
    workspace_id    UUID NOT NULL,
    team_id         UUID,
    name            VARCHAR(255) NOT NULL,
    identifier      VARCHAR(10) NOT NULL,
    description     TEXT,
    status          VARCHAR(50) NOT NULL,
    lead_id         UUID,
    issue_count     INTEGER NOT NULL DEFAULT 0,
    completed_count INTEGER NOT NULL DEFAULT 0,
    start_date      DATE,
    target_date     DATE,
    last_event_version INTEGER NOT NULL,
    created_at      TIMESTAMPTZ NOT NULL,
    updated_at      TIMESTAMPTZ NOT NULL
);

-- ============================================================
-- PROJECTION: CURRENT SPRINT STATE
-- ============================================================

CREATE TABLE proj_sprint (
    id              UUID PRIMARY KEY,
    project_id      UUID NOT NULL,
    name            VARCHAR(255) NOT NULL,
    status          VARCHAR(50) NOT NULL,
    start_date      DATE,
    end_date        DATE,
    issue_count     INTEGER NOT NULL DEFAULT 0,
    completed_count INTEGER NOT NULL DEFAULT 0,
    total_points    DECIMAL(10,2) DEFAULT 0,
    completed_points DECIMAL(10,2) DEFAULT 0,
    last_event_version INTEGER NOT NULL,
    created_at      TIMESTAMPTZ NOT NULL,
    updated_at      TIMESTAMPTZ NOT NULL
);

-- ============================================================
-- PROJECTION: USER / WORKSPACE / TEAM
-- ============================================================

CREATE TABLE proj_user (
    id              UUID PRIMARY KEY,
    email           VARCHAR(255) NOT NULL UNIQUE,
    display_name    VARCHAR(255) NOT NULL,
    avatar_url      TEXT,
    timezone        VARCHAR(100),
    is_active       BOOLEAN NOT NULL DEFAULT true,
    last_event_version INTEGER NOT NULL,
    created_at      TIMESTAMPTZ NOT NULL,
    updated_at      TIMESTAMPTZ NOT NULL
);

CREATE TABLE proj_workspace (
    id              UUID PRIMARY KEY,
    name            VARCHAR(255) NOT NULL,
    slug            VARCHAR(100) NOT NULL UNIQUE,
    plan            VARCHAR(50) NOT NULL,
    last_event_version INTEGER NOT NULL,
    created_at      TIMESTAMPTZ NOT NULL,
    updated_at      TIMESTAMPTZ NOT NULL
);

CREATE TABLE proj_workspace_member (
    workspace_id    UUID NOT NULL,
    user_id         UUID NOT NULL,
    role            VARCHAR(50) NOT NULL,
    joined_at       TIMESTAMPTZ NOT NULL,
    PRIMARY KEY (workspace_id, user_id)
);

-- ============================================================
-- PROJECTION: COMMENTS (denormalized for fast reads)
-- ============================================================

CREATE TABLE proj_comment (
    id              UUID PRIMARY KEY,
    issue_id        UUID NOT NULL,
    author_id       UUID NOT NULL,
    author_name     VARCHAR(255) NOT NULL,       -- denormalized for read performance
    author_avatar   TEXT,
    parent_id       UUID,
    body            TEXT NOT NULL,
    reaction_counts JSONB NOT NULL DEFAULT '{}',  -- {"thumbsup": 3, "heart": 1}
    created_at      TIMESTAMPTZ NOT NULL,
    updated_at      TIMESTAMPTZ NOT NULL
);

CREATE INDEX idx_proj_comment_issue ON proj_comment(issue_id, created_at);
```

## Analytics Projections (AI-Optimised)

```sql
-- ============================================================
-- PROJECTION: ISSUE STATUS HISTORY (for velocity & burndown)
-- ============================================================

CREATE TABLE proj_issue_status_history (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    issue_id        UUID NOT NULL,
    project_id      UUID NOT NULL,
    sprint_id       UUID,
    from_status     VARCHAR(100),
    to_status       VARCHAR(100) NOT NULL,
    from_category   VARCHAR(50),
    to_category     VARCHAR(50) NOT NULL,
    changed_by      UUID NOT NULL,
    changed_at      TIMESTAMPTZ NOT NULL,
    duration_in_status_seconds BIGINT       -- how long the issue was in the previous status
);

CREATE INDEX idx_status_hist_issue ON proj_issue_status_history(issue_id, changed_at);
CREATE INDEX idx_status_hist_project ON proj_issue_status_history(project_id, changed_at);
CREATE INDEX idx_status_hist_sprint ON proj_issue_status_history(sprint_id, changed_at);

-- ============================================================
-- PROJECTION: DAILY SPRINT SNAPSHOT (for burndown charts)
-- ============================================================

CREATE TABLE proj_sprint_daily_snapshot (
    sprint_id       UUID NOT NULL,
    snapshot_date   DATE NOT NULL,
    total_issues    INTEGER NOT NULL,
    completed_issues INTEGER NOT NULL,
    total_points    DECIMAL(10,2),
    completed_points DECIMAL(10,2),
    scope_change    INTEGER NOT NULL DEFAULT 0,  -- issues added/removed that day
    PRIMARY KEY (sprint_id, snapshot_date)
);

-- ============================================================
-- PROJECTION: USER VELOCITY (for AI resource allocation)
-- ============================================================

CREATE TABLE proj_user_velocity (
    user_id         UUID NOT NULL,
    project_id      UUID NOT NULL,
    week_start      DATE NOT NULL,
    issues_completed INTEGER NOT NULL DEFAULT 0,
    points_completed DECIMAL(10,2) DEFAULT 0,
    avg_cycle_time_hours DECIMAL(10,2),  -- average hours from started to completed
    PRIMARY KEY (user_id, project_id, week_start)
);

CREATE INDEX idx_user_velocity_user ON proj_user_velocity(user_id, week_start);
```

## Snapshot Store (Performance Optimisation)

```sql
-- ============================================================
-- SNAPSHOT STORE
-- Periodic snapshots avoid replaying entire event history
-- ============================================================

CREATE TABLE snapshot_store (
    stream_id       UUID NOT NULL,
    stream_type     VARCHAR(100) NOT NULL,
    event_version   INTEGER NOT NULL,           -- version at which snapshot was taken
    state           JSONB NOT NULL,              -- serialised aggregate state
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    PRIMARY KEY (stream_id, event_version)
);

-- To reconstruct state:
-- 1. Load latest snapshot for stream_id
-- 2. Replay events from snapshot.event_version + 1 to current
```

## Subscription & Notification Projections

```sql
CREATE TABLE proj_notification (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id         UUID NOT NULL,
    workspace_id    UUID NOT NULL,
    event_type      VARCHAR(200) NOT NULL,
    entity_type     VARCHAR(100) NOT NULL,
    entity_id       UUID NOT NULL,
    title           VARCHAR(500) NOT NULL,
    body            TEXT,
    is_read         BOOLEAN NOT NULL DEFAULT false,
    created_at      TIMESTAMPTZ NOT NULL
);

CREATE INDEX idx_proj_notif_user ON proj_notification(user_id, is_read, created_at DESC);

CREATE TABLE subscription (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id         UUID NOT NULL,
    entity_type     VARCHAR(100) NOT NULL,       -- issue, project, sprint
    entity_id       UUID NOT NULL,
    notify_on       TEXT[] NOT NULL DEFAULT '{"all"}',  -- all, status_changed, commented, assigned
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE(user_id, entity_type, entity_id)
);
```

## Integration Events

```sql
-- Outbox pattern for reliable event publishing to external systems
CREATE TABLE event_outbox (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    event_id        UUID NOT NULL,                -- references event_store.event_id
    destination     VARCHAR(200) NOT NULL,         -- webhook_url, slack, github
    payload         JSONB NOT NULL,
    status          VARCHAR(50) NOT NULL DEFAULT 'pending',  -- pending, sent, failed, dead_letter
    attempts        INTEGER NOT NULL DEFAULT 0,
    last_attempt_at TIMESTAMPTZ,
    next_retry_at   TIMESTAMPTZ,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_outbox_status ON event_outbox(status, next_retry_at) WHERE status IN ('pending', 'failed');
```

---

## Example: Temporal Query (State at a Point in Time)

```sql
-- What was the state of issue 'abc-123' on March 1st, 2026?
-- Replay all events up to that date:

SELECT event_type, data, occurred_at
FROM event_store
WHERE stream_id = 'abc-123'
  AND stream_type = 'issue'
  AND occurred_at <= '2026-03-01T23:59:59Z'
ORDER BY event_version ASC;

-- The application layer replays these events to reconstruct the issue state.
-- For performance, use the snapshot_store to start from the nearest snapshot before March 1st.
```

## Example: Velocity Calculation from Events

```sql
-- Calculate average cycle time (started -> completed) for a team in the last 4 weeks

SELECT
    e_start.data->>'issue_id' AS issue_id,
    e_start.occurred_at AS started_at,
    e_complete.occurred_at AS completed_at,
    EXTRACT(EPOCH FROM (e_complete.occurred_at - e_start.occurred_at)) / 3600 AS cycle_time_hours
FROM event_store e_start
JOIN event_store e_complete
    ON e_start.stream_id = e_complete.stream_id
    AND e_complete.event_type = 'issue.status_changed'
    AND e_complete.data->>'to_status' = 'done'
WHERE e_start.event_type = 'issue.status_changed'
  AND e_start.data->>'to_status' = 'in_progress'
  AND e_start.workspace_id = '<workspace-id>'
  AND e_start.occurred_at >= now() - INTERVAL '4 weeks'
ORDER BY cycle_time_hours;
```

---

## Table Count Summary

| Category | Tables | Notes |
|----------|--------|-------|
| Event Store (write side) | 2 | event_store, command_log |
| Snapshots | 1 | snapshot_store |
| Issue Projection | 1 | proj_issue |
| Project Projection | 1 | proj_project |
| Sprint Projection | 1 | proj_sprint |
| User/Workspace Projection | 3 | proj_user, proj_workspace, proj_workspace_member |
| Comment Projection | 1 | proj_comment |
| Analytics Projections | 3 | proj_issue_status_history, proj_sprint_daily_snapshot, proj_user_velocity |
| Notifications & Subscriptions | 2 | proj_notification, subscription |
| Integration | 1 | event_outbox |
| **Total** | **~16** | Plus any additional projections as needed |

---

## Key Design Decisions

1. **Single event store table with JSONB payload** -- all domain events share one table, partitioned by time. The `stream_type` and `event_type` columns enable filtering. This is simpler than separate tables per event type and supports schema evolution (new event types need no DDL).

2. **CloudEvents-compatible envelope** -- the event structure maps to the CloudEvents 1.0 spec (`type`, `source` via stream_type, `subject` via stream_id, `time` via occurred_at, `data`). This enables future event streaming to Kafka or webhook consumers with minimal transformation.

3. **Projection tables are disposable** -- all `proj_*` tables can be dropped and rebuilt from the event store. This enables schema evolution of read models without data migration. The `last_event_version` field tracks projection freshness.

4. **Snapshot store for performance** -- without snapshots, reconstructing an issue with 1,000 events requires replaying all 1,000. Periodic snapshots (e.g., every 100 events) cap the replay cost.

5. **Denormalised read models** -- `proj_comment` includes `author_name` and `author_avatar` to avoid joins on reads. This is a deliberate CQRS trade-off: write-side events are normalised, read-side projections are denormalised for performance.

6. **Analytics-specific projections** -- `proj_issue_status_history`, `proj_sprint_daily_snapshot`, and `proj_user_velocity` are purpose-built for AI features. The predictive deadline risk model consumes velocity data directly; the burndown chart reads from the daily snapshot.

7. **Outbox pattern for reliable integration** -- rather than publishing events directly to webhooks, events are written to `event_outbox` in the same transaction as the event store. A background worker processes the outbox, ensuring at-least-once delivery.

8. **Event version for ordering** -- `event_version` is monotonically increasing per stream, providing a total order within each aggregate. Combined with `occurred_at` for global time ordering.

9. **Command log for debugging** -- optional but valuable. When an issue update fails validation, the rejected command is logged with a reason. This aids debugging without polluting the event store.

10. **Partition-ready design** -- the event store can be partitioned by `occurred_at` (monthly or quarterly) for scalability. Old partitions can be moved to cheaper storage while remaining queryable. This is critical for a PM tool where event volume grows linearly with team activity.
