# 03 — Trello and Discord Usage Evidence

**Project:** CampusConnect — Campus Event & Club Management System  
**Course:** CSE451 — Software Engineering  
**Contributors:** Ananta Bhowmik (F04–F06), Tasnim Binte Rabbani (F01–F03)  
**Status:** In Progress  
**Last Updated:** November 24, 2026

---

## 1. Introduction

CampusConnect uses Trello for project management, task assignment, progress tracking, and review coordination. Discord serves as the team's primary communication platform for development discussions, technical decisions, issue reporting, and collaboration.

GitHub complements these tools by maintaining source code, feature branches, pull requests, and peer review records.

This documentation provides evidence of how these tools support collaboration throughout the CampusConnect software development lifecycle across our assigned modules.

---

## 2. Trello Usage

### 2.1 Project Management Boards

The team maintains separate Trello boards for different project activities:

**Requirements and Design Documentation**
- CampusConnect — SRS Task Management
- CampusConnect — UML Use Case Diagram
- CampusConnect — Use Case Narratives
- CampusConnect — State Diagrams
- CampusConnect — DFD Level 0

**Development and Reporting**
- CampusConnect — Implementation & Testing
- CampusConnect — Final Report & GitHub Wiki

These boards help team members organize assignments, monitor deadlines, and track project deliverables.

### 2.2 Task Tracking Workflow

The Implementation & Testing board follows a four-stage Kanban workflow:

**TO-DO → DOING → REVIEW → DONE**

- **TO-DO:** Tasks awaiting development.
- **DOING:** Tasks currently being implemented or integrated.
- **REVIEW:** Tasks awaiting final review or merge decisions.
- **DONE:** Tasks whose completion criteria have been satisfied.

Feature cards contain checklists covering requirements, UI design, implementation, peer code review, and testing evidence.

### 2.3 Feature Development Progress

#### Member 1 — Authentication & Club Management (Tasnim Binte Rabbani)

| Feature | Trello Status | Checklist | GitHub Reference |
|---|---|---|---|
| F01 — User Authentication & RBAC | REVIEW / FIXES | 4/5 | F01 Branch & Security Review Fixes |
| F02 — Club Directory & Administration | REVIEW | 4/5 | F02 Branch / PR |
| F03 — Club Membership Management | DOING | 3/5 | F03 Implementation |

- **F01** core registration, login, and role-based access control were implemented, followed by security review fixes (blocking self-assigned privileged roles during public signup, verifying JWT signing secret handling, and rejecting inactive accounts and invalid/expired tokens).
- **F02** club creation, approval/rejection, directory search, and club updates have been implemented and are going through review and cross-module integration checks.
- **F03** club membership request, approval/rejection, status tracking, and leave-club workflows are being finalized alongside testing and documentation.

#### Member 2 — Event Lifecycle & Registration (Ananta Bhowmik)

