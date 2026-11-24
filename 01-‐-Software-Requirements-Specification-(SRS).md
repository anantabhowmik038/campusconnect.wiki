# Software Requirements Specification (SRS)

**Project:** CampusConnect — Campus Event & Club Management System  
**Course:** CSE451 Software Engineering  
**Responsible Member (F01–F03):** Tasnim Binte Rabbani  
**Status:** Updated with F01–F03 Specifications — Pending Final Team Alignment

---

## 1. Introduction
**CampusConnect** is a web-based platform designed to manage university clubs, campus events, student participation, event registration, attendance, venue reservations, and club-related communication.

The purpose of this Software Requirements Specification (SRS) is to define the functional and non-functional requirements of the proposed system, with detailed specifications and acceptance criteria provided for **F01**, **F02**, and **F03** (assigned to Tasnim Binte Rabbani).

---

## 2. System Users
The system supports three primary roles:
* **Student:** Discovers clubs and events, applies for membership, tracks membership status, leaves clubs, registers for events, and submits feedback.
* **Club Officer:** Manages club-related activities and club information, reviews membership requests, proposes events, and coordinates event operations.
* **Campus Administrator:** Reviews and approves/rejects club creation requests and event proposals, manages authorized administrative activities, and oversees system operations.

---

## 3. Functional Requirements

| ID | Functional Requirement | Assigned Owner | Scope Summary |
| :--- | :--- | :--- | :--- |
| **F01** | User Authentication and Role-Based Access Control | Tasnim Binte Rabbani | Student registration, login, RBAC (`student`, `club_officer`, `campus_admin`), password & profile management |
| **F02** | Club Directory and Administration | Tasnim Binte Rabbani | Club creation requests, club approval/rejection, searchable club directory, club info updates |
| **F03** | Club Membership Management | Tasnim Binte Rabbani | Club membership requests, officer approval/rejection, status tracking, leave club |
| **F04** | Event Proposal and Approval | Team Member | Event creation and administrative approval workflow |
| **F05** | Event Discovery and Advanced Filtering | Team Member | Browsing and filtering campus events |
| **F06** | Event Registration and Waitlist Management | Team Member | Event sign-ups, capacity handling, and waitlists |
| **F07** | QR-Based Event Attendance | Team Member | Attendance verification via QR scanning |
| **F08** | Venue Booking and Conflict Detection | Team Member | Room/venue reservations with conflict checks |
| **F09** | Volunteer Recruitment and Shift Assignment | Team Member | Assigning volunteers and shifts for events |
| **F10** | Announcements and In-App Notifications | Team Member | Posting announcements and real-time/in-app alerts |
| **F11** | Post-Event Feedback and Ratings | Team Member | Collecting attendee ratings and reviews |
| **F12** | Club and Event Analytics Dashboard | Team Member | Summary metrics and reporting for clubs and events |

---

## 4. Detailed Requirements & Acceptance Criteria (F01–F03)

### 4.1 F01 — User Authentication and Role-Based Access Control (RBAC)
* **Student Registration:** Users can register with valid details; passwords are hashed before storage, and accounts default to a non-privileged role.
* **User Login & Token Handling:** Authenticated users with active accounts receive a valid signed JWT token; inactive accounts and invalid/expired tokens are rejected.
* **Role-Based Access Control:** Access to protected routes and administrative actions is restricted based on the user's verified role (`student`, `club_officer`, `campus_admin`).
* **Profile & Password Management:** Logged-in users can view/update their profile information and change passwords securely.
* **Acceptance Criteria:**
  * Public registration blocks self-assignment of privileged roles (such as `campus_admin`).
  * Valid credentials return token and role-appropriate access; invalid credentials or expired/invalid tokens return authorization/authentication errors.
  * Inactive accounts cannot log in or access protected endpoints.

### 4.2 F02 — Club Directory and Administration
* **Club Creation Request:** Users/officers can submit a new club request with club name, description, and relevant details, initially set to pending review.
* **Club Approval / Rejection:** Campus Administrators can review pending club requests and approve or reject them.
* **Club Directory & Search:** Students and users can browse and search approved/active clubs in the directory.
* **Club Information Updates:** Authorized club officers can update club information/details.
* **Acceptance Criteria:**
  * Newly submitted clubs start in a pending state and do not appear as active approved clubs until approved.
  * Only authorized administrators can approve or reject club creation requests.
  * Approved clubs appear in search and directory listings with accurate details.

### 4.3 F03 — Club Membership Management
* **Club Membership Request:** Students can request membership for an approved/active club.
* **Membership Approval / Rejection:** Club Officers can approve or reject pending membership requests for their club.
* **Membership Status Tracking:** Students can view the current status (`Pending`, `Approved`, `Rejected`, or left/inactive) of their membership requests.
* **Leave Club Functionality:** Active club members can leave a club, updating their membership status accordingly.
* **Acceptance Criteria:**
  * Duplicate active/pending requests for the same club by the same student are prevented.
  * Approving or rejecting a request immediately updates the status visible to the student and officer.
  * Leaving a club removes active membership privileges for that club.

