# Software Design Specification (SDS)

**Project:** CampusConnect — Campus Event & Club Management System  
**Responsible Member:** Ananta Bhowmik  
**Status:** Draft — System-Wide Integration Pending

## 1. Overview

The Software Design Specification describes the proposed design and behavior of CampusConnect based on the Software Requirements Specification.

The design documentation follows the UML, use case, state diagram, and Data Flow Diagram conventions discussed in CSE451 faculty lectures.

## 2. UML Use Case Diagrams

The UML Use Case Diagrams describe interactions between external actors and the CampusConnect system.

Primary actors include:

- Student
- Club Officer
- Campus Administrator

Use case coverage is organized according to the four feature modules:

- F01–F03: Authentication and Club Management
- F04–F06: Event Lifecycle and Registration
- F07–F09: Event Operations
- F10–F12: Communication and Analytics

The final integrated use case coverage will be verified against the SRS.

## 3. Use Case Narratives

Each documented use case should contain:

1. Use Case ID and Title
2. Actors
3. Preconditions
4. Trigger
5. Main Success Scenario
6. Alternate or Exceptional Flows
7. Postconditions
8. Relevant Non-Functional Requirements

The F04–F06 module has an initial set of ten use case narratives prepared in Overleaf.

## 4. UML State Diagrams

The planned system-level state diagram coverage includes at least four distinct objects:

- Club Membership
- Event Proposal
- Event Registration
- Venue Booking

Each diagram will illustrate relevant states, transition events, conditions, and initial/final states where appropriate.

## 5. Data Flow Diagram — Level 0

The faculty-style DFD Level 0 represents CampusConnect using one central system process, **Process 0 — CampusConnect System**, with external entities and labeled incoming/outgoing data flows.

The planned external entities are Student, Club Officer, and Campus Administrator.

The final data flows must reflect all twelve system features and be validated by the four members.

## 6. System Design Consistency

The design artifacts will be checked for consistency with:

- Final user stories and functional requirements
- User roles and access permissions
- Event and registration workflows
- Database and API contracts
- Implemented system behavior

## 7. Supporting Evidence

- UML Use Case Diagram PDF: Pending link
- Use Case Narratives PDF: Pending link
- State Diagrams PDF: Pending link
- DFD Level 0 PDF: Pending link
- Final SDS Overleaf Project: Pending link

## 8. Review Status

Initial diagrams and module documentation have been prepared. Full team integration, consistency checking, and final approval are pending.