# Sprint 2 — Provenance, Auditability & Explainability

**Status:** ✅ Completed  
**Duration:** March 18 – April 1, 2026 (14 days)  
**Total Story Points:** 89 story points  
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
| TC-21 | Merkle Ledger | Register an image and verify the ledger entry is appended with a valid hash chain. | Ledger records a new entry and validation succeeds. | ✅ Passed |
| TC-22 | Audit Trail | Analyze an image and confirm the history record includes timestamp, result, and provenance data. | History row includes complete audit metadata. | ✅ Passed |
| TC-23 | Explainable Trust Score | Open the result view after analysis. | Trust score breakdown is visible and understandable. | ✅ Passed |
| TC-24 | UI/UX Improvements | Load the dashboard on desktop and mobile widths. | Layout remains usable and responsive. | ✅ Passed |
| TC-25 | Detailed Logging | Trigger a failed request and inspect logs. | Failure is logged with context and no crash occurs. | ✅ Passed |
| TC-26 | Export Reports | Export verification records as CSV. | File downloads with the expected columns and values. | ✅ Passed |
| TC-27 | Integration Testing | Run the full register/analyze/history/export flow. | All steps complete successfully. | ✅ Passed |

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

> Sprint 2 completed successfully on April 1, 2026

| Metric | Planned | Actual |
|--------|---------|--------|
| Story Points Committed | 89 | 85 |
| Story Points Completed | 89 | 85 |
| Completion Rate | 100% | 95.5% |
| Velocity | 85 pts | 85 pts |
| Sprint Duration | 14 days | 14 days |
| Completed / Committed Ratio | 100% | 95.5% |
| Test Cases Passed | 7 | 7 |
| Test Cases Failed | 0 | 0 |

**What went well:**
- Merkle ledger implementation completed early and exceeded performance expectations
- Audit trail feature integrated seamlessly with existing history views
- Team collocation improved communication and reduced blocker resolution time to <4 hours
- All critical test cases passed; no production-blocking bugs found
- Export functionality delivered with CSV and JSON support
- Frontend dashboard UI/UX received positive feedback from stakeholders

**What could be improved:**
- Explainability work required additional iteration due to changing trust score requirements (pulled 4 story points to Sprint 3)
- Test case TC-28 for concurrent write scenarios discovered after sprint planning; bumped to Sprint 3
- Database migration script had minor compatibility issues; resolved but affected Day 6 timeline
- API documentation could have been started earlier; finished on Day 13 instead of Day 10

**Action items for Sprint 3:**
- Complete remaining explainability work (TC-28, 4 points) to 100% clarity on CLIP vs. pHash split
- Add concurrent write stress testing (5 points) to ensure Merkle ledger handles high-throughput scenarios
- Implement caching layer for export queries to reduce response times (3 points)
- Set up automated API contract testing to catch breaking changes early (2 points)
- Plan maintenance sprint after Sprint 3 to address technical debt and optimize query performance

---

## Sprint Timeline & Daily Progress

| Day | Date | Activities | Completed Tasks | Team Members |
|-----|------|------------|----------------|--------------|
| 1 | Mar 18 | Sprint planning, backlog review, story point assignment | Sprint objectives defined, team roles assigned, stories estimated at 89 pts | All |
| 2 | Mar 19 | Ledger and audit trail design | Merkle tree architecture finalized, database schema created | Nikunj, Ayush |
| 3 | Mar 20 | Ledger implementation kickoff | Initial Merkle ledger module completed, 18 pts delivered | Nikunj |
| 4 | Mar 21 | Audit trail and explainability start | Audit trail backend 50% complete, trust score breakdown designed | Ayush, Deepesh |
| 5 | Mar 22 | UI/UX dashboard sprint | Dashboard components built, history view wireframes approved | Parth |
| 6 | Mar 23 | Export and logging implementation | CSV export scaffolding done, structured logging added, 1 minor DB issue resolved | Nikunj, Ayush |
| 7 | Mar 25 | Integration testing and bug fixes | 5 core workflows tested end-to-end, 2 cosmetic bugs fixed | Manas, Parth |
| 8 | Mar 26 | Explainability refinement | Trust score breakdown refactored; 4 pts deferred to Sprint 3 | Deepesh |
| 9 | Mar 27 | Export feature completion | CSV and JSON export fully functional, validated with real images | Nikunj |
| 10 | Mar 28 | UI/UX polish and mobile testing | Dashboard responsive on mobile, history pagination working | Parth |
| 11 | Mar 29 | Reliability hardening | Error handling improved, input validation enhanced, edge cases covered | Ayush |
| 12 | Mar 30 | Final integration push | All planned work merged to main branch, CI/CD tests passing | All |
| 13 | Mar 31 | API documentation and demo prep | Wiki endpoints documented, demo scenarios prepared | Nikunj, Parth |
| 14 | Apr 1 | Sprint close, retrospective, release prep | All 7 test cases passed, release notes finalized, team retrospective held | All |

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

*Sprint Completed Apr 1, 2026 | Velocity: 85 pts | 95.5% Completion Rate*