---

## 5. User Stories (F01–F03)
* **US-01 (Registration):** As a **Student**, I want to register an account with my details, so that I can use CampusConnect and join clubs.
* **US-02 (Login):** As a **Registered User**, I want to log in securely, so that I can access my dashboard according to my role.
* **US-03 (RBAC):** As a **Campus Administrator**, I want role permissions enforced strictly on protected actions, so that unauthorized users cannot perform privileged operations.
* **US-04 (Profile & Password):** As a **Logged-in User**, I want to manage my profile and password, so that my account stays accurate and secure.
* **US-05 (Create Club):** As a **Club Officer / Applicant**, I want to submit a club creation request, so that it can be reviewed for approval.
* **US-06 (Approve/Reject Club):** As a **Campus Administrator**, I want to approve or reject pending club requests, so that only valid clubs operate on campus.
* **US-07 (Directory & Search):** As a **Student**, I want to search and view clubs in the directory, so that I can find clubs aligned with my interests.
* **US-08 (Update Club Info):** As a **Club Officer**, I want to update club information, so that members see current club details.
* **US-09 (Request Membership):** As a **Student**, I want to send a membership request to a club, so that I can become a member.
* **US-10 (Review Membership):** As a **Club Officer**, I want to approve or reject membership requests for my club, so that club membership is properly managed.
* **US-11 (Track Status):** As a **Student**, I want to track my club membership status, so that I know whether my request is pending, approved, or rejected.
* **US-12 (Leave Club):** As a **Club Member**, I want to leave a club, so that I am no longer listed as an active member of that club.

---

## 6. Use Cases, DFD Level 0 & Diagrams

### 6.1 Use Case Narratives (F01–F03)
* **UC-01: User Registration & Login (F01)**
  * **Actors:** Student / User, Campus Administrator
  * **Pre-condition:** User accesses the registration/login interface.
  * **Main Flow:** User submits registration or login details; system validates inputs, checks account status, hashes/verifies password, assigns default non-privileged role on registration, and issues a valid token on login.
  * **Alternative / Exception Flow:** Invalid inputs, duplicate email, inactive account, or invalid/expired token results in rejection and error feedback.
  * **Post-condition:** Account is created or session is authenticated with role permissions applied.
* **UC-02: Club Creation, Approval & Directory Management (F02)**
  * **Actors:** Club Officer / Applicant, Campus Administrator, Student
  * **Pre-condition:** User is authenticated; club request form is accessed.
  * **Main Flow:** Applicant submits club details (pending state); Admin approves or rejects; approved clubs become searchable in the directory and editable by authorized officers.
  * **Alternative / Exception Flow:** Missing/invalid fields or unauthorized approval attempts are blocked.
  * **Post-condition:** Club state (`Pending`, `Approved`, `Rejected`, or updated details) is saved and reflected appropriately.
* **UC-03: Club Membership Request, Approval & Leave Club (F03)**
  * **Actors:** Student, Club Officer
  * **Pre-condition:** Student is logged in and club is active/approved.
  * **Main Flow:** Student requests membership (`Pending`); Club Officer approves or rejects; student tracks status; active members can choose to leave the club.
  * **Alternative / Exception Flow:** Duplicate requests or actions on non-existent/unauthorized records are rejected.
  * **Post-condition:** Membership state and status tracker are updated.

### 6.2 Visual Diagrams (Manual Image Upload)
* **UML Use Case Diagram (F01–F03):**  
  `![UML Use Case Diagram - F01, F02, F03](https://raw.githubusercontent.com/anantabhowmik038/campusconnect/refs/heads/feat/f02-club-management/docs/images/use-case-diagram.jpeg)`  
* **DFD Level 0 (Context Diagram):**  
  `![DFD Level 0 - Context Diagram](https://raw.githubusercontent.com/anantabhowmik038/campusconnect/refs/heads/feat/f02-club-management/docs/images/dfd-level-zero.jpeg)`  

---

## 7. Non-Functional Requirements
The system should provide:
* **Security:** Authentication, authorization, input validation, protection against privilege escalation, and protected user data.
* **Usability:** Clear navigation, responsive layouts, and understandable feedback messages.
* **Reliability:** Consistent registration, membership, and administrative operations.
* **Maintainability:** Modular code, coding conventions, and source documentation.
* **Performance:** Efficient database queries and responsive user interactions.
* **Compatibility:** Support for commonly used modern desktop and mobile browsers.

Specific performance targets and evaluation results will be documented after implementation and testing.

