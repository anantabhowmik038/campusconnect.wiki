# 06 — Source Code Documentation Tool

**Project:** CampusConnect — Campus Event & Club Management System  
**Course:** CSE451 — Software Engineering  
**Documentation Owner:** Tasnim Binte Rabbani  
**Documentation Tool:** JSDoc 4.0.5  
**Integrated Branch:** `main`  
**Integrated Revision:** `825c3d4`  
**Documentation Date:** November 26, 2026  
**Status:** Documentation Setup, Generation and Integration Completed  

---

## 1. Introduction

Source code documentation helps developers understand function responsibilities, parameters, return values, business rules, authorization requirements, and error conditions.

CampusConnect uses React, Vite, Node.js, Express, and PostgreSQL. JSDoc was selected to provide structured documentation for representative backend functions and shared infrastructure.

The completed documentation includes:

- 23 documented functions.
- One reusable typedef.
- 13 documented backend JavaScript files.
- Representative coverage of all eight integrated features.
- Automatically generated HTML documentation.

---

## 2. Documentation Tool Selection

### 2.1 Selected Tool — JSDoc

JSDoc is a JavaScript documentation generator that converts structured source code comments into browsable HTML documentation.

### 2.2 Reasons for Selecting JSDoc

- Compatible with the project's JavaScript technology stack.
- Supports structured documentation directly within source files.
- Documents parameters, data types, return values, and exceptions.
- Generates browsable HTML documentation.
- Improves team collaboration and maintainability.
- Does not require changes to application business logic.

### 2.3 Documentation Environment

| Component | Technology |
|---|---|
| Documentation Generator | JSDoc |
| Installed Version | 4.0.5 |
| Programming Language | JavaScript |
| Backend Framework | Node.js and Express |
| Frontend Framework | React and Vite |
| Database | PostgreSQL |
| Package Manager | npm |
| Version Control | Git and GitHub |
| Documentation Output | Static HTML |

---

## 3. Installation and Configuration

### 3.1 Installing JSDoc

JSDoc was installed as a development dependency in the root CampusConnect project.

```bash
npm install --save-dev jsdoc
```

For a fresh repository checkout, install the committed dependencies using:

```bash
npm ci
```

### 3.2 Version Verification

The installed version was verified using:

```bash
npx jsdoc --version
```

**Verified Version:** JSDoc 4.0.5.

### 3.3 Configuration

A dedicated `jsdoc.json` configuration file was created in the repository root.

| Configuration Item | Value |
|---|---|
| Configuration File | `jsdoc.json` |
| Source Directory | `backend/src/` |
| Output Directory | `docs/generated/jsdoc/` |
| Generation Script | `docs:generate` |
| Generation Mode | Strict validation using `--pedantic` |
| Output Format | HTML |

