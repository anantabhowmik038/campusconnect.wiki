# CampusConnect — Project Documentation

Welcome to the official GitHub Wiki for **CampusConnect — Campus Event & Club Management System**.

**Course:** CSE451 — Software Engineering  
**Project Type:** Full-Stack Web Application  
**Development Team:** 4 Members  
**Last Updated:** November 28, 2026  
**Status:** Integrated Academic Release

---

## 1. Project Overview

CampusConnect is a web-based platform designed to simplify campus event organization, club administration, student participation, venue booking, attendance tracking, and campus communication.

The system provides role-based access for students, club officers, and campus administrators through a centralized web application.

---

## 2. Project Team

| Team Member | Assigned Features | Integrated Features | Future Scope |
|---|---|---|---|
| Tasnim Binte Rabbani | F01–F03 | F01, F02 | F03 |
| Ananta Bhowmik | F04–F06 | F04, F05 | F06 |
| Rayed Mahmud | F07–F09 | F07, F08 | F09 |
| Omar Khaium | F10–F12 | F10, F11 | F12 |

**Project Coordinator:** Ananta Bhowmik

---

## 3. Feature Implementation Status

| ID | Feature | Status |
|---|---|---|
| F01 | Authentication and Role-Based Access Control | Integrated |
| F02 | Club Directory and Administration | Integrated |
| F03 | Club Membership Management | Future Scope |
| F04 | Event Proposal and Approval | Integrated |
| F05 | Event Discovery and Filtering | Integrated |
| F06 | Registration and Waitlist Management | Future Scope |
| F07 | QR-Based Event Attendance | Integrated |
| F08 | Venue Booking and Conflict Detection | Integrated |
| F09 | Volunteer Recruitment and Shift Assignment | Future Scope |
| F10 | Announcements and In-App Notifications | Integrated |
| F11 | Post-Event Feedback and Ratings | Integrated |
| F12 | Club and Event Analytics Dashboard | Future Scope |

**Current Release:** 8 of 12 planned features integrated.

All twelve features remain documented in the system requirements and design specifications.

---

## 4. Project Documentation

The following twelve documentation sections constitute the project's academic documentation.

| Section | Documentation | Status |
|---|---|---|
| 01 | Software Requirements Specification (SRS) | Completed |
| 02 | Software Design Specification (SDS) | Completed |
| 03 | Trello and Discord Usage Evidence | Completed |
| 04 | Architectural Pattern | Completed |
| 05 | Coding Standards and Guidelines | Completed |
| 06 | Source Code Documentation Tool | Completed |
| 07 | UI Design | Completed |
| 08 | Nielsen's 10 Usability Heuristics | Completed |
| 09 | Code Review Tools and Findings | Completed |
| 10 | Git Usage and Version Control Evidence | Completed |
| 11 | Unit Testing and Test Coverage | Completed |
| 12 | Individual Team Member Contributions | Completed |

All documentation sections are available through the GitHub Wiki Pages navigation.

Additional individual implementation documentation is available for F04 and F05.

---

## 5. Technology Stack

| Component | Technology |
|---|---|
| Frontend | React and Vite |
| Backend | Node.js and Express |
| Database | PostgreSQL |
| Authentication | JWT and Role-Based Access Control |
| API | RESTful API |
| Testing | Node.js Test Runner |
| Source Documentation | JSDoc 4.0.5 |
| Version Control | Git and GitHub |

### Software Architecture

CampusConnect follows a layered client-server architecture with MVC-inspired organization and a modular monolithic backend.

---

## 6. Development and Verification Summary

| Item | Recorded Result |
|---|---|
| Planned features | 12 |
| Integrated features | 8 |
| Future Scope features | 4 |
| Automated tests passed | 73 |
| Failed tests | 0 |
| Skipped tests | 0 |
| PostgreSQL integration suites | 5 passed |
| Frontend production build | Passed |
| JSDoc generation | Passed |
| Mandatory Wiki sections | 12 prepared |
| Latest recorded main revision | `63a3a9b` |

The automated test and build results refer to previously recorded integration and documentation verification runs. They do not represent a new test execution after the README-only update.

Code coverage percentage has not been measured.

---

## 7. Repository and Development Evidence

- [CampusConnect Repository](https://github.com/anantabhowmik038/campusconnect)
- [Project README](https://github.com/anantabhowmik038/campusconnect/blob/main/README.md)
- [GitHub Wiki](https://github.com/anantabhowmik038/campusconnect/wiki)
- [Repository Branches](https://github.com/anantabhowmik038/campusconnect/branches)
- [Commit History](https://github.com/anantabhowmik038/campusconnect/commits/main/)
- [Pull Requests](https://github.com/anantabhowmik038/campusconnect/pulls)
- [Repository Contributors](https://github.com/anantabhowmik038/campusconnect/graphs/contributors)

### Final Integration Records

| Pull Request | Contribution |
|---|---|
| [PR #18](https://github.com/anantabhowmik038/campusconnect/pull/18) | F01, F02, F04 and F05 integration |
| [PR #19](https://github.com/anantabhowmik038/campusconnect/pull/19) | F10 integration |
| [PR #20](https://github.com/anantabhowmik038/campusconnect/pull/20) | F11 integration |
| [PR #21](https://github.com/anantabhowmik038/campusconnect/pull/21) | F08 integration |
| [PR #22](https://github.com/anantabhowmik038/campusconnect/pull/22) | F07 integration |
| [PR #23](https://github.com/anantabhowmik038/campusconnect/pull/23) | Dashboard status correction |
| [PR #24](https://github.com/anantabhowmik038/campusconnect/pull/24) | JSDoc documentation |
| [PR #25](https://github.com/anantabhowmik038/campusconnect/pull/25) | Final README update |

---

## 8. Team Collaboration Tools

| Tool | Purpose |
|---|---|
| GitHub | Source code, version control, Pull Requests, code review and Wiki |
| Trello | Task assignment, progress tracking and project milestones |
| Discord | Team communication, coordination and technical discussions |
| Overleaf | Academic requirements and design documentation |
| Visual Studio Code | Application development |

---

## 9. Documentation Policy

The Wiki records project requirements, software design, development activities, testing results and supporting evidence.

The documentation distinguishes between:

- Implemented and integrated functionality.
- Originally planned requirements.
- Proposed future functionality.
- Previously recorded verification results.
- Known implementation limitations.

Individual and shared contributions are documented using available development records.

---

## 10. Known Limitations

- F03, F06, F09 and F12 remain outside the current integrated release.
- Event approval does not automatically publish an event.
- Public event discovery requires published event records.
- QR attendance depends on existing registration records.
- Feedback submission requires a completed event and recorded attendance.
- Announcement creation is available through the backend API, but a dedicated creation interface is not implemented.
- Independent peer approval was incomplete for the final integration Pull Requests.
- Full browser, mobile and physical camera verification has not been established.
- Production security hardening and code coverage measurement remain future improvements.

CampusConnect is an academic software prototype and is not presented as a production-ready deployment.

---

## 11. Project Status

| Deliverable | Status |
|---|---|
| Requirements documentation | Completed |
| Software design documentation | Completed |
| Targeted feature integration | Completed |
| Automated regression testing | Previously verified |
| Source code documentation | Completed |
| GitHub Wiki content | Prepared |
| README documentation | Updated and merged |
| Comprehensive academic report | Final submission preparation |

---

**CampusConnect — Campus Event & Club Management System**

CSE451 — Software Engineering  
Academic Project · November 2026