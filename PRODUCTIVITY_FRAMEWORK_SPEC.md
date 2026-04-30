# Productivity Framework — Specification

## 1. Overview

This document defines the goals, scope, architecture, and milestones for a general-purpose productivity framework. It serves as the source of truth for design decisions during implementation.

### Problem Statement

People and teams struggle to manage tasks, time, and focus across fragmented tools. This framework provides a unified, extensible foundation for building productivity applications — from personal to-do lists to team workflow systems.

### Goals

- Capture and organize work (tasks, projects, notes)
- Surface what matters most at any given time
- Reduce friction between planning and doing
- Be extensible so new features can be added without redesigning core data

### Non-Goals

- Real-time collaboration (v1)
- Calendar / scheduling integration (v1)
- Billing or access control (v1)

---

## 2. User Personas

| Persona | Description | Primary Need |
|---|---|---|
| **Individual Contributor** | Solo user managing personal work | Capture tasks quickly, review daily priorities |
| **Team Lead** | Manages a small team's work | Assign tasks, track progress, reduce status meetings |
| **Power User** | Heavy customizer, automation-focused | Keyboard shortcuts, scripting hooks, CLI access |

---

## 3. Core Concepts

### 3.1 Task

The atomic unit of work.

| Field | Type | Notes |
|---|---|---|
| `id` | UUID | Immutable |
| `title` | string | Required |
| `description` | string (rich text) | Optional |
| `status` | enum | `todo`, `in_progress`, `done`, `cancelled` |
| `priority` | enum | `low`, `medium`, `high`, `urgent` |
| `due_date` | date | Optional |
| `tags` | string[] | Free-form labels |
| `project_id` | UUID | FK → Project |
| `assignee_id` | UUID | FK → User |
| `created_at` | timestamp | Auto |
| `updated_at` | timestamp | Auto |

### 3.2 Project

A named container grouping related tasks.

| Field | Type | Notes |
|---|---|---|
| `id` | UUID | Immutable |
| `name` | string | Required |
| `description` | string | Optional |
| `status` | enum | `active`, `archived`, `completed` |
| `owner_id` | UUID | FK → User |
| `created_at` | timestamp | Auto |

### 3.3 View

A saved query over tasks (filter + sort + grouping). Enables "Today", "High Priority", "My Team" dashboards without duplicating data.

| Field | Type | Notes |
|---|---|---|
| `id` | UUID | Immutable |
| `name` | string | Required |
| `filters` | JSON | Field-based filter rules |
| `sort` | JSON | Sort key + direction |
| `group_by` | string | Optional grouping field |
| `owner_id` | UUID | FK → User |

### 3.4 User

Represents a person using the system.

| Field | Type | Notes |
|---|---|---|
| `id` | UUID | Immutable |
| `name` | string | Required |
| `email` | string | Unique |
| `preferences` | JSON | Theme, default view, etc. |
| `created_at` | timestamp | Auto |

---

## 4. Feature Requirements

### 4.1 Task Management (P0)

- Create, read, update, delete tasks
- Set and change status via drag-and-drop or keyboard
- Bulk actions (assign, re-prioritize, move to project)
- Task search by title, tag, or description

### 4.2 Projects (P0)

- Create and archive projects
- View all tasks within a project
- Project-level progress summary (% done)

### 4.3 Views & Filters (P0)

- Pre-built views: Today, Upcoming, All Tasks, My Tasks
- Custom views with saved filters
- Sort by due date, priority, or creation date

### 4.4 Notifications (P1)

- In-app alerts for task due dates and assignments
- Configurable reminder lead times

### 4.5 Activity Log (P1)

- Append-only audit trail per task and project
- Who changed what and when

### 4.6 Integrations / Webhooks (P2)

- Outbound webhooks on task create/update/complete
- Import from CSV
- REST API for third-party clients

---

## 5. Architecture

### 5.1 Proposed Stack

| Layer | Choice | Rationale |
|---|---|---|
| Frontend | React + TypeScript | Broad ecosystem, component reuse |
| Backend | Node.js + Express (or FastAPI) | Fast iteration, JSON-native |
| Database | PostgreSQL | Relational integrity, JSON columns for flexible fields |
| Auth | JWT + refresh tokens | Stateless, easy to extend |
| Queue | Redis (BullMQ) | Background jobs, reminders |
| Storage | S3-compatible | Task attachments |

> **Note:** The stack above is a starting point. Swap any layer as needed — the core data model is framework-agnostic.

### 5.2 High-Level Component Diagram

```
┌─────────────┐     REST/GraphQL     ┌──────────────────┐
│   Web App   │ ──────────────────▶  │   API Server     │
│  (React)    │ ◀──────────────────  │  (Node/FastAPI)  │
└─────────────┘                      └────────┬─────────┘
                                              │
                              ┌───────────────┼───────────────┐
                              │               │               │
                       ┌──────▼─────┐  ┌──────▼─────┐  ┌────▼──────┐
                       │ PostgreSQL │  │   Redis    │  │    S3     │
                       │  (data)    │  │  (queues)  │  │ (files)   │
                       └────────────┘  └────────────┘  └───────────┘
```

### 5.3 API Design Principles

- RESTful resource naming: `/projects/:id/tasks`
- Consistent error envelope: `{ error: { code, message, details } }`
- Pagination via cursor (not offset) for task lists
- All timestamps in ISO 8601 UTC

---

## 6. Data Model (ERD Summary)

```
User ──< Project ──< Task
          │                └──< ActivityLog
          └──< View
```

---

## 7. Milestones

### M1 — Foundation (Weeks 1–2)
- [ ] Repo setup, CI pipeline, linting
- [ ] Database schema + migrations
- [ ] Auth (register, login, JWT refresh)
- [ ] CRUD for Users, Projects, Tasks

### M2 — Core UI (Weeks 3–4)
- [ ] Task list + board views
- [ ] Create / edit task form
- [ ] Project sidebar navigation
- [ ] Basic filtering and sorting

### M3 — Power Features (Weeks 5–6)
- [ ] Custom saved views
- [ ] Activity log
- [ ] Bulk task actions
- [ ] In-app notifications

### M4 — Integrations (Weeks 7–8)
- [ ] Outbound webhooks
- [ ] CSV import
- [ ] Public REST API docs (OpenAPI)

---

## 8. Open Questions

| # | Question | Owner | Status |
|---|---|---|---|
| 1 | SQL vs. NoSQL for long-term scale? | — | Open |
| 2 | Self-hosted vs. cloud-first deployment model? | — | Open |
| 3 | Mobile app in scope for v1? | — | Open |
| 4 | Multi-workspace / org support timeline? | — | Open |

---

## 9. Revision History

| Date | Author | Notes |
|---|---|---|
| 2026-04-30 | — | Initial draft |