---

## 8. Requirements Documentation & Supporting Documents
The complete SRS includes:
* Project introduction and scope
* Overall system description
* User roles and stakeholders
* Functional requirements (F01–F12) and user stories
* Non-functional requirements
* Use cases and acceptance criteria
* Assumptions and constraints

**Supporting Documents:**
* Final SRS document: *Pending link*
* Overleaf SRS project: *Pending link*
* User Story documentation: *Pending link*

---

## 9. Review Status
The SRS has been worked on during the requirements phase and updated with specifications for **F01–F03**. Final alignment with the implemented system and full team review are pending.

**Final Deliverable:** Reviewed SRS documentation with supporting references and diagrams.<html>
<body>
<!--StartFragment--><h1 data-pm-slice="1 1 []"><span>Software Requirements Specification (SRS)</span></h1><p><strong><span>Project:</span></strong><span> CampusConnect — Campus Event &amp; Club Management System</span><br><strong><span>Course:</span></strong><span> CSE451 Software Engineering</span><br><strong><span>Responsible Member:</span></strong><span> Tasnim Binte Rabbani</span><br><strong><span>Status:</span></strong><span> Draft — Pending Final Team Review</span></p><h2><span>1. Introduction</span></h2><p><span>CampusConnect is a web-based platform designed to manage university clubs, campus events, student participation, event registration, attendance, venue reservations, and club-related communication.</span></p><p><span>The purpose of the Software Requirements Specification (SRS) is to define the functional and non-functional requirements of the proposed system.</span></p><h2><span>2. System Users</span></h2><p><span>The system supports three primary roles:</span></p><ul data-spread="false"><li><p><strong><span>Student:</span></strong><span> Discovers clubs and events, applies for membership, registers for events, and submits feedback.</span></p></li><li><p><strong><span>Club Officer:</span></strong><span> Manages club-related activities, proposes events, and coordinates event operations.</span></p></li><li><p><strong><span>Campus Administrator:</span></strong><span> Manages authorized administrative activities, reviews event proposals, and oversees system operations.</span></p></li></ul><h2><span>3. Functional Requirements</span></h2>
ID | Functional Requirement
-- | --
F01 | User Authentication and Role-Based Access Control
F02 | Club Directory and Administration
F03 | Club Membership Management
F04 | Event Proposal and Approval
F05 | Event Discovery and Advanced Filtering
F06 | Event Registration and Waitlist Management
F07 | QR-Based Event Attendance
F08 | Venue Booking and Conflict Detection
F09 | Volunteer Recruitment and Shift Assignment
F10 | Announcements and In-App Notifications
F11 | Post-Event Feedback and Ratings
F12 | Club and Event Analytics Dashboard

<p><span>Each feature will be documented through user stories and acceptance criteria.</span></p><h2><span>4. Non-Functional Requirements</span></h2><p><span>The system should provide:</span></p><ul data-spread="false"><li><p><strong><span>Security:</span></strong><span> Authentication, authorization, input validation, and protected user data.</span></p></li><li><p><strong><span>Usability:</span></strong><span> Clear navigation, responsive layouts, and understandable feedback messages.</span></p></li><li><p><strong><span>Reliability:</span></strong><span> Consistent registration, attendance, and booking operations.</span></p></li><li><p><strong><span>Maintainability:</span></strong><span> Modular code, coding conventions, and source documentation.</span></p></li><li><p><strong><span>Performance:</span></strong><span> Efficient database queries and responsive user interactions.</span></p></li><li><p><strong><span>Compatibility:</span></strong><span> Support for commonly used modern desktop and mobile browsers.</span></p></li></ul><p><span>Specific performance targets and evaluation results will be documented after implementation.</span></p><h2><span>5. Requirements Documentation</span></h2><p><span>The complete SRS will include:</span></p><ul data-spread="false"><li><p><span>Project introduction and scope</span></p></li><li><p><span>Overall system description</span></p></li><li><p><span>User roles and stakeholders</span></p></li><li><p><span>Functional requirements and user stories</span></p></li><li><p><span>Non-functional requirements</span></p></li><li><p><span>Use cases and acceptance criteria</span></p></li><li><p><span>Assumptions and constraints</span></p></li></ul><h2><span>6. Supporting Documents</span></h2><ul data-spread="false"><li><p><span>Final SRS document: Pending link</span></p></li><li><p><span>Overleaf SRS project: Pending link</span></p></li><li><p><span>User Story documentation: Pending link</span></p></li></ul><h2><span>7. Review Status</span></h2><p><span>The SRS has been worked on during the requirements phase. Final alignment with the implemented system and team review are pending.</span></p><p><strong><span>Final Deliverable:</span></strong><span> Reviewed SRS documentation with supporting references.</span></p><!--EndFragment-->
</body>
</html>