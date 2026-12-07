# 🧩 TENEX

> **TENEX** — A production-grade, **schema-based multi-tenant SaaS Project Management Platform** that gives every organization its own isolated, secure workspace — managing projects, tasks, teams, milestones, file attachments, and analytics under a unified role-based system.

---

## 🧭 What Is TENEX?

TENEX is a **full-stack SaaS platform** where multiple independent organizations (tenants) share the same application and database server — yet every tenant's data is completely isolated in its own **PostgreSQL schema**. No tenant can ever see or touch another tenant's projects, tasks, or users.

At its core, TENEX gives each organization:

- **A private project workspace** — create and manage multiple projects with statuses, milestones, and detailed analytics.
- **A full task lifecycle engine** — create tasks with priorities, due dates, estimated time, checklists, comments, and file attachments.
- **Granular team management** — assign users to projects and tasks by explicit assignment records, not just by role.
- **A complete audit trail** — every meaningful action (creating a project, uploading a file, changing a task status) is logged in an activity log.
- **Secure file storage** — file uploads go to MinIO (S3-compatible object storage), with tenant-prefixed paths and time-limited presigned download URLs.
- **5 distinct user roles** — from Super Admin (platform-wide) to Client (read-only view) — each with dedicated dashboards and enforced permissions at both the API and database level.

It is **not a simple CRUD application**. TENEX implements a sophisticated multi-tenancy engine with two separate Hibernate persistence units, a dynamic schema provisioning system, JWT-based stateless authentication, and a layered security model with service-level authorization checks beyond Spring `@PreAuthorize`.

---

## 🔭 The Problem It Solves

Organizations running project-based work — agencies, consultancies, product teams — need a workspace that is:

1. **Isolated from other clients**: A tenant's project data must never be visible to another organization.
2. **Role-appropriate**: A client stakeholder should only see project status. A team member should only edit assigned tasks. A project manager should coordinate across their assigned projects.
3. **Audit-ready**: Every action should be logged for accountability.
4. **Scalable**: New tenants should be provisioned instantly with their own full schema — no manual database migrations, no shared table pollution.

TENEX solves all of this through a schema-per-tenant PostgreSQL strategy, dynamic DDL provisioning on tenant creation, and a layered RBAC engine.

---

## 🏗️ High-Level Architecture

```
React + Vite Frontend (Browser)
        │
        │  HTTP REST (JWT Bearer Token + X-TenantID Header)
        ▼
┌──────────────────────────────────────────────────────────┐
│                Spring Boot 3 Backend (Port 8080)          │
│                                                           │
│  ┌─────────────────────────────────────────────────┐    │
│  │  TenantFilter (Highest Precedence Filter)        │    │
│  │  → Reads X-TenantID from request header          │    │
│  │  → Sets TenantContext (ThreadLocal) per request  │    │
│  └─────────────────────────────────────────────────┘    │
│                        │                                  │
│  ┌─────────────────────────────────────────────────┐    │
│  │  Spring Security (JWT Auth Filter)               │    │
│  │  → Validates Bearer token                        │    │
│  │  → Populates SecurityContextHolder               │    │
│  └─────────────────────────────────────────────────┘    │
│                        │                                  │
│  ┌─────────────────────────────────────────────────┐    │
│  │  REST Controllers                                │    │
│  │  ├── AuthController   (signup, signin, users)    │    │
│  │  ├── TenantController (schema info, admin)       │    │
│  │  └── tenant/                                     │    │
│  │      ├── ProjectController                       │    │
│  │      ├── TaskController                          │    │
│  │      ├── CommentController                       │    │
│  │      ├── AttachmentController                    │    │
│  │      ├── ActivityLogController                   │    │
│  │      ├── ProjectMilestoneController              │    │
│  │      ├── TaskChecklistController                 │    │
│  │      ├── TaskStatusHistoryController             │    │
│  │      ├── UserProjectAssignmentController         │    │
│  │      └── UserTaskAssignmentController            │    │
│  └─────────────────────────────────────────────────┘    │
│                        │                                  │
│  ┌───────────────┐  ┌────────────────────────────────┐  │
│  │  Master EMF   │  │  Tenant EMF                     │  │
│  │  (public      │  │  (tenant schema, resolved from  │  │
│  │   schema)     │  │   TenantContext per connection) │  │
│  └───────┬───────┘  └────────────┬───────────────────┘  │
└──────────┼──────────────────────┼────────────────────────┘
           │                      │
           ▼                      ▼
┌────────────────────┐   ┌─────────────────────────────┐
│   PostgreSQL DB    │   │        MinIO Object Store     │
│  public schema:    │   │  Bucket: tenex-attachments    │
│  ├── users         │   │  Path: {tenantId}/tasks/{id}/ │
│  ├── roles         │   │                               │
│  └── user_tenant   │   └─────────────────────────────┘
│      _mappings     │
│                    │
│  {tenantId} schema:│
│  ├── projects      │
│  ├── tasks         │
│  ├── comments      │
│  ├── attachments   │
│  ├── activity_logs │
│  ├── milestones    │
│  └── ...           │
└────────────────────┘
```

