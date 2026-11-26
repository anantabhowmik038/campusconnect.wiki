# Code Review Tools and Findings

**Project:** CampusConnect — Campus Event & Club Management System  
**Documentation Owner:** Omar Khaium  
**Contributors:** All Team Members  
**Reviewed Branch:** `main`  
**Reviewed Commit:** `9cd86764fc10dbf9c510a6a9231fc1ad5d845e2b`  
**Verification Date:** November 26, 2026  
**Status:** Code Review and Regression Verification Completed; Remaining Issues Documented  

---

## 1. Introduction

Code review is an essential software engineering practice used to identify software defects, security vulnerabilities, maintainability problems, integration conflicts, and violations of coding standards.

CampusConnect uses GitHub Pull Request reviews, Git source comparison, Codex-assisted code inspection, syntax checking, and automated regression testing to improve software quality.

The review process examined original feature branches, integration commits, review comments, and the current main branch.

---

## 2. Code Review Tools Used

### 2.1 GitHub Pull Request Review

GitHub Pull Requests were used to inspect source code changes, request peer reviews, record inline comments, discuss implementation issues, and track corrective actions.

GitHub review records include approvals, change requests, and inline comments identifying actual implementation problems.

**Examples:**

- [F04 Pull Request #7](https://github.com/anantabhowmik038/campusconnect/pull/7)
- [F10 Pull Request #9](https://github.com/anantabhowmik038/campusconnect/pull/9)
- [F11 Pull Request #10](https://github.com/anantabhowmik038/campusconnect/pull/10)
- [Integration Pull Request #18](https://github.com/anantabhowmik038/campusconnect/pull/18)

### 2.2 OpenAI Codex

Codex was used for assisted source code inspection, historical code comparison, merge conflict analysis, regression investigation, and verification of corrective actions.

Its findings were checked against Git history, source code, and automated test results where applicable.

### 2.3 Git Diff and Source Inspection

Git commands were used to examine source code changes between commits, compare original feature implementations, identify conflicting changes, and verify corrections.

Representative commands:

```bash
git diff
git diff --cached --check
git log --oneline
git show
git grep
```

### 2.4 Node.js Syntax Checking

Node.js syntax checking was used to identify JavaScript parsing errors, including unresolved merge conflict markers.

```bash
node --check backend/src/app.js
```

### 2.5 Automated Regression Testing

The Node.js built-in test runner and PostgreSQL integration tests were used to verify that corrective actions preserved existing system functionality.

### 2.6 Frontend Production Build

The Vite production build was used to verify frontend compilation and integration compatibility.

```bash
npm.cmd run build --workspace=frontend
```

### 2.7 Tool Usage Summary

| Tool | Purpose | Usage Status |
|---|---|---|
| GitHub Pull Request Review | Peer review and inline findings | Used |
| OpenAI Codex | Assisted source inspection and debugging | Used |
| Git | Historical comparison and conflict analysis | Used |
| Node.js Syntax Checker | JavaScript syntax verification | Used |
| Node.js Test Runner | Automated regression verification | Used |
| PostgreSQL | Database integration verification | Used |
| Vite | Frontend production build verification | Used |
| ESLint | JavaScript linting | Usage not verified |
| SonarQube for IDE | Static code analysis | Usage not verified |

ESLint and SonarQube for IDE were initially considered. However, their actual configuration or historical usage could not be established. Therefore, no findings are attributed to these tools.

---

## 3. Code Review Workflow

The following activities were performed during feature development and integration:

1. Develop functionality on a separate feature branch.
2. Commit and push implementation changes.
3. Create a GitHub Pull Request.
4. Inspect source code and request peer review where applicable.
5. Identify defects, security issues, and integration problems.
6. Apply or document corrective actions.
7. Execute relevant regression tests.
8. Verify frontend production builds.
9. Merge verified integration changes.
10. Document unresolved findings and limitations.

Independent peer approval was not obtained for every integration Pull Request. Automated verification does not replace independent peer review.

---

## 4. Summary of Actual Code Review Findings

| ID | Finding | Category | Severity | Status |
|---|---|---|---|---|
| CR-01 | Unrestricted CORS policy | Security | Medium | Open |
| CR-02 | Competing authentication middleware implementations | Maintainability | Medium | Resolved |
| CR-03 | Duplicate JWT configuration entry | Configuration | Low | Resolved |
| CR-04 | Client-supplied user identity | Security | High | Fixed |
| CR-05 | Committed merge conflict markers | Build integrity | High | Fixed |
| CR-06 | Credential-bearing environment file | Secret management | High | Partially resolved |
| CR-07 | Inconsistent browser token key | Frontend integration | Medium | Fixed |
| CR-08 | Missing announcement creation interface | Functional completeness | Medium | Open |

The findings below were identified through actual source inspection, Git history, GitHub review records, and verification activities.

---

## 5. Detailed Code Review Findings

### 5.1 CR-01 — Unrestricted CORS Policy

**Severity:** Medium  
**Category:** Deployment Security  
**Tool:** GitHub Pull Request Review, Git, and HTTP Header Inspection  
**Source File:** `backend/src/app.js`  
**Source Line:** 18 at commit `0eca245`; 22 at the reviewed revision  
**Status:** Open  

#### Identified Issue

The backend uses the default unrestricted CORS configuration:

```javascript
app.use(cors());
```

A local HTTP verification returned the following response header:

```text
Access-Control-Allow-Origin: *
```

This confirms that the application permits requests from arbitrary browser origins under its current CORS policy.

Protected API routes still require JWT authentication. However, the unrestricted origin policy is not appropriate for a restricted production deployment.

#### Recommended Corrective Action

Configure an environment-based allowlist of trusted frontend origins.

#### Verification Result

The unrestricted policy remains present in the reviewed source. The recommendation has been documented as a production-hardening requirement.

#### Supporting Evidence

- [GitHub Inline Review — PR #18](https://github.com/anantabhowmik038/campusconnect/pull/18#discussion_r4701802636)

---

### 5.2 CR-02 — Competing Authentication Middleware Implementations

**Severity:** Medium  
**Category:** Maintainability and Integration  
**Tool:** Git Branch Comparison, Codex Source Inspection, and Regression Testing  
**Source File:** `backend/src/middleware/authMiddleware.js`  
**Status:** Resolved  

#### Identified Issue

The F10 and F11 feature branches contained independently implemented authentication middleware.

Although both implementations verified JWT signatures, they duplicated authentication responsibilities and supplied different request-user structures.

This created integration conflicts and increased the risk of inconsistent authorization behavior.

#### Corrective Action

The shared F01 authentication middleware was retained during integration.

The integrated middleware:

- Verifies authentication tokens through the shared authentication service.
- Retrieves the authenticated user through the shared user model.
- Rejects inactive users.
- Uses database-backed roles.
- Provides a consistent `req.user` contract.

#### Verification Result

Authentication regression tests passed.

The F11 PostgreSQL integration test also rejected an administrator-only action attempted by a student whose signed token claimed an administrator role.

#### Supporting Evidence

- [F10 Integration Commit](https://github.com/anantabhowmik038/campusconnect/commit/f4c89a7)
- [F11 Integration Commit](https://github.com/anantabhowmik038/campusconnect/commit/bb7a737)
- [Integration PR #19](https://github.com/anantabhowmik038/campusconnect/pull/19)
- [Integration PR #20](https://github.com/anantabhowmik038/campusconnect/pull/20)

---

### 5.3 CR-03 — Duplicate JWT Configuration Entry

**Severity:** Low  
**Category:** Configuration Hygiene  
**Tool:** Git Three-Way Merge Analysis and Source Inspection  
**Source File:** `backend/.env.example`  
**Status:** Resolved  

#### Identified Issue

During F11 integration, the automatic merge produced duplicate `JWT_SECRET` placeholder declarations.

Illustrative representation of the reconstructed merge:

```env
JWT_SECRET=replace-with-a-long-random-secret
NODE_ENV=development
JWT_SECRET=replace-with-a-long-random-secret
```

Duplicate configuration declarations can cause ambiguity and make environment configuration harder to maintain.

Both historical declarations contained placeholders rather than actual secrets.

#### Corrective Action

The duplicate entry was removed, leaving a single JWT configuration declaration.

```env
JWT_SECRET=replace-with-a-long-random-secret
```

#### Verification Result

Git inspection confirmed that the integrated configuration template contains a single declaration.

#### Supporting Evidence

- [F11 Integration Commit](https://github.com/anantabhowmik038/campusconnect/commit/bb7a737)
- [F11 Integration PR #20](https://github.com/anantabhowmik038/campusconnect/pull/20)

---

### 5.4 CR-04 — Client-Supplied User Identity

**Severity:** High  
**Category:** Authentication and Authorization  
**Tool:** GitHub Inline Review, Git, Codex Source Inspection, and Regression Testing  
**Status:** Fixed  

#### Affected Files

- `backend/src/services/communicationService.js`
- `backend/src/services/feedbackService.js`

#### Identified Issue

Early F10 and F11 implementations obtained the requesting user identity from a client-controlled HTTP header.

```javascript
request.get('x-user-id')
```

Validating the header as a UUID did not authenticate the caller or establish that the caller owned the requested resource.

This created a potential impersonation and unauthorized-access risk.

#### Corrective Action

The feature implementations were updated to use authenticated requests and were subsequently integrated with the shared F01 JWT middleware.

The trusted identity is now obtained from the authenticated request context.

```javascript
request.user
```

Authorization decisions use the verified identity and database-backed roles.

#### Verification Result

The integrated regression tests passed for:

- Protected API requests.
- Notification ownership restrictions.
- Feedback deletion permissions.
- Unauthorized role rejection.

Historical exploit reproduction was outside the review scope.

#### Supporting Evidence

- [F10 Authentication Review](https://github.com/anantabhowmik038/campusconnect/pull/9#discussion_r4639083860)
- [F11 Authentication Review](https://github.com/anantabhowmik038/campusconnect/pull/10#discussion_r4639125578)
- [Authentication Correction Commit](https://github.com/anantabhowmik038/campusconnect/commit/0853ff8)

---

### 5.5 CR-05 — Committed Merge Conflict Markers

**Severity:** High  
**Category:** Build Integrity  
**Tool:** GitHub Inline Review, Git, and Node.js Syntax Checking  
**Status:** Fixed  

#### Affected Files

- `backend/src/app.js`
- `frontend/src/App.jsx`

#### Identified Issue

A historical F11 commit contained unresolved Git conflict markers inside JavaScript and JSX source files.

```text
<<<<<<<
=======
>>>>>>>
```

The historical backend file failed Node.js syntax checking with:

```text
Unexpected token '<<'
```

Such markers prevent JavaScript parsing and can make the application unable to start or build.

#### Corrective Action

The conflicting source sections were reconciled, and the conflict markers were removed.

During final integration, the existing application entry point was preserved and the F11 feedback router was mounted alongside the existing API routes.

#### Verification Result

- Revised backend source passed syntax checking.
- Integrated backend tests passed.
- Frontend production build passed.

#### Supporting Evidence

- [GitHub Inline Review — PR #10](https://github.com/anantabhowmik038/campusconnect/pull/10#discussion_r4639115715)
- [Corrected Commit](https://github.com/anantabhowmik038/campusconnect/commit/068c06e)
- [F11 Integration PR #20](https://github.com/anantabhowmik038/campusconnect/pull/20)

---

### 5.6 CR-06 — Credential-Bearing Environment File

**Severity:** High  
**Category:** Secret Management  
**Tool:** GitHub Inline Review and Redacted Git History Inspection  
**Source File:** `backend/backend.env.txt`  
**Status:** Removed from Current Source; Historical Exposure Requires Follow-Up  

#### Identified Issue

A historical F10 commit included an environment file containing a database connection string with credential-shaped values.

The credentials are intentionally excluded from this report.

Committing environment credentials can expose sensitive configuration through repository history.

#### Corrective Action

The credential-bearing file was removed in a later commit.

A subsequent empty version of the file was excluded during F10 integration.

The file is absent from the current main branch source tree.

#### Remaining Risk

The original historical commit remains reachable from the repository history.

Credential validity, credential rotation, and complete repository-history remediation could not be verified.

Any affected credentials should be treated as potentially exposed and rotated where applicable.

#### Verification Result

Git history and filename inspection confirmed removal from the current source tree.

Historical remediation remains pending verification.

#### Supporting Evidence

- [F10 Pull Request #9](https://github.com/anantabhowmik038/campusconnect/pull/9)
- [F10 Integration PR #19](https://github.com/anantabhowmik038/campusconnect/pull/19)

No actual credential values are reproduced in this report or its screenshots.

---

### 5.7 CR-07 — Inconsistent Browser Authentication Token Key

**Severity:** Medium  
**Category:** Frontend Integration  
**Tool:** GitHub Inline Review, Git, and Codex Source Comparison  
**Status:** Fixed  

#### Affected Files

- `frontend/src/features/communication/F10Workspace.jsx`
- `frontend/src/pages/LoginPage.jsx`

#### Identified Issue

The early F10 workspace used a browser token key different from the shared F01 login implementation.

Original F10 token key:

```javascript
localStorage.getItem('campusconnect_token')
```

Shared F01 token key:

```javascript
localStorage.getItem('token')
```

Consequently, a normal F01 login did not populate the key expected by the early F10 implementation.

The original workspace also exposed a manual token input.

#### Corrective Action

F10 was updated to use the shared authentication token key:

```javascript
localStorage.getItem('token')
```

The manual token input was removed.

#### Verification Result

- Frontend production build passed.
- Backend notification authentication tests passed.
- Source comparison confirmed consistent token usage.

Complete interactive login-to-notification workflow testing was outside the code review scope.

#### Supporting Evidence

- [Token Key Review](https://github.com/anantabhowmik038/campusconnect/pull/9#discussion_r4653806001)
- [Manual Token Input Review](https://github.com/anantabhowmik038/campusconnect/pull/9#discussion_r4653810420)
- [Corrected Commit](https://github.com/anantabhowmik038/campusconnect/commit/e91fea6)

---

### 5.8 CR-08 — Missing Announcement Creation Interface

**Severity:** Medium  
**Category:** Functional Completeness  
**Tool:** GitHub Inline Review, Codex Source Inspection, and Backend Integration Testing  
**Status:** Open  

#### Affected Files

- `frontend/src/features/communication/F10Workspace.jsx`
- `backend/src/routes/communicationRoutes.js`

#### Identified Issue

The backend provides an authenticated announcement creation endpoint:

```text
POST /api/announcements
```

However, the frontend workspace provides announcement listing, refresh functionality, and notification read-state actions without an announcement creation form.

Authorized club officers and campus administrators therefore cannot complete the announcement publication workflow through the existing browser workspace.

#### Recommended Corrective Action

Add a role-aware announcement creation form for authorized users.

The frontend should submit validated announcement data to the existing backend endpoint and refresh the announcement list after successful publication.

#### Verification Result

Backend announcement publication and notification delivery passed PostgreSQL integration testing.

The missing browser creation workflow remains an open UI limitation.

#### Supporting Evidence

- [GitHub Inline Review — PR #9](https://github.com/anantabhowmik038/campusconnect/pull/9#discussion_r4653817561)
- [F10 Integration PR #19](https://github.com/anantabhowmik038/campusconnect/pull/19)

---

## 6. Additional Preventive Controls Verified

The source review also verified the following preventive mechanisms.

These are documented separately because the original feature implementations already contained relevant safeguards. They are not presented as confirmed historical defects.

### 6.1 F04 — Stale Event Proposal Review Protection

The event proposal submission version prevents an administrator from applying a decision from an outdated review screen after rejection, editing, and resubmission.

Regression testing confirmed that an outdated submission version received HTTP 409 and the refreshed version succeeded.

**Evidence:** [F04 Integration PR #18](https://github.com/anantabhowmik038/campusconnect/pull/18)

### 6.2 F08 — Concurrent Venue Booking Protection

Database transaction locking serializes approval operations for the same venue.

Concurrent overlapping approval attempts produced one successful response and one HTTP 409 conflict.

Adjacent non-overlapping bookings were allowed.

**Evidence:** [F08 Integration PR #21](https://github.com/anantabhowmik038/campusconnect/pull/21)

### 6.3 F07 — Duplicate QR Attendance Protection

Database uniqueness constraints and transaction-level protections prevent duplicate attendance records.

Three simultaneous check-in attempts produced one successful response, two HTTP 409 conflicts, and exactly one attendance record.

**Evidence:** [F07 Integration PR #22](https://github.com/anantabhowmik038/campusconnect/pull/22)

---

## 7. Code Review Screenshot Evidence

The following subsections organize evidence from actual GitHub review threads, historical source comparisons, and verification commands.

### 7.1 CR-01 — CORS Review Evidence

[Open GitHub CORS Review](https://github.com/anantabhowmik038/campusconnect/pull/18#discussion_r4701802636)
<img width="800" alt="CORS Review Evidence" src="https://github.com/user-attachments/assets/1a5107cd-a0c9-4833-a3a8-7444a813b913" />
**Figure 1:** GitHub code review identifying unrestricted CORS configuration.
The review identifies the unrestricted CORS configuration and recommends a trusted-origin policy for production deployment.

### 7.2 CR-02 — Authentication Middleware Comparison

```bash
git grep -n -E "jwt.verify|SELECT id, role|authService.verifyToken|userModel.findById|dbUser.role" e91fea6 068c06e HEAD -- backend/src/middleware/authMiddleware.js
```

The output compares the original feature-specific authentication implementations with the integrated shared middleware.

### 7.3 CR-03 — JWT Configuration Verification

```bash
git grep -n "^JWT_SECRET=" HEAD -- backend/.env.example
```

The current configuration template contains a single JWT secret placeholder declaration.

### 7.4 CR-04 — Client-Supplied Identity Review

[Open F10 Authentication Review](https://github.com/anantabhowmik038/campusconnect/pull/9#discussion_r4639083860)

[Open F11 Authentication Review](https://github.com/anantabhowmik038/campusconnect/pull/10#discussion_r4639125578)

Historical and corrected source comparison:

```bash
git grep -n -i -E "x-user-id|request.user" 326acbe ba7984e HEAD -- backend/src/services/communicationService.js backend/src/services/feedbackService.js
```
<img width="800" alt="Client-Supplied Identity Review" src="https://github.com/user-attachments/assets/e9986c28-e915-4243-8711-fa66bc669c91" />

**Figure 4:** GitHub code review identifying insecure client-controlled user identity in the F11 feedback service.
### 7.5 CR-05 — Merge Conflict Marker Review

[Open F11 Merge Conflict Review](https://github.com/anantabhowmik038/campusconnect/pull/10#discussion_r4639115715)

The following commands compare syntax verification of the historical and corrected backend files:

```cmd
git show ba7984e:backend/src/app.js | node --input-type=module --check
```

```cmd
git show 068c06e:backend/src/app.js | node --input-type=module --check
```
<img width="800" alt="Merge Conflict Marker Review" src="https://github.com/user-attachments/assets/ff9acf63-2005-46af-b672-9cbb4d3fce3b" />
**Figure 5:** GitHub code review identifying unresolved merge conflict markers that caused JavaScript syntax errors.

### 7.6 CR-06 — Environment File History

```bash
git log --all --name-status --oneline -- backend/backend.env.txt
```

The output demonstrates the historical addition and removal of the environment file without exposing its contents.

### 7.7 CR-07 — Browser Token Key Review

[Open Token Key Review](https://github.com/anantabhowmik038/campusconnect/pull/9#discussion_r4653806001)

```bash
git grep -n -E "campusconnect_token|localStorage.*token" 0853ff8 HEAD -- frontend/src/features/communication/F10Workspace.jsx frontend/src/pages/LoginPage.jsx
```

The output demonstrates the original inconsistent key and the corrected shared key.

<img width="800" alt="Authentication Token Review" src="https://github.com/user-attachments/assets/48fee786-50f0-412a-b27e-9c39271789d6" />

**Figure 7:** GitHub code review identifying manual authentication token input and recommending shared authentication integration.
### 7.8 CR-08 — Announcement Creation Interface Review

[Open Announcement Creation Review](https://github.com/anantabhowmik038/campusconnect/pull/9#discussion_r4653817561)

The review documents the missing browser interface for announcement creation.

---
<img width="800" alt="Missing Announcement Creation Interface Review" src="https://github.com/user-attachments/assets/c6270940-49c8-4299-9f1c-039a5ffbab1a" />

**Figure 8:** GitHub code review identifying the missing announcement creation interface in F10 and recommending corrective actions.
## 8. Peer Review and Team Collaboration

GitHub review records demonstrate that peer review was used during individual feature development.

| Pull Request | Recorded Review Activity |
|---|---|
| PR #7 — F04 | Approval recorded |
| PR #8 — F05 | Peer approval recorded during feature development |
| PR #9 — F10 | Change requests followed by approval |
| PR #10 — F11 | Change requests followed by approval |
| PR #18 — Shared Integration | Inline CORS review comment |
| PR #15 and #16 | No submitted review established |
| PR #19–#22 | No submitted review established |

A Copilot review entry on PR #9 indicated that the review could not run because of quota limitations. It is not counted as a completed AI review.

Independent approval was not obtained for every integration Pull Request.

---

## 9. Regression Verification Results

After integration, the complete backend test suite and frontend production build were executed.

| Verification | Result |
|---|---|
| Reviewed Branch | main |
| Reviewed Commit | `9cd8676` |
| Automated Tests | 73 |
| Passed | 73 |
| Failed | 0 |
| Skipped | 0 |
| PostgreSQL Integration Suites | 5/5 Passed |
| Frontend Production Build | Passed |

These results support the verified behavior of the integrated features and implemented corrective actions.

They do not establish that all remaining security, usability, or functional issues have been resolved.

**Related Documentation:** Section 11 — Unit Testing and Test Coverage.

---

## 10. Remaining Issues and Recommendations

| Issue | Recommended Future Action |
|---|---|
| Unrestricted CORS configuration | Configure a production origin allowlist |
| Historical environment credential exposure | Verify credential rotation and repository-history remediation |
| Missing announcement creation interface | Implement a role-aware creation form |
| Incomplete independent peer review | Obtain independent review before future releases |
| Unverified static analysis configuration | Establish a consistent linting and static analysis workflow |

---

## 11. Conclusion

CampusConnect used GitHub Pull Request reviews, Git source comparison, Codex-assisted inspection, syntax checking, and automated regression testing to identify and investigate actual software quality issues.

Eight actual findings were documented across authentication, security, configuration management, maintainability, build integrity, and frontend functionality.

Five findings were resolved, one was partially resolved, and two remain open.

Additional preventive controls for event proposal review, venue booking concurrency, and QR attendance integrity were verified separately.

The final reviewed backend suite passed all 73 automated tests with zero failures and zero skipped tests, and the frontend production build completed successfully.

The review process improved software reliability while maintaining transparency about unresolved findings, incomplete peer approval, and remaining security recommendations.