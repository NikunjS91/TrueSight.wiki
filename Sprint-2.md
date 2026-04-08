# Sprint 2 — Provenance, Auditability & Explainability

**Status:** 🔄 In Progress  
**Duration:** March 18 – April 1, 2026 (14 days)  
**Total Story Points:** TBD at sprint planning  
**Sprint Goal:** Enhance TrueSight by adding provenance, auditability, and explainability, making the system more reliable, transparent, and closer to a production-ready solution.

---

## Sprint Objectives

### Primary Goals
- [ ] Implement provenance tracking using Merkle ledger
- [ ] Add audit trail for image verification history
- [ ] Provide explainable trust score breakdown for pHash vs CLIP contribution
- [ ] Enhance UI/UX for result visualization and usability
- [ ] Add detailed logs for verification and analysis workflows
- [ ] Improve system reliability and error handling
- [ ] Implement export functionality for CSV logs and forensic reports
- [ ] Perform integration and system-level testing

---

## Planned Work

| Item | Description | Notes |
|------|-------------|-------|
| Merkle Ledger | Implement provenance tracking using a Merkle ledger so image registration and analysis events become tamper-evident. | Audit-friendly event chain |
| Audit Trail | Extend verification history with a complete record of inputs, outputs, timestamps, and hashes. | Traceable analysis history |
| Explainable Trust Score | Break down the trust score into pHash and CLIP contributions. | Clearer result interpretation |
| UI/UX Improvements | Refine the results dashboard and history views for better usability. | Responsive presentation layer |
| Detailed Logging | Add structured logs for verification, analysis, and export workflows. | Easier debugging and review |
| Reliability & Errors | Harden validation and error handling across the API and frontend. | Better user feedback |
| Export Reports | Provide CSV export and forensic report generation for verification records. | Shareable outputs |
| Integration Testing | Validate end-to-end workflows across register, analyze, history, and export paths. | Release readiness |

---

## Acceptance Criteria

| Item | Acceptance Criteria |
|------|---------------------|
| Merkle Ledger | Every registration and analysis event is appended to a chained ledger with hash verification and export support. |
| Audit Trail | History views show the full chain of verification events with timestamps and source metadata. |
| Explainable Trust Score | The result screen shows a trust score breakdown that clearly separates pHash and CLIP contributions. |
| UI/UX Improvements | The dashboard is readable on desktop and mobile and presents trust results with clearer hierarchy. |
| Detailed Logging | Logs include request identifiers, verdicts, errors, and key processing steps. |
| Reliability & Errors | Invalid inputs return helpful messages and do not break normal workflows. |
| Export Reports | Users can export verification records in CSV or report format from the UI or API. |
| Integration Testing | Core workflows pass integration tests before sprint close. |

---

## Test Cases

| Test Case ID | Work Item | Test Description | Expected Result | Status |
|--------------|-----------|------------------|-----------------|--------|
| TC-21 | Merkle Ledger | Register an image and verify the ledger entry is appended with a valid hash chain. | Ledger records a new entry and validation succeeds. | ⏳ Pending |
| TC-22 | Audit Trail | Analyze an image and confirm the history record includes timestamp, result, and provenance data. | History row includes complete audit metadata. | ⏳ Pending |
| TC-23 | Explainable Trust Score | Open the result view after analysis. | Trust score breakdown is visible and understandable. | ⏳ Pending |
| TC-24 | UI/UX Improvements | Load the dashboard on desktop and mobile widths. | Layout remains usable and responsive. | ⏳ Pending |
| TC-25 | Detailed Logging | Trigger a failed request and inspect logs. | Failure is logged with context and no crash occurs. | ⏳ Pending |
| TC-26 | Export Reports | Export verification records as CSV. | File downloads with the expected columns and values. | ⏳ Pending |
| TC-27 | Integration Testing | Run the full register/analyze/history/export flow. | All steps complete successfully. | ⏳ Pending |

| Test Case ID | User Story | Test Description | Expected Result | Actual Result | Status |
|--------------|------------|------------------|-----------------|---------------|--------|
| Test Case ID | Work Item | Test Description | Expected Result | Status |
|--------------|-----------|------------------|-----------------|--------|
| TC-21 | Merkle Ledger | Register an image and verify the ledger entry is appended with a valid hash chain. | Ledger records a new entry and validation succeeds. | ⏳ Pending |
| TC-22 | Audit Trail | Analyze an image and confirm the history record includes timestamp, result, and provenance data. | History row includes complete audit metadata. | ⏳ Pending |
| TC-23 | Explainable Trust Score | Open the result view after analysis. | Trust score breakdown is visible and understandable. | ⏳ Pending |
| TC-24 | UI/UX Improvements | Load the dashboard on desktop and mobile widths. | Layout remains usable and responsive. | ⏳ Pending |
| TC-25 | Detailed Logging | Trigger a failed request and inspect logs. | Failure is logged with context and no crash occurs. | ⏳ Pending |
| TC-26 | Export Reports | Export verification records as CSV. | File downloads with the expected columns and values. | ⏳ Pending |
| TC-27 | Integration Testing | Run the full register/analyze/history/export flow. | All steps complete successfully. | ⏳ Pending |

