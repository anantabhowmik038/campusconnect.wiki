
# Individual Team Member Contributions

**Project:** CampusConnect — Campus Event & Club Management System  
**Course:** CSE451 — Software Engineering  
**Responsible Member:** Ananta Bhowmik  
**Status:** Implementation In Progress — Individual Contributions Being Verified

## 1. Introduction

CampusConnect is a web-based Campus Event and Club Management System developed by a four-member team.

Each team member is responsible for three assigned features, including requirements analysis, UI design, implementation, testing, and code review participation.

At least two features per member are prioritized for the final demonstration, while all twelve features remain within the planned system scope.

Individual contributions are documented using GitHub commits, pull requests, code reviews, Trello tasks, Discord communication, automated testing, and GitHub Wiki revision history.

## 2. Team Member Responsibilities

### Member 1 — Tasnim Binte Rabbani — Full-Stack Club Management (F02), API & Test Integration

* **Frontend Club Management & API Standardization (`ClubsPage.jsx`, `App.jsx`):**
  * Standardized API base URL routing through the Vite proxy (`/api/health` and `/api/clubs`) to eliminate `/api/api/clubs` duplication and `404` health-check/API errors.
  * Built and refined role-aware UI workflows for guests, students, club officers, and campus administrators, including search/category filtering, inactive club visibility toggles for admins, club creation, club editing, and member roster display.
* **Backend Club Controller & Model Implementation (`clubController.js`, `clubModel.js`):**
  * Implemented club listing, filtering, creation, and partial updates with proper validation, duplicate-name conflict handling (`409`), and role/ownership authorization checks (`401`/`403`).
  * Added support for both integer and UUID club identifiers as well as flexible authenticated user ID resolution (`req.user.id`, `userId`, `user_id`, `sub`) to prevent `400` bad-request errors.
  * Replaced hardcoded member counts with dynamic approved membership counts from `club_memberships` (with safe schema fallback) and added authorized `findMembersByClubId` roster retrieval for authenticated users while keeping guest responses restricted.
* **Branch Hygiene & Automated Route Testing (`clubs.routes.test.js`, `.env.example`):**
  * Audited F02 branch changes against F01 authentication work and restored clean `.env.example` templates without exposing sensitive credentials.
  * Added automated route tests (`node --test`) covering public listing/search/filtering, guest vs. authenticated payloads, authorized club creation, student and unauthorized officer restrictions, club editing by assigned officers and admins, invalid/missing club IDs (`400`/`404`), and duplicate club names (`409`).

### Member 2 — Ananta Bhowmik

**Role:** Project Coordinator and Developer

**Assigned Features:**
- F04 — Event Proposal & Approval
- F05 — Event Discovery & Filtering
- F06 — Event Registration & Waitlist

**Documentation Responsibilities:**
- Software Design Specification (SDS)
- Trello and Discord Collaboration Evidence
- Individual Team Member Contributions

**Coordination Responsibilities:**
- Project schedule and milestone tracking
- Trello task organization and progress monitoring
- Discord team coordination
- GitHub collaboration and pull request coordination
- Documentation integration
- Final submission preparation

**Peer Review Responsibility:**
- Review Tasnim's F01 Authentication implementation.

### Member 3 — Rayed Mahmud

**Assigned Features:**
- F07 — QR Attendance
- F08 — Venue Booking & Conflict Detection
- F09 — Volunteer Recruitment & Shifts

**Documentation Responsibilities:**
- UI Design
- Nielsen's 10 Usability Heuristics
- Unit Testing and Test Coverage

**Peer Review Responsibility:**
- Additional code review assignments to be confirmed.

### Member 4 — Omar Khaium

**Assigned Features:**
- F10 — Announcements & Notifications
- F11 — Event Feedback & Ratings
- F12 — Analytics Dashboard

**Documentation Responsibilities:**
- Architectural Pattern
- Code Review Tools and Findings
- Git Usage and Version Control Evidence

**Peer Review Responsibility:**
- Review Tasnim's feature code as assigned.

## 3. Contribution Tracking

Individual contributions are verified through:

- Trello task assignments and progress records
- Discord team discussions and coordination
- GitHub commits and feature branches
- Pull requests and peer code reviews
- Implementation and UI screenshots
- Automated test execution and results
- GitHub Wiki documentation and revision history
- SRS, SDS, and other assigned documentation

All recorded contributions should be supported by actual project evidence.

## 4. Actual Contribution Record

