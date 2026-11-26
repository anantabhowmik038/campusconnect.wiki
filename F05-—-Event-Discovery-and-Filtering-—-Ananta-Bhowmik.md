
# F05 — Event Discovery & Filtering

**Developer:** Ananta Bhowmik  
**Project:** CampusConnect — Campus Event & Club Management System  
**Technologies:** React, Express.js, PostgreSQL

---

## 1. Feature Overview

The Event Discovery feature allows students and visitors to browse published campus events, search by keywords, filter by category or date, sort events, and view event details.

## 2. User Stories

| ID | User Story |
|---|---|
| US-F05-01 | As a student, I want to browse published campus events so that I can discover campus activities. |
| US-F05-02 | As a student, I want to search and filter events so that I can find relevant activities easily. |
| US-F05-03 | As a student, I want to view event details so that I can understand an event before attending. |

## 3. UI Design

**Event Discovery Page:** Displays published events with keyword search, category filtering, date filtering, and sorting.

<img src="https://github.com/user-attachments/assets/e12f26ae-294f-4c6d-9518-c615f7b774f8" alt="F05 Event Discovery Interface" width="850" />

**Figure 1: F05 Event Discovery Interface**

The interface displays published campus events with keyword search, category and date filters, and sorting options. Four demo events were successfully loaded from PostgreSQL.

**Event Details Page:** Displays the event title, category, organizing club, schedule, capacity, and description.

<img src="https://github.com/user-attachments/assets/e72f287b-0dbd-4e48-8801-13e0a38a6a51" alt="F05 Event Details Page" width="850" />

**Figure 2: F05 Event Details Page**

The page displays information about the selected Robotics Workshop event, including its schedule, organizing club, capacity, and description.

## 4. Implementation

The frontend uses React, while Express REST APIs retrieve published event information from PostgreSQL.

### 4.1 React — Filtering Logic

```javascript
function applyFilters(event) {
  event.preventDefault();
  const filters = new URLSearchParams();

  for (const [key, value] of new FormData(event.currentTarget)) {
    if (value.trim()) filters.set(key, value.trim());
  }

  if (query.has('limit')) filters.set('limit', query.get('limit'));
  window.location.assign('/events?' + filters);
}
```

**Explanation:** This function collects selected filter values and updates the event listing URL.

**Source:** `frontend/src/features/events/EventFilters.jsx`

### 4.2 Express — Event API Routes

```javascript
const controller = createPublicEventController(getPool);

router.get('/', controller.list);
router.get('/:eventId', (req, _res, next) => {
  if (protectedEventPaths.has(req.params.eventId.toLowerCase()))
    return next('route');
  next();
}, controller.detail);
```

**Explanation:** These routes handle public event listing and event details while preserving protected event workflow paths.

**Source:** `backend/src/routes/publicEventRoutes.js`

**API Endpoints:**
- `GET /api/events` — Retrieve published events with filters.
- `GET /api/events/:eventId` — Retrieve details of a published event.

### 4.3 PostgreSQL — Published Events

```javascript
const publishedEvents =
  "FROM events e JOIN clubs c ON c.id = e.club_id WHERE e.status = 'published'";
```

**Explanation:** This query fragment restricts public event retrieval to published events.

**Source:** `backend/src/models/publicEventModel.js`

## 5. Testing

### 5.1 Manual Functional Testing

| Test Case | Action | Result | Status |
|---|---|---|---|
| TC-01 | Browse Events | 4 demo events displayed | PASS |
| TC-02 | Search Robotics | 2 matching events displayed | PASS |
| TC-03 | Filter Cultural | 1 matching event displayed | PASS |
| TC-04 | Filter 23 Nov 2026 | 1 matching event displayed | PASS |
| TC-05 | Open Event Details | Event details displayed | PASS |

### 5.2 Manual Testing Evidence

**Figure 3: Category Filtering Test**

<img src="https://github.com/user-attachments/assets/93de77ae-e79c-4df4-b517-49cd756b567f" alt="F05 Category Filtering Test" width="850" />

**Test Result: PASS**

The category filter was tested using "Cultural". The system displayed one matching event, "Cultural Showcase", confirming that category filtering works correctly.

**Figure 4: Date Filtering Test**

<img src="https://github.com/user-attachments/assets/3d2c4a11-7a44-407e-bf9f-82f360418a98" alt="F05 Date Filtering Test" width="850" />

**Test Result: PASS**

The date filter was tested using November 23, 2026, as both the start and end dates. The system displayed one matching event, "Cultural Showcase", confirming that date-based filtering works correctly.

### 5.3 Automated Testing

The F05 development test record reports:

- 12 automated tests passed.
- 0 failed tests.
- PostgreSQL integration testing included.
- Published-event access restrictions tested.

**Test Files:**
- `backend/test/publicEventRoutes.test.js`
- `backend/test/publicEventPostgres.test.js`

**Reference:** [F05 Test Evidence](https://github.com/anantabhowmik038/campusconnect/blob/feat/f05-event-discovery/docs/F05-TEST-EVIDENCE.md)
<img width="284" height="215" alt="image" src="https://github.com/user-attachments/assets/53fd7960-1d2e-435f-b2b4-a4aeeb15a5f6" />

## 6. GitHub Evidence

- [F05 Feature Pull Request #8](https://github.com/anantabhowmik038/campusconnect/pull/8)
- [F04/F05 Integration Pull Request #11](https://github.com/anantabhowmik038/campusconnect/pull/11)
- [F05 Testing Evidence](https://github.com/anantabhowmik038/campusconnect/blob/feat/f05-event-discovery/docs/F05-TEST-EVIDENCE.md)

### 6.1 Code Review Evidence

**Feature:** F05 — Event Discovery & Filtering

**Pull Request:** [PR #8](https://github.com/anantabhowmik038/campusconnect/pull/8)

**Reviewer:** Tasnim494

**Review Status:** Approved

The F05 implementation was submitted through GitHub Pull Request #8 and approved by a team reviewer. At the time of documentation, the pull request had no merge conflicts and was awaiting final integration.

**Figure 5: GitHub Pull Request Review Approval**

<img src="https://github.com/user-attachments/assets/c0809f83-5905-4249-8c47-0d553d5986f1" alt="F05 Pull Request Review Approval" width="850" />

**Review Outcome:** The reviewer approved the changes. No specific corrective findings are documented in the supplied approval screenshot.

## 7. Individual Contribution

**Developer:** Ananta Bhowmik

I implemented the F05 Event Discovery & Filtering feature, including:

- Public event listing and event details UI.
- Keyword search, category and date filtering, and sorting.
- Express REST APIs and PostgreSQL integration.
- Automated tests and manual functional testing.
- GitHub pull request submission and team code review.

### Integration Testing Update

F05 was integrated with F01 and F04.
All 43 combined automated tests passed with zero failures and zero skipped tests.

**Final Integration Status:** PR #18 successfully merged into `main` (commit `3c66cba`). Post-merge testing passed all 43 automated tests with zero failures and zero skipped tests. The frontend production build also passed.

Independent peer approval of PR #18 was not obtained.

**Evidence:** [Integration PR #18](https://github.com/anantabhowmik038/campusconnect/pull/18)
