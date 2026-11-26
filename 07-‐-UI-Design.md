# UI Design

**Project:** CampusConnect — Campus Event & Club Management System  
**Documentation Owner:** Rayed Mahmud  
**Technology:** React, CSS and Vite  
**Reviewed Commit:** `9cd8676`  
**Documentation Date:** November 26, 2026  
**Status:** Eight Feature Interfaces Integrated; Manual Verification Partially Completed  

---

## 1. Introduction

The CampusConnect user interface is designed to provide students, club officers, and campus administrators with a consistent platform for campus event and club management.

The application uses React components, shared navigation, reusable interface elements, forms, status indicators, and validation messages.

Eight of the twelve originally planned features have been implemented and integrated into the current application.

---

## 2. UI Design Objectives

- Provide clear and consistent navigation.
- Use familiar campus-related terminology.
- Support desktop and mobile layouts.
- Support role-specific user workflows.
- Provide understandable form labels and validation messages.
- Display meaningful status and feedback messages.
- Reduce unnecessary steps in common tasks.
- Maintain consistent typography, colors, spacing, and components.

These objectives guided the implementation. Remaining usability limitations are documented in Section 08.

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

The interface uses a consistent visual design consisting of:

- Dark navy sidebar for navigation.
- Green primary buttons and action indicators.
- Light backgrounds for content areas.
- White cards for grouped information.
- Green badges for implemented features.
- Neutral badges for future-scope features.

Some text contrast limitations were identified through Lighthouse and are documented in Section 08.

### 4.2 Typography and Layout

The application uses:

- Clear page headings.
- Readable form labels.
- Consistent content spacing.
- Card-based information grouping.
- Shared navigation components.
- Tables and structured data presentation.

### 4.3 Forms and Interactive Controls

Forms use text inputs, dropdown selectors, date controls, action buttons, and validation messages according to the requirements of each feature.

Examples include:

- Authentication forms.
- Event proposal forms.
- Event search and filtering controls.
- QR attendance controls.
- Venue booking requests.
- Feedback and rating forms.

### 4.4 Responsive Design

Responsive CSS and flexible layouts support different viewport sizes.

However, complete interactive mobile verification remains pending. The mobile navigation limitation identified during usability evaluation is documented in Section 08.

---

## 5. Representative UI Screenshots

The following subsections document representative interfaces from the implemented CampusConnect application.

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

**Figure 1:** CampusConnect home dashboard.

---

### 5.2 Feature Implementation Overview

**Feature:** Shared Application Interface  
**User Role:** All Users  

The feature overview organizes functionality according to the four development teams' responsibility groups.

Implemented features display green status badges, while features outside the current release display neutral Future Scope badges.

**Figure 2:** Feature cards showing implemented and future-scope modules.

---

### 5.3 F01 — Login and Authentication

**Feature ID:** F01  
**User Role:** Student, Club Officer and Campus Administrator  

The login interface allows registered users to authenticate using their credentials.

**Main Functions:**

- Email and password input.
- Login submission.
- Authentication error feedback.
- Access to authorized functionality.

The backend verifies authentication tokens and user roles before allowing protected operations.

**Figure 3:** CampusConnect login interface.

---

### 5.4 F02 — Club Directory and Administration

**Feature ID:** F02  
**User Role:** Student, Club Officer and Campus Administrator  

The club directory provides access to available campus clubs.

**Main Functions:**

- Browse available clubs.
- Search for clubs.
- Filter clubs by category.
- View club information.
- Access authorized club administration operations.

Club management permissions are enforced through backend authorization.

**Figure 4:** Club directory and filtering interface.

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

**Figure 5:** Event proposal management interface.

#### Administrator Approval Queue

Campus administrators use the approval queue to review submitted proposals.

**Main Functions:**

- View pending event proposals.
- Review proposal information.
- Approve eligible proposals.
- Reject proposals with feedback.
- Prevent invalid or outdated review decisions.

**Figure 6:** Administrator event approval and review interface.

**Supporting Documentation:**

