# 05 — Coding Standards and Guidelines

**Project:** CampusConnect — Campus Event & Club Management System  
**Course:** CSE451 — Software Engineering  
**Documentation Owner:** Tasnim Binte Rabbani  
**Verified Branch:** `main`  
**Verified Revision:** `825c3d4`  
**Audit Date:** November 28, 2026  
**Status:** Coding Standards Audit Completed  

---

## 1. Introduction

Coding standards provide consistent guidelines for writing, formatting, organizing, documenting, and reviewing source code.

CampusConnect is developed by four team members using React, Vite, Node.js, Express, and PostgreSQL.

The coding standards evaluation covers eight integrated features and shared application infrastructure.

### 1.1 Objectives

- Improve source code readability and maintainability.
- Maintain consistent naming and formatting conventions.
- Reduce avoidable programming errors.
- Encourage modular software architecture.
- Support secure authentication and authorization.
- Improve collaboration and code review effectiveness.
- Maintain structured source code documentation.

### 1.2 Evaluation Scope

| Feature ID | Integrated Feature |
|---|---|
| F01 | Authentication and RBAC |
| F02 | Club Directory and Administration |
| F04 | Event Proposal and Approval |
| F05 | Event Discovery and Filtering |
| F07 | QR Attendance and Check-in |
| F08 | Venue Booking and Conflict Detection |
| F10 | Announcements and Notifications |
| F11 | Feedback and Ratings |

F03, F06, F09, and F12 remain outside the current integrated release.

---

## 2. Development Environment and Quality Tools

### 2.1 Verified Development Environment

| Component | Verified Value |
|---|---|
| Node.js | v24.18.0 |
| npm | 11.16.0 |
| JSDoc | 4.0.5 |
| Vite | 8.3.8 |
| Version Control | Git |
| Repository Hosting | GitHub |
| Verified Branch | `main` |
| Verified Revision | `825c3d4` |

### 2.2 Quality Tool Usage

| Tool | Availability | Execution Status |
|---|---|---|
| ESLint | Not installed in the workspace | Not verified |
| Prettier | Configuration exists; package not installed | Not verified |
| JSDoc | Version 4.0.5 installed | Successfully executed |
| Node.js Syntax Checker | Available | Successfully executed |
| Node.js Test Runner | Configured | Previously executed |
| Vite Production Build | Available | Previously passed |
| Git Diff Validation | Available | Successfully executed |
| Git Conflict Marker Scan | Available | Successfully executed |
| GitHub Pull Requests | Available | Used during integration |

The project contains a root `.prettierrc.json` configuration defining single quotes, semicolons, trailing commas, and a print width of 100 columns.

However, automated formatting using Prettier was not verified. ESLint execution was also not verified.

### 2.3 Development Environment Evidence


<img width="729" height="347" alt="F1" src="https://github.com/user-attachments/assets/c89df276-c300-4e79-8bc8-b87d607c1248" />


**Figure 1:** Development environment verification showing the main branch, current revision, Node.js version, npm version, and installed JSDoc dependency.

---

## 3. Naming and Formatting Conventions

### 3.1 Naming Conventions

| Element | Recommended Convention | Actual Example |
|---|---|---|
| Variables | camelCase | `isAuthenticated` |
| Functions | camelCase | `validatePublicEventQuery()` |
| React Components | PascalCase | `VenueBooking` |
| Named Fixed Constants | UPPER_SNAKE_CASE | `SALT_ROUNDS` |
| Backend Module Files | camelCase | `attendanceService.js` |
| Database Tables | snake_case | `club_memberships` |
| Database Columns | snake_case | `officer_user_id`, `joined_at` |

Naming conventions were observed in representative source files. Some exceptions remain, particularly when destructuring API payloads and declaring fixed constants.

### 3.2 Formatting Conventions

The project encourages:

- Two-space indentation.
- Single quotation marks.
- Consistent semicolon usage.
- Readable multiline statements.
- Meaningful spacing between logical operations.
- Consistent trailing comma usage.

Formatting is partially standardized. Some inconsistencies remain, and automated formatter execution was not verified.

---

## 4. Coding Rules and Actual Implementation Examples

The following examples are representative excerpts from the verified CampusConnect revision.

An Applied rating indicates that the inspected examples follow the rule. A Partially Applied rating indicates an observed exception, inconsistency, or coverage limitation.

