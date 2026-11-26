# UI Design

**Project:** CampusConnect — Campus Event & Club Management System  
**Documentation Owner:** Rayed Mahmud  
**Technology:** React, CSS and Vite  
**Reviewed Commit:** `9cd8676`  
**Documentation Date:** November 26, 2026  
**Status:** Eight Feature Interfaces Integrated; Manual Verification Partially Completed  

---

## 1. Introduction

The CampusConnect user interface provides students, club officers, and campus administrators with a shared platform for campus event and club management.

The application uses React components, reusable interface elements, shared navigation, forms, status indicators, and validation messages.

Eight of the twelve originally planned features have been implemented and integrated into the current application.

---

## 2. UI Design Objectives

- Provide clear and consistent navigation.
- Use familiar campus-related terminology.
- Support desktop and mobile layouts.
- Support role-specific user workflows.
- Provide understandable labels and validation messages.
- Display meaningful status and feedback messages.
- Reduce unnecessary steps in common tasks.
- Maintain consistent typography, colors, spacing, and components.

Remaining usability limitations are documented in Section 08.

---

## 3. Implemented User Interface Screens

| Feature ID | Interface | Main Function | Intended User |
|---|---|---|---|
| Shared | Home Dashboard | Application overview and navigation | All Users |
| F01 | Login and Registration | User authentication | All Users |
| F02 | Club Directory | Club browsing and administration | Students, Officers, Administrators |
| F04 | Event Proposal | Create, edit and submit proposals | Club Officer |
| F04 | Approval Queue | Review, approve or reject proposals | Campus Administrator |
| F05 | Event Discovery | Browse, search and filter published events | All Users |
| F05 | Event Details | View published event information | All Users |
| F07 | QR Attendance | Generate tickets and record attendance | Students, Officers, Administrators |
| F08 | Venue Booking | Request and review venue reservations | Officers, Administrators |
| F10 | Announcements and Notifications | View announcements and manage notifications | Authorized Users |
| F11 | Feedback and Ratings | Submit and manage eligible event feedback | Eligible Students |

### Features Outside the Current Integrated Release

| Feature ID | Feature | Status |
|---|---|---|
| F03 | Club Membership Management | Future Scope |
| F06 | Registration and Waitlist | Future Scope |
| F09 | Volunteer Recruitment and Shifts | Future Scope |
| F12 | Club and Event Analytics | Future Scope |

---

## 4. Design Consistency

### 4.1 Color Scheme

The application follows a shared visual design.

| Design Element | Visual Convention |
|---|---|
| Sidebar | Dark navy |
| Primary buttons | Green |
| Content background | Light neutral colors |
| Information cards | White |
| Implemented status | Green badges |
| Future Scope status | Neutral badges |

Some text contrast limitations were identified through Lighthouse and are documented in Section 08.

### 4.2 Typography and Layout

The application uses:

- Clear page headings and form labels.
- Consistent content spacing.
- Card-based information grouping.
- Shared navigation components.
- Tables and structured data presentation.

### 4.3 Forms and Interactive Controls

Forms use text inputs, dropdown selectors, date controls, action buttons, and validation messages according to feature requirements.

These controls support authentication, event proposals, event filtering, QR attendance, venue booking, and feedback submission.

### 4.4 Responsive Design

Responsive CSS and flexible layouts support different viewport sizes.

Comprehensive interactive mobile verification remains pending. The mobile navigation limitation identified during usability evaluation is documented in Section 08.

---

## 5. Representative UI Screenshots

The following subsections present representative interfaces from the implemented CampusConnect application.

### 5.1 Shared Home Dashboard

**Feature:** Shared Application Interface  
**User Role:** All Users  

The dashboard provides a common entry point to the application.

**Main Functions:**

- Navigation to available feature workspaces.
- Application overview.
- Implementation status display.
- Team ownership information.
- Backend connectivity information.

The updated dashboard displays eight implemented features out of twelve planned features.

<p align="center">
  <img src="https://github.com/user-attachments/assets/bd7a80bc-0f6d-48c7-b081-aa0a0c169120" width="800" alt="CampusConnect Home Dashboard">
</p>

**Figure 1:** CampusConnect home dashboard showing the application overview and implementation progress.

---

### 5.2 Feature Implementation Overview

**Feature:** Shared Application Interface  
**User Role:** All Users  

The feature overview organizes functionality according to the four team members' assigned responsibility groups.

Implemented features display green status badges, while features outside the current release display neutral Future Scope badges.

<p align="center">
  <img src="https://github.com/user-attachments/assets/8c65ddf0-271e-49e0-a1a9-c359b9350d97" width="800" alt="Feature Implementation Overview">
</p>

**Figure 2:** Feature cards showing implemented and future-scope modules.

---

### 5.3 F01 — Login and Authentication

**Feature ID:** F01  
**Feature Owner:** Tasnim Binte Rabbani  
**User Role:** Student, Club Officer and Campus Administrator  

The login interface allows registered users to authenticate using their credentials.

**Main Functions:**

- Email and password input.
- Login submission.
- Authentication error feedback.
- Access to authorized functionality.

The backend verifies authentication tokens and user roles before allowing protected operations.

<p align="center">
  <img src="https://github.com/user-attachments/assets/4a805633-548f-4c77-aa04-ea63e22de6fc" width="800" alt="CampusConnect Login Interface">
</p>

**Figure 3:** CampusConnect login and authentication interface.

**Evidence:** [Shared Authentication Integration PR #18](https://github.com/anantabhowmik038/campusconnect/pull/18)

---

### 5.4 F02 — Club Directory and Administration

**Feature ID:** F02  
**Feature Owner:** Tasnim Binte Rabbani  
**User Role:** Student, Club Officer and Campus Administrator  

The club directory provides access to available campus clubs.

**Main Functions:**

- Browse available clubs.
- Search for clubs.
- Filter clubs by category.
- View club information.
- Access authorized club administration operations.

Club management permissions are enforced through backend authorization.

<p align="center">
  <img src="https://github.com/user-attachments/assets/d2af6d6e-e70b-4deb-aa36-22f233702800" width="800" alt="Club Directory and Administration">
</p>

**Figure 4:** Club directory and filtering interface.

**Evidence:** [F02 Pull Request #12](https://github.com/anantabhowmik038/campusconnect/pull/12)

---

### 5.5 F04 — Event Proposal and Approval

**Feature ID:** F04  
**Feature Owner:** Ananta Bhowmik  
**User Role:** Club Officer and Campus Administrator  

#### Event Proposal Interface

Club officers use the proposal interface to prepare and submit event proposals.

**Main Functions:**

- Create event proposals.
- Edit draft proposals.
- Submit proposals for review.
- View proposal status.
- Review rejection feedback.
- Revise and resubmit rejected proposals.

<p align="center">
  <img src="https://github.com/user-attachments/assets/66e1223a-0cc2-4d24-a03d-37f58d754b51" width="800" alt="F04 Event Proposal Interface">
</p>

**Figure 5(a):** F04 event proposal management interface.

<p align="center">
  <img src="https://github.com/user-attachments/assets/c5144e50-7d3a-401b-b3d1-570519f6e273" width="800" alt="F04 Additional Interface Evidence">
</p>

**Figure 5(b):** Additional interface evidence for the F04 event proposal and approval module.

#### Administrator Approval Queue

Campus administrators use the approval queue to review submitted proposals.

**Main Functions:**

- View pending event proposals.
- Review proposal information.
- Approve eligible proposals.
- Reject proposals with feedback.
- Prevent invalid or outdated review decisions.

Additional approval, rejection, revision, and resubmission screenshots are documented in the individual F04 Wiki page.

**Supporting Documentation:**

- [F04 Individual Wiki](https://github.com/anantabhowmik038/campusconnect/wiki/F04-%E2%80%94-Event-Proposal-and-Approval-%E2%80%94-Ananta-Bhowmik)
- [F04 Pull Request #7](https://github.com/anantabhowmik038/campusconnect/pull/7)
- [F04 Integration PR #18](https://github.com/anantabhowmik038/campusconnect/pull/18)

---
### 5.6 F05 — Event Discovery and Filtering

**Feature ID:** F05  
**Feature Owner:** Ananta Bhowmik  
**User Role:** All Users  

#### Event Discovery Interface

The event discovery interface allows users to browse published campus events.

**Main Functions:**

- Keyword search.
- Category filtering.
- Date-range filtering.
- Sorting and pagination.
- Published event listing.
- Filter reset.

#### Event Details Interface

The event details interface presents information about a selected published event.

**Main Functions:**

- View event title and description.
- View available event information.
- Review event schedule and location.
- Return to the event listing with filter restoration.

<p align="center">
  <img src="https://github.com/user-attachments/assets/ce0e9dfc-409a-4963-856b-3ab4bbf73d1c" width="800" alt="F05 Event Discovery Interface Evidence">
</p>

**Figure 6(a):** Representative interface evidence for F05 Event Discovery and Filtering.

<p align="center">
  <img src="https://github.com/user-attachments/assets/ee02b2d3-5584-4ef2-ac56-5ec17f02c15f" width="800" alt="F05 Additional Interface Evidence">
</p>

**Figure 6(b):** Additional interface evidence for the F05 module.

**Supporting Documentation:**

- [F05 Pull Request #8](https://github.com/anantabhowmik038/campusconnect/pull/8)
- [F05 Integration PR #18](https://github.com/anantabhowmik038/campusconnect/pull/18)

---

### 5.7 F07 — QR Attendance and Check-in

**Feature ID:** F07  
**Feature Owner:** Rayed Mahmud  
**User Role:** Eligible Student, Club Officer and Campus Administrator  

The QR attendance workspace supports ticket generation and authorized event check-in.

**Main Functions:**

- Select an eligible registered event.
- Generate signed QR attendance tickets.
- Provide camera scanning controls.
- Support manual ticket entry.
- Confirm authorized check-in.
- Display attendance rosters.

The backend prevents duplicate check-ins and rejects invalid, expired, or tampered tickets.

<p align="center">
  <img src="https://github.com/user-attachments/assets/9b08ba82-a1b6-423b-8f01-96510b43a15c" width="800" alt="QR Attendance and Check-in Workspace">
</p>

**Figure 7:** QR attendance and check-in workspace.

**Implementation Note:** Existing eligible registration records are required because F06 is outside the current integrated scope. Physical-camera testing remains pending.

**Evidence:** [F07 Integration PR #22](https://github.com/anantabhowmik038/campusconnect/pull/22)

---

### 5.8 F08 — Venue Booking and Conflict Detection

**Feature ID:** F08  
**Feature Owner:** Rayed Mahmud  
**User Role:** Club Officer and Campus Administrator  

The venue booking workspace supports venue selection, booking requests, and administrative review.

**Main Functions:**

- Browse available venues.
- View the booking calendar.
- Submit venue booking requests.
- Review pending requests.
- Approve or reject booking requests.
- Prevent overlapping venue approvals through application-level database transactions.

<p align="center">
  <img src="https://github.com/user-attachments/assets/c250e5cd-7ac9-4c6c-bc30-61c9fa144d14" width="800" alt="Venue Booking and Conflict Detection">
</p>

**Figure 8:** Venue booking and calendar interface.

**Evidence:** [F08 Integration PR #21](https://github.com/anantabhowmik038/campusconnect/pull/21)

---

### 5.9 F10 — Announcements and Notifications

**Feature ID:** F10  
**Feature Owner:** Omar Khaium  
**User Role:** Authorized Users  

The communication workspace presents announcements and user-specific notifications.

**Main Functions:**

- View available announcements.
- Refresh announcement information.
- Display user-specific notifications.
- Mark individual notifications as read.
- Mark all notifications as read.

<p align="center">
  <img src="https://github.com/user-attachments/assets/965e2736-e0f3-4b94-9e96-f98d6c48e694" width="800" alt="Announcements and Notifications Workspace">
</p>

**Figure 9:** Announcement feed and notification management interface.

**Implementation Limitation:** Announcement publication is supported by the backend API, but the corresponding browser-based creation form remains outside the current implemented interface.

**Evidence:** [F10 Integration PR #19](https://github.com/anantabhowmik038/campusconnect/pull/19)

---

### 5.10 F11 — Post-Event Feedback and Ratings

**Feature ID:** F11  
**Feature Owner:** Omar Khaium  
**User Role:** Eligible Student  

The feedback workspace allows eligible attendees to provide feedback for completed events.

**Main Functions:**

- Select an eligible completed event.
- Select a rating between 1 and 5.
- Enter an optional written review.
- Save and update feedback.
- Delete existing feedback.
- View feedback summaries.

The submission button remains disabled before an eligible event is selected.

<p align="center">
  <img src="https://github.com/user-attachments/assets/bbb23d7a-fa24-489d-885c-6fbf3502e6a1" width="800" alt="Post-Event Feedback and Ratings Workspace">
</p>

**Figure 10:** Post-event feedback form and rating summary interface.

**Implementation Note:** Feedback eligibility requires a completed event and a recorded attendance record.

**Evidence:** [F11 Integration PR #20](https://github.com/anantabhowmik038/campusconnect/pull/20)

---

## 6. UI Design and Implementation Process

The development and review activities included:

1. Reviewing functional requirements and feature responsibilities.
2. Identifying required screens and user interactions.
3. Developing React components and interface layouts.
4. Connecting frontend interfaces with backend APIs.
5. Integrating independently developed feature workspaces.
6. Resolving shared navigation and styling conflicts.
7. Reviewing usability and accessibility characteristics.
8. Correcting inaccurate feature implementation statuses.
9. Collecting representative application screenshots.

The implementation process combined individual feature development with shared application integration.

---

## 7. UI Improvement Evidence

### 7.1 Dashboard Implementation Status Correction

The original dashboard displayed all twelve features as Planned, including features that had already been implemented and integrated.

The dashboard was subsequently corrected to represent the actual implementation status.

| Interface Element | Previous Design | Corrected Design |
|---|---|---|
| Feature status | All features displayed Planned | Eight Implemented and four Future Scope |
| Implementation count | Twelve planned features | Eight of twelve implemented |
| Status badges | Generic planned badges | Green and neutral status badges |
| Feature descriptions | Implementation pending | Updated functionality descriptions |

### 7.2 Verification

The corrected dashboard was observed in Chrome, and the frontend production build passed.

The updated interface is presented in Figures 1 and 2.

**Supporting Evidence:**

- [Dashboard Correction Commit](https://github.com/anantabhowmik038/campusconnect/commit/73ee90b)
- [Dashboard Correction PR #23](https://github.com/anantabhowmik038/campusconnect/pull/23)

---

## 8. Usability and Accessibility Evaluation

The application interface was evaluated using:

- Nielsen's 10 Usability Heuristics.
- OpenAI Codex-assisted source inspection.
- Google Chrome Developer Tools.
- Google Lighthouse.

### 8.1 Lighthouse Audit Results

| Evaluation Category | Latest Score | Assessment |
|---|---:|---|
| Performance | 56/100 | Needs Improvement |
| Accessibility | 95/100 | Good |
| Best Practices | 100/100 | Good |
| SEO | 91/100 | Good |

The audit was conducted on the local CampusConnect dashboard.

### 8.2 Usability Findings Summary

| Metric | Result |
|---|---:|
| Nielsen heuristics evaluated | 10 |
| Satisfied | 3 |
| Partially satisfied | 6 |
| Issue identified | 1 |
| Total usability findings | 9 |
| Corrected findings | 1 |
| Open findings | 8 |

Lighthouse identified insufficient color contrast in Future Scope badges, notification timestamps, and dashboard footer text.

The recorded scores do not establish complete application-wide accessibility compliance.

Detailed findings, screenshots, and recommendations are documented in Section 08 — Nielsen's 10 Usability Heuristics.

---

## 9. UI Verification Status

| Verification Activity | Status |
|---|---|
| Frontend production build | Passed |
| Application startup | Verified |
| Backend connectivity | Verified |
| PostgreSQL connectivity | Verified |
| Student login | Verified |
| Main dashboard rendering | Verified |
| Dashboard status correction | Verified |
| Announcement and notification rendering | Verified |
| Feedback form rendering | Verified |
| Automated backend regression testing | 73 Passed |
| Lighthouse dashboard audit | Completed |
| Complete interactive testing of all feature workflows | Pending |
| Physical-camera QR testing | Pending |
| Comprehensive mobile UI testing | Pending |

Automated backend verification, frontend build verification, and manual browser verification are reported separately.

Successful automated testing does not establish that every user interface interaction has been manually tested.

---

## 10. Current UI Limitations and Recommendations

| Identified Limitation | Recommended Improvement |
|---|---|
| Manual club identifier entry | Provide a named club selector |
| Missing announcement creation interface | Implement a role-aware creation form |
| Incomplete mobile navigation | Provide accessible mobile navigation |
| Insufficient color contrast | Improve affected foreground and background colors |
| Missing distinct feedback loading state | Introduce loading, empty, and error states |
| Feedback deletion without confirmation | Provide confirmation or undo functionality |
| Limited task-oriented user guidance | Add contextual instructions |
| Incomplete physical-camera verification | Conduct interactive QR camera testing |
| Incomplete browser workflow verification | Complete representative end-to-end tests |

F03, F06, F09, and F12 remain outside the current integrated release.

These limitations are documented to accurately represent the implemented application and its remaining improvement opportunities.

---

## 11. Conclusion

CampusConnect provides an integrated React-based user interface for eight targeted features covering authentication, club administration, event management, QR attendance, venue booking, communication, and feedback.

The application uses shared navigation, reusable components, consistent visual styling, and structured user workflows.

The frontend production build passed, representative interfaces were observed in the browser, and usability evaluation was conducted using manual inspection and Google Lighthouse.

The dashboard was corrected to accurately represent eight implemented features and four future-scope features.

The documented screenshots, verification results, and remaining limitations provide practical evidence of the current user interface implementation.

---

## 12. References and Supporting Documentation

- [CampusConnect GitHub Repository](https://github.com/anantabhowmik038/campusconnect)
- [CampusConnect GitHub Wiki](https://github.com/anantabhowmik038/campusconnect/wiki)
- [Dashboard Correction PR #23](https://github.com/anantabhowmik038/campusconnect/pull/23)
- [Nielsen's 10 Usability Heuristics](https://www.nngroup.com/articles/ten-usability-heuristics/)
- [Google Lighthouse Documentation](https://developer.chrome.com/docs/lighthouse/overview/)