# 04 — Architectural Pattern

**Project:** CampusConnect — Campus Event & Club Management System  
**Course:** CSE451 — Software Engineering  
**Contributors:** Omar Khaium (Initial Draft), Tasnim Binte Rabbani (Implementation Evidence)  
**Verified Branch:** `main`  
**Verified Revision:** `825c3d4`  
**Audit Date:** November 28, 2026  
**Status:** Architectural Audit Completed  

---

## 1. Introduction

A software architectural pattern defines how application components are organized, how responsibilities are distributed, and how different components communicate.

CampusConnect is a full-stack web application developed by four team members using React, Vite, Node.js, Express, and PostgreSQL.

The current integrated release contains eight of the twelve originally planned features.

The architecture supports modular feature development, separation of concerns, server-side authorization, relational data management, and maintainability.

---

## 2. Adopted Architectural Pattern

CampusConnect follows a:

**Client–Server Layered Architecture with MVC-inspired Organization and a Modular Monolithic Backend.**

The application uses identifiable presentation, HTTP request handling, business logic, and data access responsibilities.

However, it does not enforce a strict MVC structure across every feature.

### 2.1 Architectural Classification

| Architectural Pattern | Implementation Status |
|---|---|
| Client–Server Architecture | Supported |
| Layered Architecture | Supported with module-specific variations |
| MVC-inspired Architecture | Supported |
| Service Layer | Selectively implemented |
| Modular Monolith | Supported by the backend |
| Microservices | Not implemented |

### 2.2 Presentation Layer

**Technology:** React and Vite.

The presentation layer is responsible for:

- Rendering application interfaces.
- Managing frontend state.
- Handling user input.
- Providing application navigation.
- Sending HTTP requests.
- Displaying API responses and error messages.

Representative interfaces include authentication, club browsing, event discovery, proposal management, QR attendance, venue booking, announcements, and feedback.

**Source References:**

- `frontend/src/main.jsx`
- `frontend/src/App.jsx`
- `frontend/src/components/`
- `frontend/src/features/`
- `frontend/src/pages/`

### 2.3 HTTP Request Handling Layer

**Technology:** Node.js and Express.

This layer is responsible for:

- Defining REST API routes.
- Receiving and processing HTTP requests.
- Parsing request payloads.
- Applying authentication and role restrictions.
- Invoking controllers or services.
- Returning JSON responses and HTTP status codes.

**Source References:**

- `backend/src/app.js`
- `backend/src/server.js`
- `backend/src/routes/`
- `backend/src/controllers/`

### 2.4 Authentication and Authorization Layer

Authentication and authorization middleware protect restricted application operations.

Responsibilities include:

- JWT bearer-token verification.
- Authenticated user identification.
- Active-account validation.
- Role-based access control.
- Request-level authorization.

Additional ownership and eligibility checks are performed within feature-specific services.

The supported user roles include:

- `student`
- `club_officer`
- `campus_admin`

The application contains shared authentication middleware and a separate F04-specific authentication implementation.

**Source References:**

- `backend/src/middleware/authMiddleware.js`
- `backend/src/middleware/eventAuthMiddleware.js`
- `backend/src/services/authService.js`

### 2.5 Validation and Business Logic Layer

The business logic layer enforces application-specific rules.

Representative responsibilities include:

- Authentication and password hashing.
- Event proposal state transitions.
- Submission-version validation.
- Public event query validation.
- Attendance eligibility and ownership checks.
- Venue booking conflict detection.
- Announcement authorization.
- Feedback eligibility and rating validation.

**Source References:**

- `backend/src/services/`
- `backend/src/validation/`

### 2.6 Model and Data Access Layer

The data access layer manages interaction with PostgreSQL.

Responsibilities include:

- Parameterized SQL queries.
- Database connection pooling.
- Relational data retrieval.
- Database updates.
- Transaction management.
- Record locking where required.

Some features use dedicated model files, while others execute SQL directly within their service layer.

**Source References:**

- `backend/src/models/`
- `backend/src/config/database.js`
- Feature-specific service files.

### 2.7 Database Layer

**Technology:** PostgreSQL.

The database stores application data using relational tables, foreign keys, constraints, indexes, and transactions.

Representative entities include:

- `users`
- `clubs`
- `club_memberships`
- `events`
- `event_registrations`
- `event_attendance`
- `venues`
- `venue_bookings`
- `announcements`
- `notifications`
- `event_feedback`

