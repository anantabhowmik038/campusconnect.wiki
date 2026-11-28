# Git Usage and Version Control Evidence

**Project:** CampusConnect — Campus Event & Club Management System  
**Documentation Owner:** Omar Khaium  
**Contributors:** All Team Members  
**Repository:** [CampusConnect GitHub Repository](https://github.com/anantabhowmik038/campusconnect)  
**Verification Date:** November 28, 2026 (documentation consolidation; earlier verification results retained)  
**Status:** Feature Development and Integration Completed for Eight Targeted Features  

---

## 1. Introduction

Git and GitHub are used in CampusConnect to manage source code versions, support parallel development, maintain development history, coordinate code reviews, and integrate independently developed features.

The team uses a shared GitHub repository where members develop their assigned features in separate branches before integrating them into the main application.

Git also provides traceability between implementation, testing, bug fixes, documentation, and individual team member contributions.

---

## 2. Repository Initialization and Organization

The CampusConnect GitHub repository includes:

- A shared `main` branch.
- Individual feature development branches.
- Integration and bug-fix branches.
- React frontend source code.
- Express backend source code.
- PostgreSQL database migrations and seed scripts.
- Automated test files.
- Technical documentation.
- GitHub Wiki pages.
- Pull Request and commit history.

### Repository Structure

| Directory | Purpose |
|---|---|
| `frontend/` | React application and user interface |
| `backend/` | Express APIs, authentication, services, and business logic |
| `backend/test/` | Automated backend and integration tests |
| `database/` | PostgreSQL migrations and seed scripts |
| `docs/` | Technical documentation and testing evidence |
| GitHub Wiki | Project report and supporting evidence |

**Repository:** [View CampusConnect Repository](https://github.com/anantabhowmik038/campusconnect)

---

## 3. Branching Strategy

CampusConnect follows a feature-based branching strategy.

Individual developers work on separate branches to reduce interference with other team members. Integration branches are used when independently developed features require compatibility changes or merge conflict resolution.

### 3.1 Branch Types

| Branch Type | Purpose |
|---|---|
| `main` | Shared integrated application |
| `feat/` | Individual feature implementation |
| `integration/` | Feature integration and conflict resolution |
| `fix/` | Corrections and bug fixes |
| `docs/` | Documentation-only changes |

### 3.2 Actual Feature Branches

| Branch | Purpose |
|---|---|
| `feat/f02-club-management` | F02 Club Management |
| `feat/f04-event-proposal` | F04 Event Proposal and Approval |
| `feat/f05-event-discovery` | F05 Event Discovery and Filtering |
| `feat/f07-qr-attendance` | F07 QR Attendance |
| `feat/f08-venue-booking` | F08 Venue Booking |
| `feat/f10-announcements` | F10 Announcements and Notifications |
| `F11-—-Feedback-&-Ratings` | F11 Feedback and Ratings |
| `feat/database-seed-data` | Database demonstration seed data |

### 3.3 Actual Integration and Correction Branches

| Branch | Purpose |
|---|---|
| `integration/f01-f04-f05-test` | Authentication and event module integration |
| `integration/f10-final` | F10 integration |
| `integration/f11-final` | F11 integration |
| `integration/f08-final` | F08 integration |
| `integration/f07-final` | F07 integration |
| `fix/dashboard-final-status` | Final dashboard implementation status correction |
| `docs/jsdoc-documentation` | JSDoc configuration and representative source documentation |

**Evidence:** [Repository Branches](https://github.com/anantabhowmik038/campusconnect/branches)

---

## 4. Git Development Workflow

The following workflow was used during feature development and integration.

### Step 1 — Synchronize with Main

```bash
git switch main
git pull origin main
```

### Step 2 — Create a Feature Branch

Example from F04 development:

```bash
git switch -c feat/f04-event-proposal
```

### Step 3 — Stage and Commit Changes

```bash
git add .
git commit -m "feat: add event proposal workflow"
```

### Step 4 — Push the Feature Branch

```bash
git push -u origin feat/f04-event-proposal
```

### Step 5 — Create a Pull Request

The developer opens a Pull Request against the `main` branch to document changes, provide test evidence, and support review.

### Step 6 — Resolve Integration Conflicts

For independently developed features, a separate integration branch was created.

Actual F10 integration commands:

```bash
git switch main
git pull origin main
git switch -c integration/f10-final
git fetch origin
git merge --no-commit --no-ff origin/feat/f10-announcements
```

Conflicting files were inspected and resolved while preserving existing application functionality.

### Step 7 — Verify Changes

```bash
git diff --name-only --diff-filter=U
git diff --cached --check
git status -sb
```

Automated backend tests, PostgreSQL integration tests, and frontend production builds were executed before integration commits.

### Step 8 — Commit and Push Integration Changes

```bash
git commit -m "Integrate F10 announcements and notifications with shared authentication"
git push -u origin integration/f10-final
```

A new Pull Request was then created and merged into `main`.

---

## 5. Commit Message Conventions

The team uses descriptive commit messages to communicate the purpose of source code changes.

The following conventional prefixes were proposed as development guidelines.

| Prefix | Purpose |
|---|---|
| `feat:` | New functionality |
| `fix:` | Bug correction |
| `docs:` | Documentation changes |
| `test:` | Automated testing changes |
| `refactor:` | Internal code restructuring |
| `chore:` | Maintenance and setup |

Not every actual commit follows the conventional prefix format. Integration commits also use descriptive natural-language messages.

### Actual Commit Examples

| Commit | Commit Message or Purpose |
|---|---|
| `bdbaa25a` | `feat: add event proposal workflow` |
| `e3ff4f26` | `feat: add event discovery` |
| `0eca245` | Integrate F01 authentication with F04 and F05 event modules |
| `3c66cba` | Merge Pull Request #18 |
| `8184e6f` | Main branch revision after PR #12 and PR #5 integration |
| `e79d08f` | Verified main branch revision containing eight integrated features |
| `73ee90b` | Update dashboard with final feature implementation status |
| `9cd8676` | Main revision after dashboard correction PR #23 |
| `c4147f0` | JSDoc configuration and source documentation changes |
| `825c3d4` | Main revision after JSDoc documentation PR #24 |

**Evidence:** [Main Branch Commit History](https://github.com/anantabhowmik038/campusconnect/commits/main/)

---

## 6. Pull Request and Code Review Workflow

GitHub Pull Requests were used to track feature implementation, document changes, provide testing evidence, and integrate development branches.

The team's workflow included:

1. Creating individual feature branches.
2. Implementing assigned functionality.
3. Committing and pushing source code.
4. Creating Pull Requests.
5. Requesting peer review where applicable.
6. Resolving identified issues and merge conflicts.
7. Running automated tests and production builds.
8. Merging verified integration changes into `main`.

### 6.1 Original Feature Pull Requests

| PR | Feature | Assigned Feature Owner |
|---|---|---|
| [#7](https://github.com/anantabhowmik038/campusconnect/pull/7) | F04 Event Proposal and Approval | Ananta Bhowmik |
| [#8](https://github.com/anantabhowmik038/campusconnect/pull/8) | F05 Event Discovery and Filtering | Ananta Bhowmik |
| [#9](https://github.com/anantabhowmik038/campusconnect/pull/9) | F10 Announcements and Notifications | Omar Khaium |
| [#10](https://github.com/anantabhowmik038/campusconnect/pull/10) | F11 Feedback and Ratings | Omar Khaium |
| [#12](https://github.com/anantabhowmik038/campusconnect/pull/12) | F02 Club Management | Tasnim Binte Rabbani |
| [#15](https://github.com/anantabhowmik038/campusconnect/pull/15) | F08 Venue Booking | Rayed Mahmud |
| [#16](https://github.com/anantabhowmik038/campusconnect/pull/16) | F07 QR Attendance | Rayed Mahmud |

Original feature Pull Requests and final integration Pull Requests are separate development records.

### 6.2 Final Merged Pull Requests

| PR | Contribution | Status |
|---|---|---|
| [#5](https://github.com/anantabhowmik038/campusconnect/pull/5) | Database demonstration seed script | Merged |
| [#12](https://github.com/anantabhowmik038/campusconnect/pull/12) | F02 branch documentation and remaining changes | Merged |
| [#18](https://github.com/anantabhowmik038/campusconnect/pull/18) | F01, F02, F04 and F05 shared integration | Merged |
| [#19](https://github.com/anantabhowmik038/campusconnect/pull/19) | F10 Announcements and Notifications integration | Merged |
| [#20](https://github.com/anantabhowmik038/campusconnect/pull/20) | F11 Feedback and Ratings integration | Merged |
| [#21](https://github.com/anantabhowmik038/campusconnect/pull/21) | F08 Venue Booking integration | Merged |
| [#22](https://github.com/anantabhowmik038/campusconnect/pull/22) | F07 QR Attendance integration | Merged |
| [#23](https://github.com/anantabhowmik038/campusconnect/pull/23) | Dashboard implementation status correction | Merged |
| [#24](https://github.com/anantabhowmik038/campusconnect/pull/24) | JSDoc configuration and source documentation | Merged |

### 6.2.1 Documentation-only integration — PR #24

Ananta Bhowmik coordinated the documentation update on `docs/jsdoc-documentation`. Commit [`c4147f0`](https://github.com/anantabhowmik038/campusconnect/commit/c4147f0) introduced JSDoc 4.0.5, `jsdoc.json`, the `docs:generate` script and representative documentation for all eight integrated features. The audit reported 23 documented functions and one typedef across 13 backend JavaScript files. Generated HTML is excluded from version control. The documentation-only branch passed JSDoc generation, 73 automated tests (zero failed or skipped), the frontend production build and Git diff checks before merge. The reported merge revision is [`825c3d4a8a5291ba6882e61953e6b7709e2a8502`](https://github.com/anantabhowmik038/campusconnect/commit/825c3d4a8a5291ba6882e61953e6b7709e2a8502). Local and remote main were subsequently reported synchronized with a clean working tree. See Section 06 for generation and source documentation screenshots. These checks do not establish independent peer approval or production deployment.

### 6.3 Peer Review

GitHub review requests and review comments were used during development.

F05 Pull Request #8 received peer approval from Tasnim494 during individual feature development.

PR #18 included a review comment identifying permissive CORS configuration as a future production-hardening consideration.

Independent peer approval was not obtained for PR #18. Independent approval was not established for the subsequent integration Pull Requests.

Automated testing and integration verification were used before merging, but they do not replace independent peer review.

---

## 7. Merge Conflict Resolution

During integration, conflicts occurred because multiple feature branches modified shared backend and frontend files.

The team used separate integration branches and OpenAI Codex-assisted conflict resolution to preserve existing functionality while integrating additional modules.

### 7.1 Recorded Merge Conflicts

| Integration | Conflicting Files | Resolution Status |
|---|---:|---|
| F10 Announcements and Notifications | 6 | Resolved |
| F11 Feedback and Ratings | 9 | Resolved |
| F08 Venue Booking | 2 | Resolved |
| F07 QR Attendance | 3 | Resolved |
| **Total recorded conflicts across these stages** | **20** | **Resolved** |

### 7.2 Examples of Conflicting Files

- `backend/src/app.js`
- `backend/src/middleware/authMiddleware.js`
- `backend/src/middleware/errorHandler.js`
- `backend/package.json`
- `frontend/package.json`
- `frontend/src/App.jsx`
- `frontend/src/layouts/AppShell.jsx`
- `frontend/src/styles.css`

### 7.3 Resolution Strategy

- Preserve existing authentication and role-based authorization.
- Preserve existing API routes and navigation.
- Integrate new feature routes and frontend workspaces.
- Preserve previously implemented features.
- Remove duplicate or unnecessary configuration.
- Check for accidentally included credentials.
- Execute regression tests before merging.
- Verify that no unresolved merge conflicts remain.

---

## 8. Main Branch Protection

The CampusConnect repository enforces a rule requiring changes to the main branch to be submitted through Pull Requests.

During the final dashboard update, a direct push to `main` was rejected with the following repository rule violation:

```text
remote: error: GH013: Repository rule violations found
remote: Changes must be made through a pull request.
```

The dashboard changes were preserved in local commit `73ee90b`.

The developer then created a separate correction branch:

```bash
git switch -c fix/dashboard-final-status
git push -u origin fix/dashboard-final-status
```

A Pull Request was created to integrate the dashboard correction into `main`.

This demonstrates that branch protection was enforced during actual project development and that the team followed the required Pull Request workflow instead of disabling repository protection.

---

## 9. Individual Feature Development Evidence

### 9.1 F04 — Event Proposal and Approval

**Developer:** Ananta Bhowmik  
**Feature Branch:** `feat/f04-event-proposal`  
**Original Commit:** `bdbaa25a`  
**Commit Message:** `feat: add event proposal workflow`  
**Original Pull Request:** [PR #7](https://github.com/anantabhowmik038/campusconnect/pull/7)  
**Final Integration Pull Request:** [PR #18](https://github.com/anantabhowmik038/campusconnect/pull/18)

#### Implementation Summary

- Event proposal creation.
- Draft editing and submission.
- Administrator approval and rejection.
- Rejection feedback and resubmission.
- Role-based access restrictions.
- PostgreSQL persistence.
- Concurrent review and stale submission protection.

The original implementation commit included 22 files covering backend functionality, frontend components, database migration, automated tests, and documentation.

#### Historical Verification

- 17 automated tests passed.
- PostgreSQL persistence and concurrency tests passed.
- Frontend production build passed.
- Git whitespace validation passed.

#### Supporting Evidence

- [F04 Original Commit](https://github.com/anantabhowmik038/campusconnect/commit/bdbaa25a149931326b04095a2f28fb2a8727d63b)
- [F04 Original Pull Request](https://github.com/anantabhowmik038/campusconnect/pull/7)
- [F04 Test Evidence](https://github.com/anantabhowmik038/campusconnect/blob/main/docs/F04-TEST-EVIDENCE.md)
- [Final Integration Pull Request](https://github.com/anantabhowmik038/campusconnect/pull/18)

**Final Status:** Merged into the shared application through PR #18. Integrated regression testing passed.

---

### 9.2 F05 — Event Discovery and Filtering

**Developer:** Ananta Bhowmik  
**Feature Branch:** `feat/f05-event-discovery`  
**Original Commit:** `e3ff4f26`  
**Commit Message:** `feat: add event discovery`  
**Original Pull Request:** [PR #8](https://github.com/anantabhowmik038/campusconnect/pull/8)  
**Final Integration Pull Request:** [PR #18](https://github.com/anantabhowmik038/campusconnect/pull/18)

#### Implementation Summary

- Public event listing and event details.
- Keyword search.
- Category and date-range filtering.
- Sorting and pagination.
- Filter restoration after navigation.
- Public visibility restrictions.
- Responsive React components.
- Express APIs and input validation.
- Automated tests and demonstration data.

#### Historical Verification

- 12 automated tests passed.
- 11 manual browser checks were reported as completed.
- PostgreSQL integration tests passed.
- Frontend production build passed.
- Git whitespace validation passed.

#### Supporting Evidence

- [F05 Original Pull Request](https://github.com/anantabhowmik038/campusconnect/pull/8)
- [F05 Test Evidence](https://github.com/anantabhowmik038/campusconnect/blob/main/docs/F05-TEST-EVIDENCE.md)
- [Final Integration Pull Request](https://github.com/anantabhowmik038/campusconnect/pull/18)

**Final Status:** Merged into the shared application through PR #18. Integrated regression testing passed.

---

## 10. Team Contributions through GitHub

| Team Member | Assigned Implemented Features | GitHub Evidence |
|---|---|---|
| Tasnim Binte Rabbani | F01 Authentication and RBAC, F02 Club Management | PR #12, PR #18 |
| Ananta Bhowmik | F04 Event Proposal, F05 Event Discovery, shared integration coordination and documentation consolidation | PR #7, PR #8, PR #18–24 |
| Rayed Mahmud | F07 QR Attendance, F08 Venue Booking | PR #15, PR #16, PR #21, PR #22 |
| Omar Khaium | F10 Announcements, F11 Feedback | PR #9, PR #10, PR #19, PR #20 |

Individual feature ownership represents the team's assigned development responsibilities.

Final integration work also included cross-feature compatibility corrections, completion of missing frontend workspaces, regression testing, and merge coordination.

GitHub commit authorship and Pull Request history provide supporting evidence of individual and shared development activities.

**Evidence:** [Repository Contributors](https://github.com/anantabhowmik038/campusconnect/graphs/contributors)

---

## 11. Integration and Regression Testing History

Git was used to integrate features incrementally while preserving previously implemented functionality.

| Integration Stage | Passed Tests | Failed | Skipped |
|---|---:|---:|---:|
| F01, F02, F04 and F05 integration | 43 | 0 | 0 |
| F10 integration | 54 | 0 | 0 |
| F11 integration | 65 | 0 | 0 |
| F08 integration | 69 | 0 | 0 |
| F07 integration | 73 | 0 | 0 |
| Main branch verification (`e79d08f`) | 73 | 0 | 0 |
| JSDoc documentation branch, before PR #24 merge | 73 | 0 | 0 |

The eight-feature integration baseline was verified at commit `e79d08f`. The subsequent dashboard correction was merged at `9cd8676`, and documentation PR #24 at `825c3d4`. The latest reported 73-test execution was on the documentation branch before merge; these repeated test totals are not additive.

All five PostgreSQL integration suites passed, and the frontend production build completed successfully.

A subsequent dashboard-only correction updated the implemented and future-scope feature statuses. Its production build also passed. The JSDoc branch also passed documentation generation and the frontend build. The post-merge main synchronization was verified separately; no fresh post-merge regression execution is claimed here.

---

## 12. GitHub Evidence and Screenshots

The following evidence supports the team's actual use of Git and GitHub.

### 12.1 Repository Overview

The repository overview demonstrates the shared source code structure and project documentation.

[View Repository](https://github.com/anantabhowmik038/campusconnect)

<p align="center">
  <img src="https://github.com/user-attachments/assets/f1bdfeb0-2ca4-4cb0-8d80-5a71baa2b9ad" width="800" alt="CampusConnect Repository Overview">
</p>

**Figure 1:** CampusConnect shared GitHub repository and source code structure.

---

### 12.2 Branch Management

Feature branches, integration branches, and correction branches demonstrate parallel development and controlled integration.

[View Branches](https://github.com/anantabhowmik038/campusconnect/branches)

<p align="center">
  <img src="https://github.com/user-attachments/assets/821dcc8c-ee8e-43d2-8fe0-d1719a3e607b" width="800" alt="GitHub Branch Management">
</p>

**Figure 2:** Feature-specific and integration branches used during development.

---

### 12.3 Commit and Version History

Commit history demonstrates incremental implementation, integration, and changes to the shared application.

[View Commit History](https://github.com/anantabhowmik038/campusconnect/commits/main/)

<p align="center">
  <img src="https://github.com/user-attachments/assets/c46f9313-f7f4-4fef-a5b4-d91f7446d1b8" width="800" alt="Git Commit History Part 1">
</p>

**Figure 3(a):** Git commit and version history.

<p align="center">
  <img src="https://github.com/user-attachments/assets/c55603a7-23f3-4a5b-904f-6b311e5c544d" width="800" alt="Git Commit History Part 2">
</p>

**Figure 3(b):** Additional Git commit history.

<p align="center">
  <img src="https://github.com/user-attachments/assets/904168a5-098a-4023-9455-6a1e47c2f856" width="800" alt="Git Commit History Part 3">
</p>

**Figure 3(c):** Continued version control history demonstrating incremental development.

---

### 12.4 Merged Pull Requests

Merged Pull Requests demonstrate how independently developed features were integrated into the main application.

[View Merged Pull Requests](https://github.com/anantabhowmik038/campusconnect/pulls?q=is%3Apr+is%3Amerged)

<p align="center">
  <img src="https://github.com/user-attachments/assets/ed58042b-afaa-4241-9a59-5565a4f36e5d" width="800" alt="Merged Pull Requests Part 1">
</p>

**Figure 4(a):** Merged Pull Requests documenting feature integration.

<p align="center">
  <img src="https://github.com/user-attachments/assets/43a441eb-f93d-4970-a372-bce1b1a23a77" width="800" alt="Merged Pull Requests Part 2">
</p>

**Figure 4(b):** Additional merged Pull Requests in the shared repository.

---

### 12.5 Code Review Evidence

Review requests, review comments, and individual feature approval records demonstrate the use of GitHub review functionality.

- [F05 Pull Request #8](https://github.com/anantabhowmik038/campusconnect/pull/8)
- [Integration Pull Request #18](https://github.com/anantabhowmik038/campusconnect/pull/18)

<p align="center">
  <img src="https://github.com/user-attachments/assets/7b97b67c-2a6b-4fac-b4d9-50737443e003" width="800" alt="GitHub Code Review Evidence">
</p>

**Figure 5:** GitHub peer review evidence for the F05 feature.

---

### 12.6 Contributor Evidence

Repository contributor history provides supporting evidence of development participation.

[View Contributors](https://github.com/anantabhowmik038/campusconnect/graphs/contributors)

<p align="center">
  <img src="https://github.com/user-attachments/assets/fbadc37f-c996-4312-bf44-3d9ac868b08e" width="800" alt="GitHub Team Contributors">
</p>

**Figure 6:** GitHub contributor history demonstrating team participation.

---
### 12.7 Latest documentation integration evidence

- [PR #23 — Dashboard correction](https://github.com/anantabhowmik038/campusconnect/pull/23)
- [PR #24 — JSDoc documentation](https://github.com/anantabhowmik038/campusconnect/pull/24)
- [Documentation commit c4147f0](https://github.com/anantabhowmik038/campusconnect/commit/c4147f0)
- [Post-merge main revision 825c3d4](https://github.com/anantabhowmik038/campusconnect/commit/825c3d4a8a5291ba6882e61953e6b7709e2a8502)

See Section 06 — Source Code Documentation for the existing JSDoc terminal and generated documentation evidence. The nine preceding screenshots are historical GitHub evidence and are not presented as screenshots of PR #24.

---

## 13. Final Version Control Status

| Item | Final Status |
|---|---|
| GitHub repository | Established |
| Feature-specific branches | Used |
| Integration branches | Used |
| Commit history | Maintained |
| Pull Request workflow | Used |
| Code review functionality | Used |
| Merge conflicts | Resolved for integrated features |
| Main branch protection | Enforced |
| Targeted integrated features | 8 |
| Final automated backend testing | 73 Passed |
| Failed tests | 0 |
| Skipped tests | 0 |
| PostgreSQL integration | Passed |
| Frontend production build | Passed |
| Documentation PR #24 | Merged |
| JSDoc generation | Passed before merge |
| Latest reported main revision | `825c3d4` |
| Local and remote main | Reported synchronized; clean working tree |

### Current Release Scope

**Implemented and Integrated:**

- F01 — Authentication and RBAC
- F02 — Club Directory and Administration
- F04 — Event Proposal and Approval
- F05 — Event Discovery and Filtering
- F07 — QR Attendance and Check-in
- F08 — Venue Booking and Conflict Detection
- F10 — Announcements and Notifications
- F11 — Feedback and Ratings

**Outside the Current Integrated Release:**

- F03 — Club Membership Management
- F06 — Registration and Waitlist
- F09 — Volunteer Recruitment and Shifts
- F12 — Club and Event Analytics

---

## 14. Limitations

- Independent peer approval was not obtained for all integration Pull Requests.
- Some original feature Pull Requests may remain open because their changes were integrated through separate integration branches.
- Automated test success does not establish complete interactive browser testing.
- Four originally planned features remain outside the current integrated release.
- Conventional commit prefixes were not applied consistently to every commit.

---

## 15. Conclusion

Git and GitHub were used throughout CampusConnect development to support source code management, parallel feature development, traceability, code review, merge conflict resolution, and incremental system integration.

The team successfully integrated eight targeted features into the shared application. Final recorded automated verification on the documentation branch before PR #24 merge recorded 73 passing tests with zero failures and zero skipped tests. The latest reported synchronized main revision is `825c3d4`.

The repository's branches, commit history, Pull Requests, integration records, and main branch protection provide practical evidence of version control usage during the software development process.