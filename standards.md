# Standards & API Reference

> Project: Project Management Tool · Generated: 2026-05-03

## Industry Standards & Specifications

### ISO Standards

- **ISO 21500:2021 — Guidance on Project Management** — International standard providing high-level guidance on project management concepts and processes; harmonised with PMI PMBOK; used as the framework reference for enterprise project management tool requirements covering ten subject groups (integration, stakeholders, scope, resources, time, cost, risk, quality, procurement, communication). URL: https://www.iso.org/standard/75704.html

- **ISO 21502:2020 — Guidance on Portfolio Management** — Companion to ISO 21500; defines portfolio management principles relevant to project management tools offering portfolio views and resource planning across multiple projects. URL: https://www.iso.org/standard/74291.html

- **ISO 21504:2015 — Guidance on Programme Management** — Defines programme management concepts; relevant to project management tools offering multi-project programme tracking and benefit realisation features. URL: https://www.iso.org/standard/67087.html

- **ISO/IEC 27001:2022** — Information security management; governs data residency, access control, and audit logging requirements for project management tools handling confidential project data (roadmaps, financial projections, competitive intelligence). URL: https://www.iso.org/standard/82875.html

### W3C & IETF Standards

- **RFC 5545 — iCalendar** — IETF standard for calendar data exchange; defines VCALENDAR, VEVENT, VTODO, and VJOURNAL components; used by project management tools for task/milestone export, due date sync with Google Calendar and Outlook, and Gantt schedule interoperability. URL: https://datatracker.ietf.org/doc/html/rfc5545

- **RFC 4791 — CalDAV** — IETF standard extending WebDAV for calendar data; used by project management tools for bi-directional calendar sync of milestones, sprint events, and deadlines with calendar servers. URL: https://datatracker.ietf.org/doc/html/rfc4791

- **RFC 6749 — OAuth 2.0** — Authorization framework used by all major project management platforms (Jira, Linear, Asana, Notion) for third-party app authorization, bot integrations, and CI/CD pipeline connections. URL: https://datatracker.ietf.org/doc/html/rfc6749

- **RFC 7519 — JSON Web Token (JWT)** — Used in project management API authentication (Atlassian Connect, Linear API tokens, Asana personal access tokens). URL: https://datatracker.ietf.org/doc/html/rfc7519

- **RFC 7807 — Problem Details for HTTP APIs** — Standard JSON error response format used by modern project management REST APIs for structured error reporting. URL: https://datatracker.ietf.org/doc/html/rfc7807

### Data Model & API Specifications

- **OpenAPI 3.1** — Atlassian (Jira), Asana, and OpenProject use OpenAPI 3.1 to describe their REST management APIs; enables SDK code generation, Postman collection creation, and automated API testing. URL: https://spec.openapis.org/oas/latest.html

- **GraphQL** — Linear uses GraphQL as its primary API; Plane offers GraphQL alongside REST; provides flexible querying of issue hierarchies, sprint cycles, and team relationships without over-fetching. URL: https://graphql.org/

- **Atlassian Document Format (ADF)** — Atlassian's structured JSON document format used in Jira v3 API for issue descriptions, comments, and rich text fields; replaces wiki markup in modern Jira integrations. URL: https://developer.atlassian.com/cloud/jira/platform/apis/document/structure/

- **WebHooks / CloudEvents** — CloudEvents (CNCF specification) is increasingly used for project management tool event delivery; Jira, Linear, Asana, and Plane all emit webhook events for issue creation, status changes, and assignment updates. URL: https://cloudevents.io/

### Security & Authentication Standards

- **PMI PMBOK 7th Edition (2021)** — PMI's Project Management Body of Knowledge; defines twelve principles and eight performance domains; not a technical standard but the dominant reference framework for feature design in project management tools (work breakdown structure, earned value, risk registers, stakeholder management). URL: https://www.pmi.org/pmbok-guide-standards/foundational/pmbok

- **PRINCE2 7 (2023)** — UK-originated project management methodology; updated in 2023 with agile integration; used in UK government and European enterprise projects; project management tools in these markets require PRINCE2-aligned reporting templates and stage-gate workflows. URL: https://www.axelos.com/certifications/propath/prince2-project-management

- **GDPR Article 32 — Security of Processing** — Project management tools storing project plans, personnel data, and client deliverables must implement appropriate access controls, encryption, and retention policies; data residency choices (EU hosting) are a procurement requirement for European customers. URL: https://gdpr-info.eu/art-32-gdpr/

- **SOC 2 Type II** — De facto enterprise compliance certification required by large enterprise buyers for procurement of project management SaaS tools; covers Security, Availability, Confidentiality, Integrity, and Privacy. URL: https://www.aicpa-cima.com/topic/audit-assurance/audit-and-assurance-greater-than-soc-2