Database tables may support existing dependencies or future functionality. Their presence does not independently establish that every corresponding user-facing feature has been implemented.

Database schema definitions and updates are maintained through SQL migration files.

**Source References:**

- `database/migrations/001_initial_schema.sql`
- `database/migrations/002_event_submission_version.sql`
- `database/migrations/001_verify_schema.sql`

---

## 3. Overall System Architecture

The following diagram represents the actual architectural organization of the integrated CampusConnect application.

```mermaid
flowchart TD
    USER["Students, Club Officers and Administrators"]
    UI["React Browser Client"]
    VITE["Vite Development Server and Production Build"]

    USER --> UI
    VITE --> UI

    UI -->|HTTP API Requests| APP
    APP -->|JSON Responses| UI

    subgraph BACKEND["Single Express Backend"]
        APP["Express Application"]
        ROUTES["Feature API Routes"]
        AUTH["Authentication and RBAC Middleware"]
        CTRL["Controllers"]
        VALID["Validation Modules"]
        SERVICE["Business Logic Services"]
        MODEL["SQL Models"]
        POOL["Shared PostgreSQL Connection Pool"]

        APP --> ROUTES

        ROUTES -->|Protected Operations| AUTH
        AUTH --> CTRL
        AUTH -->|F07 Inline Handlers| SERVICE

        ROUTES -->|Public Operations| CTRL

        CTRL -->|F05 Validation| VALID
        CTRL -->|F01, F02, F05| MODEL
        CTRL -->|F01, F04, F08, F10, F11| SERVICE

        SERVICE -->|F04 Validation| VALID
        SERVICE -->|F04 Data Access| MODEL

        SERVICE -->|Direct SQL: F07, F08, F10, F11| POOL
        MODEL --> POOL
    end

    DB[("PostgreSQL Database")]
    MIG["SQL Database Migrations"]

    POOL -->|Queries and Transactions| DB
    MIG -->|Schema Definitions and Updates| DB
```

**Diagram 1:** Overall CampusConnect client-server layered architecture.

The diagram illustrates the main architectural responsibilities and representative request paths.

Not every feature passes through every layer. Public endpoints may bypass authentication, and some features access services or database models directly.

---

## 4. Feature-Level Architectural Mapping

### 4.1 F01 — Authentication and RBAC

| Component | Implementation |
|---|---|
| Frontend | `pages/LoginPage.jsx`, `pages/RegisterPage.jsx`, `App.jsx` |
| Routes | `authRoutes.js` |
| Controller | `authController.js` |
| Service | `authService.js` |
| Model | `userModel.js` |
| Database Entity | `users` |

Public registration and login requests are handled through authentication routes.

Protected identity operations use authentication middleware.

The controller coordinates authentication requests, while the service manages password hashing and token operations.

### 4.2 F02 — Club Directory and Administration

| Component | Implementation |
|---|---|
| Frontend | `pages/ClubsPage.jsx` |
| Routes | `clubRoutes.js` |
| Controller | `clubController.js` |
| Data Access | `clubModel.js` |
| Database Entities | `clubs`, `users`, `club_memberships` |

The club controller communicates directly with the club model.

Public reads support optional authentication. Protected club management operations enforce applicable role and ownership requirements.

### 4.3 F04 — Event Proposal and Approval

| Component | Implementation |
|---|---|
| Frontend | `EventWorkspace.jsx`, `EventProposalsPage.jsx`, `EventApprovalQueuePage.jsx` |
| Routes | `eventRoutes.js` |
| Authentication | `eventAuthMiddleware.js` |
| Controller | `eventController.js` |
| Service | `eventService.js` |
| Validation | `eventValidation.js` |
| Model | `eventModel.js` |
| Database Entities | `events`, `clubs`, `users` |

F04 provides the most explicit example of layered backend organization.

Its request path includes authentication, routing, controller handling, service-level business rules, validation, and model-level database operations.

### 4.4 F05 — Event Discovery and Filtering

| Component | Implementation |
|---|---|
| Frontend | `PublicEvents.jsx`, `EventFilters.jsx`, `EventCard.jsx` |
| API Client | `publicEventApi.js` |
| Routes | `publicEventRoutes.js` |
| Controller | `publicEventController.js` |
| Validation | `publicEventValidation.js` |
| Model | `publicEventModel.js` |
| Database Entities | `events`, `clubs` |