---

## ⚙️ Core System Components — Deep Dive

### Multi-Tenancy Engine

This is the most critical and novel part of TENEX. It implements **PostgreSQL schema-based multi-tenancy** using Hibernate's `SCHEMA` multi-tenancy mode with two separate JPA persistence units.

#### The Dual EntityManager Pattern

The backend maintains two entirely separate `LocalContainerEntityManagerFactoryBean` instances:

| EMF | Scans Package | Target Schema | DDL Mode |
|---|---|---|---|
| **Master** (`entityManagerFactory`) | `com.tenex.entity.master` | Always `public` | `update` |
| **Tenant** (`tenantEntityManagerFactory`) | `com.tenex.entity.tenant` | Resolved dynamically | `none` (tables created by code) |

The **master EMF** uses `MasterSchemaNamingStrategy` which forces all entity tables to be prefixed with `public.`, ensuring login data never accidentally goes into a tenant schema.

The **tenant EMF** uses `SchemaMultiTenantConnectionProvider` — every time Hibernate needs a connection for tenant data, it calls:
```sql
SET search_path TO {tenantId}, public;
```
This switches the active schema for that connection so all queries automatically hit the correct tenant namespace.

#### Per-Request Tenant Resolution

```
Request arrives → TenantFilter reads X-TenantID header
                → TenantContext.setCurrentTenant(tenantId)  [ThreadLocal]
                       │
                       ▼
Hibernate needs connection → TenantIdentifierResolver.resolveCurrentTenantIdentifier()
                          → TenantContext.getCurrentTenant()
                          → returns tenantId to Hibernate
                                 │
                                 ▼
SchemaMultiTenantConnectionProvider.getConnection(tenantId)
  → conn.createStatement().execute("SET search_path TO " + tenantId + ", public")
  → conn.setSchema(tenantId)
  → returns connection (now scoped to tenant schema)
                                 │
                                 ▼
All JPA queries run in the tenant's isolated schema
                                 │
                                 ▼
Request ends → TenantContext.clear()  [ThreadLocal cleaned up]
```

#### Dynamic Schema Provisioning

When a new tenant is registered, `TenantServiceImpl.createTenant()`:
1. Executes `CREATE SCHEMA IF NOT EXISTS {tenantId}` via JDBC.
2. Forces a commit to ensure schema existence before DDL.
3. Runs `initializeTenantTables()` in a **new transaction** (`REQUIRES_NEW`) to create all tenant tables via raw JDBC statements — `projects`, `tasks`, `comments`, `attachments`, `activity_logs`, `task_checklists`, `task_status_history`, `user_project_assignments`, `user_task_assignments`, `project_milestones`.

No Flyway, no Liquibase, no shared tables — just a clean schema created on-demand.

---

### Authentication & JWT Flow

TENEX uses stateless JWT authentication combined with the tenant context system.

**Sign-In Flow:**
```
POST /api/auth/signin
Body: { username, password, tenantId }
                │
                ▼
TenantContext.setCurrentTenant(tenantId)
                │
                ▼
UserTenantMappingRepository.findByTenantIdAndUsername()
→ Validates user exists in this tenant
                │
                ▼
AuthenticationManager.authenticate()
→ Spring Security validates password hash
                │
                ▼
JwtUtils.generateJwtToken()
→ Returns signed JWT (valid 24h by default)
                │
                ▼
Response: { token, userId, username, email, tenantId, roles }
```

**Every subsequent request:**
- Frontend sends `Authorization: Bearer {token}` + `X-TenantID: {tenantId}` headers.
- The Axios interceptor in `api.js` injects these automatically from `localStorage`.
- `TenantFilter` sets the tenant context before any business logic runs.
- Spring Security's JWT filter validates the token and populates `SecurityContextHolder`.

---

### Role-Based Access Control (RBAC)

TENEX implements a two-layer RBAC system:

#### Layer 1: Spring Security Annotations
Controller methods use `@PreAuthorize` for coarse-grained role guards:
```java
@PreAuthorize("hasAnyRole('TENANT_ADMIN', 'PROJECT_MANAGER')")
@GetMapping("/users")
```

