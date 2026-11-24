
# Software Design Specification (SDS)

**Project:** CampusConnect — Campus Event & Club Management System  
**Course:** CSE451 — Software Engineering  
**Responsible Member:** Ananta Bhowmik
**Status:** Draft — F01–F03 added, waiting for full team sync & final integration

---

## 1. Overview
This SDS covers how we are structuring and building **CampusConnect** based on our SRS. The goal here is to lay out the architecture, database tables, APIs, and state flows clearly—especially for **F01–F03** (which I'm handling), alongside the rest of the system.

### 1.1 Tech Stack & Setup
We went with a standard full-stack setup that fits our team workflow:
- **Frontend:** React + Vite
- **Backend:** Node.js with Express
- **Database:** PostgreSQL
- **API & Structure:** REST endpoints organized with a controller/service/route split
- **Version Control:** Git & GitHub

### 1.2 Who Owns What
We split the 12 features across 4 members so everyone has clear ownership:

| Module | Features | Owner |
|---|---|---|
| Auth & Club Management | F01–F03 | Tasnim Binte Rabbani |
| Event Proposal & Registration | F04–F06 | Ananta Bhowmik |
| Event Operations | F07–F09 | Rayed Mahmud |
| Communication & Analytics | F10–F12 | Omar Khaium |

---

## 2. Use Cases (F01–F03 & System Overview)

### 2.1 Main Roles
- **Student:** Signs up/logs in, updates profile, searches clubs, asks to join clubs, tracks membership status, leaves clubs if needed, and joins events/feedback.
- **Club Officer:** Handles club info updates, approves/rejects club join requests, and creates/submits event proposals.
- **Campus Administrator:** Reviews and approves/rejects new club requests and event proposals, and enforces system/role rules.

### 2.2 Use Cases Covered in F01–F03
- **UC-F01-01:** Register account with default non-privileged role
- **UC-F01-02:** Log in and get authenticated session/token
- **UC-F01-03:** Enforce role access (RBAC) and update profile/password
- **UC-F02-01:** Submit a new club creation request
- **UC-F02-02:** Approve or reject pending club requests (Admin)
- **UC-F02-03:** Search club directory & edit club details
- **UC-F03-01:** Request club membership & check status
- **UC-F03-02:** Approve or reject membership requests (Club Officer)
- **UC-F03-03:** Leave a club

*(Note: F04–F12 use cases are covered in their respective feature sections across the team's design docs.)*

**Use Case Diagram (F01–F03):**  
![UML Use Case Diagram - F01, F02, F03](https://raw.githubusercontent.com/anantabhowmik038/campusconnect/refs/heads/feat/f02-club-management/docs/images/use-case-diagram.jpeg)

---

## 3. Use Case Flows (F01–F03)

### 3.1 Auth, Login & RBAC (F01)
- **Who:** Student, Club Officer, Campus Admin
- **Before starting:** User is on the register/login page or calling a protected route.
- **Normal flow:** User registers (password gets hashed, role defaults to standard student role, account starts active) or logs in with valid credentials and gets a token. Protected routes check the token, confirm the account is still active, and verify role permissions.
- **What goes wrong / edge cases:** Trying to pass an admin role during public signup gets blocked/ignored. Wrong password, inactive account, bad/expired token, or unauthorized role gets rejected.
- **After:** User has a valid account or an authorized/rejected session.

### 3.2 Club Creation, Approval & Directory (F02)
- **Who:** Student / Club Officer, Campus Admin
- **Before starting:** User is logged in; admin permissions are checked for approvals.
- **Normal flow:** Someone submits club details $\rightarrow$ saved as `pending`. Campus Admin reviews and sets it to `approved` or `rejected`. Approved clubs show up in the directory/search and can be updated by authorized officers.
- **What goes wrong / edge cases:** Missing fields or non-admin trying to approve a club gets blocked.
- **After:** Club status and directory listing match the latest decision.

### 3.3 Club Membership & Leaving a Club (F03)
- **Who:** Student, Club Officer
- **Before starting:** Student is logged in and the club is active/approved.
- **Normal flow:** Student sends a join request (`pending`). Club Officer approves or rejects it, and the student can see the updated status (`pending`, `approved`, `rejected`). An active member can also leave the club.
- **What goes wrong / edge cases:** Sending duplicate active/pending requests for the same club is blocked.
- **After:** Membership status is updated in the database.

---

## 4. State Diagrams (Key Objects)
To keep track of how key records change over time across the project, here are the main states for our objects:

- **User Account (F01):** `Unregistered` $\rightarrow$ `Registered / Active` $\rightarrow$ `Deactivated`
- **Club (F02):** `Draft / Created` $\rightarrow$ `Pending Approval` $\rightarrow$ `Approved (Active)` or `Rejected` $\rightarrow$ `Archived`
- **Membership Request (F03):** `Not Applied` $\rightarrow$ `Pending` $\rightarrow$ `Approved (Member)` or `Rejected` $\rightarrow$ `Left Club`
- **Event Proposal (F04):** `Draft` $\rightarrow$ `Submitted (Pending)` $\rightarrow$ `Approved` or `Rejected` $\rightarrow$ `Published / Completed`

**State Diagrams Image:**  
![State Diagrams](https://raw.githubusercontent.com/anantabhowmik038/campusconnect/refs/heads/feat/f02-club-management/docs/images/state-diagram.jpeg)

---

## 5. Data Flow Diagram — Level 0
Following our course DFD Level 0 format, **CampusConnect System** is shown as the single central process interacting with external users:

- **Student $\leftrightarrow$ System:** Registration/login, profile updates, club search, join/leave club requests, and status/info responses.
- **Club Officer $\leftrightarrow$ System:** Login/profile, club creation/updates, membership approvals/rejections, and event proposals/updates.
- **Campus Administrator $\leftrightarrow$ System:** Admin review actions, club/event approvals or rejections, and status/queue responses.

*(Database reads/writes happen behind the scenes in PostgreSQL for users, clubs, memberships, events, etc.)*

**DFD Level 0 Image:**  
![DFD Level 0](https://raw.githubusercontent.com/anantabhowmik038/campusconnect/refs/heads/feat/f02-club-management/docs/images/dfd-level-zero.jpeg)

---

## 6. Database & API Notes (F01–F03)

### 6.1 Main Tables Used
- **`users`:** `id`, `full_name`, `email` (unique), `password_hash`, `role` (default `'student'`), `is_active` (default `true`), `created_at`
- **`clubs`:** `id`, `name` (unique), `description`, `category`, `created_by`, `status` (`pending` / `approved` / `rejected` / `archived`), `reviewed_by`, `updated_at`
- **`club_memberships`:** `id`, `club_id`, `user_id`, `status` (`pending` / `approved` / `rejected` / `left`), `requested_at`, `updated_at`

### 6.2 Key Endpoints (F01–F03)
- `POST /api/auth/register` — Register new user with safe default role
- `POST /api/auth/login` — Authenticate active user and return token
- `GET / PUT /api/users/profile` — View or update profile/password
- `GET /api/clubs` — List/search approved clubs
- `POST /api/clubs` — Submit new club request
- `PATCH /api/clubs/:id/status` — Admin approve/reject club
- `PUT /api/clubs/:id` — Officer update club details
- `POST /api/clubs/:id/join` — Student request membership
- `GET /api/memberships/my` — Student check membership statuses
- `PATCH /api/memberships/:id/decision` — Officer approve/reject request
- `PATCH / DELETE /api/clubs/:id/leave` — Leave club

---

## 7. Current Status & Next Steps
- **Done:** F01–F03 core logic and UI built; initial F01–F03 SDS sections written here.
- **Still to do with the team:** Finalize shared diagrams, wire up cross-feature dependencies cleanly (like auth middleware & club dropdowns across modules), and do final review before submission.