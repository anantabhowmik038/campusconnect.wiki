
# F04 — Event Proposal & Approval

**Developer:** Ananta Bhowmik  
**Course:** CSE451 — Software Engineering  
**Project:** CampusConnect — Campus Event & Club Management System  
**Technologies:** React, Express.js, PostgreSQL, JWT  
**Last Updated:** 26 November 2026

---

## 1. Feature Overview

F04 allows authorized club officers to create, edit, and submit event proposals. Campus administrators can approve or reject proposals with feedback. Rejected proposals can be revised and resubmitted.

**Workflow:** Draft → Pending → Approved / Rejected

## 2. User Stories

| ID | User Story |
|---|---|
| US-F04-01 | As a club officer, I want to create and save event proposals. |
| US-F04-02 | As a club officer, I want to edit and submit proposals for review. |
| US-F04-03 | As a campus administrator, I want to approve or reject proposals with feedback. |
| US-F04-04 | As a club officer, I want to revise and resubmit rejected proposals. |

## 3. Implementation

F04 uses React for the frontend, Express REST APIs for backend operations, PostgreSQL for data persistence, and JWT-based role authorization.

### Frontend Implementation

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

**Source:** `frontend/src/features/events/EventProposalsPage.jsx`

### Backend API Endpoints

| Method | Endpoint | Purpose |
|---|---|---|
| POST | `/api/events` | Create proposal |
| GET | `/api/events/proposals` | View officer proposals |
| GET | `/api/events/pending` | View pending proposals |
| PATCH | `/api/events/:eventId` | Edit proposal |
| POST | `/api/events/:eventId/submit` | Submit or resubmit |
| PATCH | `/api/events/:eventId/review` | Approve or reject |

**Source:** `backend/src/routes/eventRoutes.js`

### Security and Code Review

A stale administrative review could affect an outdated proposal version. This issue was corrected using `submission_version` validation.

```javascript
if (review.submission_version !== event.submission_version) {
  throw new EventError(
    409,
    'STALE_SUBMISSION',
    'This proposal was resubmitted. Open the latest submission before reviewing it.'
  );
}
```

**Source:** `backend/src/services/eventService.js`

Regression testing confirmed that outdated reviews are rejected with HTTP 409.

## 4. UI Design and Functional Testing

### Manual Test Results

| Test Case | Result |
|---|---|
| Club officer login | PASS |
| Create and save draft | PASS |
| Submit proposal | PASS |
| Admin approval | PASS |
| Admin rejection with feedback | PASS |
| Edit rejected proposal | PASS |
| Resubmit proposal | PASS |
| Final approval | PASS |
| Unauthorized access restriction | PASS |

### Figure 1: My Proposals — Approved Event

<img src="https://github.com/user-attachments/assets/7f21558c-00ea-4b68-976b-74e2f062fd3e" alt="F04_Test_Approved_Status" width="850" />

The AI Workshop proposal was successfully approved.

### Figure 2: Rejected Proposal with Feedback

<img src="https://github.com/user-attachments/assets/b15c9c7c-6858-4350-b6d7-1558fb587ea3" alt="F04_Test_Rejected_Status" width="850" />

The administrator rejected the Coding Bootcamp proposal and provided feedback for correction.

### Figure 3: Revised Proposal in Admin Approval Queue

<img src="https://github.com/user-attachments/assets/4362a4e7-3a27-45f9-8246-3a8be6c52168" alt="F04_Test_Resubmission_Admin" width="850" />

The corrected proposal was successfully resubmitted for review.

### Figure 4: Final Approved Status

<img src="https://github.com/user-attachments/assets/1016b05c-aec9-4274-9685-47f184fb137c" alt="F04_Test_Final_Approved_Status" width="850" />

The revised proposal was successfully approved.

## 5. Automated and Integration Testing

F04 was integrated with F01 (Authentication and RBAC) and F05 (Event Discovery and Filtering).

The combined application was tested using the Node.js Test Runner and an isolated PostgreSQL database named `campusconnect_test`.

| Metric | Result |
|---|---:|
| Total Tests | 43 |
| Passed | 43 |
| Failed | 0 |
| Skipped | 0 |
| Pass Rate | 100% |
| Execution Time | 1264.8233 ms |
| Frontend Build | Successful |

The combined test suite verified authentication, authorization, proposal workflows, PostgreSQL persistence, stale review protection, and public event filtering.

**Automated Test Files:**

- `backend/test/eventService.test.js`
- `backend/test/eventRoutes.test.js`
- `backend/test/eventPostgres.test.js`

### Automated Testing Evidence

```text
tests 43
pass 43
fail 0
cancelled 0
skipped 0
todo 0
duration_ms 1264.8233
```

**Integration Branch:** `integration/f01-f04-f05-test`

**Integration Commit:** `0eca245`

**Testing Status:** PASSED

## 6. GitHub Evidence and Individual Contribution

### GitHub Pull Requests

- [F04 Implementation — PR #7](https://github.com/anantabhowmik038/campusconnect/pull/7)
- [F04/F05 Integration — PR #11](https://github.com/anantabhowmik038/campusconnect/pull/11)
- [F01/F04/F05 Integration — PR #18](https://github.com/anantabhowmik038/campusconnect/pull/18)
- [F04 Test Evidence](https://github.com/anantabhowmik038/campusconnect/blob/feat/f04-event-proposal/docs/F04-TEST-EVIDENCE.md)

### Individual Contribution

- User stories and UI design.
- Frontend and backend implementation.
- PostgreSQL database integration.
- Role-based access control.
- Code review corrections and regression testing.
- Manual and automated testing.
- Cross-feature integration and documentation.

**Final Status:** F04 implemented and locally tested successfully. All 43 combined automated tests passed.

**Final Integration Status:** PR #18 successfully merged into `main` (commit `3c66cba`). Post-merge testing passed all 43 automated tests with zero failures and zero skipped tests. The frontend production build also passed.

Independent peer approval of PR #18 was not obtained.

---

**Developer:** Ananta Bhowmik  
**CampusConnect — CSE451 Software Engineering**
