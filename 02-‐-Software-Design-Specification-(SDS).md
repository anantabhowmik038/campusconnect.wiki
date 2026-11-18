
# Software Design Specification (SDS)

**Project:** CampusConnect — Campus Event & Club Management System  
**Course:** CSE451 — Software Engineering  
**Responsible Member:** Ananta Bhowmik  
**Status:** In Progress — F04 Implemented; System-Wide Integration Pending

## 1. Overview

The Software Design Specification (SDS) describes the architecture, system interactions, workflows, and behavioral design of CampusConnect based on its Software Requirements Specification (SRS).

CampusConnect is a web-based application designed to support campus club management, event organization, registration, attendance, venue management, communication, and analytics.

The design follows the UML Use Case, Use Case Narrative, State Diagram, and Data Flow Diagram conventions covered in CSE451.

### 1.1 Technology Architecture

The implementation uses:

- **Frontend:** React with Vite
- **Backend:** Node.js with Express
- **Database:** PostgreSQL
- **API Style:** REST
- **Design Approach:** MVC with Service Layer
- **Version Control:** Git and GitHub

The system separates user interfaces, HTTP request handling, business logic, and database operations.

### 1.2 Functional Modules

CampusConnect consists of twelve features distributed across four members.

| Module | Features | Responsible Member |
|---|---|---|
| Authentication and Club Management | F01–F03 | Tasnim Binte Rabbani |
| Event Lifecycle and Registration | F04–F06 | Ananta Bhowmik |
| Event Operations | F07–F09 | Rayed Mahmud |
| Communication and Analytics | F10–F12 | Omar Khaium |

The design will be reviewed for consistency across these modules before final submission.

## 2. UML Use Case Diagrams

UML Use Case Diagrams represent the interactions between external actors and CampusConnect.

### 2.1 Primary Actors

**Student**
- Browse available events and clubs.
- Register for eligible events.
- Manage club memberships and event participation.
- Provide feedback where permitted.

**Club Officer**
- Manage permitted club activities.
- Create and edit event proposals.
- Submit event proposals for administrative review.
- View proposal status and review feedback.

**Campus Administrator**
- Review pending event proposals.
- Approve or reject event proposals.
- Perform authorized administrative operations.

Additional actor relationships and use cases will be finalized against the approved SRS.

### 2.2 Use Case Coverage

| Feature Group | Main Use Case Area |
|---|---|
| F01–F03 | Authentication, authorization, club directory, club administration, membership |
| F04–F06 | Event proposals, approval, discovery, registration, waitlist |
| F07–F09 | QR attendance, venue booking, volunteer management |
| F10–F12 | Notifications, event feedback, analytics |

### 2.3 F04 — Event Proposal & Approval Use Cases

The following use cases are supported by the implemented F04 backend design.

| Use Case ID | Use Case | Primary Actor |
|---|---|---|
| UC-F04-01 | Create Event Proposal | Club Officer |
| UC-F04-02 | Edit Event Proposal | Club Officer |
| UC-F04-03 | Submit Event Proposal | Club Officer |
| UC-F04-04 | View Own Proposals | Club Officer |
| UC-F04-05 | View Pending Proposals | Campus Administrator |
| UC-F04-06 | Approve or Reject Proposal | Campus Administrator |

**Design Note:** The final UML diagrams will be linked once the complete system diagrams have been reviewed and exported.

## 3. Use Case Narratives

Each use case narrative follows this structure:

1. Use Case ID and Title
2. Primary Actor
3. Preconditions
4. Trigger
5. Main Success Scenario
6. Alternative or Exception Flows
7. Postconditions
8. Relevant Non-Functional Requirements

The F04–F06 module has an initial collection of ten use case narratives prepared in Overleaf. The implemented F04 behavior is summarized below.

### 3.1 UC-F04-01 — Create Event Proposal

**Primary Actor:** Club Officer

