# Nielsen's 10 Usability Heuristics

**Project:** CampusConnect — Campus Event & Club Management System  
**Documentation Owner:** Rayed Mahmud  
**Evaluated Branch:** `main`  
**Evaluated Commit:** `9cd8676`  
**Evaluation Date:** November 26, 2026  
**Status:** Heuristic Evaluation and Lighthouse Audit Completed  

---

## 1. Introduction

Nielsen's 10 Usability Heuristics are widely used principles for evaluating the usability of interactive software systems.

CampusConnect was evaluated against all ten heuristics to identify usability strengths, interface limitations, accessibility concerns, and opportunities for improvement.

The evaluation covered eight integrated features:

| Feature ID | Feature Name |
|---|---|
| F01 | Authentication and RBAC |
| F02 | Club Directory and Administration |
| F04 | Event Proposal and Approval |
| F05 | Event Discovery and Filtering |
| F07 | QR Attendance and Check-in |
| F08 | Venue Booking and Conflict Detection |
| F10 | Announcements and Notifications |
| F11 | Feedback and Ratings |

---

## 2. Evaluation Tools and Methods

### 2.1 Manual Heuristic Evaluation

A structured heuristic inspection was conducted using Nielsen's ten usability principles.

Representative interface elements, navigation patterns, forms, feedback messages, validation rules, and recovery mechanisms were examined to identify usability strengths and weaknesses.

### 2.2 OpenAI Codex

Codex was used to assist with source-based usability inspection.

The inspection covered:

- React components and navigation.
- Form controls and input validation.
- Loading, empty, and error states.
- Accessibility attributes and responsive CSS.
- Historical interface corrections.
- User feedback and recovery mechanisms.

Findings were linked to actual source files and implementation behavior.

### 2.3 Google Chrome Developer Tools

Chrome Developer Tools and its accessibility tree were used to support browser-based inspection.

The observed interface elements included:

- Dashboard rendering and feature status badges.
- Announcement and notification panels.
- Feedback event selection.
- Disabled submission controls.
- Application connectivity.

### 2.4 Google Lighthouse

Google Lighthouse, integrated into Chrome Developer Tools, was used to evaluate the running CampusConnect dashboard.

The audit examined performance, accessibility, best practices, and SEO.

Lighthouse identified an actual color contrast issue affecting several dashboard elements.

### 2.5 Git Version Control

Git was used to compare historical and corrected UI implementations, particularly the dashboard feature status correction.

The corresponding correction is documented in commit `73ee90b` and Pull Request #23.

### 2.6 Tool Usage Summary

| Tool or Method | Purpose | Status |
|---|---|---|
| Manual Heuristic Evaluation | Evaluation against Nielsen's principles | Used |
| OpenAI Codex | Source-based usability inspection | Used |
| Google Chrome | Browser interface observation | Used |
| Chrome Developer Tools | Interface and accessibility inspection | Used |
| Git | Historical UI comparison | Used |
| Google Lighthouse | Automated accessibility and technical audit | Used |
| axe DevTools | Additional accessibility evaluation | Usage not verified |

Automated accessibility tools complement heuristic evaluation but cannot independently evaluate all ten Nielsen usability principles.

---

## 3. Evaluation Methodology

The evaluation followed these activities:

1. Identify representative application screens and workflows.
2. Inspect frontend components and interface controls.
3. Observe the running application in Chrome.
4. Compare observations against Nielsen's ten heuristics.
5. Identify usability strengths and weaknesses.
6. Assign severity levels to identified problems.
7. Conduct a Lighthouse audit.
8. Document corrective actions and recommendations.
9. Verify available improvements and record limitations.

### 3.1 Severity Rating Scale

| Rating | Description |
|---:|---|
| 0 | No usability problem |
| 1 | Cosmetic usability problem |
| 2 | Minor usability problem |
| 3 | Major usability problem |
| 4 | Critical usability problem |

Severity ratings represent evaluator judgments rather than results from a formal usability study.

---

## 4. Evaluation Against Nielsen's 10 Usability Heuristics

### 4.1 H01 — Visibility of System Status

The system should provide timely and understandable feedback about its current state.

