# 01 — Software Requirements Specification (SRS)

**Project:** CampusConnect — Campus Event & Club Management System  
**Course:** CSE451 — Software Engineering  
**Version:** 1.0 — release-aligned documentation revision  
**Date:** November 28, 2026  
**Prepared by:** CampusConnect project team  
**Documentation Coordinator:** Ananta Bhowmik  
**Status:** Compiled for submission; formal team/faculty approval not verified  
**Implementation evidence baseline:** `main` at `825c3d4`

## Revision History

| Author | Date | Reason for changes | Version | Approval |
|---|---|---|---|---|
| CampusConnect project team | Earlier requirements phase | Original twelve-feature scope and feature allocation | Initial draft | Not verified |
| Ananta Bhowmik | November 8, 2026 | Member 2 F04–F06 contribution | Member 2 review draft | Not verified |
| Documentation coordinator | November 28, 2026 | Consolidate four-member requirements and reconcile with SDS and current release | 1.0 | Not verified |

## 1. Introduction

### 1.1 Purpose

This specification defines the intended functional and nonfunctional requirements of CampusConnect, a university club and event management web application. It is a baseline for design, implementation, testing, maintenance and academic evaluation. It retains all twelve originally planned features and separately identifies the eight integrated features and four deferred features. Integration does not imply that every original requirement has been fulfilled.

### 1.2 Document Conventions

- F01–F12 identify feature groups; FR-UCxx identifies a functional requirement aligned with the SDS use case UCxx. NFR identifiers denote quality requirements. REQ-G identifiers preserve original requirements not fully implemented in the release.
- “Shall” describes required behavior; Given–When–Then confirmations are acceptance conditions, not claims of executed tests.
- **I** indicates source-verified integrated behavior; **A** indicates API-only or broader API capability; **P** indicates proposed design; **Gap** indicates an original requirement not fulfilled in the current release.
- Changes from earlier requirements are recorded in Section 7 and Appendix D rather than silently removed. This is a clean consolidated revision, not a color-coded redline of the original document.

### 1.3 Intended Audience and Reading Suggestions

| Stakeholder ID | Stakeholder | Intended use |
|---|---|---|
| S-01 | Faculty evaluator | Assess scope, requirements, acceptance criteria and traceability |
| S-02 | Development team | Understand functionality, roles, dependencies and constraints |
| S-03 | Testers | Derive positive, negative and boundary test cases |
| S-04 | Project coordinator | Track ownership, risks, scope and delivery |
| S-05 | Students and club officers | Understand intended services and limitations |
| S-06 | Campus administrators | Understand administrative rules and authorization |

Read Sections 1–2 for the overview, Sections 3–4 for interfaces and domain data, Section 5 for functional behavior, Section 6 for quality requirements and Section 7 for release reconciliation.

### 1.4 Product Scope

CampusConnect aims to centralize club discovery, event planning, participation, venue coordination and communication. Its objectives are to reduce fragmented manual coordination, improve access to campus activity information, enforce role-based permissions and maintain consistent records. The original product includes twelve feature groups. The current course-project release integrates eight; F03, F06, F09 and F12 are deferred. No claim is made that the reduced scope has received faculty approval.

### 1.5 References