F05 uses public read endpoints.

Its controller validates query parameters and communicates directly with the public event model.

A separate business logic service is not required for this module.

### 4.5 F07 — QR Attendance and Check-in

| Component | Implementation |
|---|---|
| Frontend | `features/QRAttendance.jsx` |
| Routes | `attendanceRoutes.js` |
| Authentication | Shared authentication middleware |
| Service | `attendanceService.js` |
| Data Access | SQL queries within the service |
| Database Entities | `event_registrations`, `event_attendance`, `events`, `clubs`, `users` |

The route handlers invoke attendance service functions directly.

The service manages ticket generation, registration eligibility, check-in validation, ownership checks, and database operations.

A separate controller and model are not used for every attendance operation.

Existing registration records are required because F06 is outside the current integrated release.

### 4.6 F08 — Venue Booking and Conflict Detection

| Component | Implementation |
|---|---|
| Frontend | `features/VenueBooking.jsx` |
| Routes | `venueRoutes.js` |
| Controller | `venueController.js` |
| Service | `venueService.js` |
| Data Access | SQL queries and transactions within the service |
| Database Entities | `venues`, `venue_bookings`, `events`, `clubs`, `users` |

The controller delegates booking operations to the service layer.

The service implements booking validation, administrative review, and venue conflict detection.

### 4.7 F10 — Announcements and Notifications

| Component | Implementation |
|---|---|
| Frontend | `features/communication/F10Workspace.jsx` |
| Routes | `communicationRoutes.js` |
| Controller | `communicationController.js` |
| Service | `communicationService.js` |
| Data Access | SQL queries within the service |
| Database Entities | `announcements`, `notifications`, `users`, `clubs`, `events`, `club_memberships`, `event_registrations` |

The communication module supports announcement retrieval and notification management.

Public announcement reads are supported, while protected operations use authentication and feature-specific authorization.

Announcement creation is available through the backend API, but the corresponding frontend creation form is not implemented.

### 4.8 F11 — Feedback and Ratings

| Component | Implementation |
|---|---|
| Frontend | `features/feedback/F11Workspace.jsx` |
| Routes | `feedbackRoutes.js` |
| Controller | `feedbackController.js` |
| Service | `feedbackService.js` |
| Data Access | SQL queries within the service |
| Database Entities | `event_feedback`, `event_attendance`, `event_registrations`, `events`, `users` |

The feedback service enforces completed-event requirements, attendance eligibility, rating validation, and feedback ownership rules.

### 4.9 Architectural Variations

| Feature | Representative Backend Request Path |
|---|---|
| F01 | Route → Controller → Auth Service and User Model |
| F02 | Route → Controller → Model |
| F04 | Route → Controller → Service → Model |
| F05 | Route → Controller → Validation and Model |
| F07 | Route Handler → Service → Database |
| F08 | Route → Controller → Service → Database |
| F10 | Route → Controller → Service → Database |
| F11 | Route → Controller → Service → Database |

Authentication and authorization are applied where required.

These variations establish that CampusConnect uses a layered, MVC-inspired architecture rather than a uniformly strict MVC implementation.

### 4.10 Future-Scope Features

| Feature ID | Feature | Status |
|---|---|---|
| F03 | Club Membership Management | Future Scope |
| F06 | Registration and Waitlist | Future Scope |
| F09 | Volunteer Recruitment and Shifts | Future Scope |
| F12 | Club and Event Analytics | Future Scope |

These features are not presented as implemented modules.

---

## 5. Implemented Request and Response Workflows

### 5.1 F04 — Administrator Event Proposal Approval

An authenticated campus administrator reviews a pending event proposal through the approval queue.

**Endpoint:**

```http
PATCH /api/events/:eventId/review
```

The workflow includes:

1. The administrator opens the pending proposal queue.
2. The frontend retrieves pending proposals.
3. The administrator selects a proposal and submits an approval decision.
4. The request includes a bearer token and submission version.
5. Authentication middleware verifies the user.
6. The administrator role guard authorizes the review.
7. The controller passes the authenticated actor, proposal ID, and request body to the service.
8. The service validates proposal state and submission version.
9. The model locks the proposal row within a database transaction.
10. The approval decision and review metadata are persisted.
11. The API returns the updated proposal as JSON.
12. The frontend refreshes the pending proposal queue.