### 4.1 CS-01 — Meaningful Variable Names

**Rule:** Variable names should clearly describe their purpose.

**Actual Example:**

```javascript
const isAuthenticated = Boolean(req.user);
```

**Source:** `backend/src/controllers/clubController.js:42`

**Explanation:** The variable name clearly indicates whether the request belongs to an authenticated user.

**Status:** Applied.

---

### 4.2 CS-02 — Descriptive Function Names

**Rule:** Function names should communicate the operation being performed.

**Actual Example:**

```javascript
export function validatePublicEventQuery(query) {
```

**Source:** `backend/src/validation/publicEventValidation.js:34`

**Explanation:** The function name identifies its responsibility for validating public event queries.

**Status:** Applied.

---

### 4.3 CS-03 — camelCase Naming

**Rule:** JavaScript variables and functions should generally follow camelCase naming.

**Actual Example:**

```javascript
async function markRead(notificationId) {
```

**Source:** `frontend/src/features/communication/F10Workspace.jsx:50`

**Limitation:** Some backend route handlers directly destructure snake_case API properties as local variables.

**Status:** Partially Applied.

---

### 4.4 CS-04 — PascalCase React Components

**Rule:** React component names should use PascalCase.

**Actual Example:**

```jsx
export default function VenueBooking({ session, apiBase }) {
```

**Source:** `frontend/src/features/VenueBooking.jsx:10`

**Explanation:** PascalCase naming distinguishes React components from ordinary JavaScript functions.

**Status:** Applied.

---

### 4.5 CS-05 — Named Fixed Constants

**Rule:** Named fixed constants should generally use UPPER_SNAKE_CASE.

**Actual Example:**

```javascript
const SALT_ROUNDS = 10;
```

**Source:** `backend/src/services/authService.js:4`

**Limitation:** Some fixed values use camelCase names, including:

```javascript
const maxQueryBytes = 4096;
```

**Source:** `backend/src/validation/publicEventValidation.js:3`

**Status:** Partially Applied.

---

### 4.6 CS-06 — Database Naming Conventions

**Rule:** PostgreSQL table and column identifiers should use lowercase snake_case for multiword names.

**Actual Example:**

```sql
CREATE TABLE club_memberships (
```

**Source:** `database/migrations/001_initial_schema.sql:30`

Other inspected database identifiers include:

- `club_id`
- `user_id`
- `officer_user_id`
- `joined_at`

The presence of a database table does not establish that its corresponding feature is implemented.

**Status:** Applied.

---

### 4.7 CS-07 — Consistent Formatting

**Rule:** Source code should maintain readable indentation, punctuation, and formatting.

**Actual Example:**

```javascript
app.use(express.json({ limit: '1mb' }));
```

**Source:** `backend/src/app.js:47`

**Limitation:** Trailing comma usage varies between some source files. Automated formatting execution was not verified.

**Status:** Partially Applied.

---

### 4.8 CS-08 — Strict Equality Operators

**Rule:** Strict equality operators should generally be used to avoid unintended type coercion.

**Actual Example:**

```javascript
[user.id, user.role === 'campus_admin'],
```

**Source:** `backend/src/services/attendanceService.js:66`

**Observed Exceptions:**

```javascript
value == null
```

```javascript
input.referenceUrl == null
```

**Sources:**

- `backend/src/services/feedbackService.js:27`
- `backend/src/services/communicationService.js:176`

These comparisons match both null and undefined. They are documented as exceptions rather than confirmed programming defects.

**Status:** Partially Applied.

---

### 4.9 CS-09 — Separation of Concerns

**Rule:** Routing, request handling, validation, business logic, and persistence should have clearly defined responsibilities.

**Actual Example:**

```javascript
router.patch('/:eventId/review', admin, parseBody, controller.review);
```

**Source:** `backend/src/routes/eventRoutes.js:26`

**Explanation:** The event review route delegates authorization, request parsing, and controller responsibilities to separate components.

The depth of architectural separation varies across feature modules.

**Status:** Applied.

---

### 4.10 CS-10 — Input Validation and Error Handling

**Rule:** Invalid inputs should be rejected with appropriate and understandable error messages.

**Actual Example:**

```javascript
if (end <= start) throw new ApiError(400, 'end_time must be after start_time.');
```

**Source:** `backend/src/services/venueService.js:131`

**Explanation:** The validation prevents an invalid venue booking time range.