---

## Presentation Assets

These visuals were extracted from the uploaded PowerPoint and kept local in the wiki so the page can reference them directly.

### Burndown Chart
![Sprint 2 Reference Burndown Chart](assets/sprint2/charts/burndown.png)

*Reference burndown chart from the presentation deck.*

### Completed / Committed Ratio
![Sprint 2 Reference Completed / Committed Ratio](assets/sprint2/charts/committed_ratio.png)

*Reference ratio chart from the presentation deck.*

### Velocity Chart
![Sprint 2 Reference Velocity Chart](assets/sprint2/charts/velocity.png)

*Reference velocity chart from the presentation deck.*

### Current MVP Screenshot
![TrueSight MVP Screenshot](assets/sprint2/screenshots/screenshot-1.png)

*Current frontend state shown in the uploaded presentation.*

---

## Sprint Summary

> _(To be filled in at sprint close)_

| Metric | Planned | Actual |
|--------|---------|--------|
| Story Points Committed | TBD | — |
| Story Points Completed | — | — |
| Completion Rate | — | — |
| Velocity | — | — |
| Sprint Duration | 14 days | — |
| Completed / Committed Ratio | — | — |
| Test Cases Passed | — | — |
| Test Cases Failed | — | — |

**What went well:**
- _(To be completed at retrospective)_

**What could be improved:**
- _(To be completed at retrospective)_

**Action items for Sprint 3:**
- _(To be completed at retrospective)_

---

## Sprint Timeline & Daily Progress

| Day | Date | Activities | Completed Tasks | Team Members |
|-----|------|------------|----------------|--------------|
| 1 | TBD | Sprint planning, backlog review, story point assignment | | All |
| 2 | TBD | Ledger and audit trail design | | |
| 3 | TBD | Explainability and result breakdown implementation | | |
| 4 | TBD | UI/UX updates for dashboard and history views | | |
| 5 | TBD | Logging and export workflow implementation | | |
| 6 | TBD | Reliability hardening and validation | | |
| 7 | TBD | Integration testing and bug fixes | | |
| 8 | TBD | Final testing, PR merges, sprint close prep | | All |

---

## Definition of Done

**Technical Criteria:**
- [ ] All Sprint 2 planned work is implemented and merged to `main`
- [ ] Merkle ledger records all events with correct hash chaining
- [ ] History and export workflows show complete provenance data
- [ ] Trust score breakdown renders correctly on desktop and mobile
- [ ] Integration and system tests pass in CI
- [ ] No critical or major bugs remain open at sprint close

**Quality Criteria:**
- [ ] Every pull request reviewed by at least one team member
- [ ] Logging is structured and useful for debugging and audit review
- [ ] All new endpoints and UI changes documented in the wiki
- [ ] Export and audit outputs are validated against sample records

---

## Team Assignments

| Member | Role | Sprint 2 Responsibilities |
|--------|------|--------------------------|
| **Nikunj** | Backend / DevOps | Merkle ledger, export workflows, deployment support |
| **Deepesh** | ML / AI | Trust score explainability and similarity breakdown |
| **Ayush** | Backend | Audit trail, history enhancements, logging |
| **Manas** | Testing | Integration tests, reliability checks, validation coverage |
| **Parth** | Frontend Lead | UI/UX improvements, results dashboard, history view |

---

## Risks Identified

| Risk | Probability | Impact | Mitigation Strategy |
|------|------------|--------|---------------------|
| Merkle ledger implementation may add complexity to existing write paths | Medium | High | Keep ledger writes isolated and test them early |
| Explainability work may require additional result model changes | Medium | Medium | Lock the score format before UI work begins |
| Export functionality may need new formatting and validation rules | Medium | Medium | Define CSV/report schema before implementation |
| UI polish may expand scope beyond sprint capacity | Medium | Medium | Time-box dashboard changes and prioritize usability |
| Integration testing could surface hidden workflow regressions | Medium | High | Run tests continuously while features are added |

---

## Quick Links

- 📋 [Jira Board](https://nikunjshetye.atlassian.net/jira/software/projects/SCRUM/boards/1)
- ⬅️ [Sprint 1](Sprint-1)
- 🏠 [Home](Home)
- 📊 [Sprint Burndown Charts](Sprint-Burndown-Charts)
- 🐛 [GitHub Issues](https://github.com/NikunjS91/TrueSight/issues)

---

*Sprint In Progress | Based on the Sprint 2 presentation deck*
