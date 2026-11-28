# 12 — Individual Team Member Contributions

**Project:** CampusConnect — Campus Event & Club Management System  
**Course:** CSE451 — Software Engineering  
**Documentation Coordinator:** Ananta Bhowmik  
**Last Updated:** November 28, 2026  
**Status:** Contribution record compiled from available project evidence  
**Release Baseline:** `main` — `825c3d4a8a5291ba6882e61953e6b7709e2a8502`

---

## 1. Introduction

CampusConnect is a four-member full-stack course project. Each member was assigned three features and associated requirements, design, implementation, testing and collaboration responsibilities. The current integrated release contains eight of the twelve planned features, with two integrated features per member. Four features remain Future Scope. Integration does not imply that every original acceptance criterion is satisfied.

This record distinguishes feature ownership, observed implementation, individual development evidence, assigned documentation responsibilities and shared integration work. Source inspection and historical project records support the technical descriptions; they do not establish the authorship of every individual line of code.

## 2. Team Responsibility and Release Matrix

| Member | Assigned features | Integrated features | Future Scope | Assigned documentation responsibilities |
|---|---|---|---|---|
| Tasnim Binte Rabbani | F01–F03 | F01, F02 | F03 | SRS, coding standards and source documentation (section ownership; individual authorship not fully audited) |
| Ananta Bhowmik | F04–F06 | F04, F05 | F06 | SDS, Trello/Discord evidence, individual contributions; coordination and final documentation consolidation |
| Rayed Mahmud | F07–F09 | F07, F08 | F09 | UI design, Nielsen heuristics, unit testing and test coverage |
| Omar Khaium | F10–F12 | F10, F11 | F12 | Architectural pattern, code review, Git usage |

Documentation assignments describe responsibility rather than proof of exclusive authorship or completion by the assigned owner. The coordinator consolidated and revised the final Wiki sections using team evidence and source audits. Formal approval of the reduced implementation scope is not established by this record.

## 3. Member 1 — Tasnim Binte Rabbani

**Module:** Authentication and Club Management  
**Assigned features:** F01, F02, F03

### 3.1 F01 — Authentication and Role-Based Access Control

**Release status:** Integrated.

- Registration and login interfaces, password hashing and signed JWT authentication.
- Public registration with the default student role, rather than a client-selected privileged role.
- Authentication middleware, active-account verification and role-based access restrictions.
- Current identity API and local browser sign-out.
- Shared authentication functionality used by the integrated protected feature modules.

Representative source evidence: `backend/src/controllers/authController.js`, `backend/src/services/authService.js`, `backend/src/middleware/authMiddleware.js`, `backend/src/routes/authRoutes.js`, `frontend/src/pages/RegisterPage.jsx`, `frontend/src/pages/LoginPage.jsx`.

The original authentication work was reviewed through PR #6. Security findings included privileged-role assignment, JWT secret handling, inactive accounts and token error responses. Section 09 records the review findings and corrections. Profile/password update and a dedicated account activation/deactivation API are not verified in the release.

### 3.2 F02 — Club Directory and Administration

**Release status:** Integrated.

- Role-aware club directory and detail UI, keyword/category filtering and administrator visibility controls.
- Club creation and editing, administrator officer assignment and active/inactive status management.
- Controller/model validation, ownership checks and duplicate-name conflict handling.
- Membership counts and authorized roster retrieval using existing membership records.
- Earlier API routing fixes, environment-template cleanup and club-route automated tests are recorded in the original individual contribution notes.

Representative source evidence: `frontend/src/pages/ClubsPage.jsx`, `backend/src/controllers/clubController.js`, `backend/src/models/clubModel.js`, `backend/src/routes/clubRoutes.js`.

The current club workflow uses `active` and `inactive`; it does not implement the original pending/approved/rejected club-creation proposal lifecycle. Historical identifier compatibility and fallback behavior are not asserted as new runtime findings.

### 3.3 F03 — Club Membership Management

**Release status:** Future Scope. Requirements and proposed membership request, review, status tracking and leave workflows are recorded in Sections 01 and 02. The membership table exists and other modules read it, but this does not establish an implemented F03 workflow.

### 3.4 Testing, review and evidence