- **SCIM 2.0 (RFC 7643/7644)** — System for Cross-domain Identity Management; used for automated user provisioning and deprovisioning in enterprise project management tool deployments with identity providers (Okta, Azure AD, Google Workspace). URL: https://datatracker.ietf.org/doc/html/rfc7643

- **SAML 2.0** — Security Assertion Markup Language; required for SSO integration with enterprise identity providers in Jira, Asana, Notion, and Linear Enterprise tier plans. URL: https://docs.oasis-open.org/security/saml/v2.0/

- **OWASP API Security Top 10 (2023)** — Governs security of project management REST/GraphQL APIs; API1 (Broken Object Level Authorization) is critical for ensuring users can only access projects and tasks they are authorised to view. URL: https://owasp.org/API-Security/

### MCP Server Specifications

Project management tools have the richest MCP ecosystem of any software category as of 2026:

- **Atlassian MCP Server (Official Remote)** — Atlassian's official remote MCP server for Jira and Confluence; the most adopted Atlassian MCP implementation (sooperset/mcp-atlassian, 5,000+ GitHub stars); enables AI agents to create, update, search, and transition Jira issues. URL: https://developer.atlassian.com/

- **Notion MCP Server (Official)** — makenotion/notion-mcp-server v2.2.1 (Notion API 2026-03-11); uses data sources as the primary abstraction for databases; high adoption (4,257+ GitHub stars). URL: https://github.com/makenotion/notion-mcp-server

- **Asana MCP Server (Official v2, February 2026)** — Asana released v2 of their official MCP server in February 2026 using Streamable HTTP; v1 deprecated as of May 11, 2026; enables AI agents to manage projects, tasks, and team workflows. URL: https://developers.asana.com/docs/using-asanas-mcp-server

- **Linear MCP Server (Official)** — Linear added official MCP support (Linear Agent) enabling AI agents to manage issues, cycles (sprints), and project states in Linear workspaces. URL: https://linear.app/

- **Plane MCP Server (Native)** — Plane includes a native MCP server plus open API, webhooks, and OAuth apps; enables AI agents to manage issues, sprints, and documentation within self-hosted or cloud Plane instances. URL: https://plane.so/

---

## Similar Products — Developer Documentation & APIs

### Jira Cloud (Atlassian)

- **Description:** Dominant enterprise project management and issue tracking platform; highly configurable workflow engine; Jira Software (agile), Jira Service Management (ITSM), and Jira Work Management (business teams); deep integration ecosystem with 3,000+ marketplace apps.
- **API Documentation:** https://developer.atlassian.com/cloud/jira/platform/rest/v3/intro/
- **Jira Software Cloud API:** https://developer.atlassian.com/cloud/jira/software/rest/
- **Jira Service Management API:** https://developer.atlassian.com/cloud/jira/service-desk/rest/
- **SDKs/Libraries:** Atlassian Python API (jira); Forge (serverless Atlassian app framework); Atlassian Connect (web app framework); atlassian-python-api
- **Developer Guide:** https://developer.atlassian.com/cloud/jira/platform/
- **Standards:** REST/JSON (OpenAPI v3), Atlassian Document Format (ADF) for rich text, OAuth 2.0 (3LO), API tokens
- **Authentication:** OAuth 2.0 (3-legged for user context); API token + Basic Auth for server-to-server; Forge JWT for apps

### Linear

- **Description:** Speed-first, developer-focused issue tracker with a native GraphQL API; highly responsive UI; cycles (sprints), projects, initiatives; strong GitHub/GitLab integration; emerging standard for software product teams; official MCP server with Linear Agent.
- **API Documentation:** https://developers.linear.app/docs/graphql/working-with-the-graphql-api
- **GraphQL API Explorer:** https://studio.apollographql.com/public/Linear-API/
- **SDKs/Libraries:** @linear/sdk (official TypeScript/JavaScript SDK); linear-py (Python); linear-go (Go)
- **Developer Guide:** https://developers.linear.app/
- **Standards:** GraphQL, OpenAPI (partial REST), OAuth 2.0, Webhooks
- **Authentication:** OAuth 2.0 (authorization code flow); Personal API keys; Service account tokens

### Asana

- **Description:** Versatile all-rounder project management platform with timeline, board, list, and calendar views; strong in marketing, operations, and cross-functional team workflows; REST API v1 (legacy) and v2 (current); official MCP server v2 (February 2026).
- **API Documentation:** https://developers.asana.com/reference/rest-api-reference
- **SDKs/Libraries:** asana (official Python SDK); asana (official JavaScript SDK); asana-java; asana-ruby
- **Developer Guide:** https://developers.asana.com/
- **Standards:** REST/JSON (OpenAPI 3.1), OAuth 2.0, Personal Access Tokens, Webhooks
- **Authentication:** OAuth 2.0; Personal Access Tokens (PAT); Service accounts (Enterprise)