### F04 Sequence Diagram

```mermaid
sequenceDiagram
    actor Admin as Campus Administrator
    participant UI as Approval Queue
    participant API as Express Event Routes
    participant Auth as Authentication and RBAC
    participant C as Event Controller
    participant S as Event Service
    participant M as Event Model
    participant DB as PostgreSQL

    Admin->>UI: Select pending proposal
    Admin->>UI: Submit approval decision

    UI->>API: PATCH /api/events/:eventId/review
    API->>Auth: Verify bearer token and administrator role
    Auth-->>API: Authorized administrator
    API->>C: Review request
    C->>S: review(actor, eventId, body)

    S->>M: Begin transaction and lock proposal
    M->>DB: BEGIN and SELECT FOR UPDATE
    DB-->>M: Locked proposal row
    M-->>S: Proposal status and submission version

    alt Pending proposal and matching version
        S->>M: Save approval and review metadata
        M->>DB: UPDATE events RETURNING row
        DB-->>M: Updated proposal
        M-->>S: Updated proposal row
        S->>M: Complete transaction
        M->>DB: COMMIT
        S-->>C: Updated proposal
        C-->>UI: HTTP 200 JSON response
        UI->>API: Refresh pending proposal queue
    else Stale submission
        S-->>M: STALE_SUBMISSION error
        M->>DB: ROLLBACK
        M-->>S: Transaction rejected
        S-->>C: Conflict error
        C-->>API: Error propagated
        API-->>UI: HTTP 409 conflict response
        UI->>API: Refresh queue and display conflict
    end
```

**Diagram 2:** F04 event proposal approval and stale-submission handling.

### F04 Source References

| Component | Source Location |
|---|---|
| Frontend review submission | `EventApprovalQueuePage.jsx:41–62` |
| Event review route | `backend/src/routes/eventRoutes.js:26` |
| Event controller | `backend/src/controllers/eventController.js:12–14` |
| Business rules | `backend/src/services/eventService.js:103–111` |
| Record locking | `backend/src/models/eventModel.js:41–44` |
| Proposal update | `backend/src/models/eventModel.js:76–82` |

### 5.2 F05 — Public Event Discovery and Filtering

Users browse published campus events through a public event discovery interface.

**Endpoint:**

```http
GET /api/events
```

Supported query parameters include:

- `search`
- `category`
- `from`
- `to`
- `page`
- `limit`
- `sort`

The workflow includes:

1. The user enters event search or filter values.
2. The frontend constructs the supported URL query parameters.
3. The API client sends a public HTTP GET request.
4. Express forwards the request to the public event controller.
5. The controller parses and validates the query parameters.
6. The controller obtains the database connection pool.
7. The model queries published events using parameterized SQL.
8. PostgreSQL returns matching records and the result count.
9. The API returns event data and pagination information.
10. The frontend renders event cards, pagination, or an empty state.

### F05 Sequence Diagram

```mermaid
sequenceDiagram
    actor User as Public Visitor
    participant UI as Event Discovery Interface
    participant API as Public Event API Client
    participant R as Express Public Event Routes
    participant C as Public Event Controller
    participant V as Query Validation
    participant M as Public Event Model
    participant DB as PostgreSQL

    User->>UI: Apply search and filters
    UI->>API: Construct query parameters
    API->>R: GET /api/events
    R->>C: Process public event listing
    C->>V: Parse and validate query

    alt Invalid query
        V-->>C: Validation error
        C-->>API: HTTP 400 response
        API-->>UI: Display validation error
    else Valid query
        V-->>C: Validated filters

        alt Database pool unavailable
            C-->>API: HTTP 503 response
            API-->>UI: Display error and retry option
        else Database pool available
            C->>M: listPublicEvents(pool, filters)
            M->>DB: Query published events
            DB-->>M: Event rows and total count
            M-->>C: Data and pagination
            C-->>API: HTTP 200 JSON response
            API-->>UI: Render event cards and pagination
        end
    end
```

**Diagram 3:** F05 public event discovery and filtering request-response sequence.

### F05 Source References