#### Layer 2: Service-Level Authorization
For fine-grained access (e.g., "can this user view *this specific* project?"), dedicated Authorization Services check role **and** database assignment records:

```java
// ProjectAuthorizationService.canViewProject(projectId)
// TENANT_ADMIN → always yes
// Others → check user_project_assignments table for this user + project combo
```

This means a **Project Manager** with access to Project A cannot view Project B's tasks unless explicitly assigned to it — even if they share the same role.

#### The 5 Roles

| Role | Scope | Key Capabilities |
|---|---|---|
| `ROLE_SUPER_ADMIN` | Platform-wide | View all tenant schemas, global system management |
| `ROLE_TENANT_ADMIN` | Full tenant | All CRUD, user management, project creation/deletion, analytics |
| `ROLE_PROJECT_MANAGER` | Assigned projects | Create/edit projects & tasks, assign users, view analytics |
| `ROLE_TEAM_MEMBER` | Assigned tasks | View assigned projects, update task status, edit tasks |
| `ROLE_CLIENT` | View only | View project status and tasks (read-only) |

---

### File Storage — MinIO Integration

All file attachments are stored in **MinIO** (a self-hosted, S3-compatible object store).

**Upload Path Structure:**
```
Bucket: tenex-attachments
└── {tenantId}/
    ├── tasks/
    │   └── {taskId}/
    │       └── {UUID}.{ext}      ← uploaded file
    └── comments/
        └── {commentId}/
            └── {UUID}.{ext}
```

The tenant prefix in every object path provides a **second layer of isolation** beyond the database schema — even if a bug exposed raw MinIO keys, a tenant could only access objects under their own prefix.

**Download via Presigned URLs:**
Files are never streamed directly through the Spring Boot server. Instead:
1. The server validates the attachment belongs to the requesting tenant (checks that `fileUrl` starts with `tenantId/`).
2. MinIO generates a **time-limited presigned URL** (default: 15 minutes).
3. The client downloads directly from MinIO using that URL.

This keeps the backend stateless and offloads bandwidth to the object store.

---

### Activity Logging & Audit Trail

Every significant platform operation triggers `ActivityLogUtil.logActivity()`, which records:
- **Who** (authenticated user ID)
- **What** (action from the `ActivityAction` enum)
- **Which entity** (entity type + entity ID)
- **When** (auto-timestamped)

The full list of tracked actions:

| Category | Actions |
|---|---|
| Projects | `CREATE_PROJECT`, `UPDATE_PROJECT`, `DELETE_PROJECT`, `UPDATE_PROJECT_STATUS` |
| Tasks | `CREATE_TASK`, `UPDATE_TASK`, `DELETE_TASK`, `ASSIGN_TASK`, `UNASSIGN_TASK` |
| Comments | `CREATE_COMMENT`, `UPDATE_COMMENT`, `DELETE_COMMENT` |
| Assignments | `ASSIGN_USER`, `UNASSIGN_USER`, `UPDATE_USER_ROLE` |
| Checklists | `CREATE_TASK_CHECKLIST`, `UPDATE_TASK_CHECKLIST`, `DELETE_TASK_CHECKLIST` |
| Task Status | `CREATE_TASK_STATUS_HISTORY`, `DELETE_TASK_STATUS_HISTORY` |
| Attachments | `UPLOAD_ATTACHMENT`, `DELETE_ATTACHMENT` |
| Milestones | `CREATE_MILESTONE`, `UPDATE_MILESTONE`, `DELETE_MILESTONE`, `COMPLETE_MILESTONE` |

Logs are scoped to the tenant schema — every tenant sees only their own audit history.

---

## 🗃️ Data Models & Schema Design

### Global `public` Schema

```
┌─────────────────────────────────────────────────────────────┐
│                      public schema                           │
│                                                              │
│  users                    roles                             │
│  ├── id (PK)              ├── id (PK)                       │
│  ├── username             └── name (ROLE_*)                 │
│  ├── email                                                   │
│  ├── password (BCrypt)    user_roles (join table)           │
│  └── is_super_admin       ├── user_id (FK → users)         │
│                           └── role_id (FK → roles)          │
│                                                              │
│  user_tenant_mappings                                        │
│  ├── id (PK)                                                 │
│  ├── tenant_id    ← the schema name for this tenant         │
│  ├── username     ← may differ from global username         │
│  ├── email                                                   │
│  ├── user_id (FK → users)                                   │
│  └── is_tenant_admin                                         │
└─────────────────────────────────────────────────────────────┘
```

A single **global user** (identified by email in `public.users`) can belong to **multiple tenants**. Each membership is tracked by a separate `user_tenant_mappings` row, which is why username uniqueness is enforced per-tenant, not globally.

