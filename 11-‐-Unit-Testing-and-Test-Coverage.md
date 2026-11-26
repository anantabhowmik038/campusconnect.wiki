# Unit Testing and Test Coverage

**Project:** CampusConnect — Campus Event & Club Management System  
**Documentation Owner:** Rayed Mahmud  
**Contributors:** All Team Members  
**Testing Framework:** Node.js Built-in Test Runner (`node:test`)  
**Database:** PostgreSQL  
**Verification Date:** November 26, 2026  
**Status:** Integrated Automated Testing Completed  

---

## 1. Introduction

Unit testing verifies that individual functions, validation rules, and business logic behave correctly under expected and unexpected conditions.

CampusConnect uses automated unit tests, API tests, PostgreSQL integration tests, and manual browser testing to improve software reliability, security, and maintainability.

Testing was performed during individual feature development and after integration into the shared application.

The final integrated backend test suite passed all 73 automated tests with zero failures and zero skipped tests.

---

## 2. Testing Framework and Tools

| Tool | Purpose |
|---|---|
| Node.js Test Runner (`node:test`) | Automated backend test execution |
| Node.js Assertion Module | Verification of expected test results |
| PostgreSQL | Database integration and persistence testing |
| Vite | Frontend production build verification |
| Web Browser | Manual UI and functional testing |
| Git and GitHub | Regression verification and test evidence tracking |
| OpenAI Codex | Assisted test execution, integration verification, and debugging |

The project uses the Node.js built-in testing framework rather than the initially proposed Vitest framework.

Database integration tests were executed against isolated schemas in the local `campusconnect_test` database.

---

## 3. Testing Objectives

- Verify individual functions and business rules.
- Validate normal and invalid user inputs.
- Test boundary conditions and exceptional situations.
- Verify authentication and role-based authorization.
- Verify database consistency and persistence.
- Prevent duplicate attendance and overlapping venue approvals.
- Identify regressions during feature integration.
- Verify frontend production build compatibility.
- Improve application reliability and maintainability.

---

## 4. Test Categories

### 4.1 Normal Cases

Normal test cases verify expected system behavior when valid input and authorized users are provided.

Examples:

- Authorized administrators accessing protected routes.
- Club officers creating valid event proposals.
- Students browsing published events.
- Eligible students generating signed QR tickets.
- Authorized officers publishing announcements.
- Eligible attendees submitting event feedback.

### 4.2 Boundary Conditions

Boundary tests verify system behavior at important limits.

Examples:

- Feedback ratings at the minimum value of 1 and maximum value of 5.
- Back-to-back venue bookings without overlapping time periods.
- Event filtering at date-range boundaries.
- Pagination requests returning an empty page while preserving the total result count.
- Expired JWT and QR attendance tickets.

### 4.3 Invalid Inputs

Invalid-input tests verify that incorrect, malformed, or unauthorized requests are rejected safely.

Examples:

- Invalid or expired authentication tokens.
- Unauthorized administrator role assignment.
- Invalid event dates and capacity values.
- Missing rejection feedback.
- Malformed public event queries.
- Tampered QR attendance tickets.
- Feedback ratings outside the permitted range.

### 4.4 Exceptional Situations

Exceptional tests verify system behavior during conflicts, concurrent operations, and inconsistent requests.

Examples:

- Concurrent administrator review of the same event proposal.
- Stale event proposal review after resubmission.
- Concurrent overlapping venue approval requests.
- Repeated or simultaneous QR attendance check-in attempts.
- Unauthorized access following club officer reassignment.
- Attempts to access unrecognized API routes.

---

## 5. Representative Executed Test Cases

The following table presents representative cases from the automated unit, API, and database integration testing activities.