- [F04 Pull Request](https://github.com/anantabhowmik038/campusconnect/pull/7)
- [F04 Integration Pull Request](https://github.com/anantabhowmik038/campusconnect/pull/18)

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

**Figure 7:** Event discovery interface with search and filtering controls.

#### Event Details Interface

The event details interface presents information about a selected published event.

**Main Functions:**

- View event title and description.
- View available event information.
- Review event schedule and location.
- Return to the event listing with filter restoration.

**Figure 8:** Published event details interface.

**Supporting Documentation:**

- [F05 Pull Request](https://github.com/anantabhowmik038/campusconnect/pull/8)
- [F05 Integration Pull Request](https://github.com/anantabhowmik038/campusconnect/pull/18)

---

### 5.7 F07 — QR Attendance and Check-in

**Feature ID:** F07  
**User Role:** Eligible Student, Club Officer and Campus Administrator  

The QR attendance workspace supports ticket generation and event check-in.

**Main Functions:**

- Select an eligible registered event.
- Generate signed QR attendance tickets.
- Provide camera scanning controls.
- Support manual ticket entry.
- Confirm authorized check-in.
- Display attendance rosters.

The backend prevents duplicate check-ins and rejects invalid, expired, or tampered tickets.

**Figure 9:** QR attendance and check-in workspace.

**Implementation Note:** Existing eligible registration records are required because F06 is outside the current integrated scope. Physical-camera testing remains pending.

**Evidence:** [F07 Integration PR #22](https://github.com/anantabhowmik038/campusconnect/pull/22)

---

### 5.8 F08 — Venue Booking and Conflict Detection

**Feature ID:** F08  
**User Role:** Club Officer and Campus Administrator  

The venue booking workspace supports venue selection, booking requests, and administrative review.

**Main Functions:**

- Browse available venues.
- View the booking calendar.
- Submit venue booking requests.
- Review pending requests.
- Approve or reject booking requests.
- Prevent overlapping venue approvals through application-level database transactions.

**Figure 10:** Venue booking and calendar interface.

**Evidence:** [F08 Integration PR #21](https://github.com/anantabhowmik038/campusconnect/pull/21)

---

### 5.9 F10 — Announcements and Notifications

**Feature ID:** F10  
**User Role:** Authorized Users  

The communication workspace presents announcements and notifications.

**Main Functions:**

- View available announcements.
- Refresh announcement information.
- Display user-specific notifications.
- Mark individual notifications as read.
- Mark all notifications as read.

**Figure 11:** Announcement feed and notification management interface.

**Implementation Limitation:** Announcement publication is supported by the backend API, but the corresponding browser-based creation form remains outside the current implemented interface.

**Evidence:** [F10 Integration PR #19](https://github.com/anantabhowmik038/campusconnect/pull/19)

---

### 5.10 F11 — Post-Event Feedback and Ratings

**Feature ID:** F11  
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

**Figure 12:** Post-event feedback and rating interface.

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

---

## 7. UI Improvement Evidence

### Dashboard Implementation Status Correction

The original dashboard displayed all twelve features as Planned.

After integration, the dashboard was corrected to distinguish eight implemented features from four future-scope features.

The correction included:

- Updated feature descriptions.
- Green Implemented badges.
- Neutral Future Scope badges.
- An accurate implementation count.

**Verification:** The corrected dashboard was observed in Chrome, and the frontend production build passed.

**Evidence:**

- [Dashboard Correction Commit](https://github.com/anantabhowmik038/campusconnect/commit/73ee90b)
- [Dashboard Correction PR #23](https://github.com/anantabhowmik038/campusconnect/pull/23)

---

## 8. Usability and Accessibility Evaluation

The application interface was evaluated using:

- Nielsen's 10 Usability Heuristics.
- OpenAI Codex-assisted source inspection.
- Google Chrome Developer Tools.
- Google Lighthouse.

### Lighthouse Results

| Category | Latest Score |
|---|---:|
| Performance | 56/100 |
| Accessibility | 95/100 |
| Best Practices | 100/100 |
| SEO | 91/100 |

The audit was conducted on the local dashboard.

Nine usability findings were documented, including one corrected issue and eight open findings.

The scores do not represent complete application-wide accessibility certification.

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
| Complete interactive testing of all feature workflows | Pending |
| Physical-camera QR testing | Pending |
| Comprehensive mobile UI testing | Pending |

Automated backend verification and frontend build success are reported separately from manual browser verification.

---

## 10. Current UI Limitations

- Complete interactive browser verification remains pending for some workflows.
- Event proposal creation requires manual club identifier entry.
- The announcement creation interface is not implemented.
- Mobile navigation requires improvement.
- Some interface elements have insufficient color contrast.
- Feedback loading and deletion interactions require improvement.
- Physical-camera QR scanning has not been manually verified.
- F03, F06, F09 and F12 remain outside the current integrated release.

These limitations are documented to accurately represent the implemented application.

---

## 11. Conclusion

CampusConnect provides an integrated React-based user interface for eight targeted features covering authentication, club administration, event management, QR attendance, venue booking, communication, and feedback.

The application uses shared navigation, reusable components, consistent visual styling, and structured user workflows.

The frontend production build passed, representative interfaces were observed in the browser, and usability evaluation was completed using manual inspection and Google Lighthouse.

The documented screenshots and remaining limitations provide evidence of the current UI implementation and opportunities for future improvement.