### Tenant Schema (e.g., `acme_corp.*`)

```
projects ──────────────────── tasks ──────────────── comments
├── id (PK, SERIAL)           ├── id (PK, SERIAL)    ├── id (PK)
├── tenant_id                 ├── project_id (FK)     ├── task_id (FK)
├── name                      ├── title               ├── user_id
├── description               ├── description         ├── content
├── start_date                ├── status              ├── created_at
├── end_date                  ├── priority            └── updated_at
├── status                    ├── assigned_to
├── created_at                ├── created_by
└── updated_at                ├── estimated_time
                              ├── due_date
                              ├── created_at
                              └── updated_at

user_project_assignments      user_task_assignments
├── user_id   ─╮             ├── user_id   ─╮
├── project_id ─╯ (PK)      ├── task_id   ─╯ (PK)
├── role_in_project          └── assigned_at
└── assigned_at

project_milestones            task_checklists
├── id (PK)                   ├── id (PK)
├── project_id (FK)           ├── task_id (FK)
├── title                     ├── item
├── description               └── completed (BOOLEAN)
├── due_date
└── completed (BOOLEAN)

task_status_history           attachments
├── id (PK)                   ├── id (PK)
├── task_id (FK)              ├── task_id (nullable FK)
├── old_status                ├── comment_id (nullable FK)
├── new_status                ├── file_name
├── changed_by                ├── file_type
└── changed_at                ├── file_url  ← MinIO object key
                              ├── uploaded_by
                              ├── file_size
                              └── uploaded_at

activity_logs
├── id (PK)
├── user_id
├── action
├── entity_type
├── entity_id
└── timestamp
```

---

## 🔄 Core User Flows — Step by Step

### A. Registering a New Tenant Organization

```
1.  POST /api/auth/register-tenant
    Body: { tenantId, companyName, adminUsername, adminEmail, adminPassword }

2.  Backend checks tenantId is not already taken
    → Queries information_schema.schemata for existing schema with that name

3.  TenantServiceImpl.createTenant(tenantId, companyName)
    → JDBC: CREATE SCHEMA IF NOT EXISTS {tenantId}
    → JDBC: COMMIT  (force schema to exist before DDL)
    → Runs initializeTenantTables() in a new transaction:
       Creates: projects, tasks, comments, user_project_assignments,
                attachments, activity_logs, task_status_history,
                task_checklists, user_task_assignments, project_milestones

4.  Creates/finds global User in public.users

5.  Creates UserTenantMapping row linking the admin to this tenant schema
    → is_tenant_admin = true

6.  Returns 200 OK: "Tenant registered successfully with admin user!"
```

### B. Signing In to a Tenant Workspace

```
1.  POST /api/auth/signin
    Body: { username, password, tenantId }

2.  TenantFilter: reads X-TenantID header (or tenantId param for /api/auth/ endpoints)
    → TenantContext.setCurrentTenant(tenantId)

3.  Verifies user mapping exists in public.user_tenant_mappings
    for this (tenantId, username) combination

4.  Spring AuthenticationManager authenticates credentials

5.  JWT signed and returned with: token, userId, username, email, tenantId, roles[]

6.  Frontend stores: auth_token, tenant_id, user_data in localStorage

7.  Based on role in JWT, React routes user to their role-specific dashboard:
    SUPER_ADMIN    → /super-admin/dashboard
    TENANT_ADMIN   → /tenant-admin/dashboard
    PROJECT_MANAGER → /project-manager/dashboard
    TEAM_MEMBER    → /team-member/dashboard
    CLIENT         → /client/dashboard
```

### C. Creating a Project & Assigning Team Members

```
1.  Tenant Admin clicks "New Project" on their dashboard

2.  POST /api/projects
    Headers: Authorization: Bearer {jwt}, X-TenantID: {tenantId}
    Body: { name, description, startDate, endDate, status }

3.  TenantFilter sets tenant context → Hibernate uses tenant schema
    ProjectAuthorizationService.canCreateProject()
    → Confirms role is ROLE_TENANT_ADMIN or ROLE_PROJECT_MANAGER
    ProjectService.createProject() → saves to {tenantId}.projects
    ActivityLogUtil.logActivity(CREATE_PROJECT, "Project", projectId)

4.  POST /api/user-project-assignments
    Body: { userId, projectId, roleInProject }
    → Creates row in {tenantId}.user_project_assignments
    → Grants the user access to view/manage this specific project
    → Activity logged: ASSIGN_USER
```

### D. Task Workflow (Create → Assign → Status Updates → Completion)