| Test ID | Feature | Category | Test Scenario | Expected Result | Actual Result | Status |
|---|---|---|---|---|---|---|
| TC-01 | F01 | Invalid | Missing authentication token | HTTP 401 | HTTP 401 | PASS |
| TC-02 | F01 | Invalid | Expired JWT | Access rejected | Access rejected | PASS |
| TC-03 | F01 | Invalid | Public registration assigns administrator role | Unauthorized role rejected | Role rejected | PASS |
| TC-04 | F01 | Normal | Administrator accesses authorized route | Access allowed | Access allowed | PASS |
| TC-05 | F02 | Normal | Search and filter public clubs | Matching clubs returned | Matching clubs returned | PASS |
| TC-06 | F02 | Invalid | Unauthorized student edits a club | Access denied | Access denied | PASS |
| TC-07 | F02 | Exceptional | Duplicate club name | HTTP 409 conflict | HTTP 409 | PASS |
| TC-08 | F04 | Normal | Assigned officer creates a valid proposal | Proposal created | Proposal created | PASS |
| TC-09 | F04 | Invalid | Invalid proposal dates or capacity | Validation error | Validation error | PASS |
| TC-10 | F04 | Invalid | Administrator rejects without feedback | Request rejected | Request rejected | PASS |
| TC-11 | F04 | Exceptional | Concurrent administrator review | Only one decision succeeds | One decision committed | PASS |
| TC-12 | F04 | Exceptional | Review of an outdated submission version | HTTP 409 conflict | Conflict returned | PASS |
| TC-13 | F05 | Normal | Case-insensitive event search | Matching published events returned | Correct events returned | PASS |
| TC-14 | F05 | Boundary | Empty pagination result | Correct total count retained | Total count retained | PASS |
| TC-15 | F05 | Invalid | Malformed query parameters | HTTP 400 | HTTP 400 | PASS |
| TC-16 | F05 | Invalid | Event is no longer published | Event excluded from public results | Event excluded | PASS |
| TC-17 | F07 | Normal | Valid registered attendee checks in | Attendance recorded | Attendance recorded | PASS |
| TC-18 | F07 | Invalid | Expired or tampered QR ticket | Ticket rejected | Ticket rejected | PASS |
| TC-19 | F07 | Exceptional | Three concurrent check-in attempts | Only one check-in succeeds | One success and two conflicts | PASS |
| TC-20 | F08 | Normal | Authorized venue booking request | Booking request accepted | Request accepted | PASS |
| TC-21 | F08 | Boundary | Back-to-back non-overlapping bookings | Bookings allowed | Bookings allowed | PASS |
| TC-22 | F08 | Exceptional | Concurrent overlapping booking approvals | Only one conflicting approval succeeds | Conflict prevented | PASS |
| TC-23 | F10 | Normal | Announcement notification delivery | Eligible recipients notified | Notifications delivered | PASS |
| TC-24 | F10 | Normal | Mark notifications as read | Read status updated | Read status updated | PASS |
| TC-25 | F11 | Normal | Eligible attendee submits or updates feedback | Feedback saved | Feedback saved | PASS |
| TC-26 | F11 | Boundary | Rating within the range of 1 to 5 | Rating accepted | Rating accepted | PASS |
| TC-27 | F11 | Invalid | Non-attendee submits feedback | Submission rejected | Submission rejected | PASS |
| TC-28 | F11 | Invalid | Invalid rating value | Validation error | Validation error | PASS |

These cases are representative summaries of executed tests and do not constitute the complete list of 73 automated tests.

---

## 6. Test Coverage and Quality

### 6.1 Functional Test Coverage

| Feature ID | Feature | Automated Verification |
|---|---|---|
| F01 | Authentication and RBAC | PASS |
| F02 | Club Directory and Administration | PASS |
| F04 | Event Proposal and Approval | PASS |
| F05 | Event Discovery and Filtering | PASS |
| F07 | QR Attendance and Check-in | PASS |
| F08 | Venue Booking and Conflict Detection | PASS |
| F10 | Announcements and Notifications | PASS |
| F11 | Post-Event Feedback and Ratings | PASS |

### 6.2 Test Quality

The automated testing process addresses the following quality dimensions:

- Normal functional behavior.
- Boundary-value behavior.
- Invalid-input handling.
- Authentication and authorization.
- Database persistence.
- Concurrent operation safety.
- Duplicate operation prevention.
- Regression testing after integration.

### 6.3 Code Coverage Metrics

| Metric | Result |
|---|---|
| Automated test cases executed | 73 |
| Passed | 73 |
| Failed | 0 |
| Skipped | 0 |
| Executed test pass rate | 100% |
| Statement coverage | Not measured |
| Branch coverage | Not measured |
| Function coverage | Not measured |
| Line coverage | Not measured |

The 100% test pass rate represents successful execution of the recorded automated test suite. It does not represent 100% source code coverage.

No unsupported code coverage percentage is claimed.

---

## 7. Final System Testing Evidence

### 7.1 Integration Testing Progress

| Integration Stage | Passed | Failed | Skipped |
|---|---:|---:|---:|
| F01, F02, F04 and F05 integration | 43 | 0 | 0 |
| After F10 integration | 54 | 0 | 0 |
| After F11 integration | 65 | 0 | 0 |
| After F08 integration | 69 | 0 | 0 |
| After F07 integration | 73 | 0 | 0 |
| Final main branch verification | 73 | 0 | 0 |

### 7.2 Final Main Branch Verification

| Verification | Result |
|---|---|
| Branch | `main` |
| Verified commit | `e79d08f` |
| Integrated features | 8 |
| Automated tests executed | 73 |
| Passed tests | 73 |
| Failed tests | 0 |
| Skipped tests | 0 |
| PostgreSQL integration suites | 5/5 Passed |
| Frontend production build | PASS |
| Working tree at verification | Clean |