**Observed Strengths:**

- The dashboard displays 8 of 12 planned features implemented.
- Feature cards display Implemented or Future Scope badges.
- Login provides submission feedback.
- Venue booking provides calendar loading feedback.
- The announcement workspace displays loading results.

**Identified Issue:** The feedback workspace lacks distinct eligibility loading and empty-result states.

**Recommendation:** Introduce separate loading, success, empty, and error states.

**Evaluation Result:** Partially Satisfied.

### 4.2 H02 — Match Between System and the Real World

The interface should use familiar terminology and concepts that match user expectations.

**Observed Strengths:**

- Familiar campus terminology is used throughout the application.
- Event discovery provides understandable search and date filters.
- QR attendance uses Registered Event and Confirm Check-in labels.
- Venue options display names, locations, and capacities.
- Event discovery identifies Bangladesh time.

**Evaluation Result:** Satisfied for the inspected elements.

### 4.3 H03 — User Control and Freedom

Users should be able to cancel actions and recover from unwanted operations.

**Observed Strengths:**

- Event proposal editing can be cancelled.
- Administrator review actions can be cancelled.
- Event details support navigation back to the filtered event list.

**Identified Issue:** Feedback deletion immediately submits a deletion request without explicit confirmation.

**Recommendation:** Provide a confirmation dialog or recoverable undo mechanism.

**Evaluation Result:** Partially Satisfied.

### 4.4 H04 — Consistency and Standards

Interface terminology, controls, navigation, and interaction patterns should remain consistent.

**Observed Strengths:**

- The application uses a shared frontend layout.
- Login and registration provide associated form labels.
- Common interface elements follow a consistent visual design.

**Identified Issues:**

- Some club management fields lack explicit label associations.
- Equivalent mobile navigation is missing when the sidebar is hidden.
- Lighthouse identified insufficient color contrast in several interface elements.

**Recommendation:** Standardize form labels, introduce accessible mobile navigation, and improve text contrast.

**Evaluation Result:** Partially Satisfied.

### 4.5 H05 — Error Prevention

The system should prevent avoidable user errors before they occur.

**Observed Strengths:**

- Event proposals include required field validation.
- QR check-in requires a selected event and ticket code.
- Venue booking validates requested time ranges.
- Feedback submission is disabled before event selection.
- Backend validation prevents duplicate QR attendance.
- Venue booking prevents concurrent overlapping approvals through the application API.

**Evaluation Result:** Satisfied for the inspected preventive controls.

### 4.6 H06 — Recognition Rather Than Recall

Users should recognize available options instead of remembering technical information.

**Observed Strengths:**

- QR attendance provides named event selectors.
- Venue booking provides named venue and event options.

**Identified Issue:** The event proposal form requires manual entry of an assigned club UUID.

**Recommendation:** Replace manual UUID entry with a named selector containing the officer's assigned clubs.

**Evaluation Result:** Issue Identified.

### 4.7 H07 — Flexibility and Efficiency of Use

The interface should support efficient interaction for users with different experience levels.

**Observed Strengths:**

- Event discovery provides keyword search and multiple filters.
- Filter controls include a Clear option.
- QR attendance supports camera scanning and manual entry.
- Notifications provide individual and bulk read actions.

**Identified Issue:** The F10 frontend does not provide an announcement creation form despite having a backend creation endpoint.

**Recommendation:** Provide a role-aware announcement creation interface.

**Evaluation Result:** Partially Satisfied.

### 4.8 H08 — Aesthetic and Minimalist Design

Interfaces should emphasize relevant information and avoid unnecessary visual clutter.

**Observed Strengths:**

- Dashboard features are organized into logical groups.
- Feature cards contain concise descriptions and status badges.
- Screens follow a shared visual layout.
- Attendance and booking tables use scrollable containers.

**Identified Issues:**

- Developer diagnostics occupy prominent dashboard space.
- Some badges, notification timestamps, and footer text have insufficient color contrast.

**Recommendation:** Separate developer diagnostics from user workflows and improve visual readability.

**Evaluation Result:** Partially Satisfied.

### 4.9 H09 — Help Users Recognize, Diagnose, and Recover from Errors

