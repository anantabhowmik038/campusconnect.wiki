# 03 — Trello and Discord Usage Evidence

**Project:** CampusConnect — Campus Event & Club Management System  
**Course:** CSE451 — Software Engineering  
**Contributors:** Ananta Bhowmik, Tasnim Binte Rabbani  
**Project Coordinator:** Ananta Bhowmik  
**Last Updated:** November 28, 2026  
**Status:** Collaboration Evidence Compiled  

---

## 1. Introduction

CampusConnect uses Trello and Discord to support organized project management, task allocation, team communication, development coordination, and software quality improvement.

Trello provides a structured environment for assigning responsibilities, tracking development activities, managing deadlines, and recording task completion.

Discord serves as the team's communication platform for technical discussions, announcements, progress reporting, peer review coordination, and issue resolution.

GitHub complements these platforms by maintaining source code, feature branches, pull requests, review records, and integration history.

Together, these tools support collaboration throughout the CampusConnect software development lifecycle.

### 1.1 Objectives

- Organize project activities and responsibilities.
- Track individual and team development progress.
- Coordinate requirements and design documentation.
- Manage implementation and testing activities.
- Communicate technical issues and review findings.
- Maintain traceability between tasks and source code changes.
- Support final project documentation and integration.

---

## 2. Project Management Using Trello

### 2.1 Project Management Boards

The project management documentation identifies separate Trello boards for requirements, design, development, testing, and reporting activities.

| Board | Purpose |
|---|---|
| CampusConnect — SRS Task Management | Requirements documentation and task allocation |
| CampusConnect — UML Use Case Diagram | Use case diagram preparation |
| CampusConnect — Use Case Narratives | Detailed use case documentation |
| CampusConnect — State Diagrams | System behavior modeling |
| CampusConnect — DFD Level 0 | Data flow modeling |
| CampusConnect — Implementation & Testing | Feature development, testing, and integration tracking |
| CampusConnect — Final Report & GitHub Wiki | Final documentation and submission preparation |

The Implementation & Testing board was inspected and updated on November 28, 2026.

The remaining boards are included as previously documented project management arrangements. Their complete final task status was not independently audited in this section.

### 2.2 Task Tracking Workflow

The original Implementation & Testing board followed a four-stage Kanban-style workflow:

**TO-DO → DOING → REVIEW → DONE**

A FUTURE SCOPE list was subsequently added to distinguish deferred features from the current integrated release.

```mermaid
flowchart LR
    A["TO-DO"] --> B["DOING"]
    B --> C["REVIEW"]
    C --> D["DONE"]
    C -->|Deferred scope| E["FUTURE SCOPE"]
    B -->|Deferred scope| E
```

**Diagram 1:** CampusConnect task management workflow.

| List | Purpose |
|---|---|
| TO-DO | Tasks awaiting development |
| DOING | Tasks currently being implemented |
| REVIEW | Tasks awaiting review, verification, or checklist updates |
| DONE | Tasks marked complete according to their recorded criteria |
| FUTURE SCOPE | Features deferred from the current integrated release |

### 2.3 Task Card Organization

Trello task cards contain relevant project management information, including:

- Feature identifier and title.
- Assigned team member.
- Task description.
- Start date and deadline.
- Implementation checklist.
- GitHub pull request references.
- Supporting attachments.
- Development and testing updates.
- Completion status.

This organization connects assigned responsibilities with implementation evidence.

### 2.4 Historical Trello Board Evidence

The following screenshot records an earlier stage of CampusConnect development before the final scope reconciliation.

<p align="center">
  <img src="https://github.com/user-attachments/assets/d252f961-712c-4d2b-bdfc-94d666791550" width="1000" alt="Historical CampusConnect Trello board">
</p>

**Historical Evidence 1:** Earlier Implementation & Testing board showing task allocation and development progress.

Historical screenshots are retained to demonstrate the evolution of project activities. Their task statuses may differ from the final integrated release.

---

## 3. Final Trello Board Status

### 3.1 Board Verification

