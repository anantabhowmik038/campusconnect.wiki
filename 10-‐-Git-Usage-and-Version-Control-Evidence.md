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