Error messages should explain problems clearly and support recovery.

**Observed Strengths:**

- Login displays authentication error messages.
- Stale proposal reviews provide instructions for reopening the latest submission.
- Event discovery provides a Retry option.
- QR attendance provides a manual entry alternative when camera access fails.
- Venue booking provides invalid-time-range feedback.

These recovery mechanisms were inspected in the source code.

**Evaluation Result:** Satisfied for the inspected recovery mechanisms.

### 4.10 H10 — Help and Documentation

The system should provide useful guidance when users need assistance.

**Observed Strengths:**

- QR tickets provide instructions for presentation to authorized staff.
- Feedback eligibility messages explain attendance requirements.
- Developer setup documentation is available.

**Identified Issue:** Role-specific help and task-oriented instructions remain limited.

**Recommendation:** Provide contextual guidance explaining registration, attendance, authorization, and other feature prerequisites.

**Evaluation Result:** Partially Satisfied.

---

## 5. Heuristic Evaluation Summary

| ID | Heuristic | Evaluation Result |
|---|---|---|
| H01 | Visibility of System Status | Partially Satisfied |
| H02 | Match Between System and the Real World | Satisfied |
| H03 | User Control and Freedom | Partially Satisfied |
| H04 | Consistency and Standards | Partially Satisfied |
| H05 | Error Prevention | Satisfied |
| H06 | Recognition Rather Than Recall | Issue Identified |
| H07 | Flexibility and Efficiency of Use | Partially Satisfied |
| H08 | Aesthetic and Minimalist Design | Partially Satisfied |
| H09 | Error Recognition, Diagnosis and Recovery | Satisfied |
| H10 | Help and Documentation | Partially Satisfied |

### Evaluation Distribution

| Result | Number of Heuristics |
|---|---:|
| Satisfied | 3 |
| Partially Satisfied | 6 |
| Issue Identified | 1 |
| **Total Evaluated** | **10** |

The results represent the inspected interface elements and do not constitute complete usability or accessibility certification.

---

## 6. Actual Usability Findings

| ID | Heuristic | Identified Problem | Severity | Status |
|---|---|---|---:|---|
| UX-01 | H01 | Incorrect implementation status on feature cards | 2 | Corrected |
| UX-02 | H01 | Missing distinct feedback loading state | 2 | Open |
| UX-03 | H06 | Manual entry of assigned club UUID | 3 | Open |
| UX-04 | H04 | Missing explicit form label associations | 2 | Open |
| UX-05 | H03, H05 | Feedback deletion without confirmation | 2 | Open |
| UX-06 | H04, H07 | Incomplete mobile navigation | 2 | Open |
| UX-07 | H07 | Missing announcement creation interface | 2 | Open |
| UX-08 | H08, H10 | Dashboard clutter and limited user guidance | 1 | Open |
| UX-09 | H04, H08 | Insufficient UI color contrast | 2 | Open |

### Findings Summary

| Metric | Result |
|---|---:|
| Total Identified Findings | 9 |
| Corrected Findings | 1 |
| Open Findings | 8 |

The first eight findings were identified through source inspection, Git history, and limited browser observation. UX-09 was identified through an actual Google Lighthouse audit.

---
## 7. Detailed Findings and Recommendations

### 7.1 UX-01 — Incorrect Feature Implementation Status

**Heuristic:** H01 — Visibility of System Status  
**Severity:** 2 — Minor  
**Status:** Corrected  

**Source Files:**

- `frontend/src/components/FeatureCard.jsx`
- `frontend/src/App.jsx`
- `frontend/src/data/modules.js`

**Problem:** The previous dashboard displayed all 12 features as Planned, although eight had already been implemented and integrated.

**Corrective Action:**

- Marked eight integrated features as Implemented.
- Marked four remaining features as Future Scope.
- Updated feature descriptions and status badges.
- Updated the implementation count to 8 of 12.

**Verification:** The corrected dashboard was observed in Chrome, and the frontend production build passed.

**Supporting Evidence:**