The Implementation & Testing board was updated to distinguish integrated features, pending administrative verification, and future-scope features.

**Verification Date:** November 28, 2026.

| Trello List | Number of Cards |
|---|---:|
| TO-DO | 0 |
| DOING | 0 |
| REVIEW | 4 |
| DONE | 7 |
| FUTURE SCOPE | 4 |
| **Total** | **15** |

### 3.2 Final Board Distribution

```mermaid
flowchart TD
    BOARD["Implementation and Testing Board: 15 Cards"]
    BOARD --> TODO["TO-DO: 0"]
    BOARD --> DOING["DOING: 0"]
    BOARD --> REVIEW["REVIEW: 4"]
    BOARD --> DONE["DONE: 7"]
    BOARD --> FUTURE["FUTURE SCOPE: 4"]

    REVIEW --> R1["F02, F07, F08, INT-01"]
    DONE --> D1["SETUP-01, SETUP-02"]
    DONE --> D2["F01, F04, F05, F10, F11"]
    FUTURE --> F1["F03, F06, F09, F12"]
```

**Diagram 2:** Final recorded Trello card distribution.

### 3.3 Updated Board Evidence


<p align="center">
  <img src="https://github.com/user-attachments/assets/4222b1ba-0bf9-4ea6-933e-ce2401b91a97" width="1000" alt="TF3">
</p>

**Figure 1:** Updated CampusConnect Implementation & Testing board showing completed tasks, pending review tasks, and the FUTURE SCOPE list.

### 3.4 Feature Ownership and Task Status

| Member | Feature | Trello Status | Checklist | Integrated Release Status |
|---|---|---|---|---|
| Tasnim Binte Rabbani | F01 — Authentication & RBAC | DONE | 5/5 | Integrated |
| Tasnim Binte Rabbani | F02 — Club Directory & Administration | REVIEW | 0/5 | Integrated |
| Tasnim Binte Rabbani | F03 — Club Membership Management | FUTURE SCOPE | 0/5 | Not integrated |
| Ananta Bhowmik | F04 — Event Proposal & Approval | DONE | 5/5 | Integrated |
| Ananta Bhowmik | F05 — Event Discovery & Filtering | DONE | 5/5 | Integrated |
| Ananta Bhowmik | F06 — Registration & Waitlist | FUTURE SCOPE | 0/5 | Not integrated |
| Rayed Mahmud | F07 — QR Attendance | REVIEW | 0/5 | Integrated |
| Rayed Mahmud | F08 — Venue Booking & Conflict Detection | REVIEW | 0/5 | Integrated |
| Rayed Mahmud | F09 — Volunteer Recruitment & Shifts | FUTURE SCOPE | 0/5 | Not integrated |
| Omar Khaium | F10 — Announcements & Notifications | DONE | 5/5 | Integrated |
| Omar Khaium | F11 — Feedback & Ratings | DONE | 5/5 | Integrated |
| Omar Khaium | F12 — Analytics Dashboard | FUTURE SCOPE | 4/5 previously recorded | Not integrated |

Trello task completion and GitHub implementation status are separate indicators.

F02, F07, and F08 are integrated into the main application, although their Trello checklists remain incomplete.

The project coordinator did not mark these checklist items complete on behalf of their respective feature owners.

F12 retains historical checklist progress but is classified as future scope because it is not included in the current integrated application.

### 3.5 Shared Project Tasks

| Task | Trello Status | Checklist |
|---|---|---|
| SETUP-01 — Technology Stack, GitHub & Coding Rules | DONE | 5/5 |
| SETUP-02 — Database, Architecture & API Contracts | DONE | 5/5 |
| INT-01 — Full System Integration & Demonstration | REVIEW | 0/5 previously recorded |

The integration task remains under review because its recorded checklist and final demonstration requirements have not been fully reconciled.

The eight-feature application has been integrated into the main branch. However, integration completion does not independently establish that every final demonstration requirement has been satisfied.

---

## 4. Individual Trello Task Evidence

### 4.1 Member 1 — Authentication and Club Management