- Faculty-provided 14-page SRS template, *SRS (1) (1)(1).pdf*, sections 1–7 and appendices; author/version not specified in the supplied template.
- Faculty-provided *SW_ENG_SRS Content.pdf*, four pages, functional requirements in user-story format with confirmation.
- *CampusConnect — Member 2 SRS Contribution*, Ananta Bhowmik, November 8, 2026, review draft (F04–F06).
- Earlier Section 01 Wiki requirements for F01–F03, supplied November 28, 2026.
- [CampusConnect GitHub repository](https://github.com/anantabhowmik038/campusconnect) and [verified revision](https://github.com/anantabhowmik038/campusconnect/tree/825c3d4).
- [CampusConnect Wiki](https://github.com/anantabhowmik038/campusconnect/wiki), Sections 02–11; source audit and design references.
- Repository documents: `docs/API-CONTRACTS-V1.md`, `docs/AUTH-RBAC-CONTRACT.md`, `docs/DATABASE-SCHEMA-V1.md`, `docs/TEAM-DEVELOPMENT-GUIDE.md`.

## 2. Overall Description

### 2.1 Product Perspective

CampusConnect is a new self-contained course-project web application. It uses a browser client, a modular Express backend and PostgreSQL. It does not claim integration with an existing university identity provider, payment gateway or production campus information system.

### 2.2 Product Functions

| Feature ID | Function | Responsible member | Release status | SDS use cases |
|---|---|---|---|---|
| F01 | User Authentication and Role-Based Access Control | Tasnim Binte Rabbani | Integrated (see gaps) | UC01–UC04 |
| F02 | Club Directory and Administration | Tasnim Binte Rabbani | Integrated (see gaps) | UC05–UC08 |
| F03 | Club Membership Management | Tasnim Binte Rabbani | Proposed / Future Scope | UC09–UC10 |
| F04 | Event Proposal and Approval | Ananta Bhowmik | Integrated (see gaps) | UC11–UC15 |
| F05 | Event Discovery and Advanced Filtering | Ananta Bhowmik | Integrated (see gaps) | UC16–UC17 |
| F06 | Event Registration and Waitlist Management | Ananta Bhowmik | Proposed / Future Scope | UC18–UC20 |
| F07 | QR-Based Event Attendance | Rayed Mahmud | Integrated (see gaps) | UC21–UC23 |
| F08 | Venue Booking and Conflict Detection | Rayed Mahmud | Integrated (see gaps) | UC24–UC26 |
| F09 | Volunteer Recruitment and Shift Assignment | Rayed Mahmud | Proposed / Future Scope | UC27–UC29 |
| F10 | Announcements and In-App Notifications | Omar Khaium | Integrated (see gaps) | UC30–UC34 |
| F11 | Post-Event Feedback and Ratings | Omar Khaium | Integrated (see gaps) | UC35–UC37 |
| F12 | Club and Event Analytics Dashboard | Omar Khaium | Proposed / Future Scope | UC38 |

### 2.3 User Classes and Characteristics

| User class | Characteristics and needs |
|---|---|
| Public visitor | Needs public club, event and announcement information, signup and login; no privileged access. |
| Student | Authenticated user requiring personal participation records, attendance tickets, notifications and eligible feedback. Membership, registration and volunteering are planned. |
| Club officer | Authenticated user responsible for authorized club information, proposals, venue requests, attendance and communication. Planned responsibilities include membership and volunteer review. |
| Campus administrator | Authorized user responsible for club administration, event and venue reviews, attendance oversight and communication. Proposed analytics and membership oversight remain deferred. |

### 2.4 Operating Environment

The current development environment uses Windows, Node.js v24.18.0, npm 11.16.0, React with Vite 8.3.8, Express and PostgreSQL. A modern browser and network access to the application server are required. The local frontend and backend use ports 5173 and 5000 respectively. These are development settings, not mandatory production port assignments. Mobile and cross-browser compatibility remain requirements rather than fully verified release properties.

### 2.5 Design and Implementation Constraints

- Four-person student team, academic deadline and shared relational schema.
- React/Vite, Express/Node.js, PostgreSQL, Git and GitHub form the selected stack.
- REST-style JSON communication; server-side role and ownership checks are required.
- The application must preserve database integrity and avoid exposing credentials.
- The current implementation does not include a production deployment or full university identity integration verified by this audit.

### 2.6 User Documentation

The project provides repository setup guidance, GitHub Wiki design and UI evidence, feature testing documentation, and generated JSDoc for representative backend functions. A comprehensive end-user manual and production operations manual have not been verified. Refer to Sections 06, 07 and 11 of the Wiki.

### 2.7 Assumptions and Dependencies

- Campus roles and club assignments are assumed to be provisioned by authorized processes; public signup must not grant privileged roles.
- Database migrations and valid local configuration are prerequisites to persistent operation.
- F04 depends on F01 authorization and F02 club ownership. Publication rules, venue approval as a publication gate and registration deadlines require team confirmation.
- F07 requires existing registrations; F11 requires recorded attendance and completed events. F10 recipient selection uses existing membership or registration data.
- Camera access is optional for scanning where manual token entry is available; browser permissions and hardware availability affect scanning.
- F03, F06, F09 and F12 require future implementation. No external payment or email delivery service is assumed.

## 3. External Interface Requirements

### 3.1 User Interfaces

The system shall provide clear navigation, role-appropriate controls, labeled forms, understandable validation feedback and status indicators. The intended interfaces include authentication, club directory and administration, membership management, proposal creation and review, public discovery, registration/waitlist, attendance, venue booking, volunteer management, announcements, notifications, feedback and analytics. Deferred interfaces are requirements, not release evidence. Actual screens and usability findings are documented in Wiki Sections 07 and 08.

### 3.2 Hardware Interfaces

The system shall operate on a browser-capable computer or mobile device. QR scanning may use a device camera through browser permissions; manual ticket input is an alternative. No dedicated QR reader or specialized hardware is required by the verified design. Physical camera testing has not been fully verified.

### 3.3 Software Interfaces

| Interface | Required interaction |
|---|---|
| React browser client / Express | Exchange JSON requests and responses through documented REST endpoints |
| Authentication middleware | Verify bearer JWTs and enforce required role and ownership restrictions |
| PostgreSQL | Store relational data using parameterized queries and transactions where needed |
| Browser storage | Maintain local session data and remove it on local sign-out |
| Browser camera | Capture QR input when permission and supported hardware are available |

The verified endpoint inventory and database design are documented in SDS Sections 7–8. The four deferred features have proposed contracts, not mounted API claims.

### 3.4 Communications Interfaces

HTTP-based API communication shall use JSON and bearer authorization for protected operations. Error responses shall communicate invalid inputs, authentication failures, forbidden access, missing resources and conflicts. Production transport shall use HTTPS; local development HTTP does not establish production encryption. In-app notifications are stored and retrieved through the API; external email, SMS and push delivery are not verified requirements of the release.

## 4. Domain Model

The domain consists of users, clubs, memberships, events, registrations, attendance, venues, venue bookings, volunteer shifts/applications, announcements, notifications and feedback. These are the thirteen tables in the tracked schema; some are dependencies or planned-feature data rather than complete functionality.

| Entity | Principal relationship / responsibility |
|---|---|
| users | Identity and roles; owns participation and administrative actions |
| clubs | Assigned officer; hosts events and membership records |
| club_memberships | Associates user and club; proposed membership workflow |
| events | Belongs to club; proposal, review, publication and event data |
| event_registrations | Associates event and user; proposed registration/waitlist workflow |
| event_attendance | At most one attendance record per registration |
| venues | Location, capacity and availability |
| venue_bookings | Associates venue and event with requested interval and review |
| volunteer_shifts | Event-specific staffing demand; proposed |
| volunteer_applications | User application for shift; proposed |
| announcements | Club or event communication |
| notifications | Recipient-specific message and read state |
| event_feedback | One rating/comment record per event and user |

The verified ER model, cardinalities, keys and constraints are provided in SDS Section 7. F12 is a proposed aggregation of existing data, not a verified separate table. The complete use case diagrams, state models and DFD Level 0 are in SDS Sections 4–6.

## 5. System Features (Use Cases)

Functional requirements are expressed as user stories with observable Given–When–Then confirmations, followed by brief use case narratives in the faculty's actor-action/system-response form. The UC identifiers are aligned to the consolidated SDS; earlier individual identifiers are mapped in Section 7. Status labels describe source inspection, not independent acceptance-test execution. For proposed features, the behavior and confirmation are design targets requiring implementation and approval.

### 5.1 F01 — User Authentication and Role-Based Access Control

**Responsible member:** Tasnim Binte Rabbani  
**Release scope:** Integrated, with requirement-level limitations where noted

#### UC01 — Register

**Requirement ID:** FR-UC01  
**User story:** As a visitor, I want to register a student account, so that I can access campus services.  
**Confirmation:** Given valid unique email, name and password, when I submit registration, then a student account is created, the password is hashed and privileged role input cannot elevate permissions.  
**Brief description:** Register within F01.  
**Primary actor:** Visitor.  
**Business trigger and preconditions:** Visitor submits name, email and password.  
**Assumptions:** Applicable authorization, valid input and required data are available; proposed policies remain subject to agreement.

| Line | System Actor Action | System Response |
|---|---|---|
| 1 | Actor initiates the action: submit registration. | System normalizes email, checks duplication, hashes the password, creates a student and returns a JWT and user data. Browser stores the session. |

**Postcondition:** A student account is created, the password is hashed and privileged role input cannot elevate permissions.  
**Alternate / exception flow (AF1, at basic-flow line 1):** Missing fields → 400. Existing email → 409. A submitted role does not change the student role. The operation terminates with the relevant result or may be retried after correction; unsuccessful requests must not commit invalid changes.  
**Business and data rules:** Valid unique email, name and password; see Sections 4 and 6 and the corresponding SDS narrative for data constraints and authorization.  
**Status and source:** **I** · `B/controllers/authController.js:7–43`, `F/pages/RegisterPage.jsx:20–41`.  
**Design / screen reference:** SDS Section 3 (UC01) and Wiki Section 07 for available implemented interfaces; proposed or API-only actions do not imply an available screen.

#### UC02 — Sign in

**Requirement ID:** FR-UC02  
**User story:** As a registered user, I want to sign in, so that I can access authorized functions.  
**Confirmation:** Given an active account and correct credentials, when I submit login, then a signed token and user information are returned.  
**Brief description:** Sign in within F01.  
**Primary actor:** Registered user.  
**Business trigger and preconditions:** Account holder submits email and password from the public login page.  
**Assumptions:** Applicable authorization, valid input and required data are available; proposed policies remain subject to agreement.

| Line | System Actor Action | System Response |
|---|---|---|
| 1 | Actor initiates the action: submit login. | System verifies the account and password, issues a JWT and returns user data. Browser stores both. |

**Postcondition:** A signed token and user information are returned.  
**Alternate / exception flow (AF1, at basic-flow line 1):** Missing fields → 400. Wrong credentials → 401. Inactive account → 403. The operation terminates with the relevant result or may be retried after correction; unsuccessful requests must not commit invalid changes.  
**Business and data rules:** An active account and correct credentials; see Sections 4 and 6 and the corresponding SDS narrative for data constraints and authorization.  
**Status and source:** **I** · `B/controllers/authController.js:47–84`, `F/pages/LoginPage.jsx:17–34`.  
**Design / screen reference:** SDS Section 3 (UC02) and Wiki Section 07 for available implemented interfaces; proposed or API-only actions do not imply an available screen.

#### UC03 — Read current identity

**Requirement ID:** FR-UC03  
**User story:** As an authenticated user, I want to retrieve my current identity, so that I can confirm my authorized identity.  
**Confirmation:** Given a valid bearer token, when I request my identity, then only my current account is returned.  
**Brief description:** Read current identity within F01.  
**Primary actor:** Authenticated user.  
**Business trigger and preconditions:** Authenticated account requests `/me` with a bearer token.  
**Assumptions:** Applicable authorization, valid input and required data are available; proposed policies remain subject to agreement.

| Line | System Actor Action | System Response |
|---|---|---|
| 1 | Actor initiates the action: request my identity. | Middleware verifies identity. Route looks up and returns the account. |

**Postcondition:** Only my current account is returned.  
**Alternate / exception flow (AF1, at basic-flow line 1):** Invalid token or missing account during verification → 401. Inactive account → 403. Route also has a 404 for a missing result. The operation terminates with the relevant result or may be retried after correction; unsuccessful requests must not commit invalid changes.  
**Business and data rules:** A valid bearer token; see Sections 4 and 6 and the corresponding SDS narrative for data constraints and authorization.  
**Status and source:** **A** · `B/routes/authRoutes.js:11–17`, `B/middleware/authMiddleware.js:22–68`.  
**Design / screen reference:** SDS Section 3 (UC03) and Wiki Section 07 for available implemented interfaces; proposed or API-only actions do not imply an available screen.

#### UC04 — Sign out locally

**Requirement ID:** FR-UC04  
**User story:** As a signed-in user, I want to sign out, so that I can end my local session.  
**Confirmation:** Given a stored browser session, when I select sign out, then the browser removes its stored token and user information.  
**Brief description:** Sign out locally within F01.  
**Primary actor:** Signed-in user.  
**Business trigger and preconditions:** Signed-in user selects sign out on the clubs page.  
**Assumptions:** Applicable authorization, valid input and required data are available; proposed policies remain subject to agreement.

| Line | System Actor Action | System Response |
|---|---|---|
| 1 | Actor initiates the action: select sign out. | Browser removes the stored token and user. Local session ends. |

**Postcondition:** The browser removes its stored token and user information.  
**Alternate / exception flow (AF1, at basic-flow line 1):** No logout HTTP request is sent. Token expiry remains independent of the browser action. The operation terminates with the relevant result or may be retried after correction; unsuccessful requests must not commit invalid changes.  
**Business and data rules:** A stored browser session; see Sections 4 and 6 and the corresponding SDS narrative for data constraints and authorization.  
**Status and source:** **I, browser** · `F/pages/ClubsPage.jsx:133–134`, `B/routes/authRoutes.js:8–17`.  
**Design / screen reference:** SDS Section 3 (UC04) and Wiki Section 07 for available implemented interfaces; proposed or API-only actions do not imply an available screen.

### 5.2 F02 — Club Directory and Administration

**Responsible member:** Tasnim Binte Rabbani  
**Release scope:** Integrated, with requirement-level limitations where noted

#### UC05 — Browse clubs

**Requirement ID:** FR-UC05  
**User story:** As a visitor, I want to browse and search clubs, so that I can find relevant clubs.  
**Confirmation:** Given active clubs exist, when I search or filter the directory, then matching visible clubs are returned.  
**Brief description:** Browse clubs within F02.  
**Primary actor:** Visitor.  
**Business trigger and preconditions:** Visitor or signed-in user opens the directory, optionally entering search or category filters.  
**Assumptions:** Applicable authorization, valid input and required data are available; proposed policies remain subject to agreement.

| Line | System Actor Action | System Response |
|---|---|---|
| 1 | Actor initiates the action: search or filter the directory. | System reads matching clubs. Browser displays results. |

**Postcondition:** Matching visible clubs are returned.  
**Alternate / exception flow (AF1, at basic-flow line 1):** Administrator can request `includeAll`. Results may be empty. A supplied invalid bearer token can fail optional authentication. The operation terminates with the relevant result or may be retried after correction; unsuccessful requests must not commit invalid changes.  
**Business and data rules:** Active clubs exist; see Sections 4 and 6 and the corresponding SDS narrative for data constraints and authorization.  
**Status and source:** **I** · `B/routes/clubRoutes.js:16–25`, `B/controllers/clubController.js:31–60`, `F/pages/ClubsPage.jsx:108–113`.  
**Design / screen reference:** SDS Section 3 (UC05) and Wiki Section 07 for available implemented interfaces; proposed or API-only actions do not imply an available screen.

#### UC06 — View club details

**Requirement ID:** FR-UC06  
**User story:** As a visitor, I want to view club details, so that I can understand a club.  
**Confirmation:** Given a visible club exists, when I select it, then its permitted details are returned.  
**Brief description:** View club details within F02.  
**Primary actor:** Visitor.  
**Business trigger and preconditions:** Visitor or signed-in user selects a club.  
**Assumptions:** Applicable authorization, valid input and required data are available; proposed policies remain subject to agreement.

| Line | System Actor Action | System Response |
|---|---|---|
| 1 | Actor initiates the action: select it. | System reads the club and returns role-appropriate detail. Authorized viewers may see member records. |

**Postcondition:** Its permitted details are returned.  
**Alternate / exception flow (AF1, at basic-flow line 1):** Invalid ID → 400. Missing or hidden inactive club → 404. The operation terminates with the relevant result or may be retried after correction; unsuccessful requests must not commit invalid changes.  
**Business and data rules:** A visible club exists; see Sections 4 and 6 and the corresponding SDS narrative for data constraints and authorization.  
**Status and source:** **I** · `B/controllers/clubController.js:65–112`, `F/pages/ClubsPage.jsx:154–156`.  
**Design / screen reference:** SDS Section 3 (UC06) and Wiki Section 07 for available implemented interfaces; proposed or API-only actions do not imply an available screen.

#### UC07 — Create club

**Requirement ID:** FR-UC07  
**User story:** As a club officer, I want to create a club record, so that I can make club information available.  
**Confirmation:** Given authorized officer and valid unique details, when I submit club details, then the current release creates a valid club record.  
**Brief description:** Create club within F02.  
**Primary actor:** Club officer.  
**Business trigger and preconditions:** Officer or administrator submits club details.  
**Assumptions:** Applicable authorization, valid input and required data are available; proposed policies remain subject to agreement.

| Line | System Actor Action | System Response |
|---|---|---|
| 1 | Actor initiates the action: submit club details. | System validates the fields and creates the club. An administrator may specify the officer and status. |

**Postcondition:** The current release creates a valid club record.  
**Alternate / exception flow (AF1, at basic-flow line 1):** Invalid details or officer → 400. Wrong role → 403. Duplicate name → 409. The operation terminates with the relevant result or may be retried after correction; unsuccessful requests must not commit invalid changes.  
**Business and data rules:** Authorized officer and valid unique details; see Sections 4 and 6 and the corresponding SDS narrative for data constraints and authorization.  
**Status and source:** **I** · `B/controllers/clubController.js:130–212`, `F/pages/ClubsPage.jsx:189–193`.  
**Design / screen reference:** SDS Section 3 (UC07) and Wiki Section 07 for available implemented interfaces; proposed or API-only actions do not imply an available screen.

#### UC08 — Update club or change status

**Requirement ID:** FR-UC08  
**User story:** As an authorized club manager, I want to update club information, so that I can keep club data accurate.  
**Confirmation:** Given an assigned officer or administrator and an existing club, when I submit permitted changes, then allowed fields are saved; only an administrator can change restricted status or officer assignment.  
**Brief description:** Update club or change status within F02.  
**Primary actor:** Authorized club manager.  
**Business trigger and preconditions:** Assigned officer or administrator submits edits to an existing club.  
**Assumptions:** Applicable authorization, valid input and required data are available; proposed policies remain subject to agreement.

| Line | System Actor Action | System Response |
|---|---|---|
| 1 | Actor initiates the action: submit permitted changes. | System checks ownership and saves changes. Administrator may update status or officer assignment. |

**Postcondition:** Allowed fields are saved; only an administrator can change restricted status or officer assignment.  
**Alternate / exception flow (AF1, at basic-flow line 1):** Wrong actor or restricted field → 403. Missing club → 404. Invalid fields → 400. Duplicate name → 409. The operation terminates with the relevant result or may be retried after correction; unsuccessful requests must not commit invalid changes.  
**Business and data rules:** An assigned officer or administrator and an existing club; see Sections 4 and 6 and the corresponding SDS narrative for data constraints and authorization.  
**Status and source:** **I** · `B/controllers/clubController.js:219–324`, `F/pages/ClubsPage.jsx:248–256`.  
**Design / screen reference:** SDS Section 3 (UC08) and Wiki Section 07 for available implemented interfaces; proposed or API-only actions do not imply an available screen.

### 5.3 F03 — Club Membership Management

**Responsible member:** Tasnim Binte Rabbani  
**Release scope:** Proposed / Future Scope

#### UC09 — Apply, track or leave membership

**Requirement ID:** FR-UC09  
**User story:** As a student, I want to apply for, track or leave membership, so that I can manage club participation.  
**Confirmation:** Given an eligible club and an authenticated student, when I request membership or perform a permitted membership action, then the proposed workflow stores and returns the correct membership status.  
**Brief description:** Apply, track or leave membership within F03.  
**Primary actor:** Student.  
**Business trigger and preconditions:** **Proposed.** Student selects a club or opens an existing membership. Officer or administrator supports the later decision.  
**Assumptions:** Applicable authorization, valid input and required data are available; proposed policies remain subject to agreement.

| Line | System Actor Action | System Response |
|---|---|---|
| 1 | Actor initiates the action: request membership or perform a permitted membership action. | Student submits a request, sees its status and may leave an approved membership under the proposed workflow. |

**Postcondition:** The proposed workflow stores and returns the correct membership status.  
**Alternate / exception flow (AF1, at basic-flow line 1):** Existing membership requires duplicate/reapplication policy. Missing club or unauthorized access would stop the action. The operation terminates with the relevant result or may be retried after correction; unsuccessful requests must not commit invalid changes.  
**Business and data rules:** An eligible club and an authenticated student; see Sections 4 and 6 and the corresponding SDS narrative for data constraints and authorization.  
**Status and source:** **P** · `docs/API-CONTRACTS-V1.md:39–42`, `docs/DATABASE-SCHEMA-V1.md:114–141`, `docs/images/state-diagram.jpeg`.  
**Design / screen reference:** SDS Section 3 (UC09) and Wiki Section 07 for available implemented interfaces; proposed or API-only actions do not imply an available screen.

#### UC10 — Review membership request

**Requirement ID:** FR-UC10  
**User story:** As a club officer, I want to review membership requests, so that I can manage club membership.  
**Confirmation:** Given a pending request and authorized reviewer, when I approve or reject it, then the proposed workflow records the decision and makes the new status available.  
**Brief description:** Review membership request within F03.  
**Primary actor:** Club officer.  
**Business trigger and preconditions:** **Proposed.** Assigned officer or administrator opens pending requests. Student is the applicant.  
**Assumptions:** Applicable authorization, valid input and required data are available; proposed policies remain subject to agreement.

| Line | System Actor Action | System Response |
|---|---|---|
| 1 | Actor initiates the action: approve or reject it. | Reviewer chooses approval or rejection and records the decision. Applicant can read the resulting status. |

**Postcondition:** The proposed workflow records the decision and makes the new status available.  
**Alternate / exception flow (AF1, at basic-flow line 1):** Reject is an alternative outcome. Wrong club, missing request or already-decided request would block review. The operation terminates with the relevant result or may be retried after correction; unsuccessful requests must not commit invalid changes.  
**Business and data rules:** A pending request and authorized reviewer; see Sections 4 and 6 and the corresponding SDS narrative for data constraints and authorization.  
**Status and source:** **P** · `docs/API-CONTRACTS-V1.md:39–42`, `docs/DATABASE-SCHEMA-V1.md:114–141`.  
**Design / screen reference:** SDS Section 3 (UC10) and Wiki Section 07 for available implemented interfaces; proposed or API-only actions do not imply an available screen.

### 5.4 F04 — Event Proposal and Approval

**Responsible member:** Ananta Bhowmik  
**Release scope:** Integrated, with requirement-level limitations where noted

#### UC11 — List own proposals

**Requirement ID:** FR-UC11  
**User story:** As a club officer, I want to list my event proposals, so that I can monitor my submissions.  
**Confirmation:** Given an authenticated assigned officer, when I open My Proposals, then the system returns only the permitted proposal page.  
**Brief description:** List own proposals within F04.  
**Primary actor:** Club officer.  
**Business trigger and preconditions:** Club officer opens My Proposals.  
**Assumptions:** Applicable authorization, valid input and required data are available; proposed policies remain subject to agreement.

| Line | System Actor Action | System Response |
|---|---|---|
| 1 | Actor initiates the action: open My Proposals. | System validates pagination and returns the officer-scoped page. Data stays unchanged. |

**Postcondition:** The system returns only the permitted proposal page.  
**Alternate / exception flow (AF1, at basic-flow line 1):** Empty result is valid. Invalid page → 400. Wrong role → 403. The operation terminates with the relevant result or may be retried after correction; unsuccessful requests must not commit invalid changes.  
**Business and data rules:** An authenticated assigned officer; see Sections 4 and 6 and the corresponding SDS narrative for data constraints and authorization.  
**Status and source:** **I** · `B/routes/eventRoutes.js:22`, `B/services/eventService.js:114–117`, `F/features/events/EventProposalsPage.jsx:5–20`.  
**Design / screen reference:** SDS Section 3 (UC11) and Wiki Section 07 for available implemented interfaces; proposed or API-only actions do not imply an available screen.

#### UC12 — Create or edit proposal

**Requirement ID:** FR-UC12  
**User story:** As a club officer, I want to create or edit an event proposal, so that I can prepare valid event details.  
**Confirmation:** Given an authorized officer and active assigned club, when I save valid proposal details, then a draft is created or an editable draft or rejected proposal is updated.  
**Brief description:** Create or edit proposal within F04.  
**Primary actor:** Club officer.  
**Business trigger and preconditions:** Assigned officer saves a new proposal or edits an existing draft or rejection.  
**Assumptions:** Applicable authorization, valid input and required data are available; proposed policies remain subject to agreement.

| Line | System Actor Action | System Response |
|---|---|---|
| 1 | Actor initiates the action: save valid proposal details. | System validates proposal details and saves a draft or updates the editable fields. |

**Postcondition:** A draft is created or an editable draft or rejected proposal is updated.  
**Alternate / exception flow (AF1, at basic-flow line 1):** Wrong owner or disallowed club → 403. Unknown event → 404. Invalid fields → 400. Invalid edit state → 409. The operation terminates with the relevant result or may be retried after correction; unsuccessful requests must not commit invalid changes.  
**Business and data rules:** An authorized officer and active assigned club; see Sections 4 and 6 and the corresponding SDS narrative for data constraints and authorization.  
**Status and source:** **I** · `B/routes/eventRoutes.js:21,24`, `B/services/eventService.js:51–77`, `F/features/events/EventProposalsPage.jsx:12–20`.  
**Design / screen reference:** SDS Section 3 (UC12) and Wiki Section 07 for available implemented interfaces; proposed or API-only actions do not imply an available screen.

#### UC13 — Submit proposal

**Requirement ID:** FR-UC13  
**User story:** As a club officer, I want to submit or resubmit a proposal, so that I can request administrative review.  
**Confirmation:** Given an owned draft or rejected proposal, when I submit it, then the proposal becomes pending and its submission version increments.  
**Brief description:** Submit proposal within F04.  
**Primary actor:** Club officer.  
**Business trigger and preconditions:** Assigned officer submits a draft or rejected proposal.  
**Assumptions:** Applicable authorization, valid input and required data are available; proposed policies remain subject to agreement.

| Line | System Actor Action | System Response |
|---|---|---|
| 1 | Actor initiates the action: submit it. | System locks the event, sets `pending`, increments `submission_version` and clears earlier review data. Administrator can now review it. |

**Postcondition:** The proposal becomes pending and its submission version increments.  
**Alternate / exception flow (AF1, at basic-flow line 1):** Nonempty request body → 400. Wrong owner → 403. Unknown event → 404. Wrong state → 409. The operation terminates with the relevant result or may be retried after correction; unsuccessful requests must not commit invalid changes.  
**Business and data rules:** An owned draft or rejected proposal; see Sections 4 and 6 and the corresponding SDS narrative for data constraints and authorization.  
**Status and source:** **I** · `B/services/eventService.js:80–90`, `B/models/eventModel.js:67–73`, `F/features/events/EventProposalsPage.jsx:20`.  
**Design / screen reference:** SDS Section 3 (UC13) and Wiki Section 07 for available implemented interfaces; proposed or API-only actions do not imply an available screen.

#### UC14 — Read pending queue

**Requirement ID:** FR-UC14  
**User story:** As a campus administrator, I want to view pending proposals, so that I can identify events awaiting review.  
**Confirmation:** Given an authenticated administrator, when I open the pending queue, then the system returns pending proposals with pagination.  
**Brief description:** Read pending queue within F04.  
**Primary actor:** Campus administrator.  
**Business trigger and preconditions:** Campus administrator opens the approval queue.  
**Assumptions:** Applicable authorization, valid input and required data are available; proposed policies remain subject to agreement.

| Line | System Actor Action | System Response |
|---|---|---|
| 1 | Actor initiates the action: open the pending queue. | System validates pagination and returns pending proposals with the fields needed for review. |

**Postcondition:** The system returns pending proposals with pagination.  
**Alternate / exception flow (AF1, at basic-flow line 1):** An empty queue is valid. Wrong role → 403. Invalid pagination → 400. The operation terminates with the relevant result or may be retried after correction; unsuccessful requests must not commit invalid changes.  
**Business and data rules:** An authenticated administrator; see Sections 4 and 6 and the corresponding SDS narrative for data constraints and authorization.  
**Status and source:** **I** · `B/routes/eventRoutes.js:23`, `B/services/eventService.js:119–121`, `F/features/events/EventApprovalQueuePage.jsx:34–35`.  
**Design / screen reference:** SDS Section 3 (UC14) and Wiki Section 07 for available implemented interfaces; proposed or API-only actions do not imply an available screen.

#### UC15 — Review proposal

**Requirement ID:** FR-UC15  
**User story:** As a campus administrator, I want to approve or reject proposals, so that I can enforce campus review rules.  
**Confirmation:** Given a pending proposal and matching submission version, when I submit a valid decision, then the decision and review metadata are stored; a stale version is rejected.  
**Brief description:** Review proposal within F04.  
**Primary actor:** Campus administrator.  
**Business trigger and preconditions:** Administrator selects a pending proposal. Officer supplied the proposal.  
**Assumptions:** Applicable authorization, valid input and required data are available; proposed policies remain subject to agreement.

| Line | System Actor Action | System Response |
|---|---|---|
| 1 | Actor initiates the action: submit a valid decision. | System verifies administrator access, locks the event, validates decision and version, and records `approved` plus review metadata. UI refreshes the queue. |

**Postcondition:** The decision and review metadata are stored; a stale version is rejected.  
**Alternate / exception flow (AF1, at basic-flow line 1):** Rejection requires a note and stores `rejected`. Stale version or invalid transition → 409, and the UI refreshes. Invalid decision → 400. The operation terminates with the relevant result or may be retried after correction; unsuccessful requests must not commit invalid changes.  
**Business and data rules:** A pending proposal and matching submission version; see Sections 4 and 6 and the corresponding SDS narrative for data constraints and authorization.  
**Status and source:** **I** · `B/services/eventService.js:103–111`, `B/validation/eventValidation.js:87–98`, `B/models/eventModel.js:76–82`, `F/features/events/EventApprovalQueuePage.jsx:41–62`.  
**Design / screen reference:** SDS Section 3 (UC15) and Wiki Section 07 for available implemented interfaces; proposed or API-only actions do not imply an available screen.

### 5.5 F05 — Event Discovery and Advanced Filtering

**Responsible member:** Ananta Bhowmik  
**Release scope:** Integrated, with requirement-level limitations where noted

#### UC16 — Search and filter events

**Requirement ID:** FR-UC16  
**User story:** As a visitor, I want to search and filter published events, so that I can find relevant campus activities.  
**Confirmation:** Given published and unpublished events exist, when I apply supported filters, then only matching published records are returned with pagination.  
**Brief description:** Search and filter events within F05.  
**Primary actor:** Visitor.  
**Business trigger and preconditions:** Visitor or signed-in user opens discovery or applies filters.  
**Assumptions:** Applicable authorization, valid input and required data are available; proposed policies remain subject to agreement.

| Line | System Actor Action | System Response |
|---|---|---|
| 1 | Actor initiates the action: apply supported filters. | System validates the URL query, returns a page of published events and totals, and renders cards or an empty state. |

**Postcondition:** Only matching published records are returned with pagination.  
**Alternate / exception flow (AF1, at basic-flow line 1):** Search is optional. Invalid query → 400. No pool → 503. Browser offers retry for appropriate failures. The operation terminates with the relevant result or may be retried after correction; unsuccessful requests must not commit invalid changes.  
**Business and data rules:** Published and unpublished events exist; see Sections 4 and 6 and the corresponding SDS narrative for data constraints and authorization.  
**Status and source:** **I** · `B/controllers/publicEventController.js:10–17`, `B/models/publicEventModel.js:21–39`, `F/features/events/PublicEvents.jsx:25–74`.  
**Design / screen reference:** SDS Section 3 (UC16) and Wiki Section 07 for available implemented interfaces; proposed or API-only actions do not imply an available screen.

#### UC17 — View event details

**Requirement ID:** FR-UC17  
**User story:** As a visitor, I want to view published event details, so that I can decide whether to attend.  
**Confirmation:** Given a published event exists, when I open its detail page, then its public details are displayed.  
**Brief description:** View event details within F05.  
**Primary actor:** Visitor.  
**Business trigger and preconditions:** Visitor or signed-in user selects a published event or opens its link.  
**Assumptions:** Applicable authorization, valid input and required data are available; proposed policies remain subject to agreement.

| Line | System Actor Action | System Response |
|---|---|---|
| 1 | Actor initiates the action: open its detail page. | System validates the UUID and returns the published event for the detail card. |

**Postcondition:** Its public details are displayed.  
**Alternate / exception flow (AF1, at basic-flow line 1):** Invalid ID or API query → 400. Missing or unpublished event → 404. No pool → 503. The operation terminates with the relevant result or may be retried after correction; unsuccessful requests must not commit invalid changes.  
**Business and data rules:** A published event exists; see Sections 4 and 6 and the corresponding SDS narrative for data constraints and authorization.  
**Status and source:** **I** · `B/controllers/publicEventController.js:20–31`, `B/models/publicEventModel.js:50–54`, `F/features/events/PublicEvents.jsx:25–64`.  
**Design / screen reference:** SDS Section 3 (UC17) and Wiki Section 07 for available implemented interfaces; proposed or API-only actions do not imply an available screen.

### 5.6 F06 — Event Registration and Waitlist Management

**Responsible member:** Ananta Bhowmik  
**Release scope:** Proposed / Future Scope

#### UC18 — Register or join waitlist

**Requirement ID:** FR-UC18  
**User story:** As a student, I want to register or join a waitlist, so that I can participate when capacity allows.  
**Confirmation:** Given an eligible student and open event, when I request registration, then the proposed workflow allocates a seat or waitlists the student without exceeding capacity.  
**Brief description:** Register or join waitlist within F06.  
**Primary actor:** Student.  
**Business trigger and preconditions:** **Proposed.** Student selects a published, eligible event.  
**Assumptions:** Applicable authorization, valid input and required data are available; proposed policies remain subject to agreement.

| Line | System Actor Action | System Response |
|---|---|---|
| 1 | Actor initiates the action: request registration. | System allocates a seat if available or records a waitlist entry and returns the student’s status. |

**Postcondition:** The proposed workflow allocates a seat or waitlists the student without exceeding capacity.  
**Alternate / exception flow (AF1, at basic-flow line 1):** No seats leads to waitlisting. Duplicate request and concurrent allocation need transaction rules. Closed or ineligible event would block registration. The operation terminates with the relevant result or may be retried after correction; unsuccessful requests must not commit invalid changes.  
**Business and data rules:** An eligible student and open event; see Sections 4 and 6 and the corresponding SDS narrative for data constraints and authorization.  
**Status and source:** **P** · `docs/API-CONTRACTS-V1.md:53–56,155–169`, `docs/DATABASE-SCHEMA-V1.md:188–220`.  
**Design / screen reference:** SDS Section 3 (UC18) and Wiki Section 07 for available implemented interfaces; proposed or API-only actions do not imply an available screen.

#### UC19 — View or cancel own registration

**Requirement ID:** FR-UC19  
**User story:** As a student, I want to view or cancel my registration, so that I can manage participation.  
**Confirmation:** Given my own registration exists, when I view or cancel it under agreed rules, then the proposed workflow returns my status or records cancellation and considers promotion.  
**Brief description:** View or cancel own registration within F06.  
**Primary actor:** Student.  
**Business trigger and preconditions:** **Proposed.** Student opens their registration or chooses to cancel.  
**Assumptions:** Applicable authorization, valid input and required data are available; proposed policies remain subject to agreement.

| Line | System Actor Action | System Response |
|---|---|---|
| 1 | Actor initiates the action: view or cancel it under agreed rules. | System returns own status or marks it cancelled. A freed seat may trigger waitlist promotion under the agreed policy. |

**Postcondition:** The proposed workflow returns my status or records cancellation and considers promotion.  
**Alternate / exception flow (AF1, at basic-flow line 1):** Waitlist cancellation need not free an occupied seat. Missing ownership or an invalid transition would fail. The operation terminates with the relevant result or may be retried after correction; unsuccessful requests must not commit invalid changes.  
**Business and data rules:** My own registration exists; see Sections 4 and 6 and the corresponding SDS narrative for data constraints and authorization.  
**Status and source:** **P** · `docs/API-CONTRACTS-V1.md:54–55`, `docs/DATABASE-SCHEMA-V1.md:188–220`.  
**Design / screen reference:** SDS Section 3 (UC19) and Wiki Section 07 for available implemented interfaces; proposed or API-only actions do not imply an available screen.

#### UC20 — View roster or waitlist

**Requirement ID:** FR-UC20  
**User story:** As an authorized event manager, I want to view a roster or waitlist, so that I can coordinate participation.  
**Confirmation:** Given an event within my permitted scope, when I request its roster, then the proposed workflow returns only authorized registration data.  
**Brief description:** View roster or waitlist within F06.  
**Primary actor:** Authorized event manager.  
**Business trigger and preconditions:** **Proposed.** Assigned officer or administrator opens an event roster. Registered or waitlisted students are the subjects.  
**Assumptions:** Applicable authorization, valid input and required data are available; proposed policies remain subject to agreement.

| Line | System Actor Action | System Response |
|---|---|---|
| 1 | Actor initiates the action: request its roster. | System returns roster data scoped to the authorized event. |

**Postcondition:** The proposed workflow returns only authorized registration data.  
**Alternate / exception flow (AF1, at basic-flow line 1):** Empty roster is valid. Unknown event or unauthorized actor would fail. The operation terminates with the relevant result or may be retried after correction; unsuccessful requests must not commit invalid changes.  
**Business and data rules:** An event within my permitted scope; see Sections 4 and 6 and the corresponding SDS narrative for data constraints and authorization.  
**Status and source:** **P** · `docs/API-CONTRACTS-V1.md:56`, `docs/DATABASE-SCHEMA-V1.md:188–220`.  
**Design / screen reference:** SDS Section 3 (UC20) and Wiki Section 07 for available implemented interfaces; proposed or API-only actions do not imply an available screen.
### 5.7 F07 — QR-Based Event Attendance

**Responsible member:** Rayed Mahmud  
**Release scope:** Integrated, with requirement-level limitations where noted

#### UC21 — List registrations and issue QR ticket

**Requirement ID:** FR-UC21  
**User story:** As a registered attendee, I want to obtain a QR ticket, so that I can prove attendance eligibility.  
**Confirmation:** Given my registered entry exists and is not checked in, when I request a ticket, then a signed expiring ticket is returned without recording attendance.  
**Brief description:** List registrations and issue QR ticket within F07.  
**Primary actor:** Registered attendee.  
**Business trigger and preconditions:** Signed-in attendee opens attendance and selects an existing own registration.  
**Assumptions:** Applicable authorization, valid input and required data are available; proposed policies remain subject to agreement.

| Line | System Actor Action | System Response |
|---|---|---|
| 1 | Actor initiates the action: request a ticket. | System lists registered, unchecked-in entries. It verifies the selected registration and returns a signed, expiring QR ticket. Issuance does not create an attendance row. |

**Postcondition:** A signed expiring ticket is returned without recording attendance.  
**Alternate / exception flow (AF1, at basic-flow line 1):** Missing or another user’s registration → 404. Inactive or already checked in → 409. No signing configuration → 503. The operation terminates with the relevant result or may be retried after correction; unsuccessful requests must not commit invalid changes.  
**Business and data rules:** My registered entry exists and is not checked in; see Sections 4 and 6 and the corresponding SDS narrative for data constraints and authorization.  
**Status and source:** **I** · `B/routes/attendanceRoutes.js:12–21`, `B/services/attendanceService.js:46–55,81–98`, `F/features/QRAttendance.jsx:30–38,97–103`.  
**Design / screen reference:** SDS Section 3 (UC21) and Wiki Section 07 for available implemented interfaces; proposed or API-only actions do not imply an available screen.

#### UC22 — Check in attendee

**Requirement ID:** FR-UC22  
**User story:** As an authorized attendance staff member, I want to check in an attendee, so that I can record attendance once.  
**Confirmation:** Given a valid ticket and permitted event, when I scan or enter the ticket, then one attendance row is recorded and duplicate check-in is rejected.  
**Brief description:** Check in attendee within F07.  
**Primary actor:** Authorized attendance staff member.  
**Business trigger and preconditions:** Assigned officer or administrator submits a scanned or entered ticket for an event. Attendee supplies the ticket.  
**Assumptions:** Applicable authorization, valid input and required data are available; proposed policies remain subject to agreement.

| Line | System Actor Action | System Response |
|---|---|---|
| 1 | Actor initiates the action: scan or enter the ticket. | System checks signature, expiry, registration, event and staff access, then records a unique attendance row. |

**Postcondition:** One attendance row is recorded and duplicate check-in is rejected.  
**Alternate / exception flow (AF1, at basic-flow line 1):** Invalid or expired ticket → 400. Wrong staff scope → 403. Wrong event, inactive registration or duplicate → 409. The operation terminates with the relevant result or may be retried after correction; unsuccessful requests must not commit invalid changes.  
**Business and data rules:** A valid ticket and permitted event; see Sections 4 and 6 and the corresponding SDS narrative for data constraints and authorization.  
**Status and source:** **I** · `B/routes/attendanceRoutes.js:24–26`, `B/services/attendanceService.js:27–43,120–162`, `F/features/QRAttendance.jsx:44–75,110–119`.  
**Design / screen reference:** SDS Section 3 (UC22) and Wiki Section 07 for available implemented interfaces; proposed or API-only actions do not imply an available screen.

#### UC23 — View attendance roster

**Requirement ID:** FR-UC23  
**User story:** As an authorized attendance staff member, I want to view the attendance roster, so that I can monitor check-ins.  
**Confirmation:** Given an event within my authorized scope, when I select the event, then its registration and attendance information is returned.  
**Brief description:** View attendance roster within F07.  
**Primary actor:** Authorized attendance staff member.  
**Business trigger and preconditions:** Authorized staff selects an event from the staff list.  
**Assumptions:** Applicable authorization, valid input and required data are available; proposed policies remain subject to agreement.

| Line | System Actor Action | System Response |
|---|---|---|
| 1 | Actor initiates the action: select the event. | System returns the event’s registered participants and attendance state. |

**Postcondition:** Its registration and attendance information is returned.  
**Alternate / exception flow (AF1, at basic-flow line 1):** Officer visibility is club-scoped. Missing or inaccessible event → 404. Empty staff list is valid. The operation terminates with the relevant result or may be retried after correction; unsuccessful requests must not commit invalid changes.  
**Business and data rules:** An event within my authorized scope; see Sections 4 and 6 and the corresponding SDS narrative for data constraints and authorization.  
**Status and source:** **I** · `B/routes/attendanceRoutes.js:16–17,29–30`, `B/services/attendanceService.js:59–67,164–184`, `F/features/QRAttendance.jsx:105–107`.  
**Design / screen reference:** SDS Section 3 (UC23) and Wiki Section 07 for available implemented interfaces; proposed or API-only actions do not imply an available screen.

### 5.8 F08 — Venue Booking and Conflict Detection

**Responsible member:** Rayed Mahmud  
**Release scope:** Integrated, with requirement-level limitations where noted

#### UC24 — View venues and calendar

**Requirement ID:** FR-UC24  
**User story:** As an authenticated user, I want to view venues and calendars, so that I can identify available venues.  
**Confirmation:** Given a visible venue exists, when I open its schedule, then permitted booking and venue information is displayed.  
**Brief description:** View venues and calendar within F08.  
**Primary actor:** Authenticated user.  
**Business trigger and preconditions:** Signed-in user selects a venue.  
**Assumptions:** Applicable authorization, valid input and required data are available; proposed policies remain subject to agreement.

| Line | System Actor Action | System Response |
|---|---|---|
| 1 | Actor initiates the action: open its schedule. | System returns venue and schedule data with role-dependent visibility. |

**Postcondition:** Permitted booking and venue information is displayed.  
**Alternate / exception flow (AF1, at basic-flow line 1):** Administrator sees broader data. Officers can see their own club’s bookings. Invalid venue ID → 400. Unavailable venue → 404. The operation terminates with the relevant result or may be retried after correction; unsuccessful requests must not commit invalid changes.  
**Business and data rules:** A visible venue exists; see Sections 4 and 6 and the corresponding SDS narrative for data constraints and authorization.  
**Status and source:** **I** · `B/routes/venueRoutes.js:13–14`, `B/services/venueService.js:65–71,84–108`, `F/features/VenueBooking.jsx:40–65`.  
**Design / screen reference:** SDS Section 3 (UC24) and Wiki Section 07 for available implemented interfaces; proposed or API-only actions do not imply an available screen.

#### UC25 — Request venue booking

**Requirement ID:** FR-UC25  
**User story:** As a club officer, I want to request venue booking, so that I can reserve a suitable venue.  
**Confirmation:** Given an owned event, active venue and valid interval, when I submit a nonconflicting booking, then a pending request is stored.  
**Brief description:** Request venue booking within F08.  
**Primary actor:** Club officer.  
**Business trigger and preconditions:** Assigned officer selects a booking event, active venue and time interval.  
**Assumptions:** Applicable authorization, valid input and required data are available; proposed policies remain subject to agreement.

| Line | System Actor Action | System Response |
|---|---|---|
| 1 | Actor initiates the action: submit a nonconflicting booking. | System validates IDs and timestamps, checks active-club ownership and approved overlaps, and inserts `pending`. |

**Postcondition:** A pending request is stored.  
**Alternate / exception flow (AF1, at basic-flow line 1):** Invalid time → 400. Wrong owner → 403. Unknown event or inactive venue → 404. Approved overlap → 409. The operation terminates with the relevant result or may be retried after correction; unsuccessful requests must not commit invalid changes.  
**Business and data rules:** An owned event, active venue and valid interval; see Sections 4 and 6 and the corresponding SDS narrative for data constraints and authorization.  
**Status and source:** **I** · `B/routes/venueRoutes.js:15–16`, `B/services/venueService.js:73–82,126–154`, `F/features/VenueBooking.jsx:77–106`.  
**Design / screen reference:** SDS Section 3 (UC25) and Wiki Section 07 for available implemented interfaces; proposed or API-only actions do not imply an available screen.

#### UC26 — Review booking

**Requirement ID:** FR-UC26  
**User story:** As a campus administrator, I want to review a venue booking, so that I can avoid conflicting reservations.  
**Confirmation:** Given a pending booking, when I approve or reject it, then a valid decision is recorded; approval rechecks availability and approved overlaps.  
**Brief description:** Review booking within F08.  
**Primary actor:** Campus administrator.  
**Business trigger and preconditions:** Administrator chooses a decision for a pending booking. Officer submitted it.  
**Assumptions:** Applicable authorization, valid input and required data are available; proposed policies remain subject to agreement.

| Line | System Actor Action | System Response |
|---|---|---|
| 1 | Actor initiates the action: approve or reject it. | System locks the booking. Approval rechecks venue availability and overlap before updating; rejection updates the booking to `rejected`. |

**Postcondition:** A valid decision is recorded; approval rechecks availability and approved overlaps.  
**Alternate / exception flow (AF1, at basic-flow line 1):** Invalid decision → 400. Unknown booking → 404. Already reviewed, venue now inactive or overlap → 409. The operation terminates with the relevant result or may be retried after correction; unsuccessful requests must not commit invalid changes.  
**Business and data rules:** A pending booking; see Sections 4 and 6 and the corresponding SDS narrative for data constraints and authorization.  
**Status and source:** **I** · `B/routes/venueRoutes.js:17`, `B/services/venueService.js:168–190`, `F/features/VenueBooking.jsx:194–200`.  
**Design / screen reference:** SDS Section 3 (UC26) and Wiki Section 07 for available implemented interfaces; proposed or API-only actions do not imply an available screen.

### 5.9 F09 — Volunteer Recruitment and Shift Assignment

**Responsible member:** Rayed Mahmud  
**Release scope:** Proposed / Future Scope

#### UC27 — Browse or create volunteer shifts

**Requirement ID:** FR-UC27  
**User story:** As a student or club officer, I want to browse or create volunteer shifts according to my role, so that I can coordinate event staffing.  
**Confirmation:** Given an eligible event and authorized actor, when I browse shifts or an officer submits valid shift details, then the proposed workflow returns shifts or stores a valid new shift.  
**Brief description:** Browse or create volunteer shifts within F09.  
**Primary actor:** Student or club officer.  
**Business trigger and preconditions:** **Proposed.** Student opens event shifts, or assigned officer submits shift details.  
**Assumptions:** Applicable authorization, valid input and required data are available; proposed policies remain subject to agreement.

| Line | System Actor Action | System Response |
|---|---|---|
| 1 | Actor initiates the action: browse shifts or an officer submits valid shift details. | System displays eligible shifts or saves a new shift with a time interval and required volunteers. |

**Postcondition:** The proposed workflow returns shifts or stores a valid new shift.  
**Alternate / exception flow (AF1, at basic-flow line 1):** No shifts gives an empty list. Invalid time or capacity and unauthorized creation would fail. The operation terminates with the relevant result or may be retried after correction; unsuccessful requests must not commit invalid changes.  
**Business and data rules:** An eligible event and authorized actor; see Sections 4 and 6 and the corresponding SDS narrative for data constraints and authorization.  
**Status and source:** **P** · `docs/API-CONTRACTS-V1.md:63–64`, `docs/DATABASE-SCHEMA-V1.md:295–317`.  
**Design / screen reference:** SDS Section 3 (UC27) and Wiki Section 07 for available implemented interfaces; proposed or API-only actions do not imply an available screen.

#### UC28 — Apply for a shift

**Requirement ID:** FR-UC28  
**User story:** As a student, I want to apply for a volunteer shift, so that I can participate in event operations.  
**Confirmation:** Given an eligible shift exists, when I submit an application, then the proposed workflow creates a pending application without duplicates.  
**Brief description:** Apply for a shift within F09.  
**Primary actor:** Student.  
**Business trigger and preconditions:** **Proposed.** Student chooses a shift. Officer may later review.  
**Assumptions:** Applicable authorization, valid input and required data are available; proposed policies remain subject to agreement.

| Line | System Actor Action | System Response |
|---|---|---|
| 1 | Actor initiates the action: submit an application. | System records a pending application and returns its status. |

**Postcondition:** The proposed workflow creates a pending application without duplicates.  
**Alternate / exception flow (AF1, at basic-flow line 1):** Duplicate, closed or invalid shift would fail. Withdrawal is a planned state with transition rules still to define. The operation terminates with the relevant result or may be retried after correction; unsuccessful requests must not commit invalid changes.  
**Business and data rules:** An eligible shift exists; see Sections 4 and 6 and the corresponding SDS narrative for data constraints and authorization.  
**Status and source:** **P** · `docs/API-CONTRACTS-V1.md:65`, `docs/DATABASE-SCHEMA-V1.md:318–347`.  
**Design / screen reference:** SDS Section 3 (UC28) and Wiki Section 07 for available implemented interfaces; proposed or API-only actions do not imply an available screen.

#### UC29 — Review volunteer application

**Requirement ID:** FR-UC29  
**User story:** As a club officer, I want to review volunteer applications, so that I can assign staffing.  
**Confirmation:** Given an authorized pending application, when I accept or reject it, then the proposed workflow records the decision subject to capacity rules.  
**Brief description:** Review volunteer application within F09.  
**Primary actor:** Club officer.  
**Business trigger and preconditions:** **Proposed.** Assigned officer opens a pending application. Student is the applicant.  
**Assumptions:** Applicable authorization, valid input and required data are available; proposed policies remain subject to agreement.

| Line | System Actor Action | System Response |
|---|---|---|
| 1 | Actor initiates the action: accept or reject it. | Officer accepts or rejects the application and the system records the decision. |

**Postcondition:** The proposed workflow records the decision subject to capacity rules.  
**Alternate / exception flow (AF1, at basic-flow line 1):** Full shift or concurrent decisions need a capacity policy. Unauthorized or stale review would fail. The operation terminates with the relevant result or may be retried after correction; unsuccessful requests must not commit invalid changes.  
**Business and data rules:** An authorized pending application; see Sections 4 and 6 and the corresponding SDS narrative for data constraints and authorization.  
**Status and source:** **P** · `docs/API-CONTRACTS-V1.md:66`, `docs/DATABASE-SCHEMA-V1.md:318–347`.  
**Design / screen reference:** SDS Section 3 (UC29) and Wiki Section 07 for available implemented interfaces; proposed or API-only actions do not imply an available screen.

### 5.10 F10 — Announcements and In-App Notifications

**Responsible member:** Omar Khaium  
**Release scope:** Integrated, with requirement-level limitations where noted

#### UC30 — Read announcements

**Requirement ID:** FR-UC30  
**User story:** As a visitor, I want to read announcements, so that I can stay informed.  
**Confirmation:** Given public announcements exist, when I open the announcement list, then the available announcements are returned.  
**Brief description:** Read announcements within F10.  
**Primary actor:** Visitor.  
**Business trigger and preconditions:** Visitor or signed-in user opens announcements.  
**Assumptions:** Applicable authorization, valid input and required data are available; proposed policies remain subject to agreement.

| Line | System Actor Action | System Response |
|---|---|---|
| 1 | Actor initiates the action: open the announcement list. | System returns the public list. Optional API filters scope results by club or event. |

**Postcondition:** The available announcements are returned.  
**Alternate / exception flow (AF1, at basic-flow line 1):** Empty results are valid. Invalid filter UUID → 400. The operation terminates with the relevant result or may be retried after correction; unsuccessful requests must not commit invalid changes.  
**Business and data rules:** Public announcements exist; see Sections 4 and 6 and the corresponding SDS narrative for data constraints and authorization.  
**Status and source:** **I**, filters API-only · `B/routes/communicationRoutes.js:15`, `B/services/communicationService.js:52–74`, `F/features/communication/F10Workspace.jsx:21–26`.  
**Design / screen reference:** SDS Section 3 (UC30) and Wiki Section 07 for available implemented interfaces; proposed or API-only actions do not imply an available screen.

#### UC31 — Publish announcement

**Requirement ID:** FR-UC31  
**User story:** As an authorized club officer or administrator, I want to publish an announcement, so that I can inform eligible recipients.  
**Confirmation:** Given valid title, content and one permitted target, when I submit the announcement, then the API stores it and creates recipient notifications transactionally.  
**Brief description:** Publish announcement within F10.  
**Primary actor:** Authorized club officer or administrator.  
**Business trigger and preconditions:** Authorized officer or administrator submits title, content and one target through the API. Eligible members or registrants receive notifications.  
**Assumptions:** Applicable authorization, valid input and required data are available; proposed policies remain subject to agreement.

| Line | System Actor Action | System Response |
|---|---|---|
| 1 | Actor initiates the action: submit the announcement. | System verifies target and role, inserts the announcement and creates recipient notifications transactionally. |

**Postcondition:** The API stores it and creates recipient notifications transactionally.  
**Alternate / exception flow (AF1, at basic-flow line 1):** Zero recipients is valid. Invalid target selection → 400. Wrong role/ownership → 403. Missing target → 404. Failure rolls back writes. The operation terminates with the relevant result or may be retried after correction; unsuccessful requests must not commit invalid changes.  
**Business and data rules:** Valid title, content and one permitted target; see Sections 4 and 6 and the corresponding SDS narrative for data constraints and authorization.  
**Status and source:** **A** · `B/routes/communicationRoutes.js:16`, `B/services/communicationService.js:34–49,91–143`.  
**Design / screen reference:** SDS Section 3 (UC31) and Wiki Section 07 for available implemented interfaces; proposed or API-only actions do not imply an available screen.

#### UC32 — Read notifications and unread count

**Requirement ID:** FR-UC32  
**User story:** As an authenticated user, I want to read my notifications, so that I can follow relevant updates.  
**Confirmation:** Given my account has notifications, when I request my inbox, then only my notifications are returned; unread count is available through the API.  
**Brief description:** Read notifications and unread count within F10.  
**Primary actor:** Authenticated user.  
**Business trigger and preconditions:** Signed-in account requests its inbox.  
**Assumptions:** Applicable authorization, valid input and required data are available; proposed policies remain subject to agreement.

| Line | System Actor Action | System Response |
|---|---|---|
| 1 | Actor initiates the action: request my inbox. | System returns own notifications. The API also supports an unread-only filter and separate count. |

**Postcondition:** Only my notifications are returned; unread count is available through the API.  
**Alternate / exception flow (AF1, at basic-flow line 1):** Empty inbox or zero unread is valid. Invalid bearer token → 401. The operation terminates with the relevant result or may be retried after correction; unsuccessful requests must not commit invalid changes.  
**Business and data rules:** My account has notifications; see Sections 4 and 6 and the corresponding SDS narrative for data constraints and authorization.  
**Status and source:** **I**, filter and count API-only · `B/routes/communicationRoutes.js:17,19`, `B/services/communicationService.js:157–168,195–202`, `F/features/communication/F10Workspace.jsx:34–45`.  
**Design / screen reference:** SDS Section 3 (UC32) and Wiki Section 07 for available implemented interfaces; proposed or API-only actions do not imply an available screen.

#### UC33 — Mark notifications read

**Requirement ID:** FR-UC33  
**User story:** As a notification recipient, I want to mark notifications read, so that I can track unread updates.  
**Confirmation:** Given my own notification exists, when I mark it or all mine read, then the relevant own records become read.  
**Brief description:** Mark notifications read within F10.  
**Primary actor:** Notification recipient.  
**Business trigger and preconditions:** Signed-in recipient chooses one notification or marks all read.  
**Assumptions:** Applicable authorization, valid input and required data are available; proposed policies remain subject to agreement.

| Line | System Actor Action | System Response |
|---|---|---|
| 1 | Actor initiates the action: mark it or all mine read. | System updates the caller’s own rows to `is_read = true`, and the UI refreshes. |

**Postcondition:** The relevant own records become read.  
**Alternate / exception flow (AF1, at basic-flow line 1):** Mark-all may update zero rows. Invalid ID → 400. Unknown or other user’s entry → 404. The operation terminates with the relevant result or may be retried after correction; unsuccessful requests must not commit invalid changes.  
**Business and data rules:** My own notification exists; see Sections 4 and 6 and the corresponding SDS narrative for data constraints and authorization.  
**Status and source:** **I** · `B/routes/communicationRoutes.js:20–21`, `B/services/communicationService.js:205–227`, `F/features/communication/F10Workspace.jsx:50–70`.  
**Design / screen reference:** SDS Section 3 (UC33) and Wiki Section 07 for available implemented interfaces; proposed or API-only actions do not imply an available screen.

#### UC34 — Send direct notification

**Requirement ID:** FR-UC34  
**User story:** As a campus administrator, I want to send a direct notification, so that I can inform a selected user.  
**Confirmation:** Given a valid recipient and message, when I submit the direct notification, then the API creates an unread notification for that recipient.  
**Brief description:** Send direct notification within F10.  
**Primary actor:** Campus administrator.  
**Business trigger and preconditions:** Administrator submits recipient and message data through the API. Recipient is the supporting actor.  
**Assumptions:** Applicable authorization, valid input and required data are available; proposed policies remain subject to agreement.

| Line | System Actor Action | System Response |
|---|---|---|
| 1 | Actor initiates the action: submit the direct notification. | System validates and creates an unread notification for that user. |

**Postcondition:** The API creates an unread notification for that recipient.  
**Alternate / exception flow (AF1, at basic-flow line 1):** Wrong role → 403. Bad fields → 400. Missing recipient → 404. The operation terminates with the relevant result or may be retried after correction; unsuccessful requests must not commit invalid changes.  
**Business and data rules:** A valid recipient and message; see Sections 4 and 6 and the corresponding SDS narrative for data constraints and authorization.  
**Status and source:** **A** · `B/routes/communicationRoutes.js:18`, `B/services/communicationService.js:171–192`.  
**Design / screen reference:** SDS Section 3 (UC34) and Wiki Section 07 for available implemented interfaces; proposed or API-only actions do not imply an available screen.

### 5.11 F11 — Post-Event Feedback and Ratings

**Responsible member:** Omar Khaium  
**Release scope:** Integrated, with requirement-level limitations where noted

#### UC35 — Find eligible events and save feedback

**Requirement ID:** FR-UC35  
**User story:** As an eligible attendee, I want to submit or update feedback, so that I can evaluate a completed event.  
**Confirmation:** Given a completed event and my recorded attendance, when I submit a valid rating and optional comment, then one review per event and user is saved or updated.  
**Brief description:** Find eligible events and save feedback within F11.  
**Primary actor:** Eligible attendee.  
**Business trigger and preconditions:** Signed-in attendee selects a completed event with recorded attendance and submits a rating and optional comment.  
**Assumptions:** Applicable authorization, valid input and required data are available; proposed policies remain subject to agreement.

| Line | System Actor Action | System Response |
|---|---|---|
| 1 | Actor initiates the action: submit a valid rating and optional comment. | System lists eligible events, validates input and upserts the user’s single review for the event. Browser refreshes the data. |

**Postcondition:** One review per event and user is saved or updated.  
**Alternate / exception flow (AF1, at basic-flow line 1):** Existing review is updated. Invalid rating or comment → 400. No attendance → 403. Incomplete event or changed eligibility → 409. The operation terminates with the relevant result or may be retried after correction; unsuccessful requests must not commit invalid changes.  
**Business and data rules:** A completed event and my recorded attendance; see Sections 4 and 6 and the corresponding SDS narrative for data constraints and authorization.  
**Status and source:** **I** · `B/routes/feedbackRoutes.js:12,14`, `B/services/feedbackService.js:39–58,113–149`, `F/features/feedback/F11Workspace.jsx:26–36,68–84`.  
**Design / screen reference:** SDS Section 3 (UC35) and Wiki Section 07 for available implemented interfaces; proposed or API-only actions do not imply an available screen.

#### UC36 — Read feedback summary

**Requirement ID:** FR-UC36  
**User story:** As a visitor or eligible signed-in user, I want to read feedback summaries, so that I can understand event evaluations.  
**Confirmation:** Given a completed event exists, when I request its feedback summary, then the API returns ratings and reviews; the current browser entry path requires eligibility.  
**Brief description:** Read feedback summary within F11.  
**Primary actor:** Visitor or eligible signed-in user.  
**Business trigger and preconditions:** API visitor requests a completed event by ID. In the UI, a signed-in user selects an eligible event.  
**Assumptions:** Applicable authorization, valid input and required data are available; proposed policies remain subject to agreement.

| Line | System Actor Action | System Response |
|---|---|---|
| 1 | Actor initiates the action: request its feedback summary. | System returns rating totals and reviews. Browser renders aggregates and entries. |

**Postcondition:** The API returns ratings and reviews; the current browser entry path requires eligibility.  
**Alternate / exception flow (AF1, at basic-flow line 1):** A completed event can have zero reviews. Invalid ID → 400. Unknown or non-completed event → 404. The operation terminates with the relevant result or may be retried after correction; unsuccessful requests must not commit invalid changes.  
**Business and data rules:** A completed event exists; see Sections 4 and 6 and the corresponding SDS narrative for data constraints and authorization.  
**Status and source:** **I/A** · `B/routes/feedbackRoutes.js:13`, `B/services/feedbackService.js:67–101`, `F/features/feedback/F11Workspace.jsx:44–56,113–144`.  
**Design / screen reference:** SDS Section 3 (UC36) and Wiki Section 07 for available implemented interfaces; proposed or API-only actions do not imply an available screen.

#### UC37 — Delete feedback

**Requirement ID:** FR-UC37  
**User story:** As a review author or administrator, I want to delete permitted feedback, so that I can remove an inappropriate or unwanted review.  
**Confirmation:** Given a review within my permitted scope, when I request deletion, then the permitted review is removed.  
**Brief description:** Delete feedback within F11.  
**Primary actor:** Review author or administrator.  
**Business trigger and preconditions:** Author selects deletion in the UI, or author/administrator calls the API.  
**Assumptions:** Applicable authorization, valid input and required data are available; proposed policies remain subject to agreement.

| Line | System Actor Action | System Response |
|---|---|---|
| 1 | Actor initiates the action: request deletion. | System removes the permitted review and returns the result. Browser refreshes the review data. |

**Postcondition:** The permitted review is removed.  
**Alternate / exception flow (AF1, at basic-flow line 1):** Invalid ID → 400. Missing or unauthorized review → 404. The operation terminates with the relevant result or may be retried after correction; unsuccessful requests must not commit invalid changes.  
**Business and data rules:** A review within my permitted scope; see Sections 4 and 6 and the corresponding SDS narrative for data constraints and authorization.  
**Status and source:** **I**, administrator moderation API-only · `B/routes/feedbackRoutes.js:15`, `B/services/feedbackService.js:151–162`, `F/features/feedback/F11Workspace.jsx:87–95,132`.  
**Design / screen reference:** SDS Section 3 (UC37) and Wiki Section 07 for available implemented interfaces; proposed or API-only actions do not imply an available screen.

### 5.12 F12 — Club and Event Analytics Dashboard

**Responsible member:** Omar Khaium  
**Release scope:** Proposed / Future Scope

#### UC38 — View analytics

**Requirement ID:** FR-UC38  
**User story:** As a club officer or administrator, I want to view authorized analytics, so that I can understand club or campus activity.  
**Confirmation:** Given an authorized scope and relevant records, when I request analytics, then the proposed system returns scoped metrics using agreed definitions.  
**Brief description:** View analytics within F12.  
**Primary actor:** Club officer or administrator.  
**Business trigger and preconditions:** **Proposed.** Administrator requests campus totals or an assigned officer requests club statistics.  
**Assumptions:** Applicable authorization, valid input and required data are available; proposed policies remain subject to agreement.

| Line | System Actor Action | System Response |
|---|---|---|
| 1 | Actor initiates the action: request analytics. | System aggregates authorized data and returns counts or rates. |

**Postcondition:** The proposed system returns scoped metrics using agreed definitions.  
**Alternate / exception flow (AF1, at basic-flow line 1):** Empty time ranges yield empty or zero results. Invalid scope would be denied. Rate denominators and handling of cancellations need agreement. The operation terminates with the relevant result or may be retried after correction; unsuccessful requests must not commit invalid changes.  
**Business and data rules:** An authorized scope and relevant records; see Sections 4 and 6 and the corresponding SDS narrative for data constraints and authorization.  
**Status and source:** **P** · `docs/API-CONTRACTS-V1.md:69–70,218–223`, `docs/DATABASE-SCHEMA-V1.md:423–447`.  
**Design / screen reference:** SDS Section 3 (UC38) and Wiki Section 07 for available implemented interfaces; proposed or API-only actions do not imply an available screen.

## 6. Other Nonfunctional Requirements

The following are required quality properties. The evaluation column distinguishes actual evidence from requirements. Quantitative performance, availability and recovery thresholds have not been agreed in the available sources; no numerical SLA is invented.

### 6.1 Performance Requirements

| ID | Requirement | Confirmation / verification | Release evidence |
|---|---|---|---|
| NFR-P01 | The system shall support efficient filtered and paginated event retrieval. | Given a valid query, when a page is requested, then matching results and pagination metadata are returned. | Source verified for F05; load and latency thresholds not tested. |
| NFR-P02 | The system shall remain responsive for normal campus operations. | Measure response time under agreed representative load and compare against an agreed target. | Target and load test pending. |

### 6.2 Safety Requirements

| ID | Requirement | Confirmation / verification | Release evidence |
|---|---|---|---|
| NFR-SA01 | The system shall prevent conflicting approved venue reservations. | Given overlapping approved bookings, when another conflicting approval is attempted, then it is rejected without invalid persistence. | F08 conflict logic and previous tests documented. |
| NFR-SA02 | The system shall protect attendance and participation integrity. | Duplicate check-in shall not create a second attendance record; proposed registration shall not exceed capacity. | F07 implemented; F06 capacity allocation deferred. |
| NFR-SA03 | The system shall avoid accidental loss of important records and support recoverability. | Review destructive actions and verify restoration from a backup in a controlled environment. | Backup/restore and full destructive-action review not verified. |

### 6.3 Security Requirements

| ID | Requirement | Confirmation / verification | Release evidence |
|---|---|---|---|
| NFR-S01 | Passwords shall be hashed before storage; privileged roles shall not be self-assigned at public registration. | Register with valid inputs and attempt a privileged role; verify a hashed password and student role. | F01 source and security testing evidence. |
| NFR-S02 | Protected operations shall verify identity, role and applicable ownership. | Attempt protected actions with absent, invalid, expired or unauthorized credentials. | Representative checks verified; middleware paths vary. |
| NFR-S03 | User-controlled database values shall use parameterized SQL. | Inspect representative queries and exercise invalid inputs. | Representative queries verified, not a complete security certification. |
| NFR-S04 | Secrets shall remain outside version control and production traffic shall be encrypted. | Inspect configuration and history, verify rotation where necessary and HTTPS in deployment. | Historical credential file removed from current tree; rotation/history cleanup and production HTTPS not verified. |
| NFR-S05 | Private registration, notification and user information shall be restricted to authorized actors. | Attempt cross-account reads and writes and verify rejection or appropriate visibility. | Representative authorization rules exist; comprehensive privacy audit not performed. |
| NFR-S06 | Production cross-origin access shall be restricted to authorized origins. | Verify allowed/disallowed origins against the deployment policy. | Unrestricted CORS remains a recorded review finding. |

### 6.4 Software Quality Attributes

| ID | Attribute / requirement | Confirmation / verification | Release evidence |
|---|---|---|---|
| NFR-Q01 | Usability: clear navigation, labels, feedback and recovery guidance. | Inspect representative workflows using Nielsen's ten heuristics. | Wiki Section 08 records partial compliance and open findings. |
| NFR-Q02 | Reliability: preserve consistent records under concurrent and invalid requests. | Exercise duplicate check-in, stale review and overlapping bookings. | Prior regression and PostgreSQL tests documented; F06/F09 proposed concurrency policy pending. |
| NFR-Q03 | Maintainability: modular organization, consistent naming and documented functions. | Inspect source structure, coding standards and documentation output. | Section 05 records 6 applied and 9 partially applied rules; JSDoc generation passed. |
| NFR-Q04 | Compatibility: support commonly used modern desktop and mobile browsers. | Execute representative workflows across target browser/device combinations. | Full cross-browser/mobile testing not verified. |
| NFR-Q05 | Testability: support automated testing and isolated database tests. | Execute regression tests and production build using documented setup. | Previous 73 tests passed, 0 failed, 0 skipped; build passed. Not rerun for this SRS. |
| NFR-Q06 | Accessibility: provide meaningful labels, sufficient contrast and keyboard-operable controls. | Inspect keyboard navigation, labels and contrast with appropriate accessibility tools. | Section 08 records contrast and label findings; full conformance not established. |
| NFR-Q07 | Interoperability: use documented JSON APIs and consistent data contracts. | Compare request and response schemas against the SDS endpoint inventory. | API paths verified; error structures and token handling vary. |

## 7. Other Requirements

### 7.1 Database and Business Rules

The system shall use relational integrity constraints, unique identifiers, authorized ownership and transactional operations where concurrent updates can affect correctness. The design uses UUID identifiers, unique membership/registration/feedback pairs and one attendance record per registration. Event capacity, waitlist promotion and volunteer capacity rules are proposed for the deferred workflows. See SDS Section 7 for the schema and Section 5 for state models.

### 7.2 Original Requirements and Release Deviations

These requirements are retained from earlier documentation rather than rewritten as completed functionality. The following table adds explicit user stories and confirmation conditions for original requirements that the integrated SDS does not fully represent. They remain gaps or proposed extensions, not implemented use cases in the current SDS catalog.

| ID | Feature / original requirement | User story | Given–When–Then confirmation | Release status |
|---|---|---|---|---|
| REQ-G01 | F01 profile and password management | As a logged-in user, I want to update my profile and password so that my account remains accurate and secure. | Given an authenticated account, when valid authorized changes are submitted, then the system updates the permitted information securely. | Gap: dedicated update endpoints not verified. |
| REQ-G02 | F02 pending club creation and approval/rejection | As a campus administrator, I want to review club applications so that only accepted clubs become available. | Given a pending club application, when an authorized administrator approves or rejects it, then the decision is stored and public visibility follows the decision. | Gap: current schema and API use active/inactive; no pending approval lifecycle. |
| REQ-G03 | F04 publish an approved event (original UC-F04-03) | As an authorized club officer, I want to publish an approved event so that students can discover it. | Given an approved event satisfying agreed publication conditions, when an authorized officer publishes it, then it becomes publicly discoverable. | Gap: no mounted approved-to-published transition. Publication policy remains open. |
| REQ-G04 | F05 club filter (original UC-F05-02) | As a student, I want to filter published events by club so that I can find relevant activities. | Given published events from multiple clubs, when a club filter is applied, then only the selected club's matching published events appear. | Gap: current supported query keys are search, category, from, to, page, limit and sort; no dedicated club filter. |
| REQ-G05 | F05 registration availability (original UC-F05-03) | As a student, I want to see registration availability so that I can decide whether to register. | Given a published event, when I view details, then the current registration availability is shown accurately. | Gap: registration workflow is deferred; live availability not verified. |
| REQ-G06 | F06 automatic waitlist promotion (original UC-F06-04) | As a waitlisted student, I want a released seat to be offered fairly so that I can participate. | Given a released seat and eligible waiting entries, when cancellation completes, then exactly the earliest eligible entry is promoted under the agreed FIFO policy. | Proposed; promotion policy requires team agreement. |
| REQ-G07 | F10 in-app communication creation interfaces | As an authorized officer or administrator, I want to compose announcements in the browser so that I can communicate without invoking the API directly. | Given valid authorized content and target, when I submit the form, then the announcement is published and eligible notifications are created. | Gap: creation API exists; dedicated browser composer not implemented. |

### 7.3 Requirements Traceability Matrix

| Feature | Owner | Consolidated SDS use cases | Original requirement gaps / dependencies | Release status |
|---|---|---|---|---|
| F01 | Tasnim Binte Rabbani | UC01–UC04 | REQ-G01 | Integrated (partial where noted) |
| F02 | Tasnim Binte Rabbani | UC05–UC08 | REQ-G02 | Integrated (partial where noted) |
| F03 | Tasnim Binte Rabbani | UC09–UC10 | Membership schema only; workflow deferred | Proposed |
| F04 | Ananta Bhowmik | UC11–UC15 | REQ-G03; F01/F02 | Integrated (partial where noted) |
| F05 | Ananta Bhowmik | UC16–UC17 | REQ-G04, REQ-G05; published records | Integrated (partial where noted) |
| F06 | Ananta Bhowmik | UC18–UC20 | REQ-G06; F04/F05 | Proposed |
| F07 | Rayed Mahmud | UC21–UC23 | Existing registrations; F06 deferred | Integrated (partial where noted) |
| F08 | Rayed Mahmud | UC24–UC26 | Authorized event and active venue | Integrated (partial where noted) |
| F09 | Rayed Mahmud | UC27–UC29 | Shift/application schema; workflow deferred | Proposed |
| F10 | Omar Khaium | UC30–UC34 | REQ-G07; API-only operations and existing recipients | Integrated (partial where noted) |
| F11 | Omar Khaium | UC35–UC37 | Completed event and attendance; moderation API-only | Integrated (partial where noted) |
| F12 | Omar Khaium | UC38 | Aggregation rules to be agreed | Proposed |

### 7.4 Earlier Member 2 Use Case ID Mapping

The November 8 Member 2 contribution used feature-local use case identifiers. These are preserved as traceability references rather than silently renumbered.

| Earlier ID | Earlier use case | Consolidated reference |
|---|---|---|
| UC-F04-01 | Create and submit event proposal | UC12–UC13 |
| UC-F04-02 | Review and decide on event proposal | UC14–UC15 |
| UC-F04-03 | Publish approved event | REQ-G03 (unimplemented) |
| UC-F05-01 | Browse published events | UC16 |
| UC-F05-02 | Search and filter events | UC16; REQ-G04 |
| UC-F05-03 | View event details | UC17; REQ-G05 |
| UC-F06-01 | Register or join waitlist | UC18 |
| UC-F06-02 | Cancel event registration | UC19 |
| UC-F06-03 | View registration status | UC19 |
| UC-F06-04 | Promote next waitlisted student | REQ-G06; related UC19 |

### 7.5 Verification and Release Boundaries

The source audit at `825c3d4` identified eight integrated features. Earlier integrated regression results recorded 73 passing tests, zero failures and zero skips, with a successful frontend production build. These results are not proof that every functional requirement or acceptance condition is satisfied. Individual test counts must not be added to the integrated result. See Wiki Sections 09–11 for review, integration and test evidence.

## Appendix A — Glossary

| Term | Definition |
|---|---|
| SRS | Software Requirements Specification |
| SDS | Software Design Specification |
| RBAC | Role-Based Access Control |
| JWT | JSON Web Token |
| REST | Representational State Transfer |
| API | Application Programming Interface |
| DFD | Data Flow Diagram |
| ERD | Entity–Relationship Diagram |
| QR | Quick Response code |
| FIFO | First In, First Out |
| Integrated | Included in the verified main branch; not necessarily complete against every original requirement |
| Proposed / Future Scope | Planned behavior not included in the current integrated feature release |

## Appendix B — Analysis Models

The consolidated UML use case models, 38 narratives, state diagrams, context-level DFD and ER diagram are maintained in Wiki Section 02 — SDS. The following historical diagrams are retained from the previous SRS as evidence of earlier design work; they are superseded by the consolidated SDS for release documentation.

<p align="center">
  <img src="https://raw.githubusercontent.com/anantabhowmik038/campusconnect/refs/heads/feat/f02-club-management/docs/images/use-case-diagram.jpeg" width="1000" alt="Historical F01–F03 use case diagram">
</p>

**Historical Figure 1:** Early F01–F03 use case design; includes planned or outdated behavior.

<p align="center">
  <img src="https://raw.githubusercontent.com/anantabhowmik038/campusconnect/refs/heads/feat/f02-club-management/docs/images/dfd-level-zero.jpeg" width="1000" alt="Historical context diagram">
</p>

**Historical Figure 2:** Early DFD Level 0, superseded by the updated SDS context model.

## Appendix C — Interface Examples

Refer to Wiki Section 07 — UI Design for actual screenshots and explanations, Section 08 for usability findings and Section 04 for F04/F05 request-response sequences. UI mockups for proposed functionality must not be treated as evidence of implemented screens.

## Appendix D — To Be Determined List

| Item | Open decision / risk | Effect |
|---|---|---|
| TBD-01 | Approval-to-publication actor and trigger; whether venue approval is mandatory | F04/F05 lifecycle incomplete |
| TBD-02 | Registration opening/closing, cancellation deadlines, FIFO eligibility and notification policy | F06 deferred and F07 depends on existing registrations |
| TBD-03 | Membership approval/reapplication rules and volunteer capacity/withdrawal policy | F03/F09 proposed |
| TBD-04 | Analytics metrics, denominators, authorization and time-range definitions | F12 proposed |
| TBD-05 | Performance, availability, backup and recovery targets | Quantitative acceptance thresholds pending |
| TBD-06 | Historical credential rotation, CORS restriction and production HTTPS | Security readiness not established |
| TBD-07 | Full runtime workflow, mobile, camera and accessibility verification | Demonstration and compatibility limitations |
| TBD-08 | Full team SRS approval, faculty acceptance of reduced release scope, authoritative Overleaf master/PDF link | Formal sign-off and document equivalence not verified |

## Conclusion

This consolidated SRS preserves the original twelve-feature product vision, identifies the eight-feature integrated release and documents requirements for all four members. Functional requirements, user stories, confirmation conditions, design references and release deviations provide a traceable basis for testing and future development. The document follows the faculty template's principal structure and user-story guidance. The full team Overleaf master was not available for direct comparison; therefore equivalence to that master and formal approval are not asserted.