- [Dashboard Correction Commit](https://github.com/anantabhowmik038/campusconnect/commit/73ee90b)
- [Dashboard Correction PR #23](https://github.com/anantabhowmik038/campusconnect/pull/23)

---

### 7.2 UX-02 — Missing Feedback Loading State

**Heuristic:** H01  
**Severity:** 2 — Minor  
**Status:** Open  
**Source:** `frontend/src/features/feedback/F11Workspace.jsx:16–34,119–123`

**Problem:** The feedback workspace initially contains an empty event array without a separate eligibility loading state. Users may temporarily receive an empty eligibility message before the response arrives.

**Recommendation:** Display distinct loading, empty, success, and failure states.

---

### 7.3 UX-03 — Manual Club UUID Entry

**Heuristic:** H06  
**Severity:** 3 — Major  
**Status:** Open  
**Source:** `frontend/src/features/events/EventProposalForm.jsx:79–81`

**Problem:** Club officers must enter a technical club UUID instead of selecting a recognizable club name.

**Recommendation:** Provide a named club selector restricted to clubs assigned to the authenticated officer.

---

### 7.4 UX-04 — Missing Form Label Associations

**Heuristic:** H04  
**Severity:** 2 — Minor  
**Status:** Open  
**Source:** `frontend/src/pages/ClubsPage.jsx:347–366,614–640`

**Problem:** Some club filter and editing controls lack explicit associations between labels and input elements.

**Impact:** This may reduce usability for keyboard and assistive technology users.

**Recommendation:** Associate each label with its corresponding input control using appropriate HTML attributes or wrapping.

---

### 7.5 UX-05 — Feedback Deletion Without Confirmation

**Heuristic:** H03 and H05  
**Severity:** 2 — Minor  
**Status:** Open  
**Source:** `frontend/src/features/feedback/F11Workspace.jsx:87–101,132`

**Problem:** Deleting feedback immediately submits a deletion request without explicit confirmation.

**Recommendation:** Add a confirmation dialog or provide a recoverable undo mechanism.

---

### 7.6 UX-06 — Incomplete Mobile Navigation

**Heuristic:** H04 and H07  
**Severity:** 2 — Minor  
**Status:** Open  

**Source Files:**

- `frontend/src/styles.css:2`
- `frontend/src/layouts/AppShell.jsx:4–21`

**Problem:** At viewport widths of 700 pixels or less, the sidebar is hidden without equivalent navigation to all feature workspaces.

**Recommendation:** Introduce an accessible mobile navigation menu containing the same destinations as the desktop sidebar.

**Verification Limitation:** Identified through source inspection. Comprehensive interactive mobile testing remains pending.

---

### 7.7 UX-07 — Missing Announcement Creation Interface

**Heuristic:** H07  
**Severity:** 2 — Minor  
**Status:** Open  
**Source:** `frontend/src/features/communication/F10Workspace.jsx:74–106`

**Problem:** Users can view announcements and manage notifications, but authorized users cannot publish announcements through the existing browser workspace.

**Recommendation:** Implement a role-aware creation form with input validation and submission feedback.

**Supporting Evidence:**

[GitHub Code Review](https://github.com/anantabhowmik038/campusconnect/pull/9#discussion_r4653817561)

---

### 7.8 UX-08 — Dashboard Clutter and Limited User Guidance

**Heuristic:** H08 and H10  
**Severity:** 1 — Cosmetic  
**Status:** Open  
**Source:** `frontend/src/App.jsx:176–188,218–233`

**Problem:** Developer diagnostics and setup instructions share prominent dashboard space with ordinary campus tasks. Role-specific user guidance remains limited.

**Recommendation:** Separate developer information from user workflows and introduce contextual help explaining feature prerequisites.

---

### 7.9 UX-09 — Insufficient UI Color Contrast

**Heuristic:** H04 and H08  
**Severity:** 2 — Minor  
**Status:** Open  
**Detection Tool:** Google Lighthouse  

**Problem:** Lighthouse identified insufficient foreground and background color contrast in the CampusConnect dashboard.

**Affected Elements:**

- Future Scope feature badges.
- Notification timestamps.
- Dashboard footer text.

**Impact:** Insufficient contrast may reduce readability, particularly for users with visual impairments.

**Recommendation:** Adjust the affected foreground and background colors to meet applicable WCAG contrast requirements.

**Verification:** Confirmed through the Lighthouse accessibility audit. Corrective CSS changes have not yet been applied.

Detailed screenshot evidence is provided in Section 9.

---

## 8. Usability Improvements and Interface Evidence

### 8.1 Dashboard Status Before Correction

The previous dashboard displayed all feature cards as Planned, creating an inaccurate representation of implementation progress.

### 8.2 Dashboard Status After Correction

The updated dashboard displays eight implemented features and four future-scope features.

Implemented features use green status badges, while future-scope features use neutral badges.

This correction improves visibility of system status.

**Evidence:** [Dashboard Correction PR #23](https://github.com/anantabhowmik038/campusconnect/pull/23)

### 8.3 Event Discovery and Filtering

The event discovery interface provides keyword search, category filters, date filters, and public event details.

These controls support recognition rather than recall and efficient interaction.

### 8.4 Notification Management

The announcement workspace displays announcements and provides individual and bulk notification read actions.

These controls support visibility of system status and flexibility of use.

### 8.5 Feedback Error Prevention

The feedback submission button remains disabled before an eligible event is selected.

This prevents incomplete submissions.

### 8.6 Announcement Creation Limitation

GitHub code review identified the missing browser-based announcement creation form.

The issue remains open and is documented for future improvement.

**Evidence:** [F10 Announcement Creation Review](https://github.com/anantabhowmik038/campusconnect/pull/9#discussion_r4653817561)

---

## 9. Accessibility and Lighthouse Evaluation

### 9.1 Evaluation Tool and Setup

Google Lighthouse was accessed through Chrome Developer Tools.

The following procedure was used:

1. Start the local CampusConnect application.
2. Open the dashboard in Google Chrome.
3. Open Chrome Developer Tools.
4. Select the Lighthouse panel.
5. Run the page-load audit.
6. Inspect the generated category scores.
7. Expand the accessibility findings.
8. Record affected interface elements and recommended improvements.

**Audited URL:** `http://localhost:5173/#top`  
**Evaluation Date:** November 26, 2026  
**Environment:** Local development server  

### 9.2 Lighthouse Audit Results

| Evaluation Category | Initial Audit | Latest Audit | Assessment |
|---|---:|---:|---|
| Performance | 55 | 56 | Needs Improvement |
| Accessibility | 95 | 95 | Good |
| Best Practices | 100 | 100 | Good |
| SEO | 91 | 91 | Good |

The latest recorded Lighthouse scores are used for the final evaluation.

The small performance variation occurred between audit runs. It is not evidence of a verified performance improvement.
<img width="1901" height="866" alt="image" src="https://github.com/user-attachments/assets/ca73bed9-2112-41a4-8815-26009a4b982e" />

### 9.3 Interpretation of Results

**Performance — 56/100**

The result indicates opportunities to improve page loading and resource efficiency. The audit was performed on a local development server rather than a production deployment.

**Accessibility — 95/100**

The dashboard performed well in automated accessibility checks. However, Lighthouse detected insufficient color contrast.

**Best Practices — 100/100**

All scored best-practice checks passed during the recorded audit.

**SEO — 91/100**

The audited dashboard achieved a good score for the evaluated SEO checks.

### 9.4 Relationship with Nielsen's Heuristics

Lighthouse provides technical and accessibility findings that complement manual heuristic evaluation.

It is particularly useful when investigating:

- H04 — Consistency and Standards.
- H06 — Recognition Rather Than Recall.
- H07 — Flexibility and Efficiency of Use.
- H08 — Aesthetic and Minimalist Design.

Lighthouse does not independently evaluate all ten Nielsen usability heuristics.

### 9.5 Detected Accessibility Issue

**Finding ID:** UX-09  
**Tool:** Google Lighthouse  
**Category:** Accessibility — Color Contrast  
**Severity:** 2 — Minor  
**Status:** Open  

Lighthouse reported the following warning:

> Background and foreground colors do not have a sufficient contrast ratio.

#### Affected UI Elements

| UI Element | HTML Element | Identified Issue |
|---|---|---|
| Future Scope badges | `<span class="pill">` | Insufficient color contrast |
| Notification timestamps | `<small>` | Insufficient text contrast |
| Dashboard footer | `<footer>` | Insufficient text contrast |

The repeated badge contrast failures are grouped under one usability finding because they represent the same type of interface issue.

### 9.6 Accessibility Screenshot Evidence

#### Figure 1 — Future Scope Badge Contrast

<p align="center">
  <img src="https://github.com/user-attachments/assets/e50cdec4-3a41-4e1d-add5-c60b5c6f3916" width="631" alt="Lighthouse contrast failures in Future Scope badges">
</p>

**Figure 1:** Google Lighthouse identifying insufficient color contrast in Future Scope feature badges.

---

#### Figure 2 — Notification Timestamp Contrast

<p align="center">
  <img src="https://github.com/user-attachments/assets/1b3e8b11-8485-4a7f-803f-e6bbaeba968e" width="590" alt="Lighthouse contrast failures in notification timestamps">
</p>

**Figure 2:** Google Lighthouse identifying insufficient text contrast in notification timestamps.

---

#### Figure 3 — Dashboard Footer Contrast

<p align="center">
  <img src="https://github.com/user-attachments/assets/2efc151e-3437-46de-855c-95b6b8f6c9dd" width="612" alt="Lighthouse contrast failure in dashboard footer">
</p>

**Figure 3:** Google Lighthouse identifying insufficient text contrast in the dashboard footer.

### 9.7 Recommended Corrective Actions

- Improve the foreground color of Future Scope badges.
- Increase notification timestamp contrast.
- Improve footer text readability.
- Meet applicable WCAG contrast requirements.
- Investigate page loading and JavaScript bundle efficiency.
- Repeat Lighthouse testing after corrective changes.
- Continue manual evaluation of individual feature workspaces.

### 9.8 Audit Limitations

- The audit was conducted on a local development server.
- Scores represent the audited dashboard rather than every application page.
- The accessibility score does not establish complete WCAG compliance.
- Manual interaction and assistive technology testing remain necessary.
- No corrective CSS changes were applied following the recorded audit.
- axe DevTools usage was not verified.

---

## 10. Overall Evaluation Limitations

- The evaluation included source inspection and limited browser observation.
- Complete authenticated browser workflows were not verified during this evaluation.
- Physical-camera QR scanning was not evaluated.
- Comprehensive interactive mobile testing remains pending.
- Screen-reader behavior was not tested.
- No formal usability study with external participants was conducted.
- Eight of the nine identified usability issues remain open.
- Lighthouse evaluation was limited to the local dashboard.

---

## 11. Conclusion

CampusConnect was evaluated against all ten Nielsen usability heuristics using manual heuristic inspection, Codex-assisted source analysis, Git history, Chrome Developer Tools, and Google Lighthouse.

Three heuristics were satisfied, six were partially satisfied, and one contained a significant identified usability issue.

Nine usability findings were documented. One dashboard status issue was corrected, while eight findings remain open with recommended improvements.

The latest Lighthouse audit produced the following scores:

| Category | Final Recorded Score |
|---|---:|
| Performance | 56/100 |
| Accessibility | 95/100 |
| Best Practices | 100/100 |
| SEO | 91/100 |

The evaluation demonstrates practical use of usability inspection tools and provides evidence-based recommendations for improving accessibility, navigation, readability, user control, and interaction efficiency.

---

## 12. References

- [Nielsen's 10 Usability Heuristics](https://www.nngroup.com/articles/ten-usability-heuristics/)
- [Severity Ratings for Usability Problems](https://www.nngroup.com/articles/how-to-rate-the-severity-of-usability-problems/)
- [Google Lighthouse Documentation](https://developer.chrome.com/docs/lighthouse/overview/)
- [CampusConnect GitHub Repository](https://github.com/anantabhowmik038/campusconnect)
- [Dashboard Correction PR #23](https://github.com/anantabhowmik038/campusconnect/pull/23)
- [F10 Announcement Creation Code Review](https://github.com/anantabhowmik038/campusconnect/pull/9#discussion_r4653817561)