<img width="278" height="189" alt="Final_System_Testing_73_Passed" src="https://github.com/user-attachments/assets/60b5d0fd-a4ef-4252-8357-57671254c654" />

**Figure 1:** Final automated testing results — 73 tests passed with zero failures and zero skipped tests.
A subsequent dashboard-only update corrected the displayed feature implementation statuses. Its frontend production build also passed.

### 7.3 PostgreSQL Integration Testing

The following five database integration suites were executed using isolated schemas in `campusconnect_test`.

| Test Suite | Result |
|---|---|
| F04 Event Proposal and Approval | PASS |
| F05 Event Discovery and Filtering | PASS |
| F07 QR Attendance and Check-in | PASS |
| F08 Venue Booking and Conflict Detection | PASS |
| Combined F10/F11 Announcements and Feedback | PASS |

### 7.4 Test Execution Command

The following command runs the backend tests from the repository root on Windows CMD.

It reads the existing local database configuration and directs the integration tests to the isolated test database.

```cmd
node -e "const u=new URL(require('dotenv').parse(require('node:fs').readFileSync('backend/.env')).DATABASE_URL);if(!['localhost','127.0.0.1','[::1]'].includes(u.hostname))throw Error('Expected local database host');u.pathname='/campusconnect_test';for(const f of ['F04','F05','F07','F08','F11'])process.env[f+'_TEST_DATABASE_URL']=u.toString();const r=require('node:child_process').spawnSync(process.execPath,['--test'],{cwd:'backend',stdio:'inherit',env:process.env});process.exit(r.status??1)"
```

Frontend production build:

```cmd
npm.cmd run build --workspace=frontend
```

Git whitespace validation:

```cmd
git diff --check
```
<img width="764" height="313" alt="Final_Frontend_Production_Build" src="https://github.com/user-attachments/assets/a28ad6d8-b7e1-4447-901c-5bb1e31d25db" />

**Figure 2:** Successful frontend production build of the integrated CampusConnect application.

### 7.5 Pull Request Evidence

