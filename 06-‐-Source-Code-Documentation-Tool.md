# 06 — Source Code Documentation Tool

**Project:** CampusConnect — Campus Event & Club Management System  
**Course:** CSE451 — Software Engineering  
**Responsible Member:** Tasnim Binte Rabbani  
**Documentation Tool:** JSDoc  
**Status:** Active & In Progress

---

## 1. Introduction

Source code documentation helps team members understand functions, modules, parameters, return values, and implementation responsibilities without having to read every line of code from scratch. Because CampusConnect is developed by four team members using React + Vite, Node.js + Express, and PostgreSQL, **JSDoc** is used to document backend services, controllers, middleware, and key helper functions consistently.

## 2. Why JSDoc?

- Supports structured documentation comments directly inside JavaScript files.
- Clearly documents function parameters, expected types, edge cases, and return values.
- Generates browsable static HTML documentation for quick reference across modules.
- Helps teammates understand shared modules, including authentication, role-based access control (RBAC), club administration, and membership logic.
- Keeps code explanations close to the implementation, making documentation easier to maintain as the code changes.

## 3. Installation and Setup

Install **JSDoc** as a development dependency from the Node.js project directory:

```bash
npm install --save-dev jsdoc
```

Verify that JSDoc is installed and accessible:

```bash
npx jsdoc --version
```

## 4. Documentation Format and Conventions

Key service functions, middleware guards, validation helpers, and business-logic handlers should use JSDoc comment blocks placed directly above their function definitions.

Common JSDoc tags include:

- **`@param`** — Specifies a parameter's name, expected type, and description.
- **`@returns`** — Describes the returned value or resolved promise.
- **`@throws`** — Documents errors that may be thrown when validation, authorization, or conflict rules fail.
- **`@typedef`** — Defines reusable object shapes, such as request or response structures.

## 5. Sample Documented Functions (F01–F03)

The following examples align with **F01** (User Authentication & RBAC) and **F03** (Club Membership Management).

### 5.1 Student Account Registration (F01)

```javascript
/**
 * Registers a new student account with a default non-privileged role.
 *
 * @param {Object} input - Registration payload containing name, email, and password.
 * @param {string} input.fullName - User's full name.
 * @param {string} input.email - Unique user email address.
 * @param {string} input.password - Plaintext password before hashing.
 * @returns {Promise<Object>} Created user record with the safe default role.
 */
async function registerStudentAccount(input) {
  // Hash password, enforce the default non-privileged role, and save the active user.
}
```

### 5.2 Club Membership Request (F03)

```javascript
/**
 * Submits a club membership request after checking for duplicate active or pending requests.
 *
 * @param {number|string} userId - Authenticated student ID.
 * @param {number|string} clubId - Target approved club ID.
 * @returns {Promise<Object>} Newly created pending membership record.
 */
async function submitClubMembershipRequest(userId, clubId) {
  // Verify that the club is approved and prevent duplicate pending or approved memberships.
}
```

## 6. Generating HTML Documentation

Generate browsable HTML documentation from the backend source directory with:

```bash
npx jsdoc -r backend/src -d docs/generated/jsdoc
```

After generation, the output directory should contain an **`index.html`** file and any module-level HTML pages produced from the JSDoc comments. Open `docs/generated/jsdoc/index.html` in a web browser to inspect the generated documentation, including documented functions, parameters, and return types.

> **Note:** The generated output will only include source files and documentation comments that JSDoc can parse. Make sure the relevant backend files contain JSDoc comments before generating the documentation.

## 7. Maintenance Procedure

Whenever a function's parameters, behavior, role restrictions, or error conditions change during feature development or peer review, update its JSDoc comment in the same commit or pull request. Regenerate the HTML documentation to verify that the changes appear correctly before final submission.

### JSDoc Installation and Generation in the Terminal
![JSDoc Installation](https://raw.githubusercontent.com/anantabhowmik038/campusconnect/refs/heads/feat/f02-club-management/docs/images/jsdoc-instalation.jpeg)

### Generated JSDoc HTML Documentation in the Browser
![Generated JSDoc HTML Documentation](https://raw.githubusercontent.com/anantabhowmik038/campusconnect/refs/heads/feat/f02-club-management/docs/images/jsdoc-output.jpeg)

## 8. Current Status

JSDoc conventions and sample documentation for F01–F03 have been established. The conventions are being applied to documented backend modules, and the generated HTML documentation will be updated as implementation progresses.
