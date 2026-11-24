# 04 — Architectural Pattern

**Project:** CampusConnect — Campus Event & Club Management System  
**Course:** CSE451 — Software Engineering  
**Contributors:** Omar Khaium (Initial Draft), Tasnim Binte Rabbani (F01–F03 Implementation Evidence)  
**Status:** Updated with Actual Implementation — Pending Final Team Review

---

## 1. Introduction

A software architectural pattern defines how application responsibilities are organized and how different components communicate.

Because four team members are building 12 separate yet interconnected features in parallel, CampusConnect needs a clean, modular structure so that frontend screens, API routes, business rules, and database queries stay separated and easy to maintain.

---

## 2. Adopted Architectural Pattern

**Model–View–Controller (MVC) with a Service Layer (Client–Server Layered Architecture)**

We implemented this pattern across our full-stack web application so that each layer has a clear job:

### View (Frontend Presentation)
Responsible for rendering pages, handling user inputs, and managing role-based navigation in the browser.  
- **Technology:** React with Vite
- **Examples in our app:**
  - Login, Registration & Profile Pages (`F01`)
  - Club Directory, Club Creation & Admin Club Approval Views (`F02`)
  - Club Membership Request, Status Tracker & Officer Review Views (`F03`)
  - Event Discovery, Proposal & Analytics Views (`F04–F12`)

### Controller & Middleware Layer (HTTP Request Handling)
Responsible for receiving incoming REST API requests, running authentication/RBAC checks, validating request payloads, calling the appropriate service methods, and returning HTTP status codes and JSON responses.  
- **Technology:** Node.js with Express.js
- **Examples in our app:**
  - Auth & Role Guard Middleware (JWT verification, active-account validation, role checks for `student`, `club_officer`, `campus_admin`)
  - Auth Controller (`F01`), Club Controller (`F02`), Membership Controller (`F03`), Event Controller (`F04`)

### Service Layer (Business Logic & Workflow Rules)
Responsible for enforcing application rules independently of HTTP request/response objects.  
- **Examples in our app:**
  - **F01:** Password hashing, stripping/blocking self-assigned privileged roles on public signup, and token generation.
  - **F02:** Keeping newly submitted clubs in `pending` state until reviewed by a `campus_admin`, and restricting edits to authorized officers.
  - **F03:** Preventing duplicate active/pending membership requests for the same club, handling officer approval/rejection, and updating status on leave-club.
  - **F04–F12:** Event approval validation, registration capacity/waitlist logic, and venue conflict checks.

### Model / Data Access Layer (Database Persistence)
Responsible for parameterized SQL queries, connection pooling, and managing relational tables.  
- **Technology:** PostgreSQL
- **Core Entities:** `users`, `clubs`, `club_memberships`, `events`, `registrations`, `venue_bookings`

---

## 3. Request & Response Flow

Every user action follows a predictable layered path:

`React UI (View)` $\rightarrow$ `Express Route & Auth/RBAC Middleware` $\rightarrow$ `Controller` $\rightarrow$ `Service Layer` $\rightarrow$ `Model / PostgreSQL`

The database result flows back up through the Service Layer and Controller as a structured JSON response to update the React UI.

**Example Flow (F03 — Requesting Club Membership):**
1. A logged-in **Student** clicks **Join Club** in the React UI, sending `POST /api/clubs/:id/join` with their JWT bearer token.
2. The **Auth/RBAC Middleware** verifies the token signature, checks that `is_active` is `true`, and confirms the user has the `student` role.
3. The **Membership Controller** extracts `clubId` and `userId` and passes them to the **Membership Service**.
4. The **Service Layer** checks that the club is `approved` and verifies the student does not already have a `pending` or `approved` membership for that club.
5. The **Model / DB Layer** inserts a new row into `club_memberships` with `status = 'pending'`, and the API returns `201 Created` to the frontend.

---

## 4. Why This Pattern Fits CampusConnect

- **Parallel Team Development:** With 4 members working on `F01–F03`, `F04–F06`, `F07–F09`, and `F10–F12`, keeping routes, controllers, services, and database queries separated prevents merge conflicts and makes module integration straightforward.
- **Centralized Security & RBAC:** Putting JWT verification and role checks in middleware ensures `F01` security rules protect `F02`, `F03`, and downstream features consistently without duplicating auth logic inside every controller.
- **Easier Testing & Debugging:** Business rules (such as duplicate membership checks or state transitions) can be tested directly without coupling everything to frontend state.
- **Maintainability:** When peer review feedback comes in (for example, tightening registration role validation in `F01`), changes stay isolated to the relevant auth controller/service files.

---

## 5. Comparison with Alternatives

- **Entity–Control–Boundary (ECB):** ECB is helpful for conceptual object-oriented modeling, but MVC with a Service Layer maps much more naturally to a RESTful Express backend paired with a React SPA.
- **CQRS (Command Query Responsibility Segregation):** CQRS separates read and write models at scale, which adds unnecessary architectural overhead for a 12-feature university management system where standard relational queries in PostgreSQL handle both reads and writes cleanly.

---

## 6. Implementation Evidence
![Folder-Structure](https://raw.githubusercontent.com/anantabhowmik038/campusconnect/refs/heads/feat/f02-club-management/docs/images/folder-structure.png)
### 6.1 Project Directory Structure
```text
campusconnect/
├── frontend/                   # View Layer (React + Vite)
│   └── src/
│       ├── components/         # Shared UI components & protected route wrappers
│       ├── pages/              # Auth, Club Directory, Membership & Event pages
│       └── services/           # API client calls (Axios / Fetch)
└── backend/                    # Controller, Service & Data Access Layers (Node + Express)
    └── src/
        ├── config/             # PostgreSQL connection pool & environment config
        ├── middleware/         # JWT authentication & RBAC role guards (F01)
        ├── routes/             # Express route definitions (auth, clubs, memberships, events)
        ├── controllers/        # HTTP request/response handlers
        ├── services/           # Business rules & workflow validation
        └── models/             # PostgreSQL database queries & schemas