### Notion

- **Description:** All-in-one workspace combining wikis, docs, databases, and project tracking; highly flexible block-based data model; Notion API for databases, pages, and blocks; official MCP server (makenotion/notion-mcp-server) with AI integrations.
- **API Documentation:** https://developers.notion.com/reference/intro
- **SDKs/Libraries:** @notionhq/client (official JavaScript SDK); notion-client (Python); notion-sdk-go
- **Developer Guide:** https://developers.notion.com/
- **Standards:** REST/JSON (OpenAPI 3.1), OAuth 2.0, Webhooks (beta)
- **Authentication:** Internal integration tokens; OAuth 2.0 for public integrations; Bearer token

### Plane (Open Source)

- **Description:** Open-source (AGPL-3.0) Jira/Linear/Asana alternative with 500K+ Docker pulls and 31K+ GitHub stars; self-hostable; AI-native with native MCP server, open API, webhooks, and OAuth apps; imports from Jira, Linear, Asana, ClickUp, Monday; cycles, modules, pages, and analytics.
- **API Documentation:** https://developers.plane.so/
- **SDKs/Libraries:** REST API; GraphQL API; official MCP server; Python SDK (community)
- **Developer Guide:** https://developers.plane.so/
- **Standards:** REST/JSON, GraphQL, OpenAPI, Webhooks, OAuth 2.0
- **Authentication:** API token; OAuth 2.0 for external integrations

### OpenProject (Open Source)

- **Description:** Open-source (GPL v3) project management platform with strong Gantt chart, Agile board, and reporting capabilities; self-hostable; favoured in EU public sector for data sovereignty; comprehensive REST API with OpenAPI 3.1 spec.
- **API Documentation:** https://www.openproject.org/docs/api/
- **SDKs/Libraries:** openproject-api (Ruby gem); Python community SDK; REST API (OpenAPI 3.1 spec available)
- **Developer Guide:** https://www.openproject.org/docs/api/introduction/
- **Standards:** REST/JSON (OpenAPI 3.1), iCalendar (RFC 5545) for work package sync, OAuth 2.0, SAML 2.0, LDAP
- **Authentication:** API key (Basic Auth); OAuth 2.0 for external apps; SAML 2.0 for enterprise SSO

### ClickUp

- **Description:** All-in-one project management platform with highly flexible hierarchy (Workspace → Space → Folder → List → Task); strong automation engine; REST API v2 with comprehensive coverage; widely used by agencies and tech teams.
- **API Documentation:** https://clickup.com/api
- **SDKs/Libraries:** clickup-python; clickup-js; REST API (v2 current, v3 in beta)
- **Developer Guide:** https://clickup.com/api
- **Standards:** REST/JSON, OpenAPI, OAuth 2.0, Webhooks
- **Authentication:** Personal API token; OAuth 2.0 for app integrations

### Monday.com

- **Description:** Work OS platform with a board-centric data model; strong in non-technical teams; highly visual with colour-coded status columns; GraphQL API for full platform access; official MCP server.
- **API Documentation:** https://developer.monday.com/api-reference/docs
- **SDKs/Libraries:** monday-sdk-js (official JavaScript); monday-py (Python); monday-client (Ruby)
- **Developer Guide:** https://developer.monday.com/
- **Standards:** GraphQL, OAuth 2.0, Webhooks
- **Authentication:** API token; OAuth 2.0 for public apps

---

## Notes

- **MCP as the 2026 project management integration standard**: Project management tools have the densest MCP server ecosystem of any software category; Jira, Notion, Asana (v2), Linear, and Plane all have official MCP servers, enabling AI agents to manage tasks, update statuses, and query project state through natural language interactions.

- **Streamable HTTP replacing SSE for MCP**: As of early 2026, the MCP ecosystem is standardising on Streamable HTTP transport; Asana deprecated its SSE-based MCP v1 on May 11, 2026 in favour of the Streamable HTTP v2.

- **GraphQL adoption growing**: Linear's GraphQL-first approach has driven adoption among developer teams; Plane and Monday.com also offer GraphQL; this contrasts with Jira and Asana's REST-first approach.

- **Open-source landscape**: Plane (AGPL-3.0, 31K+ GitHub stars) is the current leading open-source alternative to Jira/Linear; OpenProject (GPL v3) remains the reference for EU public sector Gantt-based project management; Taiga.io and Redmine are legacy open-source options.

- **PMI PMBOK 7 shift (2021)**: The 7th edition moved from process-group/knowledge-area prescriptiveness to principles-based guidance; project management tools are adapting by offering more flexible frameworks rather than rigid PMBOK process templates.

- **iCalendar/CalDAV for deadline sync**: RFC 5545 and RFC 4791 remain the standard interchange formats for exporting project milestones and task due dates to calendar applications; all major project management tools support iCalendar export as a baseline feature.