**Limitation:** Error response structures are not completely standardized across all backend modules.

**Status:** Partially Applied.

---

### 4.11 CS-11 — Authentication and Authorization

**Rule:** Protected operations must enforce authentication, role restrictions, and ownership requirements on the server.

**Actual Example:**

```javascript
router.patch('/venue-bookings/:bookingId/review', verifyToken, requireRole('campus_admin'), updateBookingStatus);
```

**Source:** `backend/src/routes/venueRoutes.js:17`

**Explanation:** The route requires authentication and the campus administrator role before executing a venue booking review.

**Limitation:** Shared authentication and F04-specific authentication middleware retain different implementation paths.

**Status:** Partially Applied.

---

### 4.12 CS-12 — Environment Variables and Secret Management

**Rule:** Sensitive configuration values should be obtained from environment variables rather than hardcoded into source files.

**Actual Example:**

```javascript
const jwtSecret = process.env.JWT_SECRET;
```

**Source:** `backend/src/server.js:13`

The application checks for missing or blank JWT configuration during startup.

**Limitation:** A credential-bearing file was tracked historically. Its removal from the current source tree was verified, but credential rotation and complete Git history cleanup were not verified.

**Status:** Partially Applied.

---

### 4.13 CS-13 — Parameterized SQL Queries

**Rule:** User-controlled SQL values should be passed through query parameters.

**Actual Example:**

```sql
WHERE r.user_id = $1 AND r.status = 'registered' AND a.id IS NULL
```

**Source:** `backend/src/services/attendanceService.js:52`

**Explanation:** The query uses a PostgreSQL parameter placeholder rather than directly embedding the user identifier into the SQL statement.

The rating applies to representative inspected queries.

**Status:** Applied.

---

### 4.14 CS-14 — Structured Source Code Documentation

**Rule:** Important functions should include structured JSDoc comments describing parameters, return values, and relevant exceptions.

**Actual Example:**

```javascript
* @param {string} registrationId - Registration UUID.
```

**Source:** `backend/src/services/attendanceService.js:76`

JSDoc 4.0.5 documents 23 representative functions and one reusable typedef across all eight integrated features and shared infrastructure.

**Limitation:** Not every backend function has a JSDoc comment.