**Preconditions:**
- The actor is authenticated and authorized as a club officer.
- The officer is assigned to an active club.

**Trigger:** The officer selects the Create Proposal option.

**Main Success Scenario:**
1. The officer opens the proposal form.
2. The officer enters the required event information.
3. The system validates the submitted fields.
4. The system verifies the officer's club assignment.
5. The system saves the proposal in PostgreSQL.
6. The proposal receives `draft` status.
7. The system returns the created proposal.

**Alternative Flows:**
- Invalid input is rejected with a validation error.
- Unauthorized access is rejected.
- An officer cannot create a proposal for an unauthorized club.
- Creation is rejected when the selected club is inactive.

**Postcondition:** A new event proposal exists with `draft` status.

### 3.2 UC-F04-02 — Edit Event Proposal

**Primary Actor:** Club Officer

**Preconditions:**
- The officer is authenticated and authorized.
- The proposal belongs to the officer's assigned club.
- The proposal is in an editable state.

**Main Success Scenario:**
1. The officer selects an existing proposal.
2. The system retrieves its information.
3. The officer updates permitted fields.
4. The system validates the changes and authorization.
5. The system saves the updated proposal.

**Alternative Flows:**
- Editing is rejected for unauthorized clubs.
- Editing is rejected when the proposal is in a non-editable state.
- Invalid data is rejected.

**Postcondition:** The editable proposal contains the updated information.

### 3.3 UC-F04-03 — Submit Event Proposal

**Primary Actor:** Club Officer

**Preconditions:**
- The officer is authorized for the proposal's club.
- The proposal is in `draft` or `rejected` status.

**Main Success Scenario:**
1. The officer selects Submit.
2. The system verifies the proposal and its current status.
3. The system validates the submission.
4. The system increments the submission version.
5. The proposal status changes to `pending`.
6. The proposal becomes available in the administrator's review queue.

**Alternative Flows:**
- Invalid state transitions are rejected.
- Unauthorized submission is rejected.
- Invalid proposal information is rejected.

**Postcondition:** The proposal is pending administrative review.

### 3.4 UC-F04-04 — View Own Proposals

**Primary Actor:** Club Officer

**Main Success Scenario:**
1. The officer opens My Proposals.
2. The system identifies the authenticated officer.
3. The system retrieves proposals within the authorized club scope.
4. The system displays proposal details, status, and available feedback.
5. The officer may access actions permitted by the current state.

**Postcondition:** The officer can track submitted and saved proposals.

### 3.5 UC-F04-05 — View Pending Proposals

**Primary Actor:** Campus Administrator

**Main Success Scenario:**
1. The administrator opens the approval queue.
2. The system verifies administrative authorization.
3. The system retrieves pending event proposals.
4. The system displays proposal information and submission versions.
5. The administrator selects a proposal for review.

**Postcondition:** The administrator can inspect proposals awaiting a decision.

### 3.6 UC-F04-06 — Approve or Reject Proposal

**Primary Actor:** Campus Administrator

**Preconditions:**
- The administrator is authenticated and authorized.
- The proposal is pending.
- The administrator has opened the relevant submission version.

**Main Success Scenario:**
1. The administrator opens a pending proposal.
2. The system presents the proposal details.
3. The administrator chooses Approve or Reject.
4. Rejection requires a nonempty explanation.
5. The system checks the current status and submission version.
6. The system records the decision, reviewer, and timestamp.
7. The proposal becomes `approved` or `rejected`.

**Alternative Flows:**
- Non-admin review requests are rejected.
- A decision on a non-pending proposal is rejected.
- Missing rejection feedback produces a validation error.
- If the submission version has changed, the API returns HTTP 409.
- The stale review is not applied, and the administrator must refresh the proposal.

**Postcondition:** A valid administrative decision is stored without overwriting a newer submission.

## 4. UML State Diagrams

The system-level state diagram plan covers four objects:

1. Club Membership
2. Event Proposal
3. Event Registration
4. Venue Booking

### 4.1 F04 — Event Proposal State Model

The event proposal workflow uses the following relevant states:

- `draft`
- `pending`
- `approved`
- `rejected`

The database also supports broader event lifecycle states:

- `published`
- `cancelled`
- `completed`

### 4.2 Implemented F04 State Transitions

| Current State | Action | Next State | Authorized Actor |
|---|---|---|---|
| New Proposal | Create | Draft | Club Officer |
| Draft | Edit | Draft | Assigned Club Officer |
| Draft | Submit | Pending | Assigned Club Officer |
| Pending | Approve | Approved | Campus Administrator |
| Pending | Reject | Rejected | Campus Administrator |
| Rejected | Edit | Rejected | Assigned Club Officer |
| Rejected | Resubmit | Pending | Assigned Club Officer |

**Workflow Constraints:**
- Only authorized club officers may manage their assigned club's proposals.
- Only administrators may approve or reject pending proposals.
- Rejection feedback is mandatory.
- Invalid state transitions are rejected.
- Resubmission increments the submission version.
- Stale administrative decisions are rejected with HTTP 409.

### 4.3 Publication Dependency

Publication is a separate event lifecycle operation.

The transition from `approved` to `published` remains dependent on the final F08 venue booking policy and integration decisions.

The current F04 implementation does not complete the publication workflow.

### 4.4 Remaining State Diagrams

State diagrams for Club Membership, Event Registration, and Venue Booking will be incorporated after the corresponding modules are reviewed.

**Diagram Status:** Final UML state diagram images pending integration and verification.

## 5. Data Flow Diagram — Level 0

The faculty-style Level 0 DFD represents the system using one central process:

**Process 0 — CampusConnect System**

### 5.1 External Entities

- Student
- Club Officer
- Campus Administrator

### 5.2 Proposed F04 Data Flows

| External Entity | Incoming Data to System | Outgoing Data from System |
|---|---|---|
| Club Officer | Event proposal details, edit requests, submission requests | Proposal confirmation, proposal status, review feedback |
| Campus Administrator | Review requests, approval or rejection decisions | Pending proposal information, decision confirmation |
| Student | Event discovery and registration requests through F05/F06 | Event information and registration outcomes through F05/F06 |

### 5.3 F04 Internal Data Handling

At the implementation level, F04 uses PostgreSQL to store and retrieve:

- Event proposal information
- Club and creator relationships
- Proposal status
- Review decisions and feedback
- Reviewer identity and review timestamp
- Submission version

**DFD Convention:** The faculty's Level 0 system context uses one central process and labeled data flows. Internal database operations are described here for design reference rather than shown as separate internal processes in that Level 0 diagram.

The final integrated DFD will be validated against the twelve feature requirements.

## 6. System Design Consistency

The SDS must remain consistent with the approved SRS, database schema, API contracts, and implemented behavior.

### 6.1 F04 Backend Structure

F04 follows the existing Express application structure with separation of responsibilities.

| Component | Implementation |
|---|---|
| Routes | `backend/src/routes/eventRoutes.js` |
| Controller | `backend/src/controllers/eventController.js` |
| Service Layer | `backend/src/services/eventService.js` |
| Model / Data Access | `backend/src/models/eventModel.js` |
| Validation | `backend/src/validation/eventValidation.js` |
| Error Handling | `backend/src/services/eventError.js` |

### 6.2 F04 REST API Design

| HTTP Method | Endpoint | Purpose |
|---|---|---|
| POST | `/api/events` | Create a draft proposal |
| PATCH | `/api/events/:eventId` | Edit an existing proposal |
| POST | `/api/events/:eventId/submit` | Submit or resubmit a proposal |
| GET | `/api/events/proposals` | View authorized officer proposals |
| GET | `/api/events/pending` | View pending admin review queue |
| PATCH | `/api/events/:eventId/review` | Approve or reject a pending proposal |

