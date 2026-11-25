<html>
<body>
<!--StartFragment--><h1><span>F05 — Event Discovery &amp; Filtering</span></h1><p><strong><span>Developer:</span></strong><span> Ananta Bhowmik</span><br><strong><span>Project:</span></strong><span> CampusConnect — Campus Event &amp; Club Management System</span><br><strong><span>Technologies:</span></strong><span> React, Express.js, PostgreSQL</span></p><h2><span>1. Feature Overview</span></h2><p><span>The Event Discovery feature allows students and visitors to browse published campus events, search by keywords, filter by category or date, sort events, and view event details.</span></p><h2><span>2. User Stories</span></h2>
ID | User Story
-- | --
US-F05-01 | As a student, I want to browse published campus events so that I can discover campus activities.
US-F05-02 | As a student, I want to search and filter events so that I can find relevant activities easily.
US-F05-03 | As a student, I want to view event details so that I can understand an event before attending.

<p><span>The development record also reports 12 passing automated tests, including PostgreSQL integration tests.</span></p><h2><span>6. GitHub Evidence</span></h2><ul><li><p><a href="https://github.com/anantabhowmik038/campusconnect/pull/8"><span>F05 Feature Pull Request #8</span></a></p></li><li><p><a href="https://github.com/anantabhowmik038/campusconnect/pull/11"><span>F04/F05 Integration Pull Request #11</span></a></p></li><li><p><a href="https://github.com/anantabhowmik038/campusconnect/blob/feat/f05-event-discovery/docs/F05-TEST-EVIDENCE.md"><span>F05 Testing Evidence</span></a></p></li></ul><p><strong><span>Code Review:</span></strong><span> The PRs provide the development and integration history. Review comments and corrective actions should be documented using their actual GitHub evidence.</span></p><h2><span>7. Individual Contribution</span></h2><p><span>I developed F05, including the event listing interface, keyword search, category and date filtering, event details, backend APIs, PostgreSQL queries, and testing.</span></p><p><strong><span>Current Status:</span></strong><span> F05 has been demonstrated locally using database-backed demo events. Final integration into the shared application is pending.</span></p><!--EndFragment-->
</body>
</html># F05 — Event Discovery & Filtering

**Developer:** Ananta Bhowmik  
**Project:** CampusConnect — Campus Event & Club Management System  
**Technologies:** React, Express.js, PostgreSQL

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

The page displays detailed information about the selected Robotics Workshop event, including its schedule, organizing club, capacity, and description.

## 4. Implementation

The frontend was developed using React, while Express REST APIs retrieve published event information from PostgreSQL.

### React — Filtering Logic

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

**Explanation:** This function collects the selected filter values and updates the event listing URL.

**Source:** `frontend/src/features/events/EventFilters.jsx`

### Express — Event API Routes

```javascript
const controller = createPublicEventController(getPool);

router.get('/', controller.list);
router.get('/:eventId', (req, _res, next) => {
  if (protectedEventPaths.has(req.params.eventId.toLowerCase()))
    return next('route');
  next();
}, controller.detail);
```

**Explanation:** The routes handle event listing and event details while preserving protected event workflow paths.

**Source:** `backend/src/routes/publicEventRoutes.js`

### PostgreSQL — Published Events

```javascript
const publishedEvents =
  "FROM events e JOIN clubs c ON c.id = e.club_id WHERE e.status = 'published'";
```

**Explanation:** This query fragment ensures that only published events are displayed publicly.

**Source:** `backend/src/models/publicEventModel.js`

## 5. Testing

| Test Case | Action | Result |
|---|---|---|
| TC-01 | Browse Events | 4 demo events displayed — PASS |
| TC-02 | Search Robotics | 2 matching events displayed — PASS |
| TC-03 | Filter Cultural | 1 matching event displayed — PASS |
| TC-04 | Filter 23 Nov 2026 | 1 matching event displayed — PASS |
| TC-05 | Open Event Details | Event information displayed — PASS |


### Manual Testing Evidence


**Figure 3: Category Filtering Test**

<img src="https://github.com/user-attachments/assets/93de77ae-e79c-4df4-b517-49cd756b567f" alt="F05 Category Filtering Test" width="850" />

**Test Result: PASS**

The category filter was tested using "Cultural". The system displayed one matching event, "Cultural Showcase", confirming that category filtering works correctly.


**Figure 4: Date Filtering Test**

<img src="https://github.com/user-attachments/assets/3d2c4a11-7a44-407e-bf9f-82f360418a98" alt="F05 Date Filtering Test" width="850" />

**Test Result: PASS**

The date filter was tested using November 23, 2026, as both the start and end dates. The system displayed one matching event, "Cultural Showcase", confirming that date-based filtering works correctly.



### Automated Testing

The development record reports 12 passing automated tests, including PostgreSQL integration tests.



## 6. GitHub Evidence

- [F05 Feature Pull Request #8](https://github.com/anantabhowmik038/campusconnect/pull/8)
- [F04/F05 Integration Pull Request #11](https://github.com/anantabhowmik038/campusconnect/pull/11)
- [F05 Testing Evidence](https://github.com/anantabhowmik038/campusconnect/blob/feat/f05-event-discovery/docs/F05-TEST-EVIDENCE.md)

### Code Review Evidence

**Feature:** F05 — Event Discovery & Filtering

**Pull Request:** PR #8

**Reviewer:** Tasnim494

**Review Status:** Approved

The F05 implementation was reviewed and approved by a team member through GitHub Pull Request #8. The pull request has no merge conflicts and is awaiting final integration.

**Figure 5: GitHub Pull Request Review Approval**

<img src="https://github.com/user-attachments/assets/c0809f83-5905-4249-8c47-0d553d5986f1" alt="F05 Pull Request Review Approval" width="850" />



## 7. Individual Contribution

**Developer:** Ananta Bhowmik

I implemented the F05 Event Discovery & Filtering feature, including:

- Public event listing and event details UI.
- Keyword search, category and date filtering, and sorting.
- Express REST APIs and PostgreSQL integration.
- Automated tests and manual functional testing.
- GitHub pull request submission and team code review.

**Status:** Feature implemented and locally tested. Final integration is pending.