**Evidence:** [JSDoc Documentation PR #24](https://github.com/anantabhowmik038/campusconnect/pull/24)

**Status:** Partially Applied.

---

### 4.15 CS-15 — Git Commit and Pull Request Conventions

**Rule:** Commits should use descriptive messages, and integrations should remain traceable through pull requests.

**Actual Commit:**

```text
c4147f0 docs: configure JSDoc and document all eight integrated features
```

**Actual Merge Commit:**

```text
825c3d4 Merge pull request #24 from anantabhowmik038/docs/jsdoc-documentation
```

**Limitation:** Some historical commit messages are generic, and independent peer approval was not established for every integration pull request.

**Status:** Partially Applied.

---
## 5. Coding Standards Evaluation Summary

| ID | Coding Standard | Evaluation Result |
|---|---|---|
| CS-01 | Meaningful variable names | Applied |
| CS-02 | Descriptive function names | Applied |
| CS-03 | camelCase naming | Partially Applied |
| CS-04 | PascalCase React components | Applied |
| CS-05 | UPPER_SNAKE_CASE constants | Partially Applied |
| CS-06 | snake_case database naming | Applied |
| CS-07 | Consistent formatting | Partially Applied |
| CS-08 | Strict equality operators | Partially Applied |
| CS-09 | Separation of concerns | Applied |
| CS-10 | Input validation and error handling | Partially Applied |
| CS-11 | Authentication and authorization | Partially Applied |
| CS-12 | Environment variables and secret management | Partially Applied |
| CS-13 | Parameterized SQL queries | Applied |
| CS-14 | JSDoc documentation | Partially Applied |
| CS-15 | Git commits and pull requests | Partially Applied |

### 5.1 Evaluation Distribution

| Result | Number of Standards |
|---|---:|
| Applied | 6 |
| Partially Applied | 9 |
| **Total Evaluated** | **15** |

The evaluation is based on representative source inspection and available development evidence. It does not establish complete automated coding-standard compliance across the entire codebase.

---

## 6. Code Quality Workflow

The development and verification workflow includes:

1. Create a dedicated feature or documentation branch.
2. Implement modular code following the recommended conventions.
3. Validate inputs and authorization requirements.
4. Inspect changes for credentials and sensitive information.
5. Perform applicable syntax checks.
6. Run relevant unit and integration tests.
7. Review changes using Git diff.
8. Create a GitHub pull request.
9. Address identified review findings where applicable.
10. Integrate verified changes into the main branch.
11. Update source code documentation.

GitHub pull requests and code review activities were used during development.

Independent peer approval was not established for every integration pull request.

Automated ESLint and Prettier execution was not verified.

---

## 7. Applied Standards and Historical Corrections

### 7.1 Authentication Middleware Consistency

Feature integrations introduced bearer authentication and server-side authorization checks.

F10, F11, F07, and F08 use shared authentication middleware. F04 retains a dedicated event authentication middleware that also uses the authentication service.

**Evidence:** [Integration PR #18](https://github.com/anantabhowmik038/campusconnect/pull/18)

**Status:** Improved; complete middleware standardization remains a recommendation.

### 7.2 Removal of Client-Supplied Actor Identity

Earlier F10 and F11 implementations relied on client-supplied identity headers.

The implementations were corrected to obtain the authenticated actor from verified request-user information.

**Supporting Commits:**

- [F10 Correction — 0853ff8](https://github.com/anantabhowmik038/campusconnect/commit/0853ff8)
- [F11 Correction — 068c06e](https://github.com/anantabhowmik038/campusconnect/commit/068c06e)

**Status:** Corrected for the identified implementations.

### 7.3 JWT Configuration Improvements

Authentication-related changes introduced startup environment validation and security tests.

The current implementation rejects missing or blank JWT secrets and uses environment-backed token configuration.

**Evidence:** [Authentication Security Commit — fba0330](https://github.com/anantabhowmik038/campusconnect/commit/fba0330)

**Status:** Improved.

### 7.4 Removal of Credential-Bearing Files

A historically tracked credential-bearing environment file was removed from the current repository tree.

The removal was verified without displaying credential values.

**Evidence:** [File Removal Commit — 0853ff8](https://github.com/anantabhowmik038/campusconnect/commit/0853ff8)

**Status:** Removed from the current source tree.

**Remaining Concern:** Credential rotation and complete Git history cleanup were not verified.

### 7.5 Conflict Marker Removal

Previously identified merge conflict markers were removed from the F11 implementation.

The final audit scanned tracked JavaScript, JSX, JSON, and SQL files at the verified revision.

No matching conflict markers were found.

**Evidence:** [Conflict Correction Commit — 068c06e](https://github.com/anantabhowmik038/campusconnect/commit/068c06e)

**Status:** Corrected for the inspected revision.

### 7.6 Browser Token Handling Improvements

F10 and F11 were updated to support bearer-authenticated requests.

However, some frontend modules construct authentication headers separately rather than consistently using a shared authenticated request helper.

**Status:** Improved; complete standardization remains pending.

### 7.7 JSDoc Documentation Improvements

JSDoc 4.0.5 was installed and configured through Pull Request #24.

The documentation update includes:

- 23 documented functions.
- One reusable typedef.
- 13 documented backend JavaScript files.
- Representative coverage of eight integrated features.
- Automatically generated HTML documentation.

**Evidence:** [JSDoc Documentation PR #24](https://github.com/anantabhowmik038/campusconnect/pull/24)

**Status:** Completed for the selected documentation scope.

---

## 8. Final Code Quality Verification

### 8.1 Git Diff Validation

The following commands were executed to inspect whitespace and patch-format issues:

```bash
git diff --check
git diff --cached --check
git diff --check "825c3d4^1" 825c3d4
```

| Verification | Exit Code | Result |
|---|---:|---|
| Working tree diff check | 0 | Passed |
| Staged diff check | 0 | Passed |
| PR #24 integration diff check | 0 | Passed |

### 8.2 Node.js Syntax Verification

Node.js syntax checking was executed across 50 tracked backend JavaScript files, including test files.

| Verification Item | Result |
|---|---:|
| JavaScript files checked | 50 |
| Syntax failures | 0 |
| Verification result | Passed |

The syntax checks validate JavaScript parsing. They do not independently establish functional correctness.


<img width="1064" height="469" alt="F2" src="https://github.com/user-attachments/assets/946bba4c-ba83-434c-be83-23ad1ffa9a71" />


**Figure 2:** Successful Git diff validation and Node.js syntax verification of 50 backend JavaScript files with zero syntax failures.

---

### 8.3 JSDoc Generation Verification

The documentation was regenerated using:

```bash
npm run docs:generate
```

The configured script executes:

```bash
jsdoc --configure jsdoc.json --pedantic
```

| Verification Item | Result |
|---|---|
| JSDoc version | 4.0.5 |
| Generation exit code | 0 |
| HTML generation | Successful |
| Generation errors | None reported |
| Generated entry point | `docs/generated/jsdoc/index.html` |

### 8.4 Conflict Marker Verification

The following Git command scanned tracked source files for unresolved conflict markers:

```bash
git grep -n -I -E "^(<<<<<<< |={7}$|>>>>>>> )" HEAD -- "*.js" "*.jsx" "*.json" "*.sql"
```

**Exit Code:** 1.

For this command, exit code 1 indicates that no matching conflict markers were found.

### 8.5 Final Repository Status

The final repository status was verified using:

```bash
git status --short --branch
```

The reported result was:

```text
## main...origin/main
```

No working-tree file changes were listed.


<img width="1059" height="401" alt="F3" src="https://github.com/user-attachments/assets/8f2136bd-9ac0-40b5-bc9e-0f26127525b5" />

**Figure 3:** Successful JSDoc generation, conflict marker verification, and clean main branch status.

---

### 8.6 Previous Regression Testing Evidence

The previous integrated documentation-branch verification recorded:

| Verification Activity | Previous Result |
|---|---|
| Backend tests passed | 73 |
| Failed tests | 0 |
| Skipped tests | 0 |
| PostgreSQL integration tests | Passed |
| Frontend production build | Passed |

These results were recorded during the earlier integration and JSDoc verification activities.

The regression tests and frontend production build were not rerun during the November 28 coding standards audit.

Detailed testing evidence is documented in Section 11 — Unit Testing.

---

## 9. Remaining Coding Standard Improvements

| Identified Limitation | Recommended Improvement |
|---|---|
| ESLint not installed | Configure automated JavaScript linting |
| Prettier execution not verified | Install and consistently execute the formatter |
| Inconsistent naming exceptions | Standardize internal JavaScript naming where appropriate |
| Inconsistent trailing comma usage | Apply shared formatting rules |
| Different API error response structures | Introduce a consistent error response convention |
| Separate authentication implementations | Review opportunities for shared authentication logic |
| Separate browser token handling paths | Standardize authenticated API requests |
| Partial JSDoc coverage | Document additional important functions |
| Generic historical commit messages | Encourage descriptive commit conventions |
| Incomplete independent PR approval evidence | Strengthen peer review practices |
| Historical credential exposure | Verify credential rotation and address repository history |
| Unrestricted CORS identified during review | Restrict allowed origins before production deployment |

These recommendations are documented as future quality improvements rather than completed corrective actions.

---

## 10. Conclusion

CampusConnect was evaluated against 15 coding standards covering naming, formatting, modular architecture, input validation, authorization, database queries, source documentation, and version control.

Six standards were applied in the inspected examples, while nine were partially applied.

The final coding standards audit verified:

- 50 backend JavaScript files with zero syntax failures.
- Successful Git diff validation.
- Successful JSDoc HTML generation.
- No matching unresolved conflict markers.
- A clean main branch at revision `825c3d4`.

The evaluation provides practical evidence of the project's coding practices while identifying opportunities for stronger formatting consistency, security verification, documentation coverage, and automated quality checks.

---

## 11. References and Supporting Evidence

- [CampusConnect GitHub Repository](https://github.com/anantabhowmik038/campusconnect)
- [Verified Source Revision](https://github.com/anantabhowmik038/campusconnect/tree/825c3d4)
- [JSDoc Documentation PR #24](https://github.com/anantabhowmik038/campusconnect/pull/24)
- [Project Package Configuration](https://github.com/anantabhowmik038/campusconnect/blob/825c3d4/package.json)
- [JSDoc Configuration](https://github.com/anantabhowmik038/campusconnect/blob/825c3d4/jsdoc.json)
- [Official JSDoc Documentation](https://jsdoc.app/)
- [Node.js Command-Line Documentation](https://nodejs.org/api/cli.html)
- [Prettier Documentation](https://prettier.io/docs/)
- [ESLint Documentation](https://eslint.org/docs/latest/)