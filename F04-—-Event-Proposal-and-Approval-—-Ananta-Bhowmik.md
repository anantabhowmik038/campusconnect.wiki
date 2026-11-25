
# F04 — Event Proposal & Approval

**Developer:** Ananta Bhowmik  
**Project:** CampusConnect — Campus Event & Club Management System  
**Technologies:** React, Express.js, PostgreSQL, JWT Authentication

---

## 1. Feature Overview

The Event Proposal & Approval feature allows authorized club officers to create, edit, and submit event proposals. Campus administrators can review pending proposals and approve or reject them with feedback.

The system uses role-based access control and PostgreSQL to securely manage proposal information and status changes.

## 2. User Stories

| ID | User Story |
|---|---|
| US-F04-01 | As a club officer, I want to create and save event proposals so that I can organize club activities. |
| US-F04-02 | As a club officer, I want to edit and submit proposals so that administrators can review them. |
| US-F04-03 | As a campus administrator, I want to approve or reject pending proposals so that campus events can be reviewed. |
| US-F04-04 | As a club officer, I want to view rejection feedback, edit my proposal, and resubmit it for approval. |

## 3. UI Design

### 3.1 Event Proposal Creation

The club officer can enter the assigned club ID, event title, description, category, capacity, schedule, and optional image URL.

**Figure 1: F04 Create Proposal Interface**

<!-- Upload the F04 Create Proposal screenshot here -->

### 3.2 Club Officer — My Proposals

The My Proposals page displays event information and statuses such as Draft, Pending, Rejected, and Approved.

**Figure 2: F04 My Proposals Interface**

<!-- Upload the My Proposals screenshot here -->

### 3.3 Campus Admin — Approval Queue

The administrator can view pending proposals, review their details, and select Approve or Reject.

**Figure 3: F04 Admin Approval Queue**

<!-- Upload the Admin Approval Queue screenshot here -->

## 4. Implementation

F04 uses a React frontend, Express REST API, PostgreSQL database, and verified JWT authentication.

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

**Explanation:** This function creates a new draft or updates an existing proposal and refreshes the event list.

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

**Explanation:** Submission version validation prevents administrators from approving an outdated version of a proposal.

**Source:** `backend/src/services/eventService.js`

### 4.4 API Endpoints

| Method | Endpoint | Purpose |
|---|---|---|
| POST | `/api/events` | Create a draft proposal |
| GET | `/api/events/proposals` | View club officer proposals |
| GET | `/api/events/pending` | View pending proposals |
| PATCH | `/api/events/:eventId` | Edit a draft or rejected proposal |
| POST | `/api/events/:eventId/submit` | Submit or resubmit a proposal |
| PATCH | `/api/events/:eventId/review` | Approve or reject a proposal |

## 5. Testing

### 5.1 Manual Functional Testing

| Test Case | Action | Result | Status |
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

The club officer created "CampusConnect AI Workshop 2026", saved it as a draft, and submitted it for review. The campus administrator approved the proposal, and the officer verified its Approved status.

**Figure 4: Approved Proposal Status**

<!-- Upload F04_Test_Approved_Status.png here -->

### 5.3 Rejection and Resubmission Evidence

**Test Result: PASS**

The campus administrator rejected "CampusConnect Coding Bootcamp 2026" with feedback requesting a clearer schedule and learning objectives.

The club officer edited the description, saved the changes, and resubmitted the proposal. The updated description appeared correctly in the admin approval queue.

**Figure 5: Rejection Feedback and Edit Option**

<!-- Upload F04_Test_Rejected_Status.png here -->

**Figure 6: Revised Proposal in Admin Approval Queue**

<!-- Upload F04_Test_Resubmission_Admin.png here -->

**Figure 7: Final Approved Status After Resubmission**

<!-- Upload F04_Test_Final_Approved_Status.png here -->

### 5.4 Automated Testing

The final combined backend test run reported:

- **43 tests passed**
- **0 tests failed**
- **0 tests skipped**
- F04 and F05 PostgreSQL integration tests included.

The test run used a separate `campusconnect_test` database with temporary schemas.

**Automated Test Files:**

- `backend/test/eventService.test.js`
- `backend/test/eventRoutes.test.js`
- `backend/test/eventPostgres.test.js`

**Testing Evidence:** [F04 Test Evidence](https://github.com/anantabhowmik038/campusconnect/blob/feat/f04-event-proposal/docs/F04-TEST-EVIDENCE.md)

## 6. GitHub Evidence

- [F04 Feature Pull Request #7](https://github.com/anantabhowmik038/campusconnect/pull/7)
- [F04/F05 Integration Pull Request #11](https://github.com/anantabhowmik038/campusconnect/pull/11)
- [F01/F04/F05 Integration Pull Request #18](https://github.com/anantabhowmik038/campusconnect/pull/18)
- [F04 Test Evidence](https://github.com/anantabhowmik038/campusconnect/blob/feat/f04-event-proposal/docs/F04-TEST-EVIDENCE.md)

### 6.1 Code Review Finding and Correction

**Finding:** An outdated administrator review form could potentially approve an older version after a proposal was rejected, edited, and resubmitted.

**Corrective Action:** Added `submission_version` tracking and validation to prevent stale approvals.

**Files:**

- `backend/src/services/eventService.js`
- `database/migrations/002_event_submission_version.sql`

**Verification:** PostgreSQL regression testing confirmed that an outdated review returns HTTP 409 (`STALE_SUBMISSION`), while a refreshed review can process the latest proposal.

### 6.2 Integration Review

The combined F01, F04, and F05 implementation was submitted through GitHub PR #18.

The local integration build and automated tests passed. The pull request remains subject to final merge verification.

## 7. Individual Contribution

**Developer:** Ananta Bhowmik

I implemented the F04 Event Proposal & Approval feature, including:

- Event proposal creation and editing interfaces.
- Draft saving, submission, and resubmission workflows.
- Admin approval and rejection interface.
- Role-protected Express REST APIs.
- PostgreSQL data persistence and status management.
- Submission version validation for safe review.
- Automated and manual functional testing.
- GitHub pull request and integration work.

**Status:** F04 implemented and locally tested successfully. The integrated branch has been pushed to GitHub; final merge into `main` is pending.