**Feature Owner:** Tasnim Binte Rabbani.

The original task allocation includes:

- F01 — Authentication & RBAC.
- F02 — Club Directory & Administration.
- F03 — Club Membership Management.

F01 and F02 are included in the current integrated release.

F03 remains outside the current integrated scope.

<p align="center">
  <img src="https://raw.githubusercontent.com/anantabhowmik038/campusconnect/refs/heads/feat/f02-club-management/docs/images/trello-dashboard.png" width="1000" alt="Historical member 1 Trello task board">
</p>

<p align="center">
  <img src="https://raw.githubusercontent.com/anantabhowmik038/campusconnect/refs/heads/feat/f02-club-management/docs/images/trello-checklist.png" width="1000" alt="Historical member 1 Trello checklist">
</p>

**Historical Evidence 2:** Previously recorded F01–F03 task management and checklist evidence.

These screenshots document the original task allocation and earlier development activities. They do not establish that F03 is integrated into the current release.

### 4.2 Member 2 — F04 Event Proposal and Approval

**Feature Owner:** Ananta Bhowmik  
**Trello Status:** DONE  
**Checklist:** 5/5  
**Feature Pull Request:** PR #7  
**Final Integration:** PR #18  

The F04 task covers:

- Event proposal creation and modification.
- Proposal submission and resubmission.
- Administrative approval and rejection.
- Request validation.
- Submission-version tracking.
- Stale-review protection.
- Backend and frontend implementation.
- Testing and peer review.

Individual F04 testing previously recorded 17 passing automated tests.

The feature was integrated with shared authentication and club dependencies through the final integration activities.


<p align="center">
  <img src="https://github.com/user-attachments/assets/82f31951-f77e-4d10-9eef-b6c30ad7ce73" width="1000" alt="TF1">
</p>

**Figure 2:** Updated F04 Trello card showing completed task status, implementation description, and development records.

#### Historical F04 Task Evidence

<p align="center">
  <img src="https://github.com/user-attachments/assets/a363d276-ea6c-4198-b11e-808562221763" width="1000" alt="Historical F04 Trello card">
</p>

<p align="center">
  <img src="https://github.com/user-attachments/assets/399de4bb-3b6c-4a39-b738-16d8485f7daf" width="1000" alt="Historical F04 checklist and testing evidence">
</p>

**Historical Evidence 3:** Earlier F04 task descriptions, implementation tracking, and testing records.

**GitHub References:**