| Component | Source Location |
|---|---|
| Search and filtering interface | `frontend/src/features/events/EventFilters.jsx:1–24` |
| Frontend data retrieval | `frontend/src/features/events/PublicEvents.jsx:25–74` |
| API client | `frontend/src/features/events/publicEventApi.js:1–22` |
| Public route | `backend/src/routes/publicEventRoutes.js:7–15` |
| Controller | `backend/src/controllers/publicEventController.js:8–18` |
| Query validation | `backend/src/validation/publicEventValidation.js:5–52` |
| Database model | `backend/src/models/publicEventModel.js:21–39` |

### 5.3 Event Lifecycle Integration Boundary

The architectural audit identified an important distinction between event approval and public publication.

| Workflow | Event Status |
|---|---|
| F04 administrator approval | `approved` |
| F05 public discovery | `published` only |

F04 approval does not automatically make an event appear in F05 public discovery.

Approval and publication are distinct lifecycle states.

A complete approval-to-publication workflow was not established by this audit and remains an integration limitation requiring further verification.

---
## 6. Architectural Pattern Selection Rationale

### 6.1 Separation of Concerns

The architecture separates presentation, request handling, authorization, business logic, and database access responsibilities.

This organization improves readability and allows developers to focus on specific application responsibilities.

### 6.2 Parallel Feature Development

CampusConnect was developed by four team members responsible for separate feature groups.

Feature-specific routes, controllers, services, models, and frontend components support parallel development.

Shared API contracts and database dependencies still require coordination between contributors.

### 6.3 Testability

Separating business logic and data access allows individual components to be tested with controlled dependencies.

The F04 implementation accepts service and model dependencies, while F05 supports configurable database pool access.

These boundaries support unit testing and isolated PostgreSQL integration testing.

### 6.4 Maintainability

The modular structure allows developers to locate feature-specific functionality and update related components.

Changes to shared authentication, database infrastructure, and API contracts may still affect multiple modules.

### 6.5 Security

Authentication middleware and role guards enforce protected operation requirements.

Additional service-level checks enforce ownership, eligibility, and workflow restrictions.

Authentication is not completely uniform because F04 retains a dedicated authentication implementation alongside the shared middleware.

### 6.6 Database Consistency

PostgreSQL supports relational constraints, parameterized queries, and transactions.

Transactions are particularly important for:

- Event proposal review.
- Attendance check-in.
- Venue booking conflict detection.
- Feedback eligibility verification.

### 6.7 Deployment Simplicity

The modular monolithic backend avoids the operational complexity of independently deploying and maintaining multiple backend services.

A single Express application and shared PostgreSQL database are appropriate for the current student project scope.

---

## 7. Comparison with Alternative Architectural Patterns

| Architectural Pattern | Advantages | Suitability for CampusConnect |
|---|---|---|
| Layered Architecture | Clear responsibilities and maintainability | High |
| MVC-inspired Architecture | Organizes presentation, request handling, and data access | High |
| Modular Monolith | Simple deployment and shared infrastructure | High |
| Microservices | Independent deployment and scaling | Unnecessary for the current scope |
| Entity–Control–Boundary | Useful conceptual modeling of responsibilities | Complementary modeling approach |
| CQRS | Separates read and write responsibilities | Additional complexity not currently required |

The selected architecture balances development effort, team collaboration, maintainability, testing, and deployment simplicity.

Microservices and CQRS may be reconsidered if future requirements justify their additional complexity.

---

## 8. Actual Implementation Evidence

### 8.1 Project Directory Structure

The following condensed directory structure represents the tracked CampusConnect implementation.

```text
campusconnect/
├── README.md
├── package.json
├── package-lock.json
├── jsdoc.json
│
├── frontend/
│   ├── index.html
│   ├── package.json
│   ├── vite.config.js
│   ├── public/
│   └── src/
│       ├── App.jsx
│       ├── main.jsx
│       ├── components/
│       ├── data/
│       ├── features/
│       │   ├── communication/
│       │   ├── events/
│       │   ├── feedback/
│       │   ├── QRAttendance.jsx
│       │   └── VenueBooking.jsx
│       ├── layouts/
│       └── pages/
│
├── backend/
│   ├── package.json
│   ├── src/
│   │   ├── app.js
│   │   ├── server.js
│   │   ├── config/
│   │   ├── controllers/
│   │   ├── middleware/
│   │   ├── models/
│   │   ├── routes/
│   │   ├── services/
│   │   └── validation/
│   └── test/
│
├── database/
│   ├── migrations/
│   └── seeds/
│
└── docs/
```

### 8.2 Directory Structure Evidence

The actual frontend, backend, and database directories were inspected using Windows Command Prompt.

```cmd
tree backend\src /A
tree frontend\src /A
tree database /A
```

<img width="618" height="695" alt="F41" src="https://github.com/user-attachments/assets/edeb312f-4800-4736-90a5-8bae3369f878" />


**Figure 1:** Actual CampusConnect frontend, backend, and database directory structure.

---

### 8.3 Frontend and Backend Communication

The Vite development configuration forwards API requests to the local Express backend.

**Actual Source Code:**

```javascript
proxy: { '/api': 'http://localhost:5000' },
```

**Source:** `frontend/vite.config.js:8`

This configuration supports frontend-backend communication during local development.

### 8.4 Express Router Integration

The public event discovery router and protected event proposal router are mounted within the shared Express application.

**Actual Source Code:**

```javascript
app.use('/api/events', createPublicEventRouter());
```

**Source:** `backend/src/app.js:25`

```javascript
app.use('/api/events', protectF04Routes, createEventRouter());
```

**Source:** `backend/src/app.js:44`

These statements illustrate modular API routing within one Express backend.

---

### 8.5 F04 Layered Implementation Evidence

#### Routing Layer

```javascript
router.patch('/:eventId/review', admin, parseBody, controller.review);
```

**Source:** `backend/src/routes/eventRoutes.js:26`

The route applies administrator authorization, body parsing, and controller handling.

#### Controller Layer

```javascript
res.json({ data: await service.review(req.user, req.params.eventId, req.body) });
```

**Source:** `backend/src/controllers/eventController.js:13`

The controller delegates proposal review business logic to the event service and returns the resulting data.

#### Service Layer

```javascript
if (review.submission_version !== event.submission_version) {
```

**Source:** `backend/src/services/eventService.js:107`

The service checks whether the administrator is reviewing the current submission version.

A stale review decision produces an HTTP 409 conflict error.

#### Model Layer

```javascript
const { rows } = await client.query('SELECT * FROM events WHERE id = $1 FOR UPDATE', [eventId]);
```

**Source:** `backend/src/models/eventModel.js:42`

The model uses a parameterized query and row-level locking during the event review transaction.

<img width="1088" height="278" alt="F42" src="https://github.com/user-attachments/assets/be72eec2-28c8-462e-b9dc-61693d77fb70" />

**Figure 2:** Actual source code evidence showing F04 route handling, controller delegation, service validation, and database persistence.

---

### 8.6 F05 Layered Implementation Evidence

#### Routing Layer

```javascript
router.get('/', controller.list);
```

**Source:** `backend/src/routes/publicEventRoutes.js:10`

The public route delegates event listing requests to the controller.

#### Validation

```javascript
const { filters, error } = validatePublicEventQuery(parsed.query);
```

**Source:** `backend/src/controllers/publicEventController.js:13`

The controller validates the public event query parameters.

#### Controller and Model Communication

```javascript
return res.json(await listPublicEvents(pool, filters));
```

**Source:** `backend/src/controllers/publicEventController.js:17`

The controller communicates directly with the public event model.

#### Published Event Query

```javascript
const publishedEvents = "FROM events e JOIN clubs c ON c.id = e.club_id WHERE e.status = 'published'";
```

**Source:** `backend/src/models/publicEventModel.js:3`

The model restricts public event discovery to published events.


<img width="1062" height="237" alt="F43" src="https://github.com/user-attachments/assets/ead9f98f-b7d1-4e8a-a743-77604f5e5136" />


**Figure 3:** Actual F05 source code evidence showing public routing, query validation, controller delegation, and published-event filtering.

---

### 8.7 F07 Direct Route-to-Service Communication

The QR attendance module demonstrates a different architectural path.

**Actual Source Code:**

```javascript
res.json({ data: await issueTicket(req.body?.registration_id, req.user) });
```

**Source:** `backend/src/routes/attendanceRoutes.js:21`

The route handler communicates directly with the attendance service without requiring a separate controller for this operation.

### 8.8 Database Migration Evidence

The F04 submission-version migration adds the version field used to prevent stale administrative review decisions.

**Actual SQL Excerpt:**

```sql
ADD COLUMN submission_version INTEGER NOT NULL DEFAULT 0
```