```
1.  POST /api/tasks
    Body: { projectId, title, description, priority, estimatedTime, dueDate }
    → TaskAuthorizationService.canCreateTask() (Admin or PM only)
    → Saved to {tenantId}.tasks
    → Task status history entry created automatically (initial status)

2.  POST /api/user-task-assignments
    Body: { userId, taskId }
    → Creates assignment record so team member can view & edit the task
    → Activity: ASSIGN_TASK

3.  Team Member adds checklist items:
    POST /api/task-checklists  → { taskId, item }
    PATCH /api/task-checklists/{id} → { completed: true }

4.  Team Member adds a comment:
    POST /api/comments  → { taskId, content }
    → Comment saved + activity logged

5.  Team Member uploads a file:
    POST /api/attachments  → multipart/form-data (file, taskId)
    → AttachmentService.uploadAttachment()
    → Generates object key: {tenantId}/tasks/{taskId}/{UUID}.{ext}
    → Uploaded to MinIO bucket
    → Metadata saved to {tenantId}.attachments

6.  Team Member or PM updates task status:
    PATCH /api/tasks/{id}/status  → { status: "IN_PROGRESS" }
    → Old status → new status recorded in task_status_history
    → Activity: CREATE_TASK_STATUS_HISTORY
```

### E. Downloading an Attachment

```
1.  GET /api/attachments/{id}/download

2.  AttachmentService.getAttachmentWithDownloadUrl(attachmentId)

3.  Fetches attachment metadata from DB
    → Validates fileUrl starts with "{currentTenant}/"
       (tenant boundary check — prevents cross-tenant file access)

4.  MinIO.getPresignedObjectUrl()
    → Method: GET
    → Object: {tenantId}/tasks/{taskId}/{filename}
    → Expiry: 15 minutes (configurable)

5.  Returns presigned URL to client
    → Client browser downloads directly from MinIO
    → No file bytes flow through Spring Boot server
```

---

## 👥 Role Permissions Matrix

| Permission | Super Admin | Tenant Admin | Project Manager | Team Member | Client |
|---|:---:|:---:|:---:|:---:|:---:|
| View All Tenants | ✅ | ❌ | ❌ | ❌ | ❌ |
| Create/Delete Projects | ✅ | ✅ | ✅ | ❌ | ❌ |
| Create/Edit Tasks | ✅ | ✅ | ✅ | ❌ | ❌ |
| Update Task Status | ✅ | ✅ | ✅ | ✅ | ❌ |
| View Assigned Projects | ✅ | ✅ | ✅ | ✅ | ✅ |
| View Assigned Tasks | ✅ | ✅ | ✅ | ✅ | ✅ |
| Upload Attachments | ✅ | ✅ | ✅ | ✅ | ❌ |
| Add Comments | ✅ | ✅ | ✅ | ✅ | ❌ |
| Manage Users | ✅ | ✅ | 👁 view only | ❌ | ❌ |
| View Activity Logs | ✅ | ✅ | ❌ | ❌ | ❌ |
| View Analytics | ✅ | ✅ | ✅ | ❌ | ❌ |

---

## 🖥️ Frontend Architecture

The frontend is a **React 18 + Vite** single-page application with role-based routing, Chart.js analytics, and a centralized Axios API client.

### Routing — Role-Based Dashboards

All routes are defined in `routes.js` and render entirely different page components per role:

```
/signin                              → SignIn (all)
/signup                              → SignUp (all)

/super-admin/dashboard               → SuperAdminDashboard

/tenant-admin/dashboard              → TenantAdminDashboard
/tenant-admin/create-project         → CreateProject
/tenant-admin/project/:projectId     → ProjectDashboard (admin view)

/project-manager/dashboard           → ProjectManagerDashboard
/project-manager/project/:projectId  → ProjectManagerProjectDashboard
/project-manager/task/:taskId        → TaskDashboard

/team-member/dashboard               → TeamMemberDashboard  ⚠ WIP
/client/dashboard                    → ClientDashboard       ⚠ WIP
```

### Axios API Client — `api.js`

A centralized Axios instance handles all tenant-aware API calls:

```javascript
// Request Interceptor (runs before every API call)
→ Reads auth_token from localStorage → adds Authorization: Bearer {token}
→ Reads tenant_id from localStorage  → adds X-TenantID: {tenantId}

// Response Interceptor (runs after every API response)
→ On 401 Unauthorized → clears localStorage → redirects to /signin
```

This means **no component ever manually handles auth headers** — it's all transparent.

### Authentication Context — `AuthenticationContext.jsx`

