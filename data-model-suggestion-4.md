# Data Model Suggestion 4: Graph-Relational Hybrid

> Project: Project Management Tool · Created: 2026-05-20

## Philosophy

This model combines a conventional relational core for operational CRUD (creating issues, updating statuses, managing users) with a property graph layer for relationship-intensive queries. Project management data is inherently graph-shaped: issues block other issues, tasks roll up into epics that roll up into goals, team members have skill relationships to task types, and cross-project dependencies form complex webs. Traditional relational models handle these with junction tables and recursive CTEs, but performance degrades as the graph deepens and widens.

The graph layer uses a generic `graph_node` / `graph_edge` pattern implemented in PostgreSQL (no external graph database required). Every entity in the system (issue, project, sprint, user, goal, team) is registered as a graph node, and every relationship (blocks, parent_of, assigned_to, member_of, depends_on, contributes_to) is an edge with typed properties. This enables queries like "what is the full dependency chain blocking the Q3 launch?" or "which team members have worked on similar issues?" without writing complex recursive CTEs against domain-specific tables.

This pattern is used by knowledge graph systems, social networks (Facebook's TAO), and dependency analysis tools. In the PM space, Linear models issue relationships explicitly, and Jira's Advanced Roadmaps performs cross-project dependency analysis. A graph-native layer makes these queries first-class rather than expensive afterthoughts. For AI features, the graph structure enables natural-language queries ("what is blocking X?") via graph traversal, and skill-based task routing via user-skill-task type edges.

**Best for:** Teams building a PM tool where cross-project dependencies, skill-based routing, impact analysis ("if this slips, what else slips?"), and AI-driven relationship discovery are core differentiators.

**Trade-offs:**
- (+) Dependency chain and impact analysis queries are fast (graph traversal vs. recursive CTEs)
- (+) Flexible relationship types without schema changes (new edge types are just new rows)
- (+) AI features can traverse the graph for recommendations (similar issues, best assignee)
- (+) Cross-project dependencies are first-class, not bolt-on
- (+) Natural fit for visualisation (dependency graphs, org charts, roadmap maps)
- (-) Two representations of data (relational + graph) requires synchronisation
- (-) Graph queries require different mental model than SQL
- (-) More complex write paths (must update both relational tables and graph)
- (-) PostgreSQL graph queries are slower than dedicated graph databases for very deep traversals
- (-) Graph maintenance overhead (orphan cleanup, consistency checks)

---

## Standards Alignment

| Standard | How It's Used |
|----------|---------------|
| ISO 21500:2021 | Project-programme-portfolio hierarchy modeled as graph edges |
| PMI PMBOK 7 | Work Breakdown Structure modeled as parent_of edges in the graph |
| Scrum / Kanban / SAFe | Sprint-issue relationships and release train dependencies as graph edges |
| RFC 5545 (iCalendar) | Milestone nodes with due date properties for iCal export |
| RFC 6749 (OAuth 2.0) | Integration nodes connected to workspace nodes via graph edges |
| CloudEvents 1.0 | Activity events reference graph edges for relationship changes |
| ISO/IEC 27001 | Edge audit trail (created_at, created_by on every edge) supports security logging |

---

## Graph Layer

```sql
-- ============================================================
-- PROPERTY GRAPH LAYER
-- Generic graph implemented in PostgreSQL
-- ============================================================

CREATE TABLE graph_node (
    id              UUID PRIMARY KEY,           -- same as the entity's PK in its relational table
    workspace_id    UUID NOT NULL,
    node_type       VARCHAR(100) NOT NULL,       -- issue, project, sprint, user, team, goal, label, milestone
    properties      JSONB NOT NULL DEFAULT '{}',  -- denormalized key properties for graph queries
    -- properties example for an issue node:
    -- {
    --   "title": "Implement OAuth2",
    --   "status": "in_progress",
    --   "status_category": "started",
    --   "priority": "high",
    --   "estimate_points": 5,
    --   "due_date": "2026-06-15",
    --   "issue_key": "AUTH-42"
    -- }
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_gnode_workspace ON graph_node(workspace_id);
CREATE INDEX idx_gnode_type ON graph_node(workspace_id, node_type);
CREATE INDEX idx_gnode_properties ON graph_node USING gin(properties);

CREATE TABLE graph_edge (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    workspace_id    UUID NOT NULL,
    source_id       UUID NOT NULL REFERENCES graph_node(id) ON DELETE CASCADE,
    target_id       UUID NOT NULL REFERENCES graph_node(id) ON DELETE CASCADE,
    edge_type       VARCHAR(100) NOT NULL,
    -- Edge types:
    --   blocks           (issue -> issue)
    --   is_blocked_by    (issue -> issue, reverse of blocks)
    --   parent_of        (issue -> issue, epic -> story)
    --   child_of         (issue -> issue, reverse)
    --   relates_to       (issue -> issue)
    --   duplicates       (issue -> issue)
    --   belongs_to       (issue -> project)
    --   assigned_to      (issue -> user)
    --   member_of        (user -> team)
    --   leads            (user -> project)
    --   in_sprint        (issue -> sprint)
    --   contributes_to   (project -> goal)
    --   part_of          (project -> portfolio)
    --   has_skill        (user -> skill_node)
    --   requires_skill   (issue -> skill_node)
    properties      JSONB NOT NULL DEFAULT '{}',
    -- properties example:
    -- {
    --   "weight": 1.0,              -- strength of relationship
    --   "since": "2026-03-01",      -- when the relationship started
    --   "confidence": 0.85          -- for AI-discovered relationships
    -- }
    created_by      UUID,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE(source_id, target_id, edge_type)
);

CREATE INDEX idx_gedge_source ON graph_edge(source_id);
CREATE INDEX idx_gedge_target ON graph_edge(target_id);
CREATE INDEX idx_gedge_workspace ON graph_edge(workspace_id);
CREATE INDEX idx_gedge_type ON graph_edge(workspace_id, edge_type);
CREATE INDEX idx_gedge_source_type ON graph_edge(source_id, edge_type);
CREATE INDEX idx_gedge_target_type ON graph_edge(target_id, edge_type);
```

## Relational Core (Operational Tables)

```sql
-- ============================================================
-- WORKSPACE & USERS (operational)
-- ============================================================

CREATE TABLE workspace (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name            VARCHAR(255) NOT NULL,
    slug            VARCHAR(100) NOT NULL UNIQUE,
    plan            VARCHAR(50) NOT NULL DEFAULT 'free',
    settings        JSONB NOT NULL DEFAULT '{}',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE "user" (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    email           VARCHAR(255) NOT NULL UNIQUE,
    display_name    VARCHAR(255) NOT NULL,
    avatar_url      TEXT,
    profile         JSONB NOT NULL DEFAULT '{}',
    is_active       BOOLEAN NOT NULL DEFAULT true,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE workspace_member (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    workspace_id    UUID NOT NULL REFERENCES workspace(id) ON DELETE CASCADE,
    user_id         UUID NOT NULL REFERENCES "user"(id) ON DELETE CASCADE,
    role            VARCHAR(50) NOT NULL DEFAULT 'member',
    joined_at       TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE(workspace_id, user_id)
);

-- ============================================================
-- TEAMS & PROJECTS (operational)
-- ============================================================

CREATE TABLE team (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    workspace_id    UUID NOT NULL REFERENCES workspace(id) ON DELETE CASCADE,
    name            VARCHAR(255) NOT NULL,
    identifier      VARCHAR(10) NOT NULL,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE(workspace_id, identifier)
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
    issue_sequence  INTEGER NOT NULL DEFAULT 0,
    config          JSONB NOT NULL DEFAULT '{}',
    created_by      UUID NOT NULL REFERENCES "user"(id),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE(workspace_id, identifier)
);

CREATE INDEX idx_project_workspace ON project(workspace_id);

-- ============================================================
-- ISSUES (operational)
-- ============================================================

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
    sprint_id       UUID,
    labels          TEXT[] NOT NULL DEFAULT '{}',
    custom_fields   JSONB NOT NULL DEFAULT '{}',
    sort_order      DOUBLE PRECISION NOT NULL DEFAULT 0,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE(project_id, sequence_id)
);

CREATE INDEX idx_issue_workspace ON issue(workspace_id);
CREATE INDEX idx_issue_project ON issue(project_id);
CREATE INDEX idx_issue_assignee ON issue(assignee_id) WHERE assignee_id IS NOT NULL;
CREATE INDEX idx_issue_status ON issue(status_category);
CREATE INDEX idx_issue_search ON issue USING gin(
    to_tsvector('english', coalesce(title, '') || ' ' || coalesce(description, ''))
);

-- ============================================================
-- SPRINTS (operational)
-- ============================================================

CREATE TABLE sprint (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    project_id      UUID NOT NULL REFERENCES project(id) ON DELETE CASCADE,
    name            VARCHAR(255) NOT NULL,
    status          VARCHAR(50) NOT NULL DEFAULT 'planned',
    start_date      DATE,
    end_date        DATE,
    config          JSONB NOT NULL DEFAULT '{}',
    created_by      UUID NOT NULL REFERENCES "user"(id),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

ALTER TABLE issue ADD CONSTRAINT fk_issue_sprint
    FOREIGN KEY (sprint_id) REFERENCES sprint(id) ON DELETE SET NULL;
```

## Comments, Attachments & Activity

```sql
CREATE TABLE comment (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    issue_id        UUID NOT NULL REFERENCES issue(id) ON DELETE CASCADE,
    author_id       UUID NOT NULL REFERENCES "user"(id),
    parent_id       UUID REFERENCES comment(id) ON DELETE CASCADE,
    body            TEXT NOT NULL,
    reactions       JSONB NOT NULL DEFAULT '{}',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_comment_issue ON comment(issue_id, created_at);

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

CREATE TABLE activity (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    workspace_id    UUID NOT NULL REFERENCES workspace(id) ON DELETE CASCADE,
    issue_id        UUID REFERENCES issue(id) ON DELETE SET NULL,
    actor_id        UUID NOT NULL REFERENCES "user"(id),
    action          VARCHAR(100) NOT NULL,
    entity_type     VARCHAR(100) NOT NULL,
    entity_id       UUID NOT NULL,
    changes         JSONB NOT NULL DEFAULT '{}',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_activity_issue ON activity(issue_id) WHERE issue_id IS NOT NULL;
CREATE INDEX idx_activity_workspace ON activity(workspace_id, created_at DESC);
```

## Portfolio, Goals & Views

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

CREATE TABLE goal (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    workspace_id    UUID NOT NULL REFERENCES workspace(id) ON DELETE CASCADE,
    parent_id       UUID REFERENCES goal(id) ON DELETE SET NULL,
    name            VARCHAR(500) NOT NULL,
    owner_id        UUID REFERENCES "user"(id) ON DELETE SET NULL,
    status          VARCHAR(50) NOT NULL DEFAULT 'on_track',
    progress        JSONB NOT NULL DEFAULT '{}',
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
    is_shared       BOOLEAN NOT NULL DEFAULT false,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE time_entry (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    issue_id        UUID NOT NULL REFERENCES issue(id) ON DELETE CASCADE,
    user_id         UUID NOT NULL REFERENCES "user"(id),
    duration_minutes INTEGER NOT NULL CHECK (duration_minutes > 0),
    description     TEXT,
    logged_date     DATE NOT NULL DEFAULT CURRENT_DATE,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE integration (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    workspace_id    UUID NOT NULL REFERENCES workspace(id) ON DELETE CASCADE,
    provider        VARCHAR(100) NOT NULL,
    config          JSONB NOT NULL DEFAULT '{}',
    credentials     JSONB NOT NULL DEFAULT '{}',
    is_active       BOOLEAN NOT NULL DEFAULT true,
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
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_notification_user ON notification(user_id, is_read, created_at DESC);
```

---

## Graph Synchronisation Triggers

```sql
-- ============================================================
-- TRIGGER: Sync issue creation/updates to graph_node
-- ============================================================

CREATE OR REPLACE FUNCTION sync_issue_to_graph() RETURNS TRIGGER AS $$
BEGIN
    INSERT INTO graph_node (id, workspace_id, node_type, properties, created_at, updated_at)
    VALUES (
        NEW.id,
        NEW.workspace_id,
        'issue',
        jsonb_build_object(
            'title', NEW.title,
            'status', NEW.status,
            'status_category', NEW.status_category,
            'priority', NEW.priority,
            'estimate_points', NEW.estimate_points,
            'due_date', NEW.due_date,
            'issue_key', (SELECT identifier FROM project WHERE id = NEW.project_id) || '-' || NEW.sequence_id
        ),
        NEW.created_at,
        NEW.updated_at
    )
    ON CONFLICT (id) DO UPDATE SET
        properties = EXCLUDED.properties,
        updated_at = EXCLUDED.updated_at;

    -- Sync parent-child relationship
    IF NEW.parent_id IS NOT NULL THEN
        INSERT INTO graph_edge (workspace_id, source_id, target_id, edge_type, created_at)
        VALUES (NEW.workspace_id, NEW.parent_id, NEW.id, 'parent_of', now())
        ON CONFLICT (source_id, target_id, edge_type) DO NOTHING;
    END IF;

    -- Sync assignment
    IF NEW.assignee_id IS NOT NULL THEN
        INSERT INTO graph_edge (workspace_id, source_id, target_id, edge_type, created_at)
        VALUES (NEW.workspace_id, NEW.id, NEW.assignee_id, 'assigned_to', now())
        ON CONFLICT (source_id, target_id, edge_type) DO NOTHING;
    END IF;

    -- Sync project membership
    INSERT INTO graph_edge (workspace_id, source_id, target_id, edge_type, created_at)
    VALUES (NEW.workspace_id, NEW.id, NEW.project_id, 'belongs_to', now())
    ON CONFLICT (source_id, target_id, edge_type) DO NOTHING;

    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER trg_issue_graph_sync
    AFTER INSERT OR UPDATE ON issue
    FOR EACH ROW EXECUTE FUNCTION sync_issue_to_graph();
```

---

## Example: Dependency Chain Query (Graph Traversal)

```sql
-- Find the full blocking chain: "What is transitively blocking issue X?"
-- Uses the graph layer for efficient traversal

WITH RECURSIVE blocking_chain AS (
    -- Start from the target issue
    SELECT
        e.source_id AS blocker_id,
        e.target_id AS blocked_id,
        1 AS depth,
        ARRAY[e.target_id] AS path
    FROM graph_edge e
    WHERE e.target_id = '<issue-uuid>'
      AND e.edge_type = 'blocks'

    UNION ALL

    -- Traverse upward through blocking relationships
    SELECT
        e.source_id,
        e.target_id,
        bc.depth + 1,
        bc.path || e.target_id
    FROM graph_edge e
    JOIN blocking_chain bc ON e.target_id = bc.blocker_id
    WHERE e.edge_type = 'blocks'
      AND e.target_id != ALL(bc.path)  -- cycle prevention
      AND bc.depth < 20               -- depth limit
)
SELECT
    bc.depth,
    n.properties->>'issue_key' AS issue_key,
    n.properties->>'title' AS title,
    n.properties->>'status' AS status,
    n.properties->>'assignee_name' AS assignee
FROM blocking_chain bc
JOIN graph_node n ON n.id = bc.blocker_id
ORDER BY bc.depth;
```

## Example: Skill-Based Task Routing

```sql
-- Find the best assignee for a new issue based on:
-- 1. Skills matching the issue's required skills
-- 2. Current workload (fewest open issues)
-- 3. Past performance on similar issues

WITH required_skills AS (
    SELECT target_id AS skill_id
    FROM graph_edge
    WHERE source_id = '<issue-uuid>'
      AND edge_type = 'requires_skill'
),
skilled_users AS (
    SELECT
        e.source_id AS user_id,
        COUNT(DISTINCT rs.skill_id) AS matching_skills,
        (SELECT COUNT(*) FROM required_skills) AS total_required
    FROM graph_edge e
    JOIN required_skills rs ON e.target_id = rs.skill_id
    WHERE e.edge_type = 'has_skill'
    GROUP BY e.source_id
),
user_workload AS (
    SELECT
        e.target_id AS user_id,
        COUNT(*) AS open_issues
    FROM graph_edge e
    JOIN graph_node n ON n.id = e.source_id
    WHERE e.edge_type = 'assigned_to'
      AND n.node_type = 'issue'
      AND n.properties->>'status_category' IN ('unstarted', 'started')
    GROUP BY e.target_id
)
SELECT
    u.display_name,
    su.matching_skills,
    su.total_required,
    COALESCE(uw.open_issues, 0) AS current_workload,
    -- Score: skill match percentage minus workload penalty
    (su.matching_skills::FLOAT / GREATEST(su.total_required, 1)) * 100
        - COALESCE(uw.open_issues, 0) * 2 AS routing_score
FROM skilled_users su
JOIN "user" u ON u.id = su.user_id
LEFT JOIN user_workload uw ON uw.user_id = su.user_id
ORDER BY routing_score DESC
LIMIT 5;
```

## Example: Impact Analysis

```sql
-- "If issue X slips, what else is affected?"
-- Traverse all downstream dependencies

WITH RECURSIVE impact AS (
    SELECT
        e.target_id AS affected_id,
        1 AS depth,
        ARRAY[e.source_id] AS path
    FROM graph_edge e
    WHERE e.source_id = '<slipping-issue-uuid>'
      AND e.edge_type = 'blocks'

    UNION ALL

    SELECT
        e.target_id,
        i.depth + 1,
        i.path || e.source_id
    FROM graph_edge e
    JOIN impact i ON e.source_id = i.affected_id
    WHERE e.edge_type = 'blocks'
      AND e.source_id != ALL(i.path)
      AND i.depth < 20
)
SELECT
    i.depth AS cascade_level,
    n.properties->>'issue_key' AS issue_key,
    n.properties->>'title' AS title,
    n.properties->>'due_date' AS due_date,
    n.properties->>'status' AS status
FROM impact i
JOIN graph_node n ON n.id = i.affected_id
ORDER BY i.depth, n.properties->>'due_date';
```

---

## Table Count Summary

| Category | Tables | Notes |
|----------|--------|-------|
| Graph Layer | 2 | graph_node, graph_edge |
| Workspace & Users | 3 | workspace, user, workspace_member |
| Teams & Projects | 2 | team, project |
| Issues | 1 | issue |
| Sprints | 1 | sprint |
| Comments & Attachments | 2 | comment, attachment |
| Portfolio & Goals | 2 | portfolio, goal |
| Views | 1 | saved_view |
| Activity & Time | 2 | activity, time_entry |
| Integrations | 3 | integration, webhook, notification |
| **Total** | **~19** | Plus graph triggers for sync |

---

## Key Design Decisions

1. **Generic graph layer in PostgreSQL** -- the `graph_node` / `graph_edge` tables implement a property graph without requiring Neo4j or another external database. This keeps the deployment simple (single PostgreSQL instance) while providing graph traversal capabilities. For very large graphs (millions of edges), migrating to a dedicated graph DB is possible by exporting these tables.

2. **Graph nodes share IDs with relational entities** -- `graph_node.id` is the same UUID as `issue.id`, `project.id`, `user.id`, etc. This makes the graph a view over the relational data, not a separate copy. JOINs between graph and relational tables are natural.

3. **Bidirectional edge convention** -- for blocking relationships, both `blocks` (A blocks B) and `is_blocked_by` (B is blocked by A) edges are stored. This doubles edge count but makes traversal queries simpler (always follow outgoing edges regardless of direction).

4. **Properties on both nodes and edges** -- graph_node.properties caches key attributes from the relational table (title, status, priority) for graph queries that do not need to JOIN back to the relational table. graph_edge.properties stores relationship metadata (weight, confidence for AI-discovered relationships, timestamps).

5. **Trigger-based synchronisation** -- PostgreSQL triggers keep the graph layer in sync with relational writes. This is simpler than application-level dual-writes and guarantees transactional consistency. The trade-off is write overhead (each issue INSERT/UPDATE triggers graph sync).

6. **Skill nodes as first-class graph entities** -- skills (e.g., "python", "react", "devops") are graph nodes connected to users via `has_skill` edges and to issues via `requires_skill` edges. This enables the AI-powered skill-based task routing described in the project requirements without a separate skills table.

7. **Dependency queries via graph, not issue_dependency table** -- unlike Models 1-3 which use an `issue_dependency` junction table, this model stores all dependencies as graph edges. This means dependency queries use the same traversal engine as all other relationship queries, and cross-entity dependencies (issue depends on a milestone, project depends on another project) use the same pattern.

8. **Cycle prevention in traversal** -- all recursive graph queries include path tracking (`ARRAY` accumulation) and depth limits to prevent infinite loops from circular dependencies. The application layer should also validate against cycles when creating new blocking edges.

9. **AI-discovered relationship edges** -- the graph can store relationships discovered by AI (e.g., "these two issues are likely related based on description similarity") with a `confidence` property. These edges can be surfaced as suggestions without being treated as hard dependencies.

10. **Hybrid approach to keep operational queries fast** -- issue list, board view, and sprint planning queries use the relational tables directly (indexed, fast). Graph queries are used for relationship-heavy features (dependency chains, impact analysis, routing) where the graph excels. This avoids the performance penalty of running all queries through the graph layer.
