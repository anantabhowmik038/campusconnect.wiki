<html>
<body>
<!--StartFragment--><html><head></head><body><h1><span>Unit Testing and Test Coverage</span></h1><p><strong><span>Project:</span></strong><span> CampusConnect — Campus Event &amp; Club Management System</span><br><strong><span>Responsible Member:</span></strong><span> Rayed Mahmud</span><br><strong><span>Status:</span></strong><span> Test Planning — Execution Pending</span></p><h2><span>1. Introduction</span></h2><p><span>Unit testing verifies that individual functions and business rules behave correctly under expected and unexpected conditions.</span></p><p><span>CampusConnect will use automated testing to improve confidence in feature implementation.</span></p><h2><span>2. Proposed Testing Framework</span></h2><p><strong><span>Vitest</span></strong><span> is proposed for the JavaScript technology stack.</span></p><p><span>The final testing framework will be confirmed after the team approves its technology stack.</span></p><h2><span>3. Testing Objectives</span></h2><ul><li><p><span>Verify individual functions and business rules.</span></p></li><li><p><span>Detect incorrect behavior before integration.</span></p></li><li><p><span>Test valid and invalid inputs.</span></p></li><li><p><span>Test boundary conditions.</span></p></li><li><p><span>Test exceptional situations.</span></p></li><li><p><span>Reduce regressions after code changes.</span></p></li></ul><h2><span>4. Test Categories</span></h2><h3><span>Normal Cases</span></h3><p><span>Verify expected behavior with valid input.</span></p><p><span>Example: A student successfully registers for an event with available seats.</span></p><h3><span>Boundary Conditions</span></h3><p><span>Verify behavior at important limits.</span></p><p><span>Example: Registration when exactly one seat remains.</span></p><h3><span>Invalid Inputs</span></h3><p><span>Verify appropriate handling of invalid or unauthorized data.</span></p><p><span>Example: Reject registration for an invalid event ID.</span></p><h3><span>Exceptional Situations</span></h3><p><span>Verify controlled behavior when operations fail.</span></p><p><span>Example: Handle a database operation failure without producing an inconsistent registration state.</span></p><h2><span>5. Planned Test Cases</span></h2>
Test ID | Feature | Test Scenario | Expected Result
-- | -- | -- | --
UT-01 | F01 | Valid authentication | Authorized session created
UT-02 | F01 | Unauthorized role access | Access denied
UT-03 | F04 | Valid event proposal | Proposal accepted for review
UT-04 | F04 | Unauthorized approval attempt | Action rejected
UT-05 | F06 | Registration within capacity | Registration confirmed
UT-06 | F06 | Registration at full capacity | Student added to waitlist
UT-07 | F06 | Confirmed registration cancelled | Eligible waitlisted student promoted
UT-08 | F07 | Duplicate QR check-in | Duplicate attendance rejected
UT-09 | F08 | Overlapping venue booking | Conflict detected
UT-10 | F11 | Invalid feedback submission | Validation error returned

<p><span>These are planned test scenarios, not executed test results.</span></p><h2><span>6. Test Coverage</span></h2><p><span>The team will measure code coverage where supported by the selected testing framework.</span></p><p><span>Coverage evidence should include:</span></p><ul><li><p><span>Executed test counts</span></p></li><li><p><span>Passing and failing test results</span></p></li><li><p><span>Statement coverage</span></p></li><li><p><span>Branch coverage</span></p></li><li><p><span>Function coverage</span></p></li><li><p><span>Line coverage</span></p></li></ul><p><span>Coverage percentages will be reported only after actual test execution.</span></p><h2><span>7. Testing Evidence</span></h2><p><span>Each completed test should include:</span></p><ul><li><p><span>Test ID</span></p></li><li><p><span>Purpose</span></p></li><li><p><span>Input or test data</span></p></li><li><p><span>Expected result</span></p></li><li><p><span>Actual result</span></p></li><li><p><span>Pass/fail status</span></p></li><li><p><span>Relevant screenshot or test output</span></p></li></ul><h2><span>8. Team Contributions</span></h2><p><span>All four members are responsible for testing their assigned features. The documentation owner will consolidate representative evidence from the entire team.</span></p><h2><span>9. Current Status</span></h2><p><span>The testing plan has been prepared. Actual tests, execution results, and coverage statistics will be documented after implementation.</span></p></body></html><!--EndFragment-->
</body>
</html>


## F04 — Event Proposal & Approval Testing

**Developer:** Ananta Bhowmik  
**Feature:** F04 — Event Proposal & Approval  
**Test Framework:** Node.js built-in test runner (`node:test`)  
**Database:** PostgreSQL 18  
**Test Status:** 17 Passed, 0 Failed, 0 Skipped

### Test Scope

The F04 automated tests cover:

- Event proposal creation and input validation
- Club officer authorization and cross-club access restrictions
- Draft editing and submission
- Rejected proposal editing and resubmission
- Admin-only approval and rejection
- Mandatory rejection feedback
- Valid state transitions
- PostgreSQL persistence of review decisions
- Concurrent administrator review protection
- Stale submission version detection and HTTP 409 conflict handling
- Unauthorized API access returning HTTP 401

### Test Files

- `backend/test/eventRoutes.test.js`
- `backend/test/eventService.test.js`
- `backend/test/eventPostgres.test.js`

### Verification Commands

```bash
npm.cmd test
npm.cmd run build
git diff --check
```

### Test Results

| Verification | Result |
|---|---|
| Automated Tests | 17 Passed |
| Failed Tests | 0 |
| Skipped Tests | 0 |
| PostgreSQL Integration Tests | Passed |
| Concurrent Review Regression | Passed |
| Stale Review Regression | Passed |
| Production Build | Passed |
| Git Diff Check | Passed |

### Supporting Evidence

[F04 Test Evidence Document](https://github.com/anantabhowmik038/campusconnect/blob/feat/f04-event-proposal/docs/F04-TEST-EVIDENCE.md)

[F04 Pull Request #7](https://github.com/anantabhowmik038/campusconnect/pull/7)

### Pending Verification

- Authentication integration with F01
- Eligible-club selection integration with F02
- Signed-in officer and administrator browser testing
- UI screenshots and complete end-to-end workflow verification

**Note:** Automated test success does not mean signed-in browser testing is complete. The latter remains pending until authentication integration.
### F05 — Event Discovery & Filtering: Test Evidence

**Feature Owner:** Ananta Bhowmik  
**Pull Request:** [[PR #8](https://github.com/anantabhowmik038/campusconnect/pull/8)](https://github.com/anantabhowmik038/campusconnect/pull/8)

#### Automated Testing
- Test Command: `npm.cmd test`
- Result: **12 Passed, 0 Failed, 0 Skipped**
- Includes PostgreSQL integration tests using a disposable PostgreSQL 18.7 database.
- Frontend Production Build: Passed (`npm.cmd run build`).
- Git Whitespace Validation: Passed (`git diff --check`).

#### Manual Browser Testing
The following 11 checks were reported as completed:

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

**Test Documentation:** `docs/F05-TEST-EVIDENCE.md`

**Evidence Note:** Browser checks are user-reported. Screenshot attachments are pending.

**Current Status:** F05 testing completed independently; integrated regression testing with F01/F04 remains pending.