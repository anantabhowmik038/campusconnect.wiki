# F04 — Event Proposal & Approval

**Developer:** Ananta Bhowmik  
**Course:** CSE451 — Software Engineering  
**Project:** CampusConnect — Campus Event & Club Management System  
**Technologies:** React, Node.js, Express.js, PostgreSQL, JWT Authentication  
**Feature Status:** Implemented and Tested  
**Last Updated:** 26 November 2026

---

## 1. Feature Overview

The Event Proposal & Approval feature allows authorized club officers to create, edit, save, and submit event proposals. Campus administrators can review pending proposals and approve or reject them with feedback.

The system uses role-based access control and PostgreSQL to securely manage proposal information, administrative decisions, and status transitions.

The feature supports the following workflow:

**Draft → Pending → Approved / Rejected**

Rejected proposals can be edited and resubmitted for administrative review.

---

## 2. User Stories

| ID | User Story |
|---|---|
| US-F04-01 | As a club officer, I want to create and save event proposals so that I can organize club activities. |
| US-F04-02 | As a club officer, I want to edit and submit proposals so that administrators can review them. |
| US-F04-03 | As a campus administrator, I want to approve or reject pending proposals so that campus events can be reviewed. |
| US-F04-04 | As a club officer, I want to view rejection feedback, edit my proposal, and resubmit it for approval. |

---

## 3. UI Design

### 3.1 Event Proposal Creation

The club officer can enter the assigned club ID, event title, description, category, capacity, schedule, and optional image URL.

The interface allows the officer to save the event proposal as a draft before submitting it for review.

**Figure 1: F04 Create Proposal Interface**

<!-- Upload the F04 Create Proposal screenshot here. Replace src with the uploaded GitHub image URL and remove this comment wrapper.
<img src="images/F04/F04_UI_Create_Proposal.png" alt="F04 Create Proposal Form" width="850" />
-->

### 3.2 Club Officer — My Proposals

The My Proposals page displays event information and proposal statuses, including:

- Draft
- Pending
- Rejected
- Approved

Club officers can edit eligible proposals, submit drafts, view rejection feedback, and resubmit corrected proposals.

**Figure 2: F04 My Proposals Interface**

<!-- Upload the My Proposals screenshot here. Replace src with the uploaded GitHub image URL and remove this comment wrapper.
<img src="images/F04/F04_UI_My_Proposals.png" alt="F04 My Proposals Page" width="850" />
-->

### 3.3 Campus Admin — Approval Queue

The administrator can view pending proposals, review event details, and approve or reject proposals.

Rejection requires feedback explaining the reason for the decision.

**Figure 3: F04 Admin Approval Queue**

<!-- Upload the Admin Approval Queue screenshot here. Replace src with the uploaded GitHub image URL and remove this comment wrapper.
<img src="images/F04/F04_UI_Admin_Pending_Queue.png" alt="F04 Admin Approval Queue" width="850" />
-->

---

## 4. Implementation

F04 uses a React frontend, Express REST API, PostgreSQL database, and verified JWT authentication.

The implementation separates frontend interfaces, API routes, controllers, business logic, and database operations.

### 4.1 React — Proposal Creation and Editing

```javascript
async function save(body) {
  const id = editor.proposal?.id;

  await request(id ? '/' + id : '', {
    method: id ? 'PATCH' : 'POST',
    body
  });

  setEditor(null);
  setMessage(id ? 'Proposal updated.' : 'Draft saved.');
  list.refresh();
}
```

**Explanation:** This function creates a new draft or updates an existing proposal. After a successful request, it closes the editor, displays a confirmation message, and refreshes the proposal list.

**Source:** `frontend/src/features/events/EventProposalsPage.jsx`

### 4.2 Express — Event Proposal API Routes

```javascript
router.post('/', officer, parseBody, controller.create);
router.get('/proposals', officer, controller.listProposals);
router.get('/pending', admin, controller.listPending);
router.patch('/:eventId', officer, parseBody, controller.edit);
router.post('/:eventId/submit', officer, parseBody, controller.submit);
router.patch('/:eventId/review', admin, parseBody, controller.review);
```

**Explanation:** These routes implement proposal creation, editing, submission, listing, and administrative review with role-based authorization.

**Source:** `backend/src/routes/eventRoutes.js`

### 4.3 Backend — Secure Review Validation