| Pull Request | Integrated Features |
|---|---|
| [PR #18](https://github.com/anantabhowmik038/campusconnect/pull/18) | F01, F04 and F05 Integration |
| [PR #12](https://github.com/anantabhowmik038/campusconnect/pull/12) | F02 Club Management |
| [PR #19](https://github.com/anantabhowmik038/campusconnect/pull/19) | F10 Announcements and Notifications |
| [PR #20](https://github.com/anantabhowmik038/campusconnect/pull/20) | F11 Feedback and Ratings |
| [PR #21](https://github.com/anantabhowmik038/campusconnect/pull/21) | F08 Venue Booking |
| [PR #22](https://github.com/anantabhowmik038/campusconnect/pull/22) | F07 QR Attendance |

---

## 8. Individual Feature Testing Evidence

### 8.1 F04 — Event Proposal and Approval

**Feature Owner:** Ananta Bhowmik  
**Testing Framework:** Node.js Test Runner  
**Historical Independent Test Result:** 17 Passed, 0 Failed, 0 Skipped

#### Test Scope

- Event proposal creation and validation.
- Club officer authorization.
- Cross-club access restrictions.
- Draft editing and submission.
- Rejected proposal editing and resubmission.
- Administrator-only approval and rejection.
- Mandatory rejection feedback.
- Valid state transitions.
- PostgreSQL persistence.
- Concurrent administrator review protection.
- Stale submission version detection.
- Unauthorized API access.

#### Test Files

- `backend/test/eventRoutes.test.js`
- `backend/test/eventService.test.js`
- `backend/test/eventPostgres.test.js`

#### Supporting Evidence

- [F04 Test Evidence Document](https://github.com/anantabhowmik038/campusconnect/blob/main/docs/F04-TEST-EVIDENCE.md)
- [Original F04 Pull Request #7](https://github.com/anantabhowmik038/campusconnect/pull/7)
- [Final Integration Pull Request #18](https://github.com/anantabhowmik038/campusconnect/pull/18)

**Final Status:** Integrated into the main application. Automated regression testing passed.

---

### 8.2 F05 — Event Discovery and Filtering

**Feature Owner:** Ananta Bhowmik  
**Historical Independent Test Result:** 12 Passed, 0 Failed, 0 Skipped

#### Automated Testing

- Public event listing and details.
- Keyword search.
- Category and date filtering.
- Pagination and result ordering.
- Public event visibility restrictions.
- Invalid query validation.
- PostgreSQL integration.
- Frontend production build.

#### Manual Browser Testing

The following checks were previously reported as completed:

1. Published event listing.
2. Keyword search.
3. Category filtering.
4. Date range filtering.
5. Combined filtering and pagination.
6. Public event details.
7. Back navigation with filter restoration.
8. Unpublished event protection.
9. Responsive mobile layout at 440px and 360px.
10. Keyboard navigation using Tab and Enter.
11. Offline error handling and successful retry.

#### Supporting Evidence

- [F05 Test Evidence Document](https://github.com/anantabhowmik038/campusconnect/blob/main/docs/F05-TEST-EVIDENCE.md)
- [Original F05 Pull Request #8](https://github.com/anantabhowmik038/campusconnect/pull/8)
- [Final Integration Pull Request #18](https://github.com/anantabhowmik038/campusconnect/pull/18)

**Final Status:** Integrated regression testing passed. Earlier manual browser checks were reported during independent feature development.

---

### 8.3 F01 and F02 — Authentication and Club Management

**Feature Owner:** Tasnim Binte Rabbani

Automated verification included:

- JWT authentication.
- Expired and invalid token rejection.
- Inactive user restrictions.
- Role-based authorization.
- Public club listing and filtering.
- Authorized club creation and editing.
- Duplicate club name prevention.

**Result:** PASS in the integrated automated suite.

**Evidence:** [PR #18](https://github.com/anantabhowmik038/campusconnect/pull/18) and [PR #12](https://github.com/anantabhowmik038/campusconnect/pull/12)

---

### 8.4 F07 and F08 — QR Attendance and Venue Booking

**Feature Owner:** Rayed Mahmud

Automated verification included:

- Signed QR ticket validation.
- Ticket expiration and tampering detection.
- Registration eligibility.
- Unauthorized check-in prevention.
- Duplicate and concurrent attendance protection.
- Venue booking role and ownership checks.
- Calendar visibility.
- Concurrent overlapping venue approval prevention.

**Result:** PostgreSQL integration tests passed.

**Evidence:** [PR #22](https://github.com/anantabhowmik038/campusconnect/pull/22) and [PR #21](https://github.com/anantabhowmik038/campusconnect/pull/21)

---

### 8.5 F10 and F11 — Announcements and Feedback

**Feature Owner:** Omar Khaium

Automated verification included:

- Announcement publishing and listing.
- Notification delivery to eligible recipients.
- Notification read-state updates.
- Attendance-based feedback eligibility.
- Feedback rating validation.
- Feedback creation, editing and deletion.
- Administrator and author permissions.

**Result:** Combined PostgreSQL integration tests passed.

**Evidence:** [PR #19](https://github.com/anantabhowmik038/campusconnect/pull/19) and [PR #20](https://github.com/anantabhowmik038/campusconnect/pull/20)

---

## 9. Manual Browser and Runtime Verification

The integrated application was started locally and verified for frontend, backend, and PostgreSQL connectivity.

Local demonstration data was prepared for administrator, club officer, and student roles.

| Verification | Status |
|---|---|
| Frontend application startup | Verified |
| Backend API connectivity | Verified |
| PostgreSQL database health | Connected |
| Student login | Verified |
| Main dashboard rendering | Verified |
| Announcement listing | Verified |
| Notification display | Verified |
| Feedback form rendering | Verified |
| Complete manual workflow testing for all eight features | Pending |
| Physical camera QR scanning | Pending |

Automated verification and manual browser verification are reported separately to avoid overstating test completeness.

---

## 10. Team Testing Responsibilities

| Team Member | Assigned Feature Testing Responsibilities |
|---|---|
| Tasnim Binte Rabbani | F01 Authentication and F02 Club Management |
| Ananta Bhowmik | F04 Event Proposal, F05 Event Discovery, and shared integration coordination |
| Rayed Mahmud | F07 QR Attendance, F08 Venue Booking, and testing documentation |
| Omar Khaium | F10 Announcements and F11 Feedback |

Representative evidence from the integrated system was consolidated into this section.

Feature ownership identifies assigned responsibilities; it does not imply that each member independently executed every listed integration test.

---

## 11. Remaining Testing Limitations

- Complete interactive browser testing of every integrated workflow remains pending.
- Physical-camera QR scanning has not been manually verified.
- F07 requires existing eligible event registration records.
- F11 requires completed events and recorded attendance.
- F07 and F11 integration tests use controlled database fixtures where required.
- Venue double-booking protection was verified through application API operations, not direct SQL writes.
- Independent peer approval was not obtained for PR #18 and was not established for the subsequent integration pull requests.
- Statement, branch, function and line coverage percentages were not measured.
- F03, F06, F09 and F12 remain outside the current integrated release scope.

---

## 12. Final Testing Conclusion

CampusConnect successfully integrated eight targeted features into the shared application.

The final backend verification executed 73 automated tests with zero failures and zero skipped tests. All five PostgreSQL integration suites passed, and the frontend production build completed successfully.

The testing process demonstrated functional correctness across representative normal cases, boundary conditions, invalid inputs, authorization restrictions, and concurrent-operation scenarios.

The recorded results support the reliability of the current integrated project scope while acknowledging the remaining manual testing and code coverage limitations.