The original contribution notes record club-route tests for listing, filters, role/ownership restrictions, invalid identifiers, missing records and duplicate names. Authentication and club behavior are included in the integrated regression evidence; no separate final personal test total is asserted here. Tasnim also provided peer approval for F04 and F05 during individual development.

- [F01 original PR #6](https://github.com/anantabhowmik038/campusconnect/pull/6)
- [F02 original PR #12](https://github.com/anantabhowmik038/campusconnect/pull/12)
- [F04 peer review PR #7](https://github.com/anantabhowmik038/campusconnect/pull/7)
- [F05 peer review PR #8](https://github.com/anantabhowmik038/campusconnect/pull/8)
- [Shared integration PR #18](https://github.com/anantabhowmik038/campusconnect/pull/18)

Trello: F01 DONE; F02 REVIEW; F03 FUTURE SCOPE. See Section 03 for recorded checklist status and historical screenshots.

---

## 4. Member 2 — Ananta Bhowmik

**Module:** Event Management  
**Role:** Developer, Project Coordinator and Final Integration Coordinator  
**Assigned features:** F04, F05, F06

### 4.1 F04 — Event Proposal and Approval

**Release status:** Integrated through PR #18.  
**Original branch:** `feat/f04-event-proposal`  
**Original commit:** `bdbaa25a149931326b04095a2f28fb2a8727d63b`  
**Commit message:** `feat: add event proposal workflow`

Implementation contributions:

- Six REST API endpoints for creating, listing, editing, submitting and reviewing proposals.
- Officer-scoped proposal management and administrator pending-review queue.
- Draft/rejected editing, submission/resubmission and approval/rejection workflows.
- Server-side validation, role and club ownership checks, mandatory rejection note, reviewer identity and timestamp recording.
- Transactional review, row locking and submission-version protection against stale administrator decisions.
- Migration `002_event_submission_version.sql` and React proposal/review interfaces.

Testing contributions: Node.js automated tests and PostgreSQL integration tests for validation, authorization, state transitions, rejection, concurrent review and stale submissions. The historical individual result was **17 passed, 0 failed, 0 skipped**. The original implementation commit recorded 22 implementation and documentation files. The original feature PR was approved; final integration used PR #18.

Representative source evidence: `backend/src/routes/eventRoutes.js`, `backend/src/services/eventService.js`, `backend/src/models/eventModel.js`, `backend/src/validation/eventValidation.js`, `frontend/src/features/events/EventProposalsPage.jsx`, `frontend/src/features/events/EventApprovalQueuePage.jsx`.

Known limitation: approval stores `approved`; the mounted release lacks a verified publication transition to `published`. Full authenticated browser acceptance is not established solely by automated tests.

- [F04 original source commit](https://github.com/anantabhowmik038/campusconnect/commit/bdbaa25a149931326b04095a2f28fb2a8727d63b)
- [F04 original PR #7](https://github.com/anantabhowmik038/campusconnect/pull/7)
- [F04 historical test evidence](https://github.com/anantabhowmik038/campusconnect/blob/feat/f04-event-proposal/docs/F04-TEST-EVIDENCE.md)

### 4.2 F05 — Event Discovery and Filtering

**Release status:** Integrated through PR #18.  
**Original branch:** `feat/f05-event-discovery`  
**Original commit:** `e3ff4f26`  
**Commit message:** `feat: add event discovery`

Implementation contributions:

- Public event listing and detail endpoints with published-only visibility.
- Keyword search, category and date filters, sorting and pagination.
- Request validation, parameterized database queries and pagination metadata.
- React event discovery cards, event details, filters, loading/empty/error states and retry behavior.
- Integration of the shared event route namespace with F04, including reserved proposal and pending paths.

Testing contributions: historical individual result **12 passed**; testing covered discovery, filtering, published-only visibility, invalid inputs and missing event details. F05 received peer approval during original development. An earlier F04/F05 integration record reported 28 passing tests and nine live regression checks; these are historical results and are not added to the final integrated total.

Representative source evidence: `backend/src/routes/publicEventRoutes.js`, `backend/src/controllers/publicEventController.js`, `backend/src/models/publicEventModel.js`, `frontend/src/features/events/PublicEvents.jsx`.

Known limitation: discovery depends on records already marked `published`; it does not publish approved proposals. Not all original discovery/registration-availability requirements are implemented.

- [F05 original PR #8](https://github.com/anantabhowmik038/campusconnect/pull/8)
- [Historical F04/F05 integration PR #11](https://github.com/anantabhowmik038/campusconnect/pull/11)
- [Final F01/F02/F04/F05 integration PR #18](https://github.com/anantabhowmik038/campusconnect/pull/18)

### 4.3 F06 — Event Registration and Waitlist

**Release status:** Future Scope. Member 2's SRS contribution and the consolidated SRS/SDS describe registration, capacity handling, cancellation, status tracking and proposed waitlist promotion. The database schema contains registration records, but the student registration and waitlist workflows are not mounted in the release. No implementation or individual passing-test claim is made for F06.

### 4.4 Peer review contribution

Reviewed F01 through [PR #6](https://github.com/anantabhowmik038/campusconnect/pull/6), identifying four historical concerns:

1. Client-controlled privileged role assignment during registration.
2. Hardcoded JWT secret fallback.
3. Missing inactive-account validation.
4. Incorrect status handling for invalid or expired tokens.

Communicated findings and requested corrective tests through GitHub and Discord. Section 09 provides the detailed issue record and distinguishes resolved issues from remaining production-hardening work.

### 4.5 Project coordination and final integration

- Organized the shared Trello boards and Discord server, assigned tasks, communicated deadlines and coordinated peer review.
- Maintained F04/F05 task cards, evidence and documentation.
- Coordinated shared project setup and cross-feature dependencies.
- Consolidated feature branches into the main application through integration PRs #18–22, including shared authentication and routing reconciliation.
- Coordinated regression verification, frontend build and local demo data preparation.
- Corrected dashboard scope indicators to distinguish eight integrated and four Future Scope features (PR #23).
- Coordinated JSDoc setup and representative source documentation across all integrated modules (PR #24).
- Consolidated SRS, SDS and other Wiki evidence; maintained distinction between planned functionality and verified implementation.

Trello: F04 and F05 DONE (5/5 each); F06 FUTURE SCOPE. Shared INT-01 remained REVIEW in the last recorded board snapshot. See Section 03.

---
## 5. Member 3 — Rayed Mahmud

**Module:** Event Operations  
**Assigned features:** F07, F08, F09

### 5.1 F07 — QR Attendance and Check-in

**Release status:** Integrated through PR #22.

- Attendee interface for listing eligible existing registrations and requesting signed, expiring QR tickets.
- Staff event selection, QR scanning/manual ticket entry and authorized check-in.
- Server-side ticket signature, expiry, registration status, event and staff ownership validation.
- Unique attendance record per registration to prevent duplicate check-in.
- Staff attendance roster retrieval.

Representative source evidence: `backend/src/routes/attendanceRoutes.js`, `backend/src/services/attendanceService.js`, `frontend/src/features/QRAttendance.jsx`, `event_attendance` and `event_registrations` schema definitions.

Testing evidence includes ticket validity, authorization and duplicate-check-in protection in the integrated regression suite. An independent final per-member test count is not established. Existing registrations and signing configuration are required; physical camera testing and the full F06-to-F07 browser journey are not independently verified.

### 5.2 F08 — Venue Booking and Conflict Detection

**Release status:** Integrated through PR #21.

- Venue list and booking calendar with role-dependent visibility.
- Officer booking requests for authorized events and active venues.
- Time interval validation and approved-booking overlap detection.
- Administrator approval/rejection with transactional rechecking and venue locking to prevent conflicting approvals.
- React booking and review controls with schedule/status information.

Representative source evidence: `backend/src/routes/venueRoutes.js`, `backend/src/services/venueService.js`, `frontend/src/features/VenueBooking.jsx`, `venues` and `venue_bookings` schema definitions.

Testing evidence includes booking validation, authorization and conflict checks in the integrated regression suite. Pending requests can overlap; approval checks approved overlaps. A cancellation route is not mounted.

### 5.3 F09 — Volunteer Recruitment and Shifts

**Release status:** Future Scope. Proposed shift creation, browsing, applications and review are documented in the SRS/SDS. Volunteer tables exist, but the corresponding feature workflow is not integrated. No completion claim is made.

### 5.4 Documentation, testing and evidence

Assigned documentation areas: UI design, Nielsen's usability heuristics and unit testing. Final Wiki sections contain consolidated evidence; individual revision authorship and additional peer review participation are not fully verified.

- [F08 original PR #15](https://github.com/anantabhowmik038/campusconnect/pull/15)
- [F07 original PR #16](https://github.com/anantabhowmik038/campusconnect/pull/16)
- [F08 integration PR #21](https://github.com/anantabhowmik038/campusconnect/pull/21)
- [F07 integration PR #22](https://github.com/anantabhowmik038/campusconnect/pull/22)

Trello: F07 and F08 REVIEW; F09 FUTURE SCOPE. Incomplete Trello checklists remain the assigned owner's responsibility and are not marked complete by the coordinator.

## 6. Member 4 — Omar Khaium

**Module:** Communication and Analytics  
**Assigned features:** F10, F11, F12

### 6.1 F10 — Announcements and In-App Notifications

**Release status:** Integrated through PR #19.

- Public announcement listing and authenticated personal notification inbox.
- Authorized announcement creation API with club/event target validation and transactional recipient notification generation.
- Administrator direct-notification API, unread count/filter capabilities and individual/bulk mark-as-read actions.
- React announcement listing, notification inbox and read-state controls.
- PostgreSQL announcement and notification persistence with recipient-scoped access.

Representative source evidence: `backend/src/routes/communicationRoutes.js`, `backend/src/services/communicationService.js`, `frontend/src/features/communication/F10Workspace.jsx`, `announcements` and `notifications` schema definitions.

The announcement creation and direct-send operations are API capabilities; dedicated browser forms are not verified. In-app notification listing is not evidence of real-time push delivery. Testing evidence includes target validation, recipient scope and notification read behavior in the integrated regression suite.

### 6.2 F11 — Event Feedback and Ratings

**Release status:** Integrated through PR #20.

- Eligible-event selection for users with recorded attendance at completed events.
- Rating validation (integer 1–5), optional comment and single feedback record per event/user.
- Feedback creation/update, aggregate rating summary and review retrieval.
- Author deletion and administrator moderation through the API.
- React eligible-event selection, feedback form, summary and author deletion controls.

Representative source evidence: `backend/src/routes/feedbackRoutes.js`, `backend/src/services/feedbackService.js`, `frontend/src/features/feedback/F11Workspace.jsx`, `event_feedback` schema definition.

Testing evidence includes eligibility, rating validation, uniqueness and deletion authorization in the integrated regression suite. The public summary API has broader access than the browser selector; administrator moderation is API-only. Existing completed-event and attendance records are required.

### 6.3 F12 — Analytics Dashboard

**Release status:** Future Scope. The SRS/SDS contain proposed club/event statistics and scoped reporting. The shared application status dashboard is not the planned analytics feature. No F12 implementation or passing-test claim is made.

### 6.4 Documentation, review and evidence

Assigned documentation areas: architectural pattern, code review and Git usage. Original PRs #9 and #10 have recorded review/correction history. Additional review of Tasnim's feature was assigned in the original contribution record but completion is not independently established. No individual final test count is asserted.

- [F10 original PR #9](https://github.com/anantabhowmik038/campusconnect/pull/9)
- [F11 original PR #10](https://github.com/anantabhowmik038/campusconnect/pull/10)
- [F10 integration PR #19](https://github.com/anantabhowmik038/campusconnect/pull/19)
- [F11 integration PR #20](https://github.com/anantabhowmik038/campusconnect/pull/20)

Trello: F10 and F11 DONE; F12 FUTURE SCOPE.

---

## 7. Individual Contribution Traceability

| Feature | Owner | Original PR | Final integration | Status |
|---|---|---|---|---|
| F01 | Tasnim | #6 | #18 | Integrated |
| F02 | Tasnim | #12 | #12 / #18 | Integrated |
| F03 | Tasnim | Not established | — | Future Scope |
| F04 | Ananta | #7 | #18 | Integrated |
| F05 | Ananta | #8 | #18 | Integrated |
| F06 | Ananta | Not established | — | Future Scope |
| F07 | Rayed | #16 | #22 | Integrated |
| F08 | Rayed | #15 | #21 | Integrated |
| F09 | Rayed | Not established | — | Future Scope |
| F10 | Omar | #9 | #19 | Integrated |
| F11 | Omar | #10 | #20 | Integrated |
| F12 | Omar | Not established | — | Future Scope |

The original feature PRs establish development traceability, while integration PRs record shared reconciliation work. The integration coordinator's commits must not be treated as sole authorship of features originally developed by other members.

## 8. Shared Integration and Quality Evidence

| Evidence | Recorded result |
|---|---|
| Integrated features | 8 of 12 |
| Future Scope | 4 of 12 |
| Historical F04 individual tests | 17 passed |
| Historical F05 individual tests | 12 passed |
| Final recorded integrated backend tests | 73 passed, 0 failed, 0 skipped |
| PostgreSQL integration suites | F04, F05, F07, F08, F11; integrated run also included F10 tests |
| Frontend production build | Passed |
| JSDoc | Generated successfully; representative coverage across eight modules |
| Code coverage percentage | Not measured |
| Independent approval of every integration PR | Not established |
| Full final authenticated browser demonstration | Not fully verified |

The 73-test total is a shared regression result, not a per-member count. Historical feature tests overlap with later regression tests and must not be summed with that total. Tests were not rerun for this contribution-document update.

### 8.1 Shared integration references

| PR | Purpose |
|---|---|
| [#18](https://github.com/anantabhowmik038/campusconnect/pull/18) | F01/F02/F04/F05 shared integration |
| [#19](https://github.com/anantabhowmik038/campusconnect/pull/19) | F10 integration |
| [#20](https://github.com/anantabhowmik038/campusconnect/pull/20) | F11 integration |
| [#21](https://github.com/anantabhowmik038/campusconnect/pull/21) | F08 integration |
| [#22](https://github.com/anantabhowmik038/campusconnect/pull/22) | F07 integration |
| [#23](https://github.com/anantabhowmik038/campusconnect/pull/23) | Dashboard scope correction |
| [#24](https://github.com/anantabhowmik038/campusconnect/pull/24) | JSDoc documentation |

## 9. Documentation and Collaboration Evidence

| Evidence area | Supporting record |
|---|---|
| Requirements and design | Wiki Sections 01–02; original individual requirements/design contributions where available |
| Trello and Discord | Section 03; board snapshot, individual cards, review and deadline communications |
| Architecture and coding rules | Sections 04–05; verified source examples |
| Source documentation | Section 06; generated JSDoc and source references |
| UI and usability | Sections 07–08; screenshots and inspection findings |
| Code review | Section 09; review findings and fixes |
| Git usage | Section 10; feature branches, commits and pull requests |
| Unit testing | Section 11; recorded test results and representative cases |
| Individual F04/F05 evidence | Individual feature Wiki pages and original PRs |

Existing screenshots in these sections are cross-referenced instead of duplicating all image evidence. Assigned documentation ownership is not proof of exclusive writing or review activity.

## 10. Limitations and Remaining Verification

- F03, F06, F09 and F12 are deferred; their design documentation does not establish implementation.
- F01 profile/password updates, original F02 club-approval workflow and approved-to-published event transition remain unimplemented or unverified.
- F07 and F11 depend on existing registration, attendance and event-status records; F10 has API-only creation capabilities.
- Some integrated feature Trello checklists remain incomplete; full shared demonstration checklist is not reconciled.
- Independent peer approval was not established for every integration PR; complete individual commit-author statistics and Wiki revision authorship were not audited for this update.
- No new runtime tests, live GitHub author audit or full browser demonstration were performed specifically for this contribution record.

## 11. Conclusion

All four team members have two assigned features represented in the integrated release. The remaining assigned features are preserved as proposed designs. Original feature pull requests, source references, historical test evidence and shared integration records provide a traceable account of each member's technical contribution without assigning unsupported personal test totals or claiming completion of deferred features. The coordinator's project-management, integration and documentation consolidation work is recorded separately from original feature ownership.

## 12. References

- [CampusConnect repository](https://github.com/anantabhowmik038/campusconnect)
- [Verified baseline](https://github.com/anantabhowmik038/campusconnect/tree/825c3d4a8a5291ba6882e61953e6b7709e2a8502)
- [Main commit history](https://github.com/anantabhowmik038/campusconnect/commits/main/)
- [Pull request history](https://github.com/anantabhowmik038/campusconnect/pulls?q=is%3Apr)
- [Project Wiki](https://github.com/anantabhowmik038/campusconnect/wiki)
- Existing individual contribution record and Sections 01–11; source audit at the recorded baseline.