- [F04 Feature PR #7](https://github.com/anantabhowmik038/campusconnect/pull/7)
- [Final Integration PR #18](https://github.com/anantabhowmik038/campusconnect/pull/18)

### 4.3 Member 2 — F05 Event Discovery and Filtering

**Feature Owner:** Ananta Bhowmik  
**Trello Status:** DONE  
**Checklist:** 5/5  
**Feature Pull Request:** PR #8  
**Final Integration:** PR #18  

The F05 task covers:

- Public event listing.
- Individual event details.
- Keyword search.
- Category and date filtering.
- Sorting and pagination.
- Published-only event visibility.
- Backend API and frontend integration.
- Testing and peer review.

Individual F05 testing previously recorded 12 passing automated tests.

The task description was updated to reflect the final integrated release.

<p align="center">
  <img src="https://github.com/user-attachments/assets/b9d0fc56-e88d-4b14-9666-a2fcfad2ec69" width="1000" alt="TF2">
</p>

**Figure 3:** Updated F05 Trello card showing completed task status, implementation details, and integration references.

#### Historical F05 Task Evidence

<p align="center">
  <img src="https://github.com/user-attachments/assets/8e365952-571f-4ff1-b303-70e8f2a5f9c8" width="1000" alt="Historical F05 Trello card">
</p>

<p align="center">
  <img src="https://github.com/user-attachments/assets/14e76305-48e0-40a5-9b91-d33a10efdc3e" width="1000" alt="Historical F05 checklist and integration evidence">
</p>

**Historical Evidence 4:** Earlier F05 implementation tracking, test records, and integration updates.

**GitHub References:**

- [F05 Feature PR #8](https://github.com/anantabhowmik038/campusconnect/pull/8)
- [Final Integration PR #18](https://github.com/anantabhowmik038/campusconnect/pull/18)

### 4.4 Member 2 — F06 Registration and Waitlist

**Feature Owner:** Ananta Bhowmik  
**Trello Status:** FUTURE SCOPE  
**Checklist:** 0/5  

F06 was originally assigned as part of the event management module.

The feature is not included in the current integrated release.

Its Trello card remains available for future development rather than being deleted or marked complete.

### 4.5 Member 3 — Event Operations

**Feature Owner:** Rayed Mahmud.

| Feature | Trello Status | GitHub Integration |
|---|---|---|
| F07 — QR Attendance | REVIEW | PR #22 merged |
| F08 — Venue Booking | REVIEW | PR #21 merged |
| F09 — Volunteer Recruitment & Shifts | FUTURE SCOPE | Not integrated |

F07 and F08 are included in the current integrated application.

Their Trello checklists remain under the responsibility of the assigned feature owner.

**GitHub References:**

- [F07 Integration PR #22](https://github.com/anantabhowmik038/campusconnect/pull/22)
- [F08 Integration PR #21](https://github.com/anantabhowmik038/campusconnect/pull/21)

### 4.6 Member 4 — Engagement and Analytics

**Feature Owner:** Omar Khaium.

| Feature | Trello Status | GitHub Integration |
|---|---|---|
| F10 — Announcements & Notifications | DONE | PR #19 merged |
| F11 — Feedback & Ratings | DONE | PR #20 merged |
| F12 — Analytics Dashboard | FUTURE SCOPE | Not integrated |

F10 and F11 are included in the current integrated application.

F12 was moved to the FUTURE SCOPE list to reflect the actual release scope.

**GitHub References:**

- [F10 Integration PR #19](https://github.com/anantabhowmik038/campusconnect/pull/19)
- [F11 Integration PR #20](https://github.com/anantabhowmik038/campusconnect/pull/20)

---

## 5. Team Communication Using Discord

### 5.1 Discord Server Organization

The development team uses a shared Discord server named:

**CampusConnect | Development Team**

The server provides dedicated channels for project announcements, requirements discussions, technical communication, development progress, feature coordination, and issue reporting.

### 5.2 Channel Organization

| Channel | Intended Responsibility |
|---|---|
| `#welcome-and-rules` | Team communication guidelines |
| `#announcements` | Project announcements and deadlines |
| `#project-scope` | Project scope and feature planning |
| `#decisions` | Technical decisions |
| `#important-files` | Important project resources |
| `#important_link` | Relevant project links |
| `#github-info` | Repository and GitHub information |
| `#daily-progress` | Daily progress tracking |
| `#user-stories` | User story discussions |
| `#general-discussion` | Team discussions and review coordination |
| `#srs-and-use-cases` | Requirements and use case discussions |
| `#task-updates` | Development progress and testing updates |
| `#local-setup-guide` | Local environment setup guidance |
| `#member-1-club-management-tasnim` | F01–F03 coordination |
| `#member-2-event-management-ananta` | F04–F06 coordination |
| `#member-3-event-operations-rayed` | F07–F09 coordination |
| `#member-4-analytics-engagement-omar` | F10–F12 coordination |
| `#api-database-integration` | API and database technical updates |
| `#bugs-and-testing` | Issue reporting and testing discussions |
| Voice Channels | Team meetings and verbal coordination |

The table describes the intended organization of the project communication channels.

It does not imply that every channel contains active discussion or that every intended communication activity was completed.

### 5.3 Discord Server Structure Evidence

<p align="center">
  <img src="https://github.com/user-attachments/assets/b21b5d10-2e5d-4d28-9ff5-2963eec80837" width="1000" alt="CampusConnect Discord server and channel organization">
</p>

**Historical Evidence 5:** CampusConnect Discord server structure and project communication channels.

### 5.4 Peer Review Coordination

Discord was used to communicate feature implementation progress and request peer reviews.

The F04 and F05 pull request references were shared in `#general-discussion`, together with implementation updates and review requests.

The communication connected Discord discussions with GitHub pull requests and Trello task tracking.

<p align="center">
  <img src="https://github.com/user-attachments/assets/05cf0e12-6f4b-4842-81de-db71eedcb959" width="1000" alt="D1">
</p>

**Figure 4:** F04 and F05 peer review coordination through Discord, including GitHub pull request references.

### 5.5 Security Review Communication

Discord was also used to communicate authentication-related review findings.

During the F01 authentication review, four categories of issues were communicated:

- Role security.
- JWT secret handling.
- Inactive account handling.
- Authentication status codes.

The responsible developer was requested to inspect the GitHub review comments and make the necessary corrections.

<p align="center">
  <img src="https://github.com/user-attachments/assets/c905ef1d-8be5-413d-98c3-63407e9602d2" width="1000" alt="D2">
</p>

**Figure 5:** F01 authentication and RBAC security review communication in the general-discussion channel.

**GitHub Reference:**

- [F01 Authentication PR #6](https://github.com/anantabhowmik038/campusconnect/pull/6)

Additional historical communication evidence is retained below.

<p align="center">
  <img src="https://raw.githubusercontent.com/anantabhowmik038/campusconnect/refs/heads/feat/f02-club-management/docs/images/github-1.jpeg" width="1000" alt="Historical team review communication">
</p>

<p align="center">
  <img src="https://raw.githubusercontent.com/anantabhowmik038/campusconnect/refs/heads/feat/f02-club-management/docs/images/github-2.jpeg" width="1000" alt="Historical feature coordination communication">
</p>

<p align="center">
  <img src="https://raw.githubusercontent.com/anantabhowmik038/campusconnect/refs/heads/feat/f02-club-management/docs/images/github-3.jpeg" width="1000" alt="Historical development discussion">
</p>

**Historical Evidence 6:** Previously collected authentication review and feature coordination screenshots.

### 5.6 Deadline Management and Team Coordination

The project coordinator used the announcements channel to communicate project deadlines and expected team deliverables.

An announcement posted on November 23, 2026, identified November 24, 2026, as the team deadline for the activities listed in that announcement.

The announcement covered:

- Feature implementation.
- Bug fixing.
- GitHub pull requests.
- Testing and integration.
- SRS and SDS documentation.
- GitHub Wiki and final report contributions.
- Trello task updates.

<p align="center">
  <img src="https://github.com/user-attachments/assets/30bc3d5f-124b-45ee-83c3-7109cfdc741f" width="1000" alt="D3">
</p>

**Figure 6:** Historical project deadline announcement and team completion instructions.

The announced date is retained as historical team coordination evidence rather than presented as the final academic submission date.

### 5.7 Daily Development Progress Reporting

The task-updates channel was used to share technical progress and development evidence.

An early development report documented:

- Shared project foundation setup.
- React and Vite frontend organization.
- Node.js and Express backend organization.
- Project directory structure.
- Frontend-to-backend API connectivity.
- Connected and disconnected backend states.
- Initial automated testing.
- Frontend production build.
- PostgreSQL database setup.

<p align="center">
  <img src="https://github.com/user-attachments/assets/f772c578-d1ee-4e6f-8457-0ab4d811d2b9" width="1000" alt="D4">
</p>

**Figure 7:** Daily development progress report and backend connectivity verification shared through Discord.

The initial two passing tests shown in this screenshot represent an early development milestone, not the final integrated regression test count.

### 5.8 API and Database Integration Communication

The API and database integration channel is designated for sharing technical implementation summaries and integration updates.

The F04 and F05 technical summary covers:

- REST API endpoints.
- Event proposal approval workflows.
- Public event discovery and filtering.
- JWT authentication and RBAC.
- Parameterized PostgreSQL queries.
- Transaction management and row-level locking.
- Database migrations and submission-version tracking.
- Integrated regression testing.
- Known event lifecycle limitations.

Representative implemented API endpoints include:

| Feature | Method | Endpoint |
|---|---|---|
| F04 | GET | `/api/events/pending` |
| F04 | PATCH | `/api/events/:eventId/review` |
| F05 | GET | `/api/events` |
| F05 | GET | `/api/events/:eventId` |

The technical implementation is documented in the repository and Section 04 — Architectural Pattern.

<p align="center">
  <img src="https://github.com/user-attachments/assets/841a40fb-879e-451a-8e1d-81f895fe22c5" width="1000" alt="D5">
</p>

**Figure 8:** API and database integration technical update.

The technical summary should be treated as a current integration update, not as evidence of an earlier discussion that did not occur.

---
## 6. GitHub Collaboration and Integration Evidence

### 6.1 Collaboration Workflow

Trello, Discord, and GitHub support complementary project activities.

```mermaid
flowchart TD
    A["Task Assignment in Trello"]
    B["Technical Discussion in Discord"]
    C["Feature Branch Development"]
    D["Implementation and Testing"]
    E["GitHub Pull Request"]
    F["Review and Issue Resolution"]
    G["Integration into Main"]
    H["Trello Status and Documentation Update"]

    A --> B
    B --> C
    C --> D
    D --> E
    E --> F
    F -->|Corrections Required| C
    F -->|Ready for Integration| G
    G --> H
```

**Diagram 3:** Representative CampusConnect collaboration workflow.

This diagram describes the intended development and collaboration process.

Although pull requests and code reviews were used during development, independent peer approval was not established for every integration pull request.

### 6.2 F01 Authentication and Security Coordination

F01 development included registration, login, JWT authentication, and role-based access control.

Authentication review activities identified security-related improvements involving:

- Public registration role assignment.
- JWT secret configuration.
- Inactive account restrictions.
- Invalid and expired token handling.
- Authentication response behavior.

Discord communication supported the reporting and coordination of these findings.

Detailed code review findings and verified corrections are documented in Section 09 — Code Review.

### 6.3 F04 and F05 Feature Development

| Verification Item | F04 | F05 |
|---|---|---|
| Feature Owner | Ananta Bhowmik | Ananta Bhowmik |
| Feature Branch | `feat/f04-event-proposal` | `feat/f05-event-discovery` |
| Historical Feature Commit | `bdbaa25a` | `e3ff4f26` |
| Feature Pull Request | PR #7 | PR #8 |
| Individual Review Status | Approved | Approved |
| Individual Automated Tests | 17 passed | 12 passed |
| Final Integration | PR #18 | PR #18 |
| Current Trello Status | DONE | DONE |

The individual feature pull requests and Trello cards provide traceability between implementation activities, review coordination, and testing evidence.

**References:**

- [F04 Pull Request #7](https://github.com/anantabhowmik038/campusconnect/pull/7)
- [F05 Pull Request #8](https://github.com/anantabhowmik038/campusconnect/pull/8)

### 6.4 Historical F04 and F05 Integration

An earlier integration activity combined the F04 and F05 feature implementations.

**Integration Branch:** `integration/f04-f05`  
**Historical Integration Commit:** `56c0faf1`  
**Historical Regression Fix Commit:** `a61a919`  

The historical integration activities included:

- Shared backend routing coordination.
- Frontend navigation coordination.
- Public event listing and detail verification.
- Protection of restricted event workflows.
- Tracking-query regression correction.
- Combined integration and regression testing.

Previously recorded verification results included:

- 28 passing automated tests.
- Nine passing live regression checks.

**Historical Reference:**

- [Integration Pull Request #11](https://github.com/anantabhowmik038/campusconnect/pull/11)

PR #11 is retained as a historical development record.

The final integrated release is represented by the subsequent integration pull requests, particularly PR #18 for F01, F02, F04, and F05.

### 6.5 Final Integrated Release

The final application integrates eight features from the original twelve-feature plan.

| Pull Request | Integration Activity | Status |
|---|---|---|
| [PR #18](https://github.com/anantabhowmik038/campusconnect/pull/18) | F01, F02, F04 and F05 integration | Merged |
| [PR #19](https://github.com/anantabhowmik038/campusconnect/pull/19) | F10 Announcements and Notifications | Merged |
| [PR #20](https://github.com/anantabhowmik038/campusconnect/pull/20) | F11 Feedback and Ratings | Merged |
| [PR #21](https://github.com/anantabhowmik038/campusconnect/pull/21) | F08 Venue Booking | Merged |
| [PR #22](https://github.com/anantabhowmik038/campusconnect/pull/22) | F07 QR Attendance | Merged |
| [PR #23](https://github.com/anantabhowmik038/campusconnect/pull/23) | Dashboard implementation status correction | Merged |
| [PR #24](https://github.com/anantabhowmik038/campusconnect/pull/24) | JSDoc source code documentation | Merged |

**Verified Branch:** `main`

**Verified Revision:** `825c3d4`

### 6.6 Previous Integrated Testing Results

| Verification Item | Recorded Result |
|---|---|
| Integrated features | 8 |
| Future-scope features | 4 |
| Backend regression tests passed | 73 |
| Failed tests | 0 |
| Skipped tests | 0 |
| PostgreSQL integration testing | Passed |
| Frontend production build | Passed |

These results represent the previously recorded integrated application verification.

The test suite was not rerun specifically for the Trello and Discord documentation update.

The earlier individual and partial integration test counts must not be added to the final 73-test result.

Detailed verification is documented in Section 11 — Unit Testing.

---

## 7. Project Management Tool Responsibilities

### 7.1 Trello Responsibilities

Trello supports structured task management through:

- Feature assignment.
- Development checklists.
- Deadline tracking.
- Progress visualization.
- Task status updates.
- Supporting attachments.
- Integration references.
- Future-scope management.

The updated board preserves incomplete tasks rather than marking them complete without supporting evidence.

### 7.2 Discord Responsibilities

Discord supports communication through:

- Project announcements.
- Technical discussions.
- Development progress reports.
- Peer review requests.
- Security issue communication.
- Implementation coordination.
- Sharing GitHub references.
- Technical integration summaries.

### 7.3 GitHub Responsibilities

GitHub supports technical implementation and version control through:

- Source code repositories.
- Feature branches.
- Commit history.
- Pull requests.
- Code review records.
- Feature integration.
- Testing evidence.
- Project Wiki documentation.

### 7.4 Combined Tool Usage

| Project Activity | Trello | Discord | GitHub |
|---|---|---|---|
| Task assignment | Primary | Supporting | Supporting |
| Deadline tracking | Primary | Supporting | — |
| Team communication | Supporting | Primary | Supporting |
| Technical discussions | Supporting | Primary | Supporting |
| Source code management | — | — | Primary |
| Peer review coordination | Supporting | Supporting | Primary |
| Testing evidence | Supporting | Supporting | Primary |
| Integration tracking | Supporting | Supporting | Primary |
| Documentation progress | Primary | Supporting | Primary |

The three platforms serve complementary purposes rather than replacing one another.

---

## 8. Evidence Summary

| Evidence Item | Tool | Evidence Status |
|---|---|---|
| Historical implementation board | Trello | Collected |
| Updated implementation board | Trello | Collected |
| Original feature ownership | Trello | Recorded |
| F01–F03 historical task evidence | Trello | Previously collected |
| F04 completed card | Trello | Updated |
| F05 completed card | Trello | Updated |
| Future-scope task classification | Trello | Verified |
| Discord server structure | Discord | Collected |
| F04/F05 review coordination | Discord | Collected |
| F01 security review communication | Discord | Collected |
| Historical deadline announcement | Discord | Collected |
| Daily development progress report | Discord | Collected |
| API and database technical summary | Project documentation | Prepared |
| Final feature integration records | GitHub | Recorded |
| Previous integrated regression testing | GitHub / Local Testing | Recorded |
| Full final demonstration | Application / Trello | Not fully verified |

The evidence demonstrates representative project management and team collaboration activities.

It is not presented as a complete audit of every Trello board, checklist, Discord channel, or team member communication.

---

## 9. Project Management and Collaboration Limitations

| Identified Limitation | Recommended Improvement |
|---|---|
| Some integrated features retain incomplete Trello checklists | Feature owners should reconcile their checklist records |
| Trello and GitHub status indicators differ | Maintain regular synchronization between task and integration status |
| Some original features remain outside the integrated release | Preserve future-scope classification and complete them when appropriate |
| Shared integration task remains under review | Verify final integration and demonstration criteria |
| Not every Discord channel has verified active discussion | Use relevant communication channels consistently |
| Independent peer approval is not established for every integration PR | Strengthen formal review practices |
| Final status of every documentation board was not audited | Perform a complete documentation board review when required |

The current release contains eight integrated features.

F03, F06, F09, and F12 remain outside the implemented release scope.

These features are recorded as future scope rather than presented as completed functionality.

---

## 10. Evidence Integrity and Privacy

Project management and communication evidence is maintained according to the following principles:

- Use authentic project screenshots and records.
- Preserve historical development evidence.
- Identify the relevant task or communication activity.
- Distinguish earlier development status from final integration status.
- Avoid falsely marking incomplete tasks as completed.
- Do not disclose passwords, database credentials, JWT secrets, or private configuration values.
- Distinguish recorded test results from newly executed tests.
- Respect individual feature ownership and checklist responsibilities.

Historical screenshots may contain task statuses that were accurate at the time of collection but have since changed.

The final board status and integrated release status are reported separately to preserve documentation accuracy.

---

## 11. Conclusion

Trello and Discord supported organized task management, feature allocation, technical communication, progress reporting, peer review coordination, and project collaboration throughout CampusConnect development.

The updated Implementation & Testing board contains 15 cards:

- Seven completed cards.
- Four cards under review.
- Four future-scope cards.

The project coordinator's F04 and F05 tasks have completed checklists and are marked as DONE.

The current GitHub main branch contains eight integrated features, supported by previous regression testing and production build verification.

Discord communication evidence demonstrates actual review requests, authentication security feedback, deadline announcements, and development progress reporting.

Together with GitHub, these tools provide traceability between project planning, development activities, implementation evidence, and integration results.

Remaining checklist updates, deferred features, and demonstration requirements are documented as limitations rather than presented as completed work.

---

## 12. References and Supporting Resources

- [CampusConnect GitHub Repository](https://github.com/anantabhowmik038/campusconnect)
- [Verified Main Revision](https://github.com/anantabhowmik038/campusconnect/tree/825c3d4)
- [CampusConnect GitHub Wiki](https://github.com/anantabhowmik038/campusconnect/wiki)
- [F01 Authentication PR #6](https://github.com/anantabhowmik038/campusconnect/pull/6)
- [F04 Feature PR #7](https://github.com/anantabhowmik038/campusconnect/pull/7)
- [F05 Feature PR #8](https://github.com/anantabhowmik038/campusconnect/pull/8)
- [Historical Integration PR #11](https://github.com/anantabhowmik038/campusconnect/pull/11)
- [Final Integration PR #18](https://github.com/anantabhowmik038/campusconnect/pull/18)
- [F10 Integration PR #19](https://github.com/anantabhowmik038/campusconnect/pull/19)
- [F11 Integration PR #20](https://github.com/anantabhowmik038/campusconnect/pull/20)
- [F08 Integration PR #21](https://github.com/anantabhowmik038/campusconnect/pull/21)
- [F07 Integration PR #22](https://github.com/anantabhowmik038/campusconnect/pull/22)
- [Dashboard Correction PR #23](https://github.com/anantabhowmik038/campusconnect/pull/23)
- [JSDoc Documentation PR #24](https://github.com/anantabhowmik038/campusconnect/pull/24)
- [Trello](https://trello.com/)
- [Discord](https://discord.com/)