```javascript
if (review.submission_version !== event.submission_version) {
  throw new EventError(
    409,
    'STALE_SUBMISSION',
    'This proposal was resubmitted. Open the latest submission before reviewing it.'
  );
}
```

**Explanation:** Submission version validation prevents administrators from approving or rejecting an outdated version of a proposal after it has been edited and resubmitted.

**Source:** `backend/src/services/eventService.js`

### 4.4 API Endpoints

| Method | Endpoint | Purpose | Authorized Role |
|---|---|---|---|
| POST | `/api/events` | Create a draft proposal | Club Officer |
| GET | `/api/events/proposals` | View authorized proposals | Club Officer |
| GET | `/api/events/pending` | View pending proposals | Campus Admin |
| PATCH | `/api/events/:eventId` | Edit a draft or rejected proposal | Club Officer |
| POST | `/api/events/:eventId/submit` | Submit or resubmit a proposal | Club Officer |
| PATCH | `/api/events/:eventId/review` | Approve or reject a proposal | Campus Admin |

### 4.5 Security and Validation

The implementation includes:

- JWT-based authentication.
- Role-based access control.
- Assigned club ownership verification.
- Event date and capacity validation.
- Proposal status transition validation.
- Mandatory rejection feedback.
- Submission version validation.
- Protection against concurrent administrative decisions.
- Prevention of unauthorized proposal modification.

---

## 5. Feature Testing

### 5.1 Manual Functional Testing

| Test Case | Action | Actual Result | Status |
|---|---|---|---|
| TC-01 | Club Officer Login | Authorized access granted | PASS |
| TC-02 | Create Proposal | Proposal saved as Draft | PASS |
| TC-03 | Submit Proposal | Status changed to Pending | PASS |
| TC-04 | Admin Approval | Proposal approved | PASS |
| TC-05 | Admin Rejection | Proposal rejected with feedback | PASS |
| TC-06 | Edit Rejected Proposal | Updated description saved | PASS |
| TC-07 | Resubmit Proposal | Revised proposal returned to Pending | PASS |
| TC-08 | Final Admin Approval | Revised proposal approved | PASS |
| TC-09 | Student Access Restriction | Access denied for unauthorized student | PASS |

### 5.2 Approval Testing Evidence

**Test Result: PASS**

The club officer created "CampusConnect AI Workshop 2026", saved it as a draft, and submitted it for review.

The campus administrator approved the proposal, and the officer verified its Approved status.

**Figure 4: Approved Proposal Status**

<img src="https://github.com/user-attachments/assets/7f21558c-00ea-4b68-976b-74e2f062fd3e" alt="F04_Test_Approved_Status" width="850" />

### 5.3 Rejection and Resubmission Evidence

**Test Result: PASS**

The campus administrator rejected "CampusConnect Coding Bootcamp 2026" with feedback requesting a clearer schedule and learning objectives.

The club officer edited the description, saved the changes, and resubmitted the proposal.

The updated description appeared correctly in the admin approval queue, and the revised proposal was subsequently approved.

**Figure 5: Rejection Feedback and Edit Option**

<img src="https://github.com/user-attachments/assets/b15c9c7c-6858-4350-b6d7-1558fb587ea3" alt="F04_Test_Rejected_Status" width="850" />

**Figure 6: Revised Proposal in Admin Approval Queue**

<img src="https://github.com/user-attachments/assets/4362a4e7-3a27-45f9-8246-3a8be6c52168" alt="F04_Test_Resubmission_Admin" width="850" />

**Figure 7: Final Approved Status After Resubmission**

<img src="https://github.com/user-attachments/assets/1016b05c-aec9-4274-9685-47f184fb137c" alt="F04_Test_Final_Approved_Status" width="850" />

### 5.4 Automated Feature Testing

Automated tests were used to verify F04 business logic, API behavior, authorization, input validation, and PostgreSQL data persistence.

**Automated Test Files:**

- `backend/test/eventService.test.js`
- `backend/test/eventRoutes.test.js`
- `backend/test/eventPostgres.test.js`

The automated testing covered:

- Proposal creation and validation.
- Assigned club authorization.
- Draft editing and submission.
- Approval and rejection.
- Rejection feedback validation.
- Concurrent review protection.
- Stale submission protection.
- Unauthorized access restrictions.
- PostgreSQL data persistence.

**Testing Evidence:**