| Feature | Trello Status | Checklist | GitHub Reference |
|---|---|---|---|
| F04 — Event Proposal & Approval | REVIEW | 5/5 | [[PR #7](https://github.com/anantabhowmik038/campusconnect/pull/7)](https://github.com/anantabhowmik038/campusconnect/pull/7) |
| F05 — Event Discovery & Filtering | REVIEW | 5/5 | [[PR #8](https://github.com/anantabhowmik038/campusconnect/pull/8)](https://github.com/anantabhowmik038/campusconnect/pull/8) |
| F06 — Event Registration & Waitlist | DOING (On Hold) | 0/5 | Not submitted |
| INT-01 — Full System Integration | DOING | 0/5 | [[Integration PR #11](https://github.com/anantabhowmik038/campusconnect/pull/11)](https://github.com/anantabhowmik038/campusconnect/pull/11) |

F04 and F05 development and individual peer reviews are complete. Both features remain in REVIEW while their combined integration awaits final review and merge. INT-01 remains in progress because all 12 CampusConnect features have not yet been integrated.

### 2.4 Trello Evidence

**Figure 1: CampusConnect Implementation & Testing Board**

*Evidence: Screenshot showing TO-DO, DOING, REVIEW, and DONE columns, feature assignments, and task progress.*
<img width="1334" height="646" alt="Screenshot 2026-11-20 154831" src="https://github.com/user-attachments/assets/d252f961-712c-4d2b-bdfc-94d666791550" />

**Figure 2: F01–F03 — Authentication & Club Management Task Cards (Tasnim Binte Rabbani)**

*Evidence: Screenshot showing Trello cards, checklists, and task tracking for F01, F02, and F03.*
![F01-F03 Trello Task Cards](https://raw.githubusercontent.com/anantabhowmik038/campusconnect/refs/heads/feat/f02-club-management/docs/images/trello-dashboard.png)
![F01-F03 Trello Task Cards](https://raw.githubusercontent.com/anantabhowmik038/campusconnect/refs/heads/feat/f02-club-management/docs/images/trello-checklist.png)

**Figure 3: F04 — Event Proposal & Approval Task Card**

*Evidence: Screenshot showing completed checklist items, GitHub PR #7, implementation notes, and testing records.*
<img width="1320" height="810" alt="image" src="https://github.com/user-attachments/assets/a363d276-ea6c-4198-b11e-808562221763" />
<img width="1338" height="761" alt="image" src="https://github.com/user-attachments/assets/399de4bb-3b6c-4a39-b738-16d8485f7daf" />

**Figure 4: F05 — Event Discovery & Filtering Task Card**

*Evidence: Screenshot showing completed checklist items, GitHub PR #8, and integration updates.*
<img width="1339" height="755" alt="image" src="https://github.com/user-attachments/assets/8e365952-571f-4ff1-b303-70e8f2a5f9c8" />
<img width="1332" height="763" alt="image" src="https://github.com/user-attachments/assets/14e76305-48e0-40a5-9b91-d33a10efdc3e" />

---

## 3. Discord Usage

### 3.1 Team Communication Platform

The CampusConnect development team uses a shared Discord server named **CampusConnect | Development Team**.

Channels are organized into categories for project information, team collaboration, feature development, and integration testing:

| Channel | Purpose |
|---|---|
| `#announcements` | Project announcements and deadlines |
| `#decisions` | Technical decisions and coordination |
| `#general-discussion` | Team discussions, security findings, and issue resolution |
| `#task-updates` | Development progress and task updates |
| `#srs-and-use-cases` | Requirements documentation discussions |
| `#member-1-club-management` | Authentication (F01) and club management (F02–F03) coordination |
| `#member-2-event-management-ananta` | Event management feature coordination |
| `#api-database-integration` | API and database integration discussions |
| `#bugs-and-testing` | Testing and bug-related discussions |
| `Team Meeting` | Voice meetings and coordination |

### 3.2 Peer Review & Security Coordination

Discord was actively used for both cross-module security feedback and pull request reviews:

- **F01 Security Review & Fixes (November 19, 2026):** During repository analysis in `#general-discussion`, security review points were flagged on the F01 authentication branch (preventing privileged role self-assignment during public registration, requiring a configured JWT signing secret, rejecting inactive accounts on login/protected routes, and rejecting invalid/expired tokens). These findings were coordinated via Discord and addressed in F01.
- **F04 & F05 Peer Reviews:** Tasnim Binte Rabbani reviewed and approved Ananta's F04 (`PR #7`) and F05 (`PR #8`) pull requests after coordination on Discord.
- **PR #11 Integration Update (November 20, 2026):** An integration review request was shared in `#general-discussion` reporting completion of F04 and F05 integration, 28 automated tests, API/browser checks, and conflict resolution, awaiting final review.

### 3.3 Discord Evidence

**Figure 5: CampusConnect Discord Server Structure**

*Evidence: Screenshot showing organized communication channels for project management, feature development, and integration.*
<img width="1812" height="992" alt="Screenshot 2026-11-20 152929" src="https://github.com/user-attachments/assets/b21b5d10-2e5d-4d28-9ff5-2963eec80837" />

**Figure 6: F01 Security Review & Feature Coordination in `#general-discussion` and `#member-1-club-management`**

*Evidence: Screenshots showing repository security review feedback on F01 and feature coordination for F01–F03.*
![Discord F01 Security Review & F01-F03 Coordination](https://raw.githubusercontent.com/anantabhowmik038/campusconnect/refs/heads/feat/f02-club-management/docs/images/github-1.jpeg)
![Discord F01 Security Review & F01-F03 Coordination](https://raw.githubusercontent.com/anantabhowmik038/campusconnect/refs/heads/feat/f02-club-management/docs/images/github-2.jpeg)
![Discord F01 Security Review & F01-F03 Coordination](https://raw.githubusercontent.com/anantabhowmik038/campusconnect/refs/heads/feat/f02-club-management/docs/images/github-3.jpeg)

---

## 4. GitHub Collaboration and Integration Evidence

GitHub provides traceability for source code changes, feature branches, peer reviews, and integration.

### 4.1 F01–F03 — User Authentication, Club Directory & Membership Management

**Feature Owner:** Tasnim Binte Rabbani  
**Scope & Branches:** F01 (`Authentication & RBAC`), F02 (`Club Directory & Administration`), F03 (`Club Membership Management`)  
**Status:** Implemented & Security-Hardened (Integration Pending)

Development and collaboration evidence includes:
- Registration, login, JWT authentication, and RBAC guards (`student`, `club_officer`, `campus_admin`).
- Security hardening fixes on F01 following peer repository analysis (blocking role escalation during signup, enforcing JWT secret configuration, blocking inactive users, and validating token expiration).
- Club creation, admin approval/rejection, searchable club directory, and club detail updates (F02).
- Club membership join requests, officer approval/rejection, status tracking, and leave-club flows (F03).
- Peer review contributions on F04 (`PR #7`) and F05 (`PR #8`).

### 4.2 F04 — Event Proposal & Approval

**Feature Owner:** Ananta Bhowmik  
**Reviewer:** Tasnim Binte Rabbani  
**Branch:** `feat/f04-event-proposal`  
**Commit:** `bdbaa25a`  
**Pull Request:** [[PR #7](https://github.com/anantabhowmik038/campusconnect/pull/7)](https://github.com/anantabhowmik038/campusconnect/pull/7)  
**Review Status:** Approved

Development evidence includes:
- Event proposal and approval backend workflows.
- Database migrations and validation.
- Protected proposal and administration interfaces.
- Successful execution of 17 automated tests.
- GitHub pull request review and approval.

Protected workflows remain dependent on secure authentication integration.

### 4.3 F05 — Event Discovery & Filtering

**Feature Owner:** Ananta Bhowmik  
**Reviewer:** Tasnim Binte Rabbani  
**Branch:** `feat/f05-event-discovery`  
**Commit:** `e3ff4f26`  
**Pull Request:** [[PR #8](https://github.com/anantabhowmik038/campusconnect/pull/8)](https://github.com/anantabhowmik038/campusconnect/pull/8)  
**Review Status:** Approved

Development evidence includes:
- Public event listing and event details.
- Keyword search and category filtering.
- Date filtering, sorting, and pagination.
- Successful execution of 12 automated tests.
- GitHub pull request review and approval.

### 4.4 F04 + F05 Combined Integration

**Integration Branch:** `integration/f04-f05`  
**Integration Merge Commit:** `56c0faf1`  
**Regression Fix Commit:** `a61a919`  
**Pull Request:** [[PR #11 — Integrate F04 and F05 Event Workflows](https://github.com/anantabhowmik038/campusconnect/pull/11)](https://github.com/anantabhowmik038/campusconnect/pull/11)  
**Status:** Open — Awaiting Review

The integration combined the two feature branches while preserving their functionality:
- Resolved shared backend routing conflicts and frontend navigation conflicts.
- Verified public event listing and details while preserving authentication protection for restricted workflows.
- Fixed the tracking-query regression and completed combined integration and regression testing (28 automated tests passed, 9 live regression checks passed).

### 4.5 Pending Dependencies

- Review and merge decision for PR #11.
- Full cross-module integration of F01 authentication/RBAC and F02 club selection with F04–F12.
- Integration of remaining features (`F06`–`F12`) and full-system demonstration.

---

## 5. Collaboration Evidence Summary

| Evidence | Tool | Status |
|---|---|---|
| Task management board overview | Trello | Collected |
| F01–F03 task cards and checklist progress | Trello | Ready to attach |
| F04 & F05 implementation and checklist progress | Trello | Collected |
| Team communication channel structure | Discord | Collected |
| F01 security review & F01–F03 discussion screenshots | Discord | Ready to attach |
| PR #7, PR #8 approvals & PR #11 coordination | GitHub / Discord | Verified |
| Combined F04/F05 integration and regression tests | GitHub / Local Testing | Verified |
| Full-system integration and demonstration | Project Application | Pending |

---

## 6. Evidence Guidelines

All evidence should:
- Use authentic project screenshots and records.
- Include a clear figure title and short explanation.
- Identify the relevant project activity.
- Preserve accurate review, testing, and integration status.
- Avoid exposing credentials, secrets, or private information.
- Distinguish completed feature work from pending full-system integration.

---

## 7. Conclusion

Trello and Discord have supported organized task management, progress tracking, security review coordination, and team communication throughout CampusConnect development. GitHub provides traceability through feature branches, pull requests, peer reviews, and integration commits across F01–F03 and F04–F05 while full-system integration continues.