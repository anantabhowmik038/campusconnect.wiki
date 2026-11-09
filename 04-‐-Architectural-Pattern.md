# Architectural Pattern

**Project:** CampusConnect — Campus Event & Club Management System  
**Responsible Member:** Omar Khaium  
**Status:** Proposed — Pending Team Approval

## 1. Introduction

A software architectural pattern defines how application responsibilities are organized and how different components communicate.

CampusConnect requires a modular structure because four team members are developing separate but interconnected features.

## 2. Proposed Architectural Pattern

**Model–View–Controller (MVC) with Service Layer**

This pattern is proposed for the CampusConnect web application.

### View

Responsible for presenting the user interface and handling user interactions.

Proposed technology: React.

Examples:
- Event Discovery Page
- Event Registration Form
- Club Membership Page
- Analytics Dashboard

### Controller

Responsible for handling HTTP requests, validating request-level information, and returning responses.

Proposed technology: Express.js.

Examples:
- Event Controller
- Registration Controller
- Club Controller

### Service Layer

Responsible for application business rules and workflows.

Examples:
- Event approval validation
- Registration capacity enforcement
- Waitlist promotion
- Venue conflict detection

### Model and Data Access Layer

Responsible for persistent data access and interaction with the database.

Proposed database: PostgreSQL.

Examples:
- User
- Club
- Event
- Registration
- Venue Booking

## 3. Proposed Request Flow

User Interface → API Controller → Service Layer → Data Access Layer → Database

The response follows the reverse path back to the user interface.

## 4. Justification

MVC with Service Layer is suitable for CampusConnect because it:

- Separates presentation, request handling, business rules, and data access.
- Reduces unnecessary coupling between components.
- Supports four-member parallel development.
- Improves testability and maintainability.
- Makes responsibilities easier to understand and review.

## 5. Comparison with Alternatives

ECB is another useful responsibility-separation pattern, but MVC with Service Layer maps more directly to the proposed web application structure.

CQRS can be beneficial for systems with significantly different read and write requirements, but its additional complexity may not be necessary for the current course project.

## 6. Implementation Evidence

The final page must include:

- Approved architecture decision
- Architecture diagram
- Actual project directory structure
- Real controller, service, and model examples
- Screenshot or code reference demonstrating the implementation

## 7. Final Status

Architecture selection and implementation verification are pending. This section will be updated after team approval and actual development.