A React Context Provider (`AuthProvider`) wraps the entire app and exposes:
- `user`, `token`, `isAuthenticated` — current session state
- `signIn(credentials)` → calls signin API → stores token + user → routes to role dashboard
- `signOut()` → clears all localStorage → redirects to `/signin`
- **Token validity polling** — every 5 minutes, the app silently verifies the JWT is still valid. If not, it signs the user out automatically.

### Tenant Admin Dashboard — Most Feature-Complete View

The Tenant Admin dashboard is the most integrated frontend view. It fetches and displays:
- **KPI Cards** — total projects (active/completed), total members, total tasks (with todo/in-progress breakdown)
- **Pie Chart** — project status distribution (ACTIVE / COMPLETED / ON_HOLD / CANCELLED) with animated Chart.js rendering
- **Recent Activity Feed** — last 5 activity log entries with human-readable relative timestamps ("5 minutes ago")
- **Member Browser Popup** — searchable, role-filterable modal listing all users in the tenant
- **Task Report Popup** — full task analysis overlay
- **Project Report Popup** — detailed project reporting view
- **Activity Logs Popup** — full audit log with delete capability

---

## 📁 Project Structure

```
TENEX/
├── README.md
└── backend/                          ← Spring Boot backend (Maven)
    ├── pom.xml
    ├── src/main/
    │   ├── resources/
    │   │   └── application.properties
    │   └── java/com/tenex/
    │       ├── TenexApplication.java         ← Entry point, seeds roles on startup
    │       ├── config/
    │       │   ├── multitenancy/
    │       │   │   ├── TenantContext.java             ← ThreadLocal tenant holder
    │       │   │   ├── TenantFilter.java              ← Reads X-TenantID per request
    │       │   │   ├── TenantIdentifierResolver.java  ← Feeds schema name to Hibernate
    │       │   │   ├── SchemaMultiTenantConnectionProvider.java ← SET search_path
    │       │   │   ├── MultiTenantDataSourceConfig.java ← Master EMF config
    │       │   │   ├── TenantEntityManagerConfig.java   ← Tenant EMF config
    │       │   │   ├── MasterSchemaNamingStrategy.java  ← Forces public. prefix
    │       │   │   └── TenantSchemaNamingStrategy.java
    │       │   ├── security/
    │       │   └── minio/
    │       ├── controller/
    │       │   ├── AuthController.java        ← signin, signup, register-tenant, users
    │       │   ├── TenantController.java      ← schema admin (Super Admin only)
    │       │   └── tenant/                    ← All tenant-scoped controllers
    │       │       ├── ProjectController.java
    │       │       ├── TaskController.java
    │       │       ├── CommentController.java
    │       │       ├── AttachmentController.java
    │       │       ├── ActivityLogController.java
    │       │       ├── ProjectMilestoneController.java
    │       │       ├── TaskChecklistController.java
    │       │       ├── TaskStatusHistoryController.java
    │       │       ├── UserProjectAssignmentController.java
    │       │       └── UserTaskAssignmentController.java
    │       ├── entity/
    │       │   ├── master/        ← Global: User, Role, UserTenantMapping, ERole
    │       │   └── tenant/        ← Tenant: Project, Task, Comment, Attachment, etc.
    │       ├── service/
    │       │   ├── TenantService.java              ← Schema creation interface
    │       │   ├── impl/TenantServiceImpl.java     ← Dynamic DDL provisioning
    │       │   └── tenant/                         ← Business logic per domain
    │       ├── security/
    │       │   ├── jwt/                            ← JWT generation & validation
    │       │   ├── services/UserDetailsImpl.java   ← Spring Security user adapter
    │       │   └── tenant/                         ← Fine-grained auth services
    │       │       ├── ProjectAuthorizationService.java
    │       │       ├── TaskAuthorizationService.java
    │       │       └── ...
    │       ├── repository/
    │       │   ├── master/        ← Uses Master EMF (public schema)
    │       │   └── tenant/        ← Uses Tenant EMF (tenant schema)
    │       ├── dto/               ← Request/Response DTOs
    │       ├── enums/
    │       │   └── ActivityAction.java   ← All auditable action constants
    │       ├── exception/         ← ResourceNotFoundException, ValidationException
    │       └── util/
    │           └── ActivityLogUtil.java  ← Centralized audit logger
    └── frontend/                         ← React + Vite frontend
        ├── index.html
        ├── vite.config.js
        ├── package.json
        └── src/
            ├── App.jsx                   ← Router + AuthProvider wrapper
            ├── main.jsx
            ├── config/
            │   ├── routes.js             ← All route → component mappings
            │   ├── apiEndpoints.js       ← Centralized API URL constants
            │   └── permissions.js        ← Role → permission mapping matrix
            ├── context/
            │   └── AuthenticationContext.jsx  ← Auth state + signIn/signOut
            ├── services/
            │   ├── api.js               ← Axios instance + interceptors
            │   └── authService.js
            ├── hooks/
            │   └── useAuth.js           ← useContext hook for AuthContext
            ├── utils/
            │   ├── storageUtils.js      ← localStorage get/set for token, tenantId
            │   ├── roleUtils.js         ← Role constants, hierarchy, dashboard routes
            │   ├── validators.js
            │   ├── dateUtils.js
            │   └── helpers.js
            └── pages/
                ├── auth/               ← SignIn, SignUp, ForgotPassword, ResetPassword
                ├── super-admin/        ← SuperAdmin dashboard
                ├── tenant-admin/       ← Full-featured admin dashboard + popups
                ├── project-manager/    ← PM dashboard + project/task views
                ├── team-member/        ← [WIP] Team member dashboard
                ├── client/             ← [WIP] Client dashboard
                ├── profile/
                └── error/              ← 404, Unauthorized, ServerError pages
```

