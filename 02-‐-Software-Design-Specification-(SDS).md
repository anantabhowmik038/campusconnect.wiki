# 02 — Software Design Specification (SDS)

**Project:** CampusConnect — Campus Event & Club Management System  
**Course:** CSE451 — Software Engineering  
**Documentation Coordinator:** Ananta Bhowmik  
**Last Updated:** November 28, 2026  
**Status:** Design documentation compiled — integrated and proposed scope distinguished

**Verified baseline:** `main` at `825c3d4a8a5291ba6882e61953e6b7709e2a8502`. Git reported a clean working tree tracking `origin/main`. The audit used tracked code, migrations, documents and design images. Implementation status reflects source inspection. No application files were changed, and no tests, migrations or database commands were run.

**Release scope:** F01, F02, F04, F05, F07, F08, F10 and F11 are integrated. F03, F06, F09 and F12 are Future Scope. Some integrated features have API operations without corresponding browser controls. The dashboard records the same release boundary. `frontend/src/data/modules.js:3–20`.

**Principal design gap:** F04 review writes `approved`. F05 discovery reads `published`. The mounted API has no `approved` → `published` transition. F07 consumes existing registrations, and F11 requires recorded attendance and an event already marked `completed`. These workflows depend on data states beyond what the integrated UI can produce end to end. `backend/src/models/eventModel.js:76–82`, `backend/src/models/publicEventModel.js:3`, `backend/src/routes/eventRoutes.js:21–26`, `backend/src/services/attendanceService.js:81–98`, `backend/src/services/feedbackService.js:113–147`.

## 1. System overview and design document inventory

CampusConnect uses React and Vite for presentation, Node.js and Express for the modular layered backend, and PostgreSQL for persistence. See Section 04 — Architectural Pattern for the verified architecture.

| Member | Feature allocation | Integrated | Proposed / Future Scope |
|---|---|---|---|
| Tasnim Binte Rabbani | F01–F03 | F01, F02 | F03 |
| Ananta Bhowmik | F04–F06 | F04, F05 | F06 |
| Rayed Mahmud | F07–F09 | F07, F08 | F09 |
| Omar Khaium | F10–F12 | F10, F11 | F12 |

### 1.1 Existing design artifacts

| Artifact                   | Exact tracked path                                                                                                                                                                                               | Audit result                                                                                                                                                                                              |
| -------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Project overview and scope | `README.md`, `frontend/src/data/modules.js`                                                                                                                                                                      | Useful scope evidence. No standalone, complete SRS was found in the tracked tree.                                                                                                                         |
| SDS                        | No standalone tracked SDS found                                                                                                                                                                                  | Design material is distributed across the contracts, database design, evidence reports and diagram images.                                                                                                |
| Use case diagram           | `docs/images/use-case-diagram.jpeg`                                                                                                                                                                              | Covers F01–F03. The image includes profile and club approval concepts that do not match the mounted release. Its `Login` → `View Profile` include relationship does not describe current behavior.        |
| Use case narratives        | `docs/F04-TEST-EVIDENCE.md`, `docs/F05-TEST-EVIDENCE.md`, `docs/AUTH-RBAC-CONTRACT.md`                                                                                                                           | Partial stories, acceptance criteria and authentication workflows exist. No complete narrative set for all 12 features was found.                                                                         |
| State diagrams             | `docs/images/state-diagram.jpeg`                                                                                                                                                                                 | Covers account, club, club proposal and membership concepts. The club proposal/review states and account deactivation action are planned concepts. F03 membership is deferred.                            |
| DFD Level 0                | `docs/images/dfd-level-zero.jpeg`                                                                                                                                                                                | Covers authentication, clubs and membership. It exposes a system data store at the context boundary and includes planned flows such as profile/password updates and club approvals.                       |
| Database design            | `docs/DATABASE-SCHEMA-V1.md`, `database/migrations/001_initial_schema.sql`, `database/migrations/001_verify_schema.sql`, `database/migrations/002_event_submission_version.sql`, `database/migrations/README.md` | V1 provides design intent. The migrations are the evidence for physical tables, constraints and the F04 submission version. The schema verifier reads PostgreSQL metadata.                                |
| API documentation          | `docs/API-CONTRACTS-V1.md`, `docs/AUTH-RBAC-CONTRACT.md`, `docs/SHARED-CONTRACTS-DRAFT.md`, `docs/F04-TEST-EVIDENCE.md`, `docs/F05-TEST-EVIDENCE.md`                                                             | The API register is explicitly tentative. The F04/F05 evidence is feature-specific. Public logout, event publication and deferred-feature routes appear in plans without corresponding mounted endpoints. |
| Ownership and decisions    | `docs/TEAM-DEVELOPMENT-GUIDE.md:42–74`, `docs/DATABASE-SCHEMA-V1.md:46–53`, `docs/APPROVAL-CHECKLIST.md`                                                                                                         | Establishes the feature allocation. Draft and checklist headings provide planning context.                                                                                                                |

The legacy diagram images were inspected visually during the source audit. Updated UML source is retained below; accompanying rendered UML-style diagrams are provided separately for insertion into the Wiki. Mermaid diagrams should be checked in Wiki preview.

## 2. System actors

| Actor                     | Actual responsibilities and access                                                                                                                                                                                                 | Role or ownership boundary                                                                                                                                                                                                 |
| ------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Public visitor**        | Registers, submits login credentials, browses public club data, discovers published events and reads announcements. Can request a completed-event feedback summary through the public API.                                         | No bearer token required for these public operations. Inactive clubs are restricted. The F11 browser summary is reached through an authenticated eligible-event selector even though its API is public.                    |
| **Authenticated student** | Uses public reads, accesses their identity and notifications, obtains tickets for their registered attendance, uses authenticated venue reads and manages eligible feedback.                                                       | Tickets and inbox entries are scoped to the account. Feedback submission requires attendance and a completed event. Membership applications, event registration and volunteering remain proposed.                          |
| **Club officer**          | Uses authenticated common operations, creates or manages club records within the permitted scope, manages proposals, requests venue bookings, checks in attendees, and can post announcements through the API.                     | Proposal and venue booking actions require the assigned officer and applicable club constraints. Club updates and attendance management enforce ownership. Announcement creation is scoped to the officer’s club or event. |
| **Campus administrator**  | Uses authenticated common operations, manages club status and officer assignment, reviews proposals and venue bookings, manages attendance, posts announcements and direct notifications, and can remove feedback through the API. | Administrator actions require `campus_admin`. The release exposes no separate administrator account-management or club proposal approval workflow.                                                                         |

`student`, `club_officer` and `campus_admin` are the stored role values. The public visitor is an access state, and attendance staff use the existing officer or administrator roles. Browser camera access is an input to F07, with no separate external QR service in the inspected workflow. `database/migrations/001_initial_schema.sql:6–15`, `backend/src/routes/attendanceRoutes.js:6–30`, `frontend/src/features/QRAttendance.jsx:44–75`.

## 3. Use case catalog and narratives

Each row is a use case narrative. **Access and trigger** identifies the primary actor, supporting actor where applicable, trigger and preconditions. **Success and postcondition** states the goal, the main scenario and the outcome. **Alternatives and exceptions** records meaningful branches. Actors who merely receive data or acted earlier are identified where relevant. Internal components are outside the actor model.

**I** = integrated browser and API flow or browser-only behavior as indicated. **A** = API capability with no dedicated browser action verified, or broader API access than the UI. **P** = proposed design. For compact evidence references, `B/` means `backend/src/` and `F/` means `frontend/src/`.

### Member 1 — Tasnim Binte Rabbani

| ID · Feature · Use case                           | Access and trigger                                                                                                          | Success and postcondition                                                                                                                        | Alternatives and exceptions                                                                                                     | Status and source                                                                                                 |
| ------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------- |
| **UC01 · F01 · Register**                         | Visitor submits name, email and password.                                                                                   | System normalizes email, checks duplication, hashes the password, creates a student and returns a JWT and user data. Browser stores the session. | Missing fields → 400. Existing email → 409. A submitted role does not change the student role.                                  | **I** · `B/controllers/authController.js:7–43`, `F/pages/RegisterPage.jsx:20–41`.                                 |
| **UC02 · F01 · Sign in**                          | Account holder submits email and password from the public login page.                                                       | System verifies the account and password, issues a JWT and returns user data. Browser stores both.                                               | Missing fields → 400. Wrong credentials → 401. Inactive account → 403.                                                          | **I** · `B/controllers/authController.js:47–84`, `F/pages/LoginPage.jsx:17–34`.                                   |
| **UC03 · F01 · Read current identity**            | Authenticated account requests `/me` with a bearer token.                                                                   | Middleware verifies identity. Route looks up and returns the account.                                                                            | Invalid token or missing account during verification → 401. Inactive account → 403. Route also has a 404 for a missing result.  | **A** · `B/routes/authRoutes.js:11–17`, `B/middleware/authMiddleware.js:22–68`.                                   |
| **UC04 · F01 · Sign out locally**                 | Signed-in user selects sign out on the clubs page.                                                                          | Browser removes the stored token and user. Local session ends.                                                                                   | No logout HTTP request is sent. Token expiry remains independent of the browser action.                                         | **I, browser** · `F/pages/ClubsPage.jsx:133–134`, `B/routes/authRoutes.js:8–17`.                                  |
| **UC05 · F02 · Browse clubs**                     | Visitor or signed-in user opens the directory, optionally entering search or category filters.                              | System reads matching clubs. Browser displays results.                                                                                           | Administrator can request `includeAll`. Results may be empty. A supplied invalid bearer token can fail optional authentication. | **I** · `B/routes/clubRoutes.js:16–25`, `B/controllers/clubController.js:31–60`, `F/pages/ClubsPage.jsx:108–113`. |
| **UC06 · F02 · View club details**                | Visitor or signed-in user selects a club.                                                                                   | System reads the club and returns role-appropriate detail. Authorized viewers may see member records.                                            | Invalid ID → 400. Missing or hidden inactive club → 404.                                                                        | **I** · `B/controllers/clubController.js:65–112`, `F/pages/ClubsPage.jsx:154–156`.                                |
| **UC07 · F02 · Create club**                      | Officer or administrator submits club details.                                                                              | System validates the fields and creates the club. An administrator may specify the officer and status.                                           | Invalid details or officer → 400. Wrong role → 403. Duplicate name → 409.                                                       | **I** · `B/controllers/clubController.js:130–212`, `F/pages/ClubsPage.jsx:189–193`.                               |
| **UC08 · F02 · Update club or change status**     | Assigned officer or administrator submits edits to an existing club.                                                        | System checks ownership and saves changes. Administrator may update status or officer assignment.                                                | Wrong actor or restricted field → 403. Missing club → 404. Invalid fields → 400. Duplicate name → 409.                          | **I** · `B/controllers/clubController.js:219–324`, `F/pages/ClubsPage.jsx:248–256`.                               |
| **UC09 · F03 · Apply, track or leave membership** | **Proposed.** Student selects a club or opens an existing membership. Officer or administrator supports the later decision. | Student submits a request, sees its status and may leave an approved membership under the proposed workflow.                                     | Existing membership requires duplicate/reapplication policy. Missing club or unauthorized access would stop the action.         | **P** · `docs/API-CONTRACTS-V1.md:39–42`, `docs/DATABASE-SCHEMA-V1.md:114–141`, `docs/images/state-diagram.jpeg`. |
| **UC10 · F03 · Review membership request**        | **Proposed.** Assigned officer or administrator opens pending requests. Student is the applicant.                           | Reviewer chooses approval or rejection and records the decision. Applicant can read the resulting status.                                        | Reject is an alternative outcome. Wrong club, missing request or already-decided request would block review.                    | **P** · `docs/API-CONTRACTS-V1.md:39–42`, `docs/DATABASE-SCHEMA-V1.md:114–141`.                                   |

### Member 2 — Ananta Bhowmik

| ID · Feature · Use case                          | Access and trigger                                                                                                         | Success and postcondition                                                                                                                                   | Alternatives and exceptions                                                                                                                             | Status and source                                                                                                                                                            |
| ------------------------------------------------ | -------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **UC11 · F04 · List own proposals**              | Club officer opens My Proposals.                                                                                           | System validates pagination and returns the officer-scoped page. Data stays unchanged.                                                                      | Empty result is valid. Invalid page → 400. Wrong role → 403.                                                                                            | **I** · `B/routes/eventRoutes.js:22`, `B/services/eventService.js:114–117`, `F/features/events/EventProposalsPage.jsx:5–20`.                                                 |
| **UC12 · F04 · Create or edit proposal**         | Assigned officer saves a new proposal or edits an existing draft or rejection.                                             | System validates proposal details and saves a draft or updates the editable fields.                                                                         | Wrong owner or disallowed club → 403. Unknown event → 404. Invalid fields → 400. Invalid edit state → 409.                                              | **I** · `B/routes/eventRoutes.js:21,24`, `B/services/eventService.js:51–77`, `F/features/events/EventProposalsPage.jsx:12–20`.                                               |
| **UC13 · F04 · Submit proposal**                 | Assigned officer submits a draft or rejected proposal.                                                                     | System locks the event, sets `pending`, increments `submission_version` and clears earlier review data. Administrator can now review it.                    | Nonempty request body → 400. Wrong owner → 403. Unknown event → 404. Wrong state → 409.                                                                 | **I** · `B/services/eventService.js:80–90`, `B/models/eventModel.js:67–73`, `F/features/events/EventProposalsPage.jsx:20`.                                                   |
| **UC14 · F04 · Read pending queue**              | Campus administrator opens the approval queue.                                                                             | System validates pagination and returns pending proposals with the fields needed for review.                                                                | An empty queue is valid. Wrong role → 403. Invalid pagination → 400.                                                                                    | **I** · `B/routes/eventRoutes.js:23`, `B/services/eventService.js:119–121`, `F/features/events/EventApprovalQueuePage.jsx:34–35`.                                            |
| **UC15 · F04 · Review proposal**                 | Administrator selects a pending proposal. Officer supplied the proposal.                                                   | System verifies administrator access, locks the event, validates decision and version, and records `approved` plus review metadata. UI refreshes the queue. | Rejection requires a note and stores `rejected`. Stale version or invalid transition → 409, and the UI refreshes. Invalid decision → 400.               | **I** · `B/services/eventService.js:103–111`, `B/validation/eventValidation.js:87–98`, `B/models/eventModel.js:76–82`, `F/features/events/EventApprovalQueuePage.jsx:41–62`. |
| **UC16 · F05 · Search and filter events**        | Visitor or signed-in user opens discovery or applies filters.                                                              | System validates the URL query, returns a page of published events and totals, and renders cards or an empty state.                                         | Search is optional. Invalid query → 400. No pool → 503. Browser offers retry for appropriate failures.                                                  | **I** · `B/controllers/publicEventController.js:10–17`, `B/models/publicEventModel.js:21–39`, `F/features/events/PublicEvents.jsx:25–74`.                                    |
| **UC17 · F05 · View event details**              | Visitor or signed-in user selects a published event or opens its link.                                                     | System validates the UUID and returns the published event for the detail card.                                                                              | Invalid ID or API query → 400. Missing or unpublished event → 404. No pool → 503.                                                                       | **I** · `B/controllers/publicEventController.js:20–31`, `B/models/publicEventModel.js:50–54`, `F/features/events/PublicEvents.jsx:25–64`.                                    |
| **UC18 · F06 · Register or join waitlist**       | **Proposed.** Student selects a published, eligible event.                                                                 | System allocates a seat if available or records a waitlist entry and returns the student’s status.                                                          | No seats leads to waitlisting. Duplicate request and concurrent allocation need transaction rules. Closed or ineligible event would block registration. | **P** · `docs/API-CONTRACTS-V1.md:53–56,155–169`, `docs/DATABASE-SCHEMA-V1.md:188–220`.                                                                                      |
| **UC19 · F06 · View or cancel own registration** | **Proposed.** Student opens their registration or chooses to cancel.                                                       | System returns own status or marks it cancelled. A freed seat may trigger waitlist promotion under the agreed policy.                                       | Waitlist cancellation need not free an occupied seat. Missing ownership or an invalid transition would fail.                                            | **P** · `docs/API-CONTRACTS-V1.md:54–55`, `docs/DATABASE-SCHEMA-V1.md:188–220`.                                                                                              |
| **UC20 · F06 · View roster or waitlist**         | **Proposed.** Assigned officer or administrator opens an event roster. Registered or waitlisted students are the subjects. | System returns roster data scoped to the authorized event.                                                                                                  | Empty roster is valid. Unknown event or unauthorized actor would fail.                                                                                  | **P** · `docs/API-CONTRACTS-V1.md:56`, `docs/DATABASE-SCHEMA-V1.md:188–220`.                                                                                                 |

### Member 3 — Rayed Mahmud

| ID · Feature · Use case                                 | Access and trigger                                                                                                | Success and postcondition                                                                                                                                                  | Alternatives and exceptions                                                                                                   | Status and source                                                                                                                           |
| ------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------- |
| **UC21 · F07 · List registrations and issue QR ticket** | Signed-in attendee opens attendance and selects an existing own registration.                                     | System lists registered, unchecked-in entries. It verifies the selected registration and returns a signed, expiring QR ticket. Issuance does not create an attendance row. | Missing or another user’s registration → 404. Inactive or already checked in → 409. No signing configuration → 503.           | **I** · `B/routes/attendanceRoutes.js:12–21`, `B/services/attendanceService.js:46–55,81–98`, `F/features/QRAttendance.jsx:30–38,97–103`.    |
| **UC22 · F07 · Check in attendee**                      | Assigned officer or administrator submits a scanned or entered ticket for an event. Attendee supplies the ticket. | System checks signature, expiry, registration, event and staff access, then records a unique attendance row.                                                               | Invalid or expired ticket → 400. Wrong staff scope → 403. Wrong event, inactive registration or duplicate → 409.              | **I** · `B/routes/attendanceRoutes.js:24–26`, `B/services/attendanceService.js:27–43,120–162`, `F/features/QRAttendance.jsx:44–75,110–119`. |
| **UC23 · F07 · View attendance roster**                 | Authorized staff selects an event from the staff list.                                                            | System returns the event’s registered participants and attendance state.                                                                                                   | Officer visibility is club-scoped. Missing or inaccessible event → 404. Empty staff list is valid.                            | **I** · `B/routes/attendanceRoutes.js:16–17,29–30`, `B/services/attendanceService.js:59–67,164–184`, `F/features/QRAttendance.jsx:105–107`. |
| **UC24 · F08 · View venues and calendar**               | Signed-in user selects a venue.                                                                                   | System returns venue and schedule data with role-dependent visibility.                                                                                                     | Administrator sees broader data. Officers can see their own club’s bookings. Invalid venue ID → 400. Unavailable venue → 404. | **I** · `B/routes/venueRoutes.js:13–14`, `B/services/venueService.js:65–71,84–108`, `F/features/VenueBooking.jsx:40–65`.                    |
| **UC25 · F08 · Request venue booking**                  | Assigned officer selects a booking event, active venue and time interval.                                         | System validates IDs and timestamps, checks active-club ownership and approved overlaps, and inserts `pending`.                                                            | Invalid time → 400. Wrong owner → 403. Unknown event or inactive venue → 404. Approved overlap → 409.                         | **I** · `B/routes/venueRoutes.js:15–16`, `B/services/venueService.js:73–82,126–154`, `F/features/VenueBooking.jsx:77–106`.                  |
| **UC26 · F08 · Review booking**                         | Administrator chooses a decision for a pending booking. Officer submitted it.                                     | System locks the booking. Approval rechecks venue availability and overlap before updating; rejection updates the booking to `rejected`.                                   | Invalid decision → 400. Unknown booking → 404. Already reviewed, venue now inactive or overlap → 409.                         | **I** · `B/routes/venueRoutes.js:17`, `B/services/venueService.js:168–190`, `F/features/VenueBooking.jsx:194–200`.                          |
| **UC27 · F09 · Browse or create volunteer shifts**      | **Proposed.** Student opens event shifts, or assigned officer submits shift details.                              | System displays eligible shifts or saves a new shift with a time interval and required volunteers.                                                                         | No shifts gives an empty list. Invalid time or capacity and unauthorized creation would fail.                                 | **P** · `docs/API-CONTRACTS-V1.md:63–64`, `docs/DATABASE-SCHEMA-V1.md:295–317`.                                                             |
| **UC28 · F09 · Apply for a shift**                      | **Proposed.** Student chooses a shift. Officer may later review.                                                  | System records a pending application and returns its status.                                                                                                               | Duplicate, closed or invalid shift would fail. Withdrawal is a planned state with transition rules still to define.           | **P** · `docs/API-CONTRACTS-V1.md:65`, `docs/DATABASE-SCHEMA-V1.md:318–347`.                                                                |
| **UC29 · F09 · Review volunteer application**           | **Proposed.** Assigned officer opens a pending application. Student is the applicant.                             | Officer accepts or rejects the application and the system records the decision.                                                                                            | Full shift or concurrent decisions need a capacity policy. Unauthorized or stale review would fail.                           | **P** · `docs/API-CONTRACTS-V1.md:66`, `docs/DATABASE-SCHEMA-V1.md:318–347`.                                                                |

### Member 4 — Omar Khaium

| ID · Feature · Use case                                 | Access and trigger                                                                                                                                | Success and postcondition                                                                                                     | Alternatives and exceptions                                                                                                                   | Status and source                                                                                                                                                                    |
| ------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **UC30 · F10 · Read announcements**                     | Visitor or signed-in user opens announcements.                                                                                                    | System returns the public list. Optional API filters scope results by club or event.                                          | Empty results are valid. Invalid filter UUID → 400.                                                                                           | **I**, filters API-only · `B/routes/communicationRoutes.js:15`, `B/services/communicationService.js:52–74`, `F/features/communication/F10Workspace.jsx:21–26`.                       |
| **UC31 · F10 · Publish announcement**                   | Authorized officer or administrator submits title, content and one target through the API. Eligible members or registrants receive notifications. | System verifies target and role, inserts the announcement and creates recipient notifications transactionally.                | Zero recipients is valid. Invalid target selection → 400. Wrong role/ownership → 403. Missing target → 404. Failure rolls back writes.        | **A** · `B/routes/communicationRoutes.js:16`, `B/services/communicationService.js:34–49,91–143`.                                                                                     |
| **UC32 · F10 · Read notifications and unread count**    | Signed-in account requests its inbox.                                                                                                             | System returns own notifications. The API also supports an unread-only filter and separate count.                             | Empty inbox or zero unread is valid. Invalid bearer token → 401.                                                                              | **I**, filter and count API-only · `B/routes/communicationRoutes.js:17,19`, `B/services/communicationService.js:157–168,195–202`, `F/features/communication/F10Workspace.jsx:34–45`. |
| **UC33 · F10 · Mark notifications read**                | Signed-in recipient chooses one notification or marks all read.                                                                                   | System updates the caller’s own rows to `is_read = true`, and the UI refreshes.                                               | Mark-all may update zero rows. Invalid ID → 400. Unknown or other user’s entry → 404.                                                         | **I** · `B/routes/communicationRoutes.js:20–21`, `B/services/communicationService.js:205–227`, `F/features/communication/F10Workspace.jsx:50–70`.                                    |
| **UC34 · F10 · Send direct notification**               | Administrator submits recipient and message data through the API. Recipient is the supporting actor.                                              | System validates and creates an unread notification for that user.                                                            | Wrong role → 403. Bad fields → 400. Missing recipient → 404.                                                                                  | **A** · `B/routes/communicationRoutes.js:18`, `B/services/communicationService.js:171–192`.                                                                                          |
| **UC35 · F11 · Find eligible events and save feedback** | Signed-in attendee selects a completed event with recorded attendance and submits a rating and optional comment.                                  | System lists eligible events, validates input and upserts the user’s single review for the event. Browser refreshes the data. | Existing review is updated. Invalid rating or comment → 400. No attendance → 403. Incomplete event or changed eligibility → 409.              | **I** · `B/routes/feedbackRoutes.js:12,14`, `B/services/feedbackService.js:39–58,113–149`, `F/features/feedback/F11Workspace.jsx:26–36,68–84`.                                       |
| **UC36 · F11 · Read feedback summary**                  | API visitor requests a completed event by ID. In the UI, a signed-in user selects an eligible event.                                              | System returns rating totals and reviews. Browser renders aggregates and entries.                                             | A completed event can have zero reviews. Invalid ID → 400. Unknown or non-completed event → 404.                                              | **I/A** · `B/routes/feedbackRoutes.js:13`, `B/services/feedbackService.js:67–101`, `F/features/feedback/F11Workspace.jsx:44–56,113–144`.                                             |
| **UC37 · F11 · Delete feedback**                        | Author selects deletion in the UI, or author/administrator calls the API.                                                                         | System removes the permitted review and returns the result. Browser refreshes the review data.                                | Invalid ID → 400. Missing or unauthorized review → 404.                                                                                       | **I**, administrator moderation API-only · `B/routes/feedbackRoutes.js:15`, `B/services/feedbackService.js:151–162`, `F/features/feedback/F11Workspace.jsx:87–95,132`.               |
| **UC38 · F12 · View analytics**                         | **Proposed.** Administrator requests campus totals or an assigned officer requests club statistics.                                               | System aggregates authorized data and returns counts or rates.                                                                | Empty time ranges yield empty or zero results. Invalid scope would be denied. Rate denominators and handling of cancellations need agreement. | **P** · `docs/API-CONTRACTS-V1.md:69–70,218–223`, `docs/DATABASE-SCHEMA-V1.md:423–447`.                                                                                              |

A shared UML `<<include>>` to **Verify identity and role** is appropriate for protected actions that always authenticate and authorize. The diagrams show representative uses of that relationship. **View event details** can `<<extend>>` discovery when a visitor selects a result. Direct links are also valid. Sign-in is a precondition for protected operations. Its execution is separate from verifying the bearer token on each request. F04 approval and F05 publication visibility have no UML include or extend relationship.

## 4. UML use case diagrams

### Complete CampusConnect model

<p align="center">
  <img src="https://github.com/user-attachments/assets/f8490ef7-f1fd-4504-919d-9acf0084779a" width="1000" alt="01_Complete_Use_Case">
</p>

**Diagram:** Complete Use Case — integrated, API-only and proposed use cases.

<details>
<summary>Editable PlantUML source</summary>

```plantuml
@startuml
left to right direction
actor "Public visitor" as V
actor "Authenticated user" as U
actor Student as S
actor "Club officer" as O
actor "Campus administrator" as A
S --|> U
O --|> U
A --|> U

rectangle CampusConnect {
  usecase "UC01 Register" as C01
  usecase "UC02 Sign in" as C02
  usecase "UC03 Read current identity" as C03
  usecase "UC04 Sign out locally" as C04
  usecase "UC05 Browse clubs" as C05
  usecase "UC06 View club details" as C06
  usecase "UC07 Create club" as C07
  usecase "UC08 Update club or status" as C08
  usecase "UC09 Apply, track or leave membership" as C09 <<proposed>>
  usecase "UC10 Review membership request" as C10 <<proposed>>
  usecase "UC11 List own proposals" as C11
  usecase "UC12 Create or edit proposal" as C12
  usecase "UC13 Submit proposal" as C13
  usecase "UC14 Read pending queue" as C14
  usecase "UC15 Review proposal" as C15
  usecase "UC16 Search and filter events" as C16
  usecase "UC17 View event details" as C17
  usecase "UC18 Register or join waitlist" as C18 <<proposed>>
  usecase "UC19 View or cancel own registration" as C19 <<proposed>>
  usecase "UC20 View roster or waitlist" as C20 <<proposed>>
  usecase "UC21 List registrations and issue ticket" as C21
  usecase "UC22 Check in attendee" as C22
  usecase "UC23 View attendance roster" as C23
  usecase "UC24 View venues and calendar" as C24
  usecase "UC25 Request venue booking" as C25
  usecase "UC26 Review booking" as C26
  usecase "UC27 Browse or create volunteer shifts" as C27 <<proposed>>
  usecase "UC28 Apply for a shift" as C28 <<proposed>>
  usecase "UC29 Review volunteer application" as C29 <<proposed>>
  usecase "UC30 Read announcements" as C30
  usecase "UC31 Publish announcement" as C31 <<API>>
  usecase "UC32 Read notifications and unread count" as C32
  usecase "UC33 Mark notifications read" as C33
  usecase "UC34 Send direct notification" as C34 <<API>>
  usecase "UC35 Find eligible events and save feedback" as C35
  usecase "UC36 Read feedback summary" as C36
  usecase "UC37 Delete feedback" as C37
  usecase "UC38 View analytics" as C38 <<proposed>>
  usecase "Verify identity and role" as Guard
}
V -- C01
V -- C02
U -- C03
U -- C04
V -- C05
U -- C05
V -- C06
U -- C06
O -- C07
A -- C07
O -- C08
A -- C08
S -- C09
O -- C10
A -- C10
O -- C11
O -- C12
O -- C13
A -- C14
A -- C15
V -- C16
U -- C16
V -- C17
U -- C17
S -- C18
S -- C19
O -- C20
A -- C20
U -- C21
O -- C22
A -- C22
O -- C23
A -- C23
U -- C24
O -- C25
A -- C26
S -- C27 : browse
O -- C27 : create
S -- C28
O -- C29
V -- C30
U -- C30
O -- C31
A -- C31
U -- C32
U -- C33
A -- C34
U -- C35
V -- C36 : API
U -- C36
U -- C37 : author
A -- C37 : moderation API
O -- C38 : own club
A -- C38 : campus
C15 ..> Guard : <<include>>
C22 ..> Guard : <<include>>
C26 ..> Guard : <<include>>
C34 ..> Guard : <<include>>
C17 ..> C16 : <<extend>>\nselect a result
@enduml
```

</details>

### Member 1 · F01–F03

<p align="center">
  <img src="https://github.com/user-attachments/assets/c1af49c4-e0a3-4c1a-a89a-ed25f9042fe5" width="1000" alt="02_Member1_F01_F03">
</p>

**Diagram:** Member1 F01 F03 — integrated, API-only and proposed use cases.

<details>
<summary>Editable PlantUML source</summary>

```plantuml
@startuml
left to right direction
actor Visitor as V
actor "Authenticated user" as U
actor Student as S
actor "Club officer" as O
actor "Campus administrator" as A
S --|> U
O --|> U
A --|> U
rectangle "F01–F03" {
  usecase "UC01 Register" as C1
  usecase "UC02 Sign in" as C2
  usecase "UC03 Read current identity" as C3
  usecase "UC04 Sign out locally" as C4
  usecase "UC05 Browse clubs" as C5
  usecase "UC06 View club details" as C6
  usecase "UC07 Create club" as C7
  usecase "UC08 Update club or status" as C8
  usecase "UC09 Apply, track or leave membership" as C9 <<proposed>>
  usecase "UC10 Review membership request" as C10 <<proposed>>
  usecase "Verify identity and role" as G
}
V -- C1
V -- C2
U -- C3
U -- C4
V -- C5
U -- C5
V -- C6
U -- C6
O -- C7
A -- C7
O -- C8
A -- C8
S -- C9
O -- C10
A -- C10
C7 ..> G : <<include>>
C8 ..> G : <<include>>
@enduml
```

</details>

### Member 2 · F04–F06

<p align="center">
  <img src="https://github.com/user-attachments/assets/c3af5497-0854-4437-937f-535c581b1e07" width="1000" alt="03_Member2_F04_F06">
</p>

**Diagram:** Member2 F04 F06 — integrated, API-only and proposed use cases.

<details>
<summary>Editable PlantUML source</summary>

```plantuml
@startuml
left to right direction
actor "Public visitor" as V
actor "Authenticated user" as U
actor Student as S
actor "Club officer" as O
actor "Campus administrator" as A
S --|> U
O --|> U
A --|> U
rectangle "F04–F06" {
  usecase "UC11 List own proposals" as C11
  usecase "UC12 Create or edit proposal" as C12
  usecase "UC13 Submit proposal" as C13
  usecase "UC14 Read pending queue" as C14
  usecase "UC15 Review proposal" as C15
  usecase "UC16 Search and filter events" as C16
  usecase "UC17 View event details" as C17
  usecase "UC18 Register or join waitlist" as C18 <<proposed>>
  usecase "UC19 View or cancel own registration" as C19 <<proposed>>
  usecase "UC20 View roster or waitlist" as C20 <<proposed>>
  usecase "Verify identity and role" as G
}
O -- C11
O -- C12
O -- C13
A -- C14
A -- C15
V -- C16
U -- C16
V -- C17
U -- C17
S -- C18
S -- C19
O -- C20
A -- C20
C15 ..> G : <<include>>
C17 ..> C16 : <<extend>>\nselect a result
@enduml
```

</details>

### Member 3 · F07–F09

<p align="center">
  <img src="https://github.com/user-attachments/assets/8ea95442-4261-4785-971d-0a86075ee9f6" width="1000" alt="04_Member3_F07_F09">
</p>

**Diagram:** Member3 F07 F09 — integrated, API-only and proposed use cases.

<details>
<summary>Editable PlantUML source</summary>

```plantuml
@startuml
left to right direction
actor "Authenticated user" as U
actor Student as S
actor "Club officer" as O
actor "Campus administrator" as A
S --|> U
O --|> U
A --|> U
rectangle "F07–F09" {
  usecase "UC21 List registrations and issue ticket" as C21
  usecase "UC22 Check in attendee" as C22
  usecase "UC23 View attendance roster" as C23
  usecase "UC24 View venues and calendar" as C24
  usecase "UC25 Request venue booking" as C25
  usecase "UC26 Review booking" as C26
  usecase "UC27 Browse or create volunteer shifts" as C27 <<proposed>>
  usecase "UC28 Apply for a shift" as C28 <<proposed>>
  usecase "UC29 Review volunteer application" as C29 <<proposed>>
  usecase "Verify identity and role" as G
}
U -- C21
O -- C22
A -- C22
O -- C23
A -- C23
U -- C24
O -- C25
A -- C26
S -- C27 : browse
O -- C27 : create
S -- C28
O -- C29
C22 ..> G : <<include>>
C26 ..> G : <<include>>
@enduml
```

</details>

### Member 4 · F10–F12

<p align="center">
  <img src="https://github.com/user-attachments/assets/cd596adf-2f65-45a4-8acc-881d0db9f7b8" width="1000" alt="05_Member4_F10_F12">
</p>

**Diagram:** Member4 F10 F12 — integrated, API-only and proposed use cases.

<details>
<summary>Editable PlantUML source</summary>

```plantuml
@startuml
left to right direction
actor "Public visitor" as V
actor "Authenticated user" as U
actor Student as S
actor "Club officer" as O
actor "Campus administrator" as A
S --|> U
O --|> U
A --|> U
rectangle "F10–F12" {
  usecase "UC30 Read announcements" as C30
  usecase "UC31 Publish announcement" as C31 <<API>>
  usecase "UC32 Read notifications and unread count" as C32
  usecase "UC33 Mark notifications read" as C33
  usecase "UC34 Send direct notification" as C34 <<API>>
  usecase "UC35 Find eligible events and save feedback" as C35
  usecase "UC36 Read feedback summary" as C36
  usecase "UC37 Delete feedback" as C37
  usecase "UC38 View analytics" as C38 <<proposed>>
  usecase "Verify identity and role" as G
}
V -- C30
U -- C30
O -- C31
A -- C31
U -- C32
U -- C33
A -- C34
U -- C35
V -- C36 : API
U -- C36
U -- C37 : author
A -- C37 : moderation API
O -- C38 : own club
A -- C38 : campus
C31 ..> G : <<include>>
C34 ..> G : <<include>>
@enduml
```

</details>

### 4.6 Historical design evidence

The following earlier diagrams are retained for traceability only. They cover a limited subset of the original design and contain planned or outdated workflows. The updated diagrams and narratives above supersede them for release documentation.

<p align="center">
  <img src="https://raw.githubusercontent.com/anantabhowmik038/campusconnect/refs/heads/feat/f02-club-management/docs/images/use-case-diagram.jpeg" width="1000" alt="Historical F01–F03 use case diagram">
</p>

**Historical evidence:** F01–F03 use case diagram.

<p align="center">
  <img src="https://raw.githubusercontent.com/anantabhowmik038/campusconnect/refs/heads/feat/f02-club-management/docs/images/state-diagram.jpeg" width="1000" alt="Historical state diagram">
</p>

**Historical evidence:** state diagram.

<p align="center">
  <img src="https://raw.githubusercontent.com/anantabhowmik038/campusconnect/refs/heads/feat/f02-club-management/docs/images/dfd-level-zero.jpeg" width="1000" alt="Historical DFD Level 0">
</p>

**Historical evidence:** DFD Level 0.

## 5. State models and transition audit

### F01 — Account and authentication

`users.is_active` is a stored boolean. Registration defaults to active. Login and protected requests reject inactive users. The tracked routes do not provide an account activation/deactivation operation. Signed-in and signed-out are browser session states. The JWT has an expiry, and expiry can cause a 401 while the browser still has the token in storage. `database/migrations/001_initial_schema.sql:6–15`, `backend/src/controllers/authController.js:21–39,60–79`, `backend/src/services/authService.js:4–5,25–39`, `backend/src/middleware/authMiddleware.js:36–68`.

```mermaid
stateDiagram-v2
    state "No account row" as New
    state "Active account row" as Active
    New --> Active: Student registration
    note right of Active
      An existing row may have is_active false.
      Account activation and deactivation routes are absent.
    end note
```

```mermaid
stateDiagram-v2
    state "No local session" as Out
    state "Token and user in browser storage" as Stored
    Out --> Stored: Successful registration or sign-in
    Stored --> Out: Local sign-out
    Stored --> Stored: Protected API may return 401 when token expires
```

### F02 — Club status

`active` and `inactive` are the stored values. Officers can create clubs with the default active status. Administrators can choose a valid status on creation and change it later. The legacy proposed/approved/rejected club workflow has no corresponding mounted route or stored states. `backend/src/controllers/clubController.js:130–204,280–289`, `database/migrations/001_initial_schema.sql:18–28`.

```mermaid
stateDiagram-v2
    [*] --> active: Create with default or active status
    [*] --> inactive: Administrator creates inactive club
    active --> inactive: Administrator changes status
    inactive --> active: Administrator changes status
```

### F03 — Proposed membership lifecycle

The migration constrains state values. The proposed application, review and leave transitions come from the design artifacts. Integrated modules can read membership data. `database/migrations/001_initial_schema.sql:30–41`, `docs/images/state-diagram.jpeg`, `backend/src/models/clubModel.js:112–129`.

```mermaid
stateDiagram-v2
    [*] --> pending: Proposed student application
    pending --> approved: Proposed authorized approval
    pending --> rejected: Proposed authorized rejection
    approved --> left: Proposed student departure
```

### F04/F05 — Event proposal and discovery

F04 edits `draft` or `rejected`, submits either state to `pending`, and reviews a matching pending version. `published`, `completed` and `cancelled` are schema values outside the verified F04 transitions. F05 has a read-only published-event predicate and no object transition. `backend/src/services/eventService.js:51–90,103–111`, `backend/src/models/eventModel.js:67–82`, `backend/src/models/publicEventModel.js:3`, `database/migrations/001_initial_schema.sql:43–61`.

```mermaid
stateDiagram-v2
    [*] --> draft: Create proposal
    draft --> draft: Edit
    draft --> pending: Submit and increment version
    pending --> approved: Approve matching version
    pending --> rejected: Reject matching version with note
    rejected --> rejected: Edit
    rejected --> pending: Resubmit and increment version
    note right of approved
      No verified route publishes the approved event.
      F05 reads rows already marked published.
    end note
```

### F06 — Proposed registration and waitlist lifecycle

The schema stores `registered`, `waitlisted` and `cancelled`. The draft allows promotion when a seat becomes free and calls for transaction control. Promotion and re-registration policy are design decisions. `database/migrations/001_initial_schema.sql:64–75`, `docs/DATABASE-SCHEMA-V1.md:188–220`.

```mermaid
stateDiagram-v2
    [*] --> registered: Proposed allocation when seat is available
    [*] --> waitlisted: Proposed allocation when event is full
    waitlisted --> registered: Proposed promotion when a seat frees
    waitlisted --> cancelled: Proposed withdrawal from waitlist
    registered --> cancelled: Proposed cancellation
```

### F07 — QR check-in

“Ticket available” is a conceptual state. The signed ticket is returned to the client and is not a persisted ticket entity. Check-in requires an existing registration with `status = 'registered'`. A unique `event_attendance.registration_id` and the insertion logic prevent a second attendance row. `backend/src/services/attendanceService.js:81–98,120–162`, `database/migrations/001_initial_schema.sql:100–105`.

```mermaid
stateDiagram-v2
    state "Registered with no attendance row" as Ready
    state "Signed ticket available" as Ticket
    state "Attendance row recorded" as Checked
    Ready --> Ticket: Registration owner requests ticket
    Ticket --> Ready: Ticket expires without check-in
    Ticket --> Checked: Valid ticket and authorized check-in
    note right of Checked
      Duplicate check-in returns 409.
      Registration status remains registered.
    end note
```

### F08 — Venue booking

Creation and approval check for overlapping **approved** bookings. Pending requests may overlap with one another. Approval serializes the venue check using a row lock, then rechecks approved overlaps. A conflict returns 409 and leaves an existing pending booking unchanged. `cancelled` is permitted by the migration, with no cancellation route mounted. `backend/src/services/venueService.js:30–62,126–154,168–190`, `database/migrations/001_initial_schema.sql:86–98`.

```mermaid
stateDiagram-v2
    [*] --> pending: Valid request with no approved overlap
    pending --> approved: Administrator approves after availability check
    pending --> rejected: Administrator rejects
    pending --> pending: Approval conflicts and returns 409
```

### F09 — Proposed volunteer application lifecycle

The application table constrains `pending`, `accepted`, `rejected` and `withdrawn`. Only submission and pending review are drawn. The reviewed design does not establish which states allow withdrawal. Shifts have time and capacity fields but no stored lifecycle status. `database/migrations/001_initial_schema.sql:107–127`, `docs/DATABASE-SCHEMA-V1.md:295–347`.

```mermaid
stateDiagram-v2
    [*] --> pending: Proposed student application
    pending --> accepted: Proposed officer acceptance
    pending --> rejected: Proposed officer rejection
    note right of pending
      withdrawn is a schema value.
      Source state and withdrawal rules remain unspecified.
    end note
```

### F10 — Notifications and announcements

Notifications store `is_read`, defaulting to false. Individual or bulk marking changes it to true. Announcements are inserted and read through the API. There is no announcement status column or separate draft/review lifecycle. `database/migrations/001_initial_schema.sql:129–148`, `backend/src/services/communicationService.js:121–143,205–227`.

```mermaid
stateDiagram-v2
    state "Unread, is_read = false" as Unread
    state "Read, is_read = true" as Read
    [*] --> Unread: Announcement fan-out or direct notification
    Unread --> Read: Owner marks one or all notifications read
```

### F11 — Feedback

A completed event and an attendance row connected through the user’s registration establish eligibility. The eligibility query does not add a separate registration-status predicate. Rating must be an integer from 1 to 5. A second save updates the same event/user row. Author or administrator deletion removes it. The states below describe row existence. `backend/src/services/feedbackService.js:18–29,39–58,113–162`, `database/migrations/001_initial_schema.sql:150–158`.

```mermaid
stateDiagram-v2
    state "No feedback row for event and user" as Absent
    state "Feedback row exists" as Present
    Absent --> Present: Eligible attendee saves feedback
    Present --> Present: Eligible attendee updates feedback
    Present --> Absent: Author or administrator deletes row
```

F12 is proposed read-only aggregation, so it has no object lifecycle to diagram.

## 6. DFD Level 0 — System context

| External entity      | Integrated data into CampusConnect                                                                                                 | Integrated data from CampusConnect                                                                             | Proposed exchange                                                                                                    |
| -------------------- | ---------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------- |
| Public visitor       | Signup/login details, club and event filters, detail identifiers, announcement and feedback-summary requests                       | Account/session result, directory, published events, announcements, completed-event feedback summaries, errors | None assigned to an unauthenticated visitor.                                                                         |
| Student              | Bearer session, venue queries, registration selection for a ticket, notification actions, rating/comment                           | Own identity, schedules, signed ticket, inbox, review and eligibility data                                     | F03 membership request/status/leave; F06 registration/waitlist/cancellation; F09 shift search/applications.          |
| Club officer         | Club and proposal data, venue requests, attendance tickets, announcement data                                                      | Club/proposal results, booking states, attendance roster, announcement result                                  | F03 membership decisions; F06 roster/waitlist queries; F09 shifts and application decisions; F12 own-club analytics. |
| Campus administrator | Club administration, event and venue decisions, attendance actions, announcement and direct-notification data, moderation requests | Pending queue, decisions, roster, communication outcomes and moderation result                                 | F03 membership review; F06 roster oversight; F12 campus and club analytics.                                          |

The context boundary contains the frontend, backend and PostgreSQL. Its external flows represent user exchanges. Solid lines are integrated. Dashed lines are proposed.

```mermaid
flowchart LR
    V["Public visitor"]
    S["Authenticated student"]
    O["Club officer"]
    A["Campus administrator"]
    CC(("0 CampusConnect"))

    V -->|"Signup and login, filters, detail and public read requests"| CC
    CC -->|"Session result, clubs, published events, announcements and feedback summaries"| V

    S -->|"Session, venue query, ticket selection, inbox actions and ratings"| CC
    CC -->|"Identity, schedules, QR ticket, notifications and feedback results"| S

    O -->|"Club edits, proposals, booking requests, tickets and announcements"| CC
    CC -->|"Club and proposal data, booking status, attendance roster and announcement result"| O

    A -->|"Club changes, review decisions, check-in, communication and moderation inputs"| CC
    CC -->|"Pending proposals, booking and review outcomes, attendance and communication results"| A

    S -.->|"Proposed F03 membership, F06 registration and F09 applications"| CC
    CC -.->|"Proposed membership, registration, waitlist and shift results"| S

    O -.->|"Proposed F03 reviews, F06 roster queries, F09 shift actions and F12 analytics queries"| CC
    CC -.->|"Proposed membership results, roster, shift decisions and club metrics"| O

    A -.->|"Proposed F03 review, F06 roster queries and F12 analytics queries"| CC
    CC -.->|"Proposed membership results, rosters and campus metrics"| A
```

## 7. PostgreSQL design

Every table below has `id UUID PRIMARY KEY DEFAULT gen_random_uuid()`. Foreign keys are UUIDs. Required references default to `ON DELETE RESTRICT`. In this migration, nullable reviewer references use `ON DELETE SET NULL`. The optional announcement targets use `RESTRICT`. `timestamptz` is used for the timestamps below.

| Table and migration lines                                     | Foreign keys                                                                                     | Important columns and constraints                                                                                                                                                                                                                                                                                    | Dependencies                       |
| ------------------------------------------------------------- | ------------------------------------------------------------------------------------------------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------- |
| `users`, `001_initial_schema.sql:6–16`                        | None                                                                                             | `full_name varchar(120)`, unique `email varchar(255)`, `password_hash text`, `role varchar(30)` constrained to `student`, `club_officer`, `campus_admin`, `is_active boolean` default true                                                                                                                           | F01 and protected features         |
| `clubs`, `:18–28`                                             | `officer_user_id → users`                                                                        | Unique `name varchar(150)`, `category varchar(80)`, `description` and `logo_url text`, `status varchar(20)` in `active`, `inactive`                                                                                                                                                                                  | F02; shared by F04/F05/F07/F08/F10 |
| `club_memberships`, `:30–41`                                  | `club_id → clubs`, `user_id → users`, optional `reviewed_by → users`                             | `status varchar(20)` in `pending`, `approved`, `rejected`, `left`; `joined_at timestamptz`; unique `(club_id,user_id)`                                                                                                                                                                                               | F03 proposed; F02 and F10 read it  |
| `events`, `:43–62` and `002_event_submission_version.sql:4–6` | `club_id → clubs`, `created_by → users`, optional `reviewed_by → users`                          | `title varchar(200)`, `description text`, `category varchar(80)`, `image_url text`, positive `capacity integer`, start/end ordered, review note/time; `submission_version integer` default 0, nonnegative. `status varchar(30)` in `draft`, `pending`, `approved`, `rejected`, `published`, `cancelled`, `completed` | F04/F05; depended on by F06–F12    |
| `event_registrations`, `:64–75`                               | `event_id → events`, `user_id → users`                                                           | `status varchar(20)` in `registered`, `waitlisted`, `cancelled`; registration, waitlist and cancellation timestamps; unique `(event_id,user_id)`                                                                                                                                                                     | F06 proposed; F07/F10/F11 read it  |
| `venues`, `:77–84`                                            | None                                                                                             | `name varchar(150)`, `location varchar(200)`, `capacity integer > 0`, `is_active boolean`                                                                                                                                                                                                                            | F08                                |
| `venue_bookings`, `:86–98`                                    | `venue_id → venues`, `event_id → events`, `requested_by → users`, optional `reviewed_by → users` | Ordered start/end timestamps; `status varchar(20)` in `pending`, `approved`, `rejected`, `cancelled`. Overlap protection is in the service.                                                                                                                                                                          | F08                                |
| `event_attendance`, `:100–105`                                | Unique `registration_id → event_registrations`, `checked_in_by → users`                          | `checked_in_at timestamptz`; one row per registration                                                                                                                                                                                                                                                                | F07, F11                           |
| `volunteer_shifts`, `:107–116`                                | `event_id → events`                                                                              | `title varchar(150)`, ordered start/end timestamps, `required_volunteers integer > 0`; no status column                                                                                                                                                                                                              | F09 proposed                       |
| `volunteer_applications`, `:118–127`                          | `shift_id → volunteer_shifts`, `user_id → users`, optional `reviewed_by → users`                 | `status varchar(20)` in `pending`, `accepted`, `rejected`, `withdrawn`; unique `(shift_id,user_id)`                                                                                                                                                                                                                  | F09 proposed                       |
| `announcements`, `:129–137`                                   | Optional `club_id → clubs`, optional `event_id → events`, `created_by → users`                   | `title varchar(200)`, `content text`, `created_at timestamptz`. Exactly one target is enforced by the service.                                                                                                                                                                                                       | F10                                |
| `notifications`, `:139–148`                                   | `user_id → users`                                                                                | `title varchar(200)`, `message text`, `type varchar(40)`, `reference_url text`, `is_read boolean` default false                                                                                                                                                                                                      | F10                                |
| `event_feedback`, `:150–158`                                  | `event_id → events`, `user_id → users`                                                           | `rating smallint` with range 1–5, `comment text`, `created_at timestamptz`, unique `(event_id,user_id)`                                                                                                                                                                                                              | F11; potential input to F12        |

The migration already contains tables for F03, F06 and F09. The proposed F12 design uses aggregates over existing data and specifies no dedicated analytics table. `docs/DATABASE-SCHEMA-V1.md:423–447`.

```mermaid
erDiagram
    USERS ||..o{ CLUBS : assigned_officer
    USERS ||..o{ CLUB_MEMBERSHIPS : member
    USERS o|..o{ CLUB_MEMBERSHIPS : reviews
    CLUBS ||..o{ CLUB_MEMBERSHIPS : has

    CLUBS ||..o{ EVENTS : hosts
    USERS ||..o{ EVENTS : creates
    USERS o|..o{ EVENTS : reviews
    EVENTS ||..o{ EVENT_REGISTRATIONS : receives
    USERS ||..o{ EVENT_REGISTRATIONS : registers

    EVENT_REGISTRATIONS ||..o| EVENT_ATTENDANCE : records
    USERS ||..o{ EVENT_ATTENDANCE : checks_in

    VENUES ||..o{ VENUE_BOOKINGS : hosts
    EVENTS ||..o{ VENUE_BOOKINGS : reserves
    USERS ||..o{ VENUE_BOOKINGS : requests
    USERS o|..o{ VENUE_BOOKINGS : reviews

    EVENTS ||..o{ VOLUNTEER_SHIFTS : has
    VOLUNTEER_SHIFTS ||..o{ VOLUNTEER_APPLICATIONS : receives
    USERS ||..o{ VOLUNTEER_APPLICATIONS : applies
    USERS o|..o{ VOLUNTEER_APPLICATIONS : reviews

    CLUBS o|..o{ ANNOUNCEMENTS : targets
    EVENTS o|..o{ ANNOUNCEMENTS : targets
    USERS ||..o{ ANNOUNCEMENTS : authors
    USERS ||..o{ NOTIFICATIONS : receives

    EVENTS ||..o{ EVENT_FEEDBACK : receives
    USERS ||..o{ EVENT_FEEDBACK : writes
```

## 8. Mounted API inventory

This register covers the **36 feature endpoints** across the eight integrated features, plus **two health endpoints** (38 declared endpoints in total). Full paths come from `backend/src/app.js:24–55`. `Bearer` means a verified token. Protected routes commonly return 401 for absent, invalid or expired credentials, and 403 for inactive accounts or failed role checks. The error column highlights operation-specific outcomes alongside those shared rules. `B/` = `backend/src/`.

| Feature    | Method and full endpoint                        | Purpose and access                                                          | Main inputs                                                                                 | Success / important errors                                                                         | Route declaration                                                 |
| ---------- | ----------------------------------------------- | --------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------- |
| F01        | `POST /api/auth/register`                       | Public student signup                                                       | `full_name`, `email`, `password`                                                            | **201** user and token; 400 missing, 409 duplicate, 500 failure                                    | `B/routes/authRoutes.js:8`                                        |
| F01        | `POST /api/auth/login`                          | Public login                                                                | `email`, `password`                                                                         | **200** user and token; 400 missing, 401 invalid, 403 inactive, 500 failure                        | `B/routes/authRoutes.js:9`                                        |
| F01        | `GET /api/auth/me`                              | Bearer, own identity                                                        | Bearer header                                                                               | **200** user; 401/403 auth, 404 missing result, 500 lookup failure                                 | `B/routes/authRoutes.js:11–17`                                    |
| F02        | `GET /api/clubs`                                | Directory; optional bearer, admin `includeAll`                              | `search`, `category`, `includeAll`                                                          | **200** clubs; 401/403 for rejected supplied bearer, 500 failure                                   | `B/routes/clubRoutes.js:25`                                       |
| F02        | `GET /api/clubs/:id`                            | Club detail; optional bearer, visibility restrictions                       | `id`                                                                                        | **200** club detail; 400 invalid ID, 404 missing/hidden                                            | `B/routes/clubRoutes.js:26`                                       |
| F02        | `POST /api/clubs`                               | Bearer, officer or administrator                                            | `name`, `description`, `category`, `logo_url`; admin may supply `status`, `officer_user_id` | **201** club; 400 invalid field, 403 role, 409 duplicate                                           | `B/routes/clubRoutes.js:29`                                       |
| F02        | `PATCH /api/clubs/:id`                          | Bearer, assigned officer or admin; status and officer assignment admin-only | `id`, editable club fields                                                                  | **200** club; 400 invalid fields, 403 restricted, 404 missing, 409 duplicate                       | `B/routes/clubRoutes.js:30`                                       |
| F04        | `POST /api/events`                              | Bearer, assigned officer of active club; create draft                       | `club_id`, proposal title/description, start/end, capacity, optional category/image         | **201** data; 400 invalid, 403 club/role, 503 no storage                                           | `B/routes/eventRoutes.js:21`                                      |
| F04        | `GET /api/events/proposals`                     | Bearer, officer-scoped proposals                                            | `page`, `limit`                                                                             | **200** page; 400 invalid paging, 403 role, 503 no storage                                         | `B/routes/eventRoutes.js:22`                                      |
| F04        | `GET /api/events/pending`                       | Bearer, admin approval queue                                                | `page`, `limit`                                                                             | **200** page; 400 invalid paging, 403 role, 503 no storage                                         | `B/routes/eventRoutes.js:23`                                      |
| F04        | `PATCH /api/events/:eventId`                    | Bearer, assigned officer edits draft/rejected                               | `eventId`, allowed proposal fields                                                          | **200** data; 400 invalid, 403 ownership, 404 missing, 409 state                                   | `B/routes/eventRoutes.js:24`                                      |
| F04        | `POST /api/events/:eventId/submit`              | Bearer, assigned officer submits draft/rejected                             | `eventId`, empty body                                                                       | **200** pending row; 400 input, 403 ownership, 404 missing, 409 state                              | `B/routes/eventRoutes.js:25`                                      |
| F04        | `PATCH /api/events/:eventId/review`             | Bearer, campus administrator                                                | `eventId`, `decision`, `submission_version`, `review_note`                                  | **200** reviewed row; 400 invalid, 403 role, 404 missing, 409 state/version                        | `B/routes/eventRoutes.js:26`                                      |
| F05        | `GET /api/events`                               | Public published-event discovery                                            | `search`, `category`, `from`, `to`, `page`, `limit`, `sort`                                 | **200** data and pagination; 400 query, 503 no pool                                                | `B/routes/publicEventRoutes.js:10`                                |
| F05        | `GET /api/events/:eventId`                      | Public published detail                                                     | UUID `eventId`; API accepts no query fields                                                 | **200** data; 400 invalid, 404 missing/unpublished, 503 no pool                                    | `B/routes/publicEventRoutes.js:11–15`                             |
| F07        | `GET /api/attendance/registrations`             | Bearer, own eligible registrations                                          | Session actor                                                                               | **200** data; 503 no pool                                                                          | `B/routes/attendanceRoutes.js:12–14`                              |
| F07        | `GET /api/attendance/events`                    | Bearer, officer/admin staff events                                          | Session role and actor                                                                      | **200** data; 403 role, 503 no pool                                                                | `B/routes/attendanceRoutes.js:16–18`                              |
| F07        | `POST /api/attendance/tickets`                  | Bearer, registration owner                                                  | `registration_id`                                                                           | **200** signed ticket and expiry; 400 ID, 404 missing/unowned, 409 state, 503 configuration        | `B/routes/attendanceRoutes.js:20–22`                              |
| F07        | `POST /api/attendance/check-in`                 | Bearer, assigned officer/admin check-in                                     | `ticket_token`, optional `event_id`                                                         | **201** attendance; 400 invalid/expired, 403 scope, 404 registration, 409 mismatch/state/duplicate | `B/routes/attendanceRoutes.js:24–27`                              |
| F07        | `GET /api/events/:eventId/attendance`           | Bearer, assigned officer/admin roster                                       | `eventId`                                                                                   | **200** data; 400 invalid ID, 403 role, 404 missing/out of scope                                   | `B/routes/attendanceRoutes.js:29–30`                              |
| F08        | `GET /api/venues`                               | Bearer venue list; visibility varies by role                                | Session role                                                                                | **200** data; 503 no pool                                                                          | `B/routes/venueRoutes.js:13`                                      |
| F08        | `GET /api/venues/:venueId/bookings`             | Bearer calendar; role and ownership shape visibility                        | `venueId`                                                                                   | **200** data; 400 ID, 404 unavailable venue, 503 no pool                                           | `B/routes/venueRoutes.js:14`                                      |
| F08        | `GET /api/venue-bookings/events`                | Bearer officer; events for own active club                                  | Session actor                                                                               | **200** data; 403 role, 503 no pool                                                                | `B/routes/venueRoutes.js:15`                                      |
| F08        | `POST /api/venue-bookings`                      | Bearer assigned officer; request venue                                      | `event_id`, `venue_id`, `start_time`, `end_time`                                            | **201** pending booking; 400 data, 403 scope, 404 event/venue, 409 overlap                         | `B/routes/venueRoutes.js:16`                                      |
| F08        | `PATCH /api/venue-bookings/:bookingId/review`   | Bearer campus administrator                                                 | `bookingId`, `status` = `approved` or `rejected`                                            | **200** updated booking; 400 invalid, 403 role, 404 missing, 409 state/overlap                     | `B/routes/venueRoutes.js:17`                                      |
| F10        | `GET /api/announcements`                        | Public announcements                                                        | Optional `clubId`, `eventId`                                                                | **200** announcements; 400 invalid UUID, 503 no pool                                               | `B/routes/communicationRoutes.js:15`                              |
| F10        | `POST /api/announcements`                       | Bearer, administrator or target’s assigned officer                          | `title`, `content`, exactly one of `clubId`/`eventId`                                     | **201** announcement; 400 input, 403 scope, 404 target, 503 no pool                                | `B/routes/communicationRoutes.js:16`                              |
| F10        | `GET /api/notifications`                        | Bearer, own inbox                                                           | Optional `unreadOnly=true`                                                                  | **200** notifications; 503 no pool                                                                 | `B/routes/communicationRoutes.js:17`                              |
| F10        | `POST /api/notifications`                       | Bearer administrator; direct notification                                   | `userId`, `title`, `message`, `type`, optional `referenceUrl`                               | **201** notification; 400 input, 403 role, 404 recipient                                           | `B/routes/communicationRoutes.js:18`                              |
| F10        | `GET /api/notifications/unread-count`           | Bearer, own count                                                           | Session actor                                                                               | **200** `unread_count`; 503 no pool                                                                | `B/routes/communicationRoutes.js:19`                              |
| F10        | `PATCH /api/notifications/read-all`             | Bearer, own unread entries                                                  | Session actor                                                                               | **200** `updated_count`; 503 no pool                                                               | `B/routes/communicationRoutes.js:20`                              |
| F10        | `PATCH /api/notifications/:notificationId/read` | Bearer, recipient                                                           | `notificationId`                                                                            | **200** notification; 400 ID, 404 missing/unowned                                                  | `B/routes/communicationRoutes.js:21`                              |
| F11        | `GET /api/feedback/eligible-events`             | Bearer, own completed attended events                                       | Session actor                                                                               | **200** events; 503 no pool                                                                        | `B/routes/feedbackRoutes.js:12`                                   |
| F11        | `GET /api/feedback/events/:eventId`             | Public completed-event feedback summary                                     | `eventId`                                                                                   | **200** summary and reviews; 400 ID, 404 missing/non-completed, 503 no pool                        | `B/routes/feedbackRoutes.js:13`                                   |
| F11        | `POST /api/feedback/events/:eventId`            | Bearer eligible attendee; insert/update own feedback                        | `eventId`, `rating`, optional `comment`                                                     | **201** feedback for insert or update; 400 fields, 403 attendance, 409 completion/eligibility      | `B/routes/feedbackRoutes.js:14`                                   |
| F11        | `DELETE /api/feedback/:feedbackId`              | Bearer author or administrator                                              | `feedbackId`                                                                                | **200** deletion; 400 ID, 404 missing/unowned for non-admin                                        | `B/routes/feedbackRoutes.js:15`                                   |
| Foundation | `GET /api/health`                               | Public API health                                                           | None                                                                                        | **200** health payload                                                                             | `B/routes/healthRoutes.js:5`                                      |
| Foundation | `GET /api/health/database`                      | Public PostgreSQL connectivity status                                       | None                                                                                        | **200** connected; **503** missing configuration or failed query                                   | `B/routes/healthRoutes.js:6`, `B/services/healthService.js:10–26` |

The backend also handles unmatched `/api` paths with a 404. Express’s automatic HTTP behavior, such as HEAD handling for GET routes, is outside the declared-endpoint count. `backend/src/app.js:57–64`.

**Backend-only or broader API behavior:** `/auth/me`; F10 announcement creation, direct notifications, announcement filters, unread-only filtering and the unread-count endpoint; and F11 administrator moderation and unauthenticated summary access. The browser does implement F10 listing and read actions and F11 author deletion. `frontend/src/features/communication/F10Workspace.jsx:15–70`, `frontend/src/features/feedback/F11Workspace.jsx:26–95,113–144`.

## 9. Feature traceability matrix

| ID  | Feature name                         | Owner                | Use case IDs | Design status                                       | Backend status                                   | Frontend status                           | Database dependencies                                                          | Integration status and known limitations                                                                     |
| --- | ------------------------------------ | -------------------- | ------------ | --------------------------------------------------- | ------------------------------------------------ | ----------------------------------------- | ------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------ |
| F01 | Authentication and RBAC              | Tasnim Binte Rabbani | UC01–04      | Contract + verified flows                           | Signup, login, `/me`, bearer/RBAC                | Signup/login and local sign-out           | `users`                                                                        | **Integrated.** `/me` API-only. Draft logout endpoint and account management absent.                         |
| F02 | Club Directory and Administration    | Tasnim Binte Rabbani | UC05–08      | Legacy diagram partially outdated                   | Directory/detail/create/update                   | `ClubsPage`                               | `clubs`, `users`, `club_memberships`                                           | **Integrated.** Active/inactive administration replaces planned club approval states.                        |
| F03 | Club Membership Management           | Tasnim Binte Rabbani | UC09–10      | Proposed contract and legacy lifecycle              | No mounted membership management                 | Dashboard marks Future Scope              | `club_memberships`, `clubs`, `users`                                           | **Future Scope.** Other features read membership rows.                                                       |
| F04 | Event Proposal and Approval          | Ananta Bhowmik       | UC11–15      | Feature evidence and verified versioned review      | Draft/edit/submit/queue/review                   | Proposal and approval pages               | `events`, `clubs`, `users`                                                     | **Integrated.** Approval produces `approved`. Publication is absent from mounted routes.                     |
| F05 | Event Discovery and Filtering        | Ananta Bhowmik       | UC16–17      | Feature evidence and verified public contract       | Published list/detail                            | Filters, cards, details and paging        | `events`, `clubs`                                                              | **Integrated.** Depends on rows already marked `published`.                                                  |
| F06 | Registration and Waitlist            | Ananta Bhowmik       | UC18–20      | Proposed contract and schema                        | No mounted registration management               | Dashboard marks Future Scope              | `event_registrations`, `events`, `users`                                       | **Future Scope.** Capacity allocation and promotion are unimplemented in mounted workflows.                  |
| F07 | QR Attendance and Check-in           | Rayed Mahmud         | UC21–23      | Draft contract plus verified ticket/check-in design | Registration list, signed tickets and attendance | Ticket, scan/check-in and roster          | `event_registrations`, `event_attendance`, `events`, `clubs`, `users`          | **Integrated.** Requires existing registrations and ticket configuration.                                    |
| F08 | Venue Booking and Conflict Detection | Rayed Mahmud         | UC24–26      | Draft contract plus verified booking rules          | Calendar, request, review and conflict checks    | Venue calendar and role-specific controls | `venues`, `venue_bookings`, `events`, `clubs`, `users`                         | **Integrated.** Service-side overlap checks. Cancellation status has no mounted action.                      |
| F09 | Volunteer Recruitment and Shifts     | Rayed Mahmud         | UC27–29      | Proposed contract and schema                        | No mounted volunteer API                         | Dashboard marks Future Scope              | `volunteer_shifts`, `volunteer_applications`, `events`, `users`                | **Future Scope.** Application and withdrawal policies need completion.                                       |
| F10 | Announcements and Notifications      | Omar Khaium          | UC30–34      | Draft contract plus verified routes                 | Public reads, creation, inbox and read markers   | Announcement list and inbox/read actions  | `announcements`, `notifications`, users/clubs/events and audience tables       | **Integrated.** Creation, direct send and some inbox/filter capabilities are API-only.                       |
| F11 | Feedback and Ratings                 | Omar Khaium          | UC35–37      | Draft contract plus verified eligibility            | Summary, eligible events, save/delete            | Eligible picker, save/delete, summary     | `event_feedback`, `event_attendance`, `event_registrations`, `events`, `users` | **Integrated.** Requires completed events and recorded attendance. Public API access is broader than the UI. |
| F12 | Analytics Dashboard                  | Omar Khaium          | UC38         | Proposed aggregates and scope                       | No mounted analytics API                         | Dashboard marks Future Scope              | Proposed aggregates over existing domain tables                                | **Future Scope.** Metric definitions and access policy need finalization.                                    |

## 10. Design consistency and limitations

| Area                                     | Planned design vs. verified implementation                                                                                                                                                                                                                                                                                                                                       |
| ---------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Requirements baseline                    | The tracked contracts, draft, dashboard and feature evidence establish scope and several design decisions. A standalone SRS was unavailable in the inspected tree, so completeness against the original approved requirements cannot be established from those artifacts alone.                                                                                                  |
| Account and club approval diagrams       | The legacy images show profile and account-control actions and a proposed/rejected club approval workflow. The actual account API exposes register/login/me. The club API exposes directory and active/inactive administration.                                                                                                                                                  |
| Event lifecycle                          | The tentative API contract lists publication, but the mounted routes end at review. `approved`, `published` and `completed` are separate states. F05 and F11 require the latter two respectively.                                                                                                                                                                                |
| Membership and registration dependencies | Physical tables support F02/F07/F10/F11 reads. The release has no F03 or F06 workflow to create and manage those records through the product.                                                                                                                                                                                                                                    |
| Venue integrity                          | V1 identified overlap constraints as a design need. The actual service protects approved bookings through transactions and row locks. The migration itself has no exclusion constraint, so a writer outside that service would bypass its overlap check.                                                                                                                         |
| F11 privacy and discoverability          | The public summary API returns reviewer names with reviews. The integrated browser reaches summaries through a signed-in eligible-event picker. Document both facts when describing visibility. `backend/src/services/feedbackService.js:84–101`, `frontend/src/features/feedback/F11Workspace.jsx:113–144`.                                                                     |
| API documentation drift                  | The tentative contract describes routes such as logout and publication that are absent from the mounted API. Actual routes include ticket issuance, bulk notification operations and the `/api/feedback/...` paths. F04 and shared handlers also use different error envelope shapes. `backend/src/routes/eventRoutes.js:28–38`, `backend/src/middleware/errorHandler.js:13–17`. |
| Design artifact coverage                 | The tracked raster diagrams cover some of Member 1’s design. The report supplies the four-member UML model, proposed/verified lifecycles, context DFD and physical ER diagram in editable text.                                                                                                                                                                                  |

## 11. Implementation evidence commands

Run these from the repository root. They print tracked paths and selected source lines. They do not start services, open environment files or execute SQL.

```
git status --short --branch
git branch --show-current
git rev-parse HEAD
git ls-files README.md docs database/migrations backend/src frontend/src
git grep -n "implemented:" HEAD -- frontend/src/data/modules.js
git grep -n -F -e "app.use('/api" -e "router.get(" -e "router.post(" -e "router.patch(" -e "router.delete(" HEAD -- backend/src/app.js backend/src/routes
```

```
git grep -n -F -e "STALE_SUBMISSION" -e "SET status=$2" -e "e.status = 'published'" HEAD -- backend/src/services/eventService.js backend/src/models/eventModel.js backend/src/models/publicEventModel.js
git grep -n -F -e "registration.status" -e "ON CONFLICT" -e "e.status = 'completed'" -e "Venue booking time conflict" HEAD -- backend/src/services/attendanceService.js backend/src/services/feedbackService.js backend/src/services/venueService.js
git grep -n -F -e "CREATE TABLE" -e "REFERENCES" -e "CHECK (" -e "submission_version" HEAD -- database/migrations/001_initial_schema.sql database/migrations/002_event_submission_version.sql
```

The strongest release evidence is the combination of the mounted route declarations, the frontend entry points and the migrations. It supports eight integrated features with the limitations recorded above. The four deferred features retain proposed use cases and schema dependencies without being counted as implemented.

## 12. Conclusion

The SDS covers all four contributors and twelve planned features, including 38 use case narratives, five UML use case models, eleven state models, a context-level DFD and a physical ER model. Eight features are integrated; four retain proposed designs. Source inspection establishes the documented design boundaries, but does not establish full end-to-end runtime operation or approval of the reduced scope.

## 13. References

- [Verified repository revision](https://github.com/anantabhowmik038/campusconnect/tree/825c3d4)
- [Design documents](https://github.com/anantabhowmik038/campusconnect/tree/825c3d4/docs)
- [Database migrations](https://github.com/anantabhowmik038/campusconnect/tree/825c3d4/database/migrations)
- [Backend source](https://github.com/anantabhowmik038/campusconnect/tree/825c3d4/backend/src)
- [Frontend source](https://github.com/anantabhowmik038/campusconnect/tree/825c3d4/frontend/src)
- Section 04 — Architectural Pattern
- Section 11 — Unit Testing