| Member | Implementation | Documentation | Testing / Review | Evidence |
|---|---|---|---|---|
| Tasnim | F01 in development; F02/F03 status to be verified | Assigned | F01 PR #6 reviewed by Ananta; F04 review requested | [F01 PR #6](https://github.com/anantabhowmik038/campusconnect/pull/6) |
| Ananta | F04 implemented; F05/F06 pending | Trello and Wiki evidence updated | 17 F04 tests passed; F01 code review; F04 peer review pending | [F04 PR #7](https://github.com/anantabhowmik038/campusconnect/pull/7) |
| Rayed | Implementation status to be verified | Assigned | Pending verification | To be linked |
| Omar | Implementation status to be verified | Assigned | Pending verification | To be linked |

The table will be updated as implementation, reviews, testing, and documentation progress.

### 4.1 Ananta Bhowmik — F04 Implementation

**Feature:** F04 — Event Proposal & Approval  
**Developer:** Ananta Bhowmik  
**Git Branch:** `feat/f04-event-proposal`  
**Status:** Implementation completed; peer review and integration pending

#### Implementation Contributions

- Implemented six REST API endpoints for event proposal management.
- Developed event creation, editing, submission, and resubmission workflows.
- Implemented administrative approval and rejection.
- Added server-side authorization and club assignment checks.
- Implemented mandatory rejection feedback.
- Stored review decisions, reviewer identity, and timestamps in PostgreSQL.
- Developed React interfaces for club officers and campus administrators.
- Implemented submission version tracking to prevent stale administrator reviews.
- Added PostgreSQL migration 002 for submission version tracking.
- Applied migrations 001 and 002 to the local development database.

#### Testing Contributions

- Developed automated backend tests using the Node.js test runner.
- Implemented PostgreSQL integration tests.
- Tested proposal validation and workflow transitions.
- Verified club ownership and unauthorized-access restrictions.
- Tested administrator approval and rejection.
- Tested concurrent review behavior.
- Added regression testing for stale submission reviews.
- Verified that 17 automated tests passed with zero failures and zero skipped tests.
- Verified the frontend production build.
- Verified local PostgreSQL database connectivity.

**Test Result:** 17 Passed, 0 Failed, 0 Skipped.

**Note:** Signed-in browser testing remains pending until F01 authentication integration is complete.

#### Git and Version Control Contributions

- Created and used the `feat/f04-event-proposal` feature branch.
- Committed and pushed 22 implementation and documentation files.
- Used a short and meaningful Git commit message.
- Opened Pull Request #7 against the `main` branch.
- Assigned Tasnim Binte Rabbani as the peer reviewer.
- Preserved the main branch without prematurely merging unfinished integration work.

**Commit Message:** `feat: add event proposal workflow`

**Commit Hash:** `bdbaa25a149931326b04095a2f28fb2a8727d63b`

#### Code Review Participation

Ananta reviewed Tasnim's F01 Authentication & Role-Based Access Control implementation through GitHub Pull Request #6.

The review identified four security and API concerns:

1. Client-controlled privileged role assignment during public registration.
2. Hardcoded JWT signing secret fallback.
3. Missing inactive-account validation.
4. Incorrect HTTP status for invalid or expired authentication tokens.

Review comments and corrective recommendations were provided through the GitHub pull request.

The review requested corrections and relevant automated tests before integration.

#### Project Coordination Contributions

- Coordinated F04 development and integration dependencies.
- Used Trello to track implementation progress.
- Updated the F04 Trello card with development and testing results.
- Attached the GitHub pull request to the relevant Trello card.
- Used Discord to request peer review from Tasnim.
- Maintained GitHub Wiki evidence for version control, testing, and individual contributions.
- Coordinated dependencies between F04, F01 authentication, F02 club management, and F08 venue booking.

#### Supporting Evidence

- [F04 Source Commit](https://github.com/anantabhowmik038/campusconnect/commit/bdbaa25a149931326b04095a2f28fb2a8727d63b)
- [F04 Pull Request #7](https://github.com/anantabhowmik038/campusconnect/pull/7)
- [F04 Test Evidence Document](https://github.com/anantabhowmik038/campusconnect/blob/feat/f04-event-proposal/docs/F04-TEST-EVIDENCE.md)
- [F01 Code Review — Pull Request #6](https://github.com/anantabhowmik038/campusconnect/pull/6)
- [F01 Pull Request #6](https://github.com/anantabhowmik038/campusconnect/pull/6)
- [F02 Pull Request #12](https://github.com/anantabhowmik038/campusconnect/pull/12)

#### Remaining F04 Work

- Receive and address Tasnim's F04 review feedback.
- Integrate verified F01 authentication.
- Integrate F02 eligible-club selection.
- Complete signed-in officer and administrator browser testing.
- Capture UI and workflow screenshots.
- Complete final acceptance verification.
- Merge after approval and successful integration.

### 4.2 Ananta Bhowmik — F05 and F06

**F05 — Event Discovery & Filtering:** Implementation pending.

**F06 — Event Registration & Waitlist:** Implementation pending.

The contribution records for these features will be added after implementation and verification.

### 4.3 Other Team Members

The implementation, test results, code review participation, and supporting evidence for Tasnim, Rayed, and Omar will be updated as their contributions are verified.

No unverified development work will be marked as completed.

## 5. Final Verification

Before final submission, the team will verify that:

- Each member has contributed to their assigned features.
- Relevant GitHub commits and pull requests are accessible.
- Code review findings and corrections are documented.
- Automated test results reflect actual execution.
- UI screenshots demonstrate implemented functionality.
- Trello and Discord evidence reflects real collaboration.
- GitHub Wiki sections contain verified supporting information.
- All completed features satisfy their final acceptance criteria.

Final contribution status will be updated following integration testing and project review.

## 6. Conclusion

The contribution tracking process provides a transparent record of individual responsibilities, implementation progress, testing, peer review, and project coordination.

Using GitHub, Trello, Discord, and the project Wiki allows team contributions to be traced through actual development activities and supporting evidence.