[F04 Test Evidence](https://github.com/anantabhowmik038/campusconnect/blob/feat/f04-event-proposal/docs/F04-TEST-EVIDENCE.md)

The final combined automated test results are presented in Section 7.

---

## 6. Code Review and Corrective Actions

### 6.1 Code Review Finding

An outdated administrator review form could potentially approve an older version after a proposal was rejected, edited, and resubmitted.

### 6.2 Corrective Action

Added `submission_version` tracking and validation to ensure administrative decisions apply only to the latest submitted version.

**Updated Files:**

- `backend/src/services/eventService.js`
- `database/migrations/002_event_submission_version.sql`

### 6.3 Regression Testing

PostgreSQL regression testing confirmed that an outdated review returns HTTP 409 (`STALE_SUBMISSION`).

A refreshed review can process the latest proposal version.

| Review Finding | Corrective Action | Verification |
|---|---|---|
| Outdated proposal review | Added submission version validation | PASS |
| Concurrent administrative decisions | Prevented multiple successful decisions | PASS |
| Unauthorized proposal access | Enforced role and club authorization | PASS |

**Review Status:** Identified issues corrected and locally verified.

Independent peer approval of the final integration pull request is not confirmed.

---

## 7. Integration Testing — F01, F04 & F05

### 7.1 Integration Overview

F04 was integrated with the authentication module and public event discovery module to verify compatibility between the features.

| Feature ID | Feature Name |
|---|---|
| F01 | User Authentication & Role-Based Access Control |
| F04 | Event Proposal & Approval Workflow |
| F05 | Event Discovery & Advanced Filtering |

**Integration Date:** 26 November 2026

**Integration Branch:** `integration/f01-f04-f05-test`

### 7.2 Integration Objectives

The integration testing objectives were to:

- Verify authentication and event module compatibility.
- Ensure proper role-based authorization.
- Validate protected proposal routes.
- Verify anonymous public event access.
- Verify shared API route compatibility.
- Confirm PostgreSQL data persistence.
- Identify and resolve integration conflicts.
- Verify that the combined application passes its automated tests.

### 7.3 Testing Environment

| Component | Technology |
|---|---|
| Frontend | React and Vite |
| Backend | Node.js and Express.js |
| Database | PostgreSQL 18.7 |
| Authentication | JWT |
| Testing Framework | Node.js Test Runner |
| Test Database | `campusconnect_test` |
| Version Control | Git and GitHub |
| Operating System | Windows |

### 7.4 Integration Process

1. Created a dedicated integration branch.
2. Integrated F01 authentication with F04 and F05.
3. Resolved Git merge conflicts.
4. Integrated authentication and authorization middleware.
5. Verified the frontend production build.
6. Configured an isolated PostgreSQL test database.
7. Executed the combined automated backend test suite.
8. Pushed the integration branch to GitHub.
9. Created GitHub Pull Request #18.

### 7.5 Integration Test Cases

| Test ID | Test Scenario | Expected Result | Status |
|---|---|---|---|
| IT-01 | Missing authentication token | Return HTTP 401 | PASS |
| IT-02 | Invalid or expired JWT | Deny access | PASS |
| IT-03 | Inactive user authentication | Reject access | PASS |
| IT-04 | Student accessing protected admin routes | Deny access | PASS |
| IT-05 | Authorized administrator access | Allow permitted operations | PASS |
| IT-06 | Authorized event proposal creation | Create valid proposal | PASS |
| IT-07 | Unauthorized club officer access | Deny access | PASS |
| IT-08 | Proposal editing and submission | Apply valid status transitions | PASS |
| IT-09 | Proposal rejection and feedback | Store rejection feedback | PASS |
| IT-10 | Concurrent proposal review | Commit only one valid decision | PASS |
| IT-11 | Outdated proposal review | Reject stale review | PASS |
| IT-12 | Anonymous event discovery | Return permitted public events | PASS |
| IT-13 | Event search and filtering | Return matching public events | PASS |
| IT-14 | Public event pagination | Return correctly ordered results | PASS |
| IT-15 | Event visibility status change | Remove event from public results | PASS |
| IT-16 | Invalid event query parameters | Return validation error | PASS |
| IT-17 | Shared public and protected API routes | Preserve correct access behavior | PASS |
| IT-18 | PostgreSQL-backed event workflow | Persist and retrieve data correctly | PASS |
| IT-19 | Application health endpoint | Return safe health response | PASS |
| IT-20 | Frontend production build | Complete successfully | PASS |

*The table summarizes selected integration validation scenarios. It is not a one-to-one listing of all 43 automated test runner entries.*

### 7.6 PostgreSQL Integration Verification

The isolated test database `campusconnect_test` was used to execute the F04 and F05 PostgreSQL integration tests.

The database verification included:

- Database connectivity.
- Test schema creation permissions.
- Event proposal persistence.
- Proposal status transitions.
- Concurrent administrative decisions.
- Stale submission validation.
- Public event retrieval.
- Search, filtering, and pagination.

Both PostgreSQL integration test groups executed successfully without being skipped.

### 7.7 Final Automated Testing Results

The combined backend test run included authentication, club-related tests, F04, F05, and shared application route tests.

| Metric | Result |
|---|---:|
| Total Tests | 43 |
| Passed | 43 |
| Failed | 0 |
| Cancelled | 0 |
| Skipped | 0 |
| TODO | 0 |
| Pass Rate | 100% |
| Execution Time | 1264.8233 ms |

**Terminal Output:**

```text
tests 43
suites 0
pass 43
fail 0
cancelled 0
skipped 0
todo 0
duration_ms 1264.8233
```

**Result:** All 43 automated test runner entries passed successfully, including the PostgreSQL-backed F04 and F05 tests.

### 7.8 Frontend Build Verification

The following command was executed:

```bash
npm.cmd run build --workspace=frontend
```

| Verification | Result |
|---|---|
| Build Tool | Vite 8.3.8 |
| Modules Transformed | 42 |
| Build Duration | 157 ms |
| Build Status | Successful |

The frontend production build completed successfully without reported build errors.

### 7.9 Integration Issues and Resolutions

| Issue | Resolution | Status |
|---|---|---|
| Git merge conflicts | Resolved conflicting files | Resolved |
| Authentication compatibility | Integrated authentication and event authorization middleware | Resolved |
| Test database permission | Configured schema creation permission | Resolved |
| Shared event API routes | Verified public and protected route compatibility | Verified |
| Frontend compatibility | Executed production build | Verified |

### 7.10 Integration Testing Evidence

**Evidence A: Integration Branch and Git Status**

<!-- Upload the corresponding integration screenshot here. Replace src with the uploaded GitHub image URL and remove this comment wrapper.
<img src="PASTE_GITHUB_IMAGE_URL_HERE" alt="Integration Branch and Git Status" width="850" />
-->

**Evidence B: Integrated Application Interface**

<!-- Upload the corresponding application screenshot here. Replace src with the uploaded GitHub image URL and remove this comment wrapper.
<img src="PASTE_GITHUB_IMAGE_URL_HERE" alt="Integrated Application Interface" width="850" />
-->

**Evidence C: Authentication and Authorization**

<!-- Upload the corresponding authentication screenshot here. Replace src with the uploaded GitHub image URL and remove this comment wrapper.
<img src="PASTE_GITHUB_IMAGE_URL_HERE" alt="Authentication and Authorization" width="850" />
-->

**Evidence D: Integrated Event Proposal Workflow**

<!-- Upload the corresponding F04 integration screenshot here. Replace src with the uploaded GitHub image URL and remove this comment wrapper.
<img src="PASTE_GITHUB_IMAGE_URL_HERE" alt="Integrated Event Proposal Workflow" width="850" />
-->

**Evidence E: Event Discovery and Filtering**

<!-- Upload the corresponding F05 integration screenshot here. Replace src with the uploaded GitHub image URL and remove this comment wrapper.
<img src="PASTE_GITHUB_IMAGE_URL_HERE" alt="Event Discovery and Filtering" width="850" />
-->

**Evidence F: Automated Test Results — 43/43 Passed**

<!-- Upload the automated test results screenshot here. Replace src with the uploaded GitHub image URL and remove this comment wrapper.
<img src="PASTE_GITHUB_IMAGE_URL_HERE" alt="Automated Test Results - 43 of 43 Passed" width="850" />
-->

**Evidence G: Successful Frontend Production Build**

<!-- Upload the frontend build screenshot here. Replace src with the uploaded GitHub image URL and remove this comment wrapper.
<img src="PASTE_GITHUB_IMAGE_URL_HERE" alt="Successful Frontend Production Build" width="850" />
-->

**Evidence H: GitHub Integration Pull Request #18**

<!-- Upload the GitHub PR screenshot here. Replace src with the uploaded GitHub image URL and remove this comment wrapper.
<img src="PASTE_GITHUB_IMAGE_URL_HERE" alt="GitHub Integration Pull Request 18" width="850" />
-->

### 7.11 Integration Scope and Limitations

The integration testing covered F01, F04, F05, and related application functionality included in the combined test suite.

Event publishing and event registration routes remain outside the implemented scope of this integration.

The results do not represent complete testing of all twelve CampusConnect features.

Independent peer approval and the final merge status of Pull Request #18 are not confirmed.

**Integration Testing Status: PASSED**

---

## 8. GitHub Evidence

### 8.1 Source Code Repository

[CampusConnect GitHub Repository](https://github.com/anantabhowmik038/campusconnect)

### 8.2 Pull Requests

| Pull Request | Description |
|---|---|
| [PR #7](https://github.com/anantabhowmik038/campusconnect/pull/7) | F04 Feature Implementation |
| [PR #11](https://github.com/anantabhowmik038/campusconnect/pull/11) | F04 and F05 Integration |
| [PR #18](https://github.com/anantabhowmik038/campusconnect/pull/18) | F01, F04 and F05 Integration |

### 8.3 Integration Commit

| Field | Details |
|---|---|
| Branch | `integration/f01-f04-f05-test` |
| Commit ID | `0eca245` |
| Commit Message | Integrate F01 authentication with F04 and F05 event modules |
| Push Status | Successful |
| Pull Request | #18 |
| Local Testing | Passed |

[View Integration Commit](https://github.com/anantabhowmik038/campusconnect/commit/0eca245)

### 8.4 Testing Documentation

[F04 Test Evidence](https://github.com/anantabhowmik038/campusconnect/blob/feat/f04-event-proposal/docs/F04-TEST-EVIDENCE.md)

### 8.5 Integration Review Status

The combined F01, F04, and F05 implementation was submitted through GitHub Pull Request #18.

The local production build and automated tests passed successfully.

The final merge into the main branch remains subject to verification.

---

## 9. Individual Contribution

**Developer:** Ananta Bhowmik

**Assigned Feature:** F04 — Event Proposal & Approval

I contributed to the design, implementation, testing, documentation, and integration of the F04 feature.

My individual contributions include:

- Defined feature-specific user stories.
- Designed event proposal creation and editing interfaces.
- Developed the club officer proposal management interface.
- Implemented draft saving, submission, and resubmission.
- Developed the administrative approval and rejection interface.
- Implemented role-protected Express REST APIs.
- Implemented PostgreSQL data persistence and status management.
- Added submission version validation for secure administrative review.
- Performed manual functional testing.
- Developed and executed automated tests.
- Corrected identified code review issues.
- Integrated F04 with F05 and F01.
- Resolved Git integration conflicts.
- Verified the frontend production build.
- Executed PostgreSQL-backed integration tests.
- Submitted GitHub pull requests.
- Prepared feature and testing documentation.

---

## 10. Final Development Status

| Development Activity | Status |
|---|---|
| User Stories | Completed |
| UI Design | Completed |
| Frontend Implementation | Completed |
| Backend Implementation | Completed |
| Database Integration | Completed |
| Authentication and Authorization | Completed |
| Manual Functional Testing | Passed |
| Automated Testing | Passed |
| Code Review Corrections | Completed |
| F04/F05 Integration | Locally Tested |
| F01/F04/F05 Integration | Locally Tested |
| PostgreSQL Integration Testing | Passed |
| Frontend Production Build | Passed |
| GitHub Integration Push | Completed |
| Integration Pull Request | Created |
| Independent Integration Peer Review | Not Confirmed |
| Final Merge into Main | Not Confirmed |

---

## 11. Conclusion

The F04 Event Proposal & Approval feature was successfully implemented using React, Express.js, PostgreSQL, and JWT-based authentication.

The implemented workflow allows authorized club officers to create, edit, submit, and resubmit event proposals, while campus administrators can review and approve or reject pending proposals.

Manual testing, automated testing, and regression testing verified the implemented feature behavior.

The integration of F01, F04, and F05 was successfully tested on a dedicated integration branch. All 43 automated tests passed with zero failures and zero skipped tests. The frontend production build also completed successfully.

The results demonstrate that the integrated modules operate correctly within the tested scope.

**Feature Implementation Status:** Completed

**Final Local Testing Status:** PASSED

**Developer:** Ananta Bhowmik

---

**CampusConnect — Campus Event & Club Management System**

**CSE451 — Software Engineering**