**Configuration Reference:** [jsdoc.json](https://github.com/anantabhowmik038/campusconnect/blob/825c3d4/jsdoc.json)

### 3.4 Documentation Generation Command

The root `package.json` includes a dedicated documentation generation script.

Run the following command from the repository root:

```bash
npm run docs:generate
```

The script executes:

```bash
jsdoc --configure jsdoc.json --pedantic
```

The command generates HTML documentation using the committed configuration.

**Script Reference:** [package.json](https://github.com/anantabhowmik038/campusconnect/blob/825c3d4/package.json)

### 3.5 Terminal Verification Evidence

<p align="center">
  <img src="https://github.com/user-attachments/assets/7ba3083e-1352-4a25-a421-30a381928d34" width="687" alt="JSDoc version verification and successful HTML generation">
</p>

**Figure 1:** JSDoc 4.0.5 version verification, successful documentation generation, and generated HTML output files.

The documentation generation completed without reported errors or warnings.

---

## 4. Documentation Format and Conventions

JSDoc comment blocks are placed directly above their corresponding function definitions.

The comments describe actual function behavior, business rules, and implementation responsibilities.

### 4.1 Common Documentation Tags

| Tag | Purpose |
|---|---|
| `@param` | Documents a parameter, its type, and description |
| `@returns` | Describes the returned value or resolved promise |
| `@throws` | Documents applicable error and exception conditions |
| `@async` | Identifies asynchronous functions where applicable |
| `@typedef` | Defines reusable data structures |

### 4.2 Documentation Conventions

The following conventions are applied to documented functions:

- Provide a concise function description.
- Document actual parameter names and expected types.
- Explain relevant authorization requirements.
- Describe business rules and validation conditions.
- Specify return values and asynchronous results.
- Document applicable exceptions.
- Keep documentation synchronized with implementation changes.
- Avoid including credentials, passwords, tokens, or sensitive information.

### 4.3 General Documentation Structure

The following template illustrates the documentation convention:

```javascript
/**
 * Describes the function's responsibility.
 *
 * @param {Type} parameter - Parameter description.
 * @returns {Promise<Type>} Description of the resolved value.
 * @throws {Error} Description of applicable error conditions.
 */
```

This is a formatting template rather than an implemented application function.

Actual documented functions and their source references are presented in Section 5.

---

## 5. Source Code Documentation Coverage

### 5.1 Documentation Coverage by Feature

| Feature ID | Module | Documented Functions |
|---|---|---:|
| F01 | Authentication and RBAC | 2 |
| F02 | Club Directory and Administration | 3 |
| F04 | Event Proposal and Approval | 3 |
| F05 | Event Discovery and Filtering | 2 |
| F07 | QR Attendance and Check-in | 2 |
| F08 | Venue Booking and Conflict Detection | 2 |
| F10 | Announcements and Notifications | 2 |
| F11 | Feedback and Ratings | 2 |
| Shared | Database, Health and Error Handling | 5 |
| **Total** | **Eight integrated features and shared infrastructure** | **23** |

One reusable typedef is also included in the generated documentation.

The documentation covers representative functions rather than every function in the codebase.

### 5.2 Documented Source Files

All paths below are relative to `backend/src/`.

| Module | Documented Source Files |
|---|---|
| F01 | `middleware/authMiddleware.js` |
| F02 | `controllers/clubController.js`, `routes/clubRoutes.js` |
| F04 | `services/eventService.js` |
| F05 | `models/publicEventModel.js` |
| F07 | `services/attendanceService.js` |
| F08 | `services/venueService.js` |
| F10 | `services/communicationService.js` |
| F11 | `services/feedbackService.js` |
| Shared | `config/database.js`, `controllers/healthController.js`, `middleware/errorHandler.js`, `services/healthService.js` |

**Total Documented JavaScript Files:** 13.

### 5.3 Representative Documented Function — F04

**Feature:** Event Proposal and Approval  
**Function:** `review(actor, eventId, body)`  
**Source File:** `backend/src/services/eventService.js`  
**Declaration Line:** 103  

The documentation describes:

- Administrator authorization.
- Pending proposal requirements.
- Approval and rejection decisions.
- Submission-version validation.
- Protection against stale review decisions.
- Function parameters, exceptions, and return values.

**Actual Source Code:** [F04 review() function and JSDoc comments](https://github.com/anantabhowmik038/campusconnect/blob/825c3d4/backend/src/services/eventService.js#L103)

### 5.4 Representative Documented Function — F07

**Feature:** QR Attendance and Check-in  
**Function:** `issueTicket(registrationId, user)`  
**Source File:** `backend/src/services/attendanceService.js`  
**Declaration Line:** 81  

The documentation describes:

- Registration ownership and eligibility.
- Signed attendance ticket generation.
- Ticket validity of 24 hours.
- Restrictions on inactive or already checked-in registrations.
- Applicable validation and authorization errors.
- Function parameters and return values.

**Actual Source Code:** [F07 issueTicket() function and JSDoc comments](https://github.com/anantabhowmik038/campusconnect/blob/825c3d4/backend/src/services/attendanceService.js#L81)

### 5.5 Representative Documented Function — F11

**Feature:** Feedback and Ratings  
**Function:** `saveFeedback(request, eventId, input)`  
**Source File:** `backend/src/services/feedbackService.js`  
**Declaration Line:** 113  

The documentation describes:

- Attendance-based feedback eligibility.
- Completed-event requirements.
- Integer rating validation from 1 to 5.
- Optional feedback comments of up to 2,000 characters after trimming.
- Saved feedback return values.
- Applicable error conditions.

**Actual Source Code:** [F11 saveFeedback() function and JSDoc comments](https://github.com/anantabhowmik038/campusconnect/blob/825c3d4/backend/src/services/feedbackService.js#L113)

### 5.6 Documentation Improvements

| Documentation Metric | Result |
|---|---:|
| Existing comments improved | 6 |
| New function comments added | 17 |
| Total documented functions | 23 |
| Reusable typedefs | 1 |
| Documented JavaScript files | 13 |
| Integrated features represented | 8 |

F03, F06, F09, and F12 are outside the current integrated release and are not presented as implemented features.

---
## 6. Generated HTML Documentation

JSDoc successfully generated browsable HTML documentation from the documented backend source files.

### Generated Output

| Generated File or Directory | Purpose |
|---|---|
| `docs/generated/jsdoc/` | Generated documentation directory |
| `index.html` | Documentation homepage |
| `global.html` | Function and type reference |
| `fonts/` | Documentation fonts |
| `scripts/` | Documentation scripts |
| `styles/` | Documentation stylesheets |

### Opening the Documentation

From the repository root, run:

```bash
npm run docs:generate
```

On Windows Command Prompt, open the generated homepage using:

```cmd
start "" "docs\generated\jsdoc\index.html"
```

The generated documentation can be opened locally without starting the CampusConnect frontend or backend servers.

<p align="center">
  <img src="https://github.com/user-attachments/assets/5047603d-c626-457e-a108-1479c3047480" width="1000" alt="Generated CampusConnect JSDoc homepage">
</p>

**Figure 2:** Generated CampusConnect JSDoc homepage displaying 23 documented backend functions.

---

### 6.1 F04 — Event Proposal and Approval Documentation

The generated reference for `review()` provides structured information about administrator authorization, proposal status, submission-version validation, function parameters, exception conditions, and return values.

This documentation helps developers understand the event approval workflow and the restrictions applied to administrative decisions.

<p align="center">
  <img src="https://github.com/user-attachments/assets/d697f139-16d8-4cd7-94c6-5d1571fa1824" width="1000" alt="Generated JSDoc reference for the F04 review function">
</p>

**Figure 3:** Generated JSDoc reference for the F04 `review()` function, showing parameters, validation requirements, exception conditions, and return type.

---

### 6.2 F07 — QR Attendance Documentation

The generated reference for `issueTicket()` describes registration eligibility, ownership verification, signed ticket generation, ticket validity, exception conditions, and return values.

This documentation supports understanding of the attendance ticket generation process and its security-related requirements.

<p align="center">
  <img src="https://github.com/user-attachments/assets/32700cb5-da40-43c7-9542-61e3dea6c46f" width="1000" alt="Generated JSDoc reference for the F07 issueTicket function">
</p>

**Figure 4:** Generated JSDoc reference for the F07 `issueTicket()` function, showing registration eligibility, ticket validity, parameters, exception conditions, and return values.

---

### 6.3 F11 — Feedback and Ratings Documentation

The generated reference for `saveFeedback()` describes completed-event requirements, attendance eligibility, rating validation, input parameters, applicable exceptions, and the returned feedback record.

This documentation supports understanding of the feedback submission workflow and its business rules.

<p align="center">
  <img src="https://github.com/user-attachments/assets/b930b2b8-197e-4d37-989c-04a0df742b0b" width="1000" alt="Generated JSDoc reference for the F11 saveFeedback function">
</p>

**Figure 5:** Generated JSDoc reference for the F11 `saveFeedback()` function, showing eligibility requirements, rating validation, exceptions, and return values.

---

## 7. Documentation Verification

### 7.1 Generation Results

| Verification Item | Result |
|---|---|
| JSDoc installation | Successful |
| Installed version | 4.0.5 |
| Configuration file | Available |
| Documentation generation script | Available |
| HTML generation | Successful |
| Generation errors | None reported |
| Generation warnings | None reported |
| Generated homepage | Available |
| Generated function reference | Available |
| Function documentation | 23 functions |
| Reusable type documentation | 1 typedef |

### 7.2 Regression Testing and Build Verification

Regression testing was performed after the documentation changes to check that existing application behavior remained unchanged.

| Verification Activity | Result |
|---|---|
| Backend regression tests passed | 73 |
| Failed tests | 0 |
| Skipped tests | 0 |
| PostgreSQL integration suites | Passed |
| Frontend production build | Passed |
| Git diff validation | Passed |
| JavaScript token comparison | Matched baseline after excluding comments |
| Generated documentation secret scan | No matches reported |

The regression tests used the isolated `campusconnect_test` PostgreSQL database.

The JavaScript token comparison covered all 13 changed backend source files and found no differences after excluding comments.

These verification activities were performed on the documentation branch before integration.

### 7.3 Scope of Changes

The documentation update did not change:

- Application business logic.
- API behavior.
- Database schema.
- User interface behavior.
- Existing test behavior.

The changes consisted of source code documentation comments, JSDoc configuration, package dependency updates, a documentation generation script, and Git ignore rules.

---

## 8. Git and GitHub Integration

The JSDoc documentation work was completed in a dedicated documentation branch and integrated into the main application through a GitHub pull request.

### 8.1 Version Control Details

| Item | Details |
|---|---|
| Base Branch | `main` |
| Original Revision | `9cd8676` |
| Documentation Branch | `docs/jsdoc-documentation` |
| Documentation Commit | `c4147f0` |
| Pull Request | #24 |
| Integrated Main Revision | `825c3d4` |
| Changed Files | 17 |
| Integration Status | Merged |
| Local Working Tree After Integration | Clean |

### 8.2 GitHub Evidence

- [Documentation Commit — c4147f0](https://github.com/anantabhowmik038/campusconnect/commit/c4147f0)
- [JSDoc Documentation Pull Request #24](https://github.com/anantabhowmik038/campusconnect/pull/24)
- [Integrated Main Revision — 825c3d4](https://github.com/anantabhowmik038/campusconnect/commit/825c3d4)
- [JSDoc Configuration](https://github.com/anantabhowmik038/campusconnect/blob/825c3d4/jsdoc.json)
- [Package Configuration](https://github.com/anantabhowmik038/campusconnect/blob/825c3d4/package.json)
- [Git Ignore Configuration](https://github.com/anantabhowmik038/campusconnect/blob/825c3d4/.gitignore)

### 8.3 Generated Output Management

Generated HTML documentation is excluded from Git version control.

The source comments, JSDoc dependency, configuration, and generation script are committed to the repository.

This approach avoids committing automatically generated files while allowing developers to reproduce the documentation after checking out the repository.

For a fresh checkout:

```bash
npm ci
npm run docs:generate
```

The generated documentation entry point is:

```text
docs/generated/jsdoc/index.html
```

After merging Pull Request #24, the local main branch was synchronized with the remote repository and the working tree was verified as clean.

---

## 9. Documentation Maintenance Procedure

The recommended documentation maintenance procedure is:

1. Update JSDoc comments whenever documented function behavior changes.
2. Keep parameter names and data types synchronized with actual function signatures.
3. Update authorization and validation requirements when applicable.
4. Document relevant return values and exceptions.
5. Regenerate HTML documentation.
6. Inspect the generated function reference.
7. Include documentation changes in the corresponding Git commit or pull request.

Documentation generation is performed using:

```bash
npm run docs:generate
```

---

## 10. Documentation Limitations

- The current documentation covers selected representative backend functions.
- Not every function in the codebase contains a JSDoc comment.
- Comprehensive frontend component documentation is outside the current documentation scope.
- Generated HTML files must be regenerated after a fresh repository checkout.
- Future-scope features F03, F06, F09, and F12 are excluded.
- Generated documentation describes implementation behavior but does not replace source code review, automated testing, or API specifications.

These limitations accurately represent the current documentation coverage.

---

## 11. Conclusion

JSDoc 4.0.5 was successfully configured and integrated into the CampusConnect project as the source code documentation tool.

The completed documentation covers 23 functions and one reusable typedef across 13 backend JavaScript files, representing all eight integrated features and shared infrastructure.

HTML documentation was generated successfully without reported errors or warnings.

The documentation changes were verified through 73 passing backend regression tests, a successful frontend production build, Git diff validation, and JavaScript token comparison.

The changes were integrated into the main branch through Pull Request #24.

The resulting documentation provides structured function references that support source code readability, team collaboration, maintainability, and understanding of important application business rules.

---

## 12. References

- [Official JSDoc Documentation](https://jsdoc.app/)
- [JSDoc Command-Line Reference](https://jsdoc.app/about-commandline)
- [JSDoc Configuration Reference](https://jsdoc.app/about-configuring-jsdoc)
- [CampusConnect GitHub Repository](https://github.com/anantabhowmik038/campusconnect)
- [JSDoc Documentation Pull Request #24](https://github.com/anantabhowmik038/campusconnect/pull/24)