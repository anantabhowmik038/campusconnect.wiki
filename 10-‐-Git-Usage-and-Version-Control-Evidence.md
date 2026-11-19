# Git Usage and Version Control Evidence

**Project:** CampusConnect — Campus Event & Club Management System  
**Responsible Member:** Omar Khaium  
**Repository:** https://github.com/anantabhowmik038/campusconnect  
**Status:** Initial Repository Setup Completed; Feature Development Workflow Pending

## 1. Introduction

Git and GitHub are used to manage source code versions, support parallel development, maintain change history, and coordinate code reviews.

CampusConnect uses a shared GitHub repository for development and documentation.

## 2. Repository Initialization

The CampusConnect repository has been created with:

- A main branch
- An initial README file
- Project description and feature information
- An initialized GitHub Wiki

The repository will be updated as development progresses.

## 3. Branching Strategy

The team plans to use feature-specific branches.

Example branch names:

- `feat/f01-auth`
- `feat/f04-event-approval`
- `feat/f06-registration-waitlist`
- `feat/f07-qr-attendance`
- `feat/f10-notifications`

The main branch should contain reviewed and stable shared code.

## 4. Example Git Workflow

Create a feature branch:

```bash
git switch main
git pull origin main
git switch -c feat/f04-event-approval
```

After implementing and testing changes:

```bash
git add .
git commit -m "feat: implement event proposal submission"
git push -u origin feat/f04-event-approval
```

A Pull Request is then created on GitHub for review before merging.

The example commands above illustrate the planned workflow; actual branch names and activity will be verified from repository history.

## 5. Commit Message Conventions

Proposed commit prefixes:

- `feat:` New functionality
- `fix:` Bug correction
- `docs:` Documentation changes
- `test:` Testing changes
- `refactor:` Internal code restructuring
- `chore:` Maintenance or setup tasks

## 6. Pull Request Workflow

1. Developer creates a feature branch.
2. Developer commits and pushes changes.
3. Developer opens a Pull Request.
4. Assigned reviewer examines the changes.
5. Developer addresses requested corrections.
6. Tests are verified.
7. Approved changes are merged.

## 7. Required Evidence

Screenshots should demonstrate:

- Repository structure
- Different feature branches
- Meaningful commit history
- Pull Requests
- Peer review comments
- Approved and merged changes
- Contributions from all four members

## 8. Current Status

The initial repository and Wiki setup have been completed. Actual feature branches, Pull Requests, review history, and merge evidence are pending implementation.

## F04 — Event Proposal & Approval: Git Evidence

**Developer:** Ananta Bhowmik  
**Feature Branch:** `feat/f04-event-proposal`  
**Commit:** `bdbaa25a`  
**Commit Message:** `feat: add event proposal workflow`  
**Pull Request:** [PR #7 — F04 Event Proposal and Approval](https://github.com/anantabhowmik038/campusconnect/pull/7)  
**Reviewer:** Tasnim Binte Rabbani  
**Review Status:** Requested; feedback pending

### Development Workflow

F04 was developed on a separate feature branch to keep its implementation isolated from the main branch.

The commit includes 22 files covering the Express backend, React frontend, PostgreSQL migration, automated tests, and test documentation.

The branch was pushed to GitHub, and PR #7 was opened against `main` for peer review.

### Verification Before Pull Request

- 17 automated tests passed.
- PostgreSQL persistence and concurrency tests passed.
- Frontend production build passed.
- Local database migrations 001 and 002 were applied and verified.
- The working tree was clean after committing and pushing.

### Supporting Links

- [F04 Commit](https://github.com/anantabhowmik038/campusconnect/commit/bdbaa25a149931326b04095a2f28fb2a8727d63b)
- [F04 Pull Request #7](https://github.com/anantabhowmik038/campusconnect/pull/7)
- [F04 Test Evidence](https://github.com/anantabhowmik038/campusconnect/blob/feat/f04-event-proposal/docs/F04-TEST-EVIDENCE.md)

### Pending Work

- Peer review and any required corrections
- F01 authentication integration
- F02 eligible-club selection integration
- Signed-in browser testing and screenshots
- Final merge after approval and verification

### F05 — Event Discovery & Filtering

**Developer:** Ananta Bhowmik  
**Feature Branch:** `feat/f05-event-discovery`  
**Commit:** `e3ff4f26`  
**Commit Message:** `feat: add event discovery`  
**Pull Request:** [[PR #8 — F05: Event Discovery and Filtering](https://github.com/anantabhowmik038/campusconnect/pull/8)](https://github.com/anantabhowmik038/campusconnect/pull/8)  
**Reviewer:** Tasnim Binte Rabbani

**Implementation Summary:**
- Implemented public event listing and event details.
- Added keyword search, category filtering, date range filtering, sorting, and pagination.
- Implemented filter restoration after returning from event details.
- Restricted public event discovery to published events.
- Added responsive React components, API routes, validation, tests, and demo seed data.

**Verification:**
- Automated Tests: 12 passed.
- Manual Browser Checks: 11 completed.
- Frontend Build: Passed.
- Git Whitespace Check: Passed.

**Current Status:** Pull request submitted; peer review and integration pending.

**Note:** The feature has not yet been merged into `main`.