The implemented endpoints use the existing PostgreSQL application schema.

### 6.3 Database Design

F04 primarily uses the `events` table and its relationships with `clubs` and `users`.

The database maintains proposal content, ownership, review information, and workflow state.

**Migration 001:** Initial application database schema.

**Migration 002:** Added event submission version tracking.

The `events.submission_version` column is configured as:

- Type: `INTEGER`
- Nullability: `NOT NULL`
- Default: `0`
- Constraint: `submission_version >= 0`

The version is incremented on submission and resubmission.

Administrator review checks the expected version while protecting the database operation against concurrent modifications.

### 6.4 Frontend Design

The F04 React interface contains:

- Event proposal form
- Officer proposal list
- Proposal editing interface
- Administrator approval queue
- Approval and rejection actions
- Validation and workflow feedback

The frontend follows the existing shared CampusConnect layout and styling.

### 6.5 Authentication and Integration Dependencies

**F01 — Authentication and RBAC**

F04 depends on verified authentication and role information supplied by F01.

Protected F04 endpoints currently reject unauthenticated requests with HTTP 401 until verified authentication integration is available.

**F02 — Club Directory and Administration**

F04 depends on authoritative club assignment and an eligible-club selection interface.

A club UUID is currently used in the proposal creation interface pending F02 integration.

**F05 — Event Discovery**

F05 will provide public event discovery independently of F04's private proposal management.

**F06 — Event Registration**

F06 depends on suitable published events and registration eligibility rules.

**F08 — Venue Booking**

Publication requirements must be coordinated with the venue booking module.

### 6.6 F04 Verification Results

The following results were reported from the completed F04 verification runs.

| Verification | Result |
|---|---|
| Automated Tests | 17 Passed |
| Failed Tests | 0 |
| Skipped Tests | 0 |
| PostgreSQL Integration | Passed |
| Concurrent Review Test | Passed |
| Stale Submission Regression | Passed |
| Frontend Production Build | Passed |
| Local Database Health Check | HTTP 200 |
| Signed-In Browser Test | Pending |
| Cross-Module Integration | Pending |

The 17 tests were executed against disposable PostgreSQL test instances. The local development database was initialized separately using migrations 001 and 002.

Passing automated tests does not establish that authenticated end-to-end browser testing is complete.

## 7. Supporting Evidence

### 7.1 F04 Implementation

- [F04 Pull Request #7](https://github.com/anantabhowmik038/campusconnect/pull/7)
- [F04 Implementation Commit](https://github.com/anantabhowmik038/campusconnect/commit/bdbaa25a149931326b04095a2f28fb2a8727d63b)
- [F04 Test Evidence](https://github.com/anantabhowmik038/campusconnect/blob/feat/f04-event-proposal/docs/F04-TEST-EVIDENCE.md)

### 7.2 System Design Artifacts

- UML Use Case Diagram PDF: Pending final link
- Use Case Narratives PDF: Pending final link
- UML State Diagrams PDF: Pending final link
- DFD Level 0 PDF: Pending final link
- Final SDS Overleaf Project: Pending final link

The final design files will be linked after integration and faculty-style diagram verification.

## 8. Review Status

### Completed or Implemented

- Initial system design structure established.
- Functional module ownership documented.
- F04 use case behavior documented.
- F04 proposal states and transitions documented.
- F04 backend and frontend design implemented.
- PostgreSQL schema and migration dependencies documented.
- F04 automated and database testing completed.

### Pending

- Final integrated UML diagrams and exported PDFs.
- Completion and verification of all use case narratives.
- F01 authentication integration.
- F02 club selection integration.
- F08 publication policy integration.
- Signed-in browser workflow testing and screenshots.
- Peer review corrections, if required.
- Final SDS consistency review and approval.

The SDS will be finalized after the system design artifacts are reconciled with the integrated implementation and approved requirements.