**Source:** `database/migrations/002_event_submission_version.sql:5`

This migration demonstrates the relationship between application workflow requirements and database schema changes.

---

## 9. Architectural Verification

### 9.1 Verified Repository

| Verification Item | Result |
|---|---|
| Repository | CampusConnect |
| Branch | `main` |
| Verified Revision | `825c3d4` |
| Working Tree | Clean during the audit |
| Frontend Organization | Verified through source inspection |
| Backend Organization | Verified through source inspection |
| Database Organization | Verified through source inspection |
| Integrated Features Mapped | 8 |
| Representative Workflows Traced | 2 |
| Architectural Diagrams Prepared | 3 |

### 9.2 Verification Methods

The architectural evaluation used:

- Git repository inspection.
- Tracked directory structure analysis.
- Frontend source inspection.
- Backend route, controller, service, and model inspection.
- Database migration inspection.
- Automated test structure inspection.
- Actual source code excerpts.
- Terminal-based implementation evidence.

The audit did not modify application files, install dependencies, execute database migrations, or perform new runtime application testing.

### 9.3 Previous Quality Verification

The earlier integrated documentation verification recorded the following results:

| Verification Activity | Previous Result |
|---|---|
| Backend regression tests | 73 passed |
| Failed tests | 0 |
| Skipped tests | 0 |
| PostgreSQL integration testing | Passed |
| Frontend production build | Passed |

These results provide previous implementation verification evidence.

They were not newly executed during the November 28 architectural audit.

Detailed testing documentation is available in Section 11 — Unit Testing.

---

## 10. Architectural Limitations and Recommendations

| Identified Limitation | Recommended Improvement |
|---|---|
| Layer boundaries vary across modules | Standardize architectural conventions where beneficial |
| Separate F04 authentication middleware | Review opportunities for shared authentication |
| Different API error structures | Introduce a consistent error response convention |
| Direct SQL inside several services | Consider dedicated data access modules where appropriate |
| Shared database dependencies | Maintain explicit schema and API contracts |
| F04 and F05 share the `/api/events` namespace | Preserve router ordering and reserved-path handling |
| F04 approval writes `approved`, but F05 reads `published` | Verify and complete the approval-to-publication lifecycle |
| Hardcoded local API origin in some authentication interfaces | Standardize configurable API base URLs |
| F07 depends on existing registration records | Complete registration integration when F06 is implemented |
| F10 announcement creation UI is unavailable | Implement the authorized announcement creation interface |
| Comprehensive runtime architecture verification not performed | Conduct additional end-to-end workflow testing |

These recommendations describe remaining improvement opportunities and are not presented as completed corrective actions.

---

## 11. Conclusion

CampusConnect follows a client-server layered architecture with MVC-inspired organization, selective service-layer implementation, and a modular monolithic Express backend.

The application integrates React-based frontend interfaces, Express API routes, authentication middleware, controllers, validation modules, business logic services, SQL models, and a shared PostgreSQL connection pool.

The architectural audit mapped all eight integrated features and traced the F04 event approval and F05 public event discovery workflows.

The selected architecture provides a practical balance between modularity, maintainability, testability, team collaboration, and deployment simplicity.

Actual source code evidence and architectural limitations were documented to accurately represent the current implementation.

---

## 12. References and Supporting Evidence

- [CampusConnect GitHub Repository](https://github.com/anantabhowmik038/campusconnect)
- [Verified Source Revision](https://github.com/anantabhowmik038/campusconnect/tree/825c3d4)
- [Express Application Configuration](https://github.com/anantabhowmik038/campusconnect/blob/825c3d4/backend/src/app.js)
- [Backend Source Structure](https://github.com/anantabhowmik038/campusconnect/tree/825c3d4/backend/src)
- [Frontend Source Structure](https://github.com/anantabhowmik038/campusconnect/tree/825c3d4/frontend/src)
- [Database Migrations](https://github.com/anantabhowmik038/campusconnect/tree/825c3d4/database/migrations)
- [F04 and F05 Integration PR #18](https://github.com/anantabhowmik038/campusconnect/pull/18)
- [React Documentation](https://react.dev/)
- [Express Documentation](https://expressjs.com/)
- [PostgreSQL Documentation](https://www.postgresql.org/docs/)
- [Vite Documentation](https://vite.dev/)