---

## 🛠️ Tech Stack

| Layer | Technology |
|---|---|
| **Backend Framework** | Java 21, Spring Boot 3.4.5 |
| **ORM** | Spring Data JPA, Hibernate 6.6 |
| **Database** | PostgreSQL (schema-based multi-tenancy) |
| **Security** | Spring Security, JWT (JJWT 0.11.5) |
| **Object Storage** | MinIO (S3-compatible) |
| **Utilities** | Lombok, Spring Validation |
| **Frontend Framework** | React 18, Vite |
| **HTTP Client** | Axios |
| **Charts** | Chart.js, react-chartjs-2 |
| **Routing** | React Router v6 |
| **Notifications** | React Toastify |
| **Build Tool** | Maven (backend), Vite (frontend) |
| **Containerization** | Docker (for MinIO) |

---

## 🚀 Setup & Local Development

### Prerequisites

- **Java 21+** and **Maven**
- **PostgreSQL** (local or remote) — create a database named `tenex_db`
- **Docker** (to run MinIO)
- **Node.js 18+** (for frontend)

### Step 1 — Start MinIO

```bash
docker run -p 9000:9000 -p 9001:9001 \
  -e MINIO_ROOT_USER=minioadmin \
  -e MINIO_ROOT_PASSWORD=minioadmin \
  minio/minio server /data --console-address ":9001"
```

MinIO Console available at: `http://localhost:9001` (login: `minioadmin` / `minioadmin`)

### Step 2 — Configure Backend

Edit `backend/src/main/resources/application.properties`:

```properties
# PostgreSQL
spring.datasource.url=jdbc:postgresql://localhost:5432/tenex_db
spring.datasource.username=postgres
spring.datasource.password=your_password

# JWT
tenex.app.jwtSecret=your_jwt_secret_min_64_chars
tenex.app.jwtExpirationMs=86400000       # 24 hours

# MinIO
minio.url=http://localhost:9000
minio.accessKey=minioadmin
minio.secretKey=minioadmin
minio.bucketName=tenex-attachments
minio.presignedUrlExpiryMinutes=15
```

### Step 3 — Start the Backend

```bash
cd backend
mvn spring-boot:run
```

On first startup, `TenexApplication` automatically:
- Seeds the 5 roles (`ROLE_SUPER_ADMIN`, `ROLE_TENANT_ADMIN`, etc.) into `public.roles`
- Creates a `master` tenant schema (system default)

Backend runs at: `http://localhost:8080`

### Step 4 — Configure & Start the Frontend

```bash
cd backend/frontend

# Create .env file
echo "VITE_API_BASE_URL=http://localhost:8080/api" > .env

npm install
npm run dev
```

Frontend runs at: `http://localhost:5173`

### Step 5 — Register Your First Tenant

```bash
curl -X POST http://localhost:8080/api/auth/register-tenant \
  -H "Content-Type: application/json" \
  -d '{
    "tenantId": "acme_corp",
    "companyName": "Acme Corporation",
    "adminUsername": "admin",
    "adminEmail": "admin@acme.com",
    "adminPassword": "securePassword123"
  }'
```

This creates:
- PostgreSQL schema: `acme_corp` with all tenant tables
- Admin user in `public.users`
- Tenant mapping in `public.user_tenant_mappings`

Sign in at `http://localhost:5173/signin` with `tenantId: acme_corp`.

---

## 🔌 API Reference

### Authentication (`/api/auth`)

| Method | Endpoint | Auth Required | Description |
|---|---|---|---|
| `POST` | `/signin` | No | Sign in and receive JWT |
| `POST` | `/signup` | No | Register a new user in a tenant |
| `POST` | `/register-tenant` | No | Create a new tenant organization |
| `GET` | `/users` | Admin/PM | List all users in current tenant |
| `GET` | `/users/team-members` | Admin/PM | List only team members and clients |

### Projects (`/api/projects`)

| Method | Endpoint | Auth Required | Description |
|---|---|---|---|
| `GET` | `/` | All roles | Get all projects (filtered by assignment) |
| `GET` | `/{id}` | Assigned users | Get project by ID |
| `POST` | `/` | Admin/PM | Create project |
| `PUT` | `/{id}` | Admin/PM | Update project |
| `DELETE` | `/{id}` | Admin/PM | Delete project |
| `GET` | `/status/{status}` | Admin | Filter by status |
| `GET` | `/search?name=` | Admin | Search by name |
| `PATCH` | `/{id}/status` | Admin | Update project status only |
| `GET` | `/minimal` | Admin | Get lightweight list (id, name, status) |

### Tasks (`/api/tasks`)

| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/` | All tasks in tenant (Admin only) |
| `GET` | `/{id}` | Task by ID (admin/PM or assigned user) |
| `POST` | `/` | Create task (Admin/PM) |
| `PUT` | `/{id}` | Update task (Admin/PM) |
| `DELETE` | `/{id}` | Delete task (Admin/PM) |
| `GET` | `/project/{projectId}` | Tasks in a project |
| `GET` | `/assignee/{userId}` | Tasks by assignee |
| `GET` | `/status/{status}` | Filter by status |
| `GET` | `/priority/{priority}` | Filter by priority |
| `PATCH` | `/{id}/status` | Update status only (Admin/PM/Member) |

### Attachments (`/api/attachments`)

| Method | Endpoint | Description |
|---|---|---|
| `POST` | `/upload` | Upload file (multipart) to MinIO |
| `GET` | `/{id}` | Get attachment metadata |
| `GET` | `/{id}/download` | Get presigned MinIO download URL |
| `DELETE` | `/{id}` | Delete from MinIO + DB |

### Tenant Management (`/api/tenants`) — Super Admin Only

| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/schemas` | List all tenant schemas |
| `GET` | `/schemas/{schemaName}` | Get schema info (tables, row counts, sizes) |

---

## 🚧 Work In Progress

| Feature | Status | Notes |
|---|---|---|
| **Team Member Dashboard** | 🔨 In Development | UI mockup complete, needs API integration for task views, checklists, status updates |
| **Client Dashboard** | 🔨 In Development | UI mockup complete, needs read-only project/task views |
| **Project Manager API Integration** | 🔨 In Development | Dashboard uses hardcoded demo data; needs live data hooks |
| **Forgot/Reset Password** | 🔨 In Development | UI pages exist; backend email flow not implemented |
| **Profile Management** | 📋 Planned | Profile click is a no-op currently |

---

## 📌 Roadmap

- [ ] Email-based password reset flow
- [ ] Notification system (in-app + email) for task assignments and mentions
- [ ] Full Project Manager dashboard API integration (live data)
- [ ] Client portal — project progress visibility with milestone tracking
- [ ] Reporting exports (CSV/PDF for project and task reports)
- [ ] Subscription/billing layer per tenant
- [ ] OAuth2 social login (Google, GitHub)
- [ ] Real-time updates via WebSocket (live dashboard refresh on data changes)

---

## ⚠️ Important Notes

- **Tenant IDs become PostgreSQL schema names** — they must be lowercase, no spaces, no special characters (use underscores). Avoid reserved PostgreSQL schema names like `public`, `pg_catalog`.
- **JWT is stateless** — there is no token blacklisting. Log out is purely client-side (clearing localStorage).
- **MinIO must be running** before starting the backend, or attachment uploads will fail. The bucket is auto-created on first upload if it doesn't exist.
- **`application.properties` contains secrets** — never commit your actual JWT secret or database password to source control. Use environment variables in production.
- **Multi-tenancy is enforced at the connection level** — the `SET search_path` command runs on every Hibernate connection checkout. Even if a controller bug forgets to check tenant context, Hibernate will still query the correct schema.

---

## 🎯 Summary

TENEX demonstrates a complete, production-oriented SaaS multi-tenancy architecture — combining PostgreSQL schema isolation, a dual-persistence-unit Hibernate configuration, dynamic DDL schema provisioning, stateless JWT authentication, MinIO object storage with presigned URLs, a two-layer RBAC system (Spring Security + service-level assignment checks), and a React frontend with role-based routing and centralized tenant-aware API communication — all within a single cohesive full-stack application.

