# Sprint 2 — Merkle Ledger, Frontend Polish & Performance

**Status:** 🔄 In Progress  
**Duration:** March 18 – April 1, 2026 (14 days)  
**Total Story Points:** _(TBD at sprint planning)_  
**Sprint Goal:** Integrate Merkle ledger for tamper-proof provenance, polish the React frontend results dashboard, and optimize CLIP inference performance.

---

## Sprint Objectives

### Primary Goals
- [ ] Implement Merkle Tree ledger integration for cryptographic audit trail
- [ ] Build React frontend results dashboard with trust score visualization
- [ ] Optimize CLIP model inference latency
- [ ] Add JWT-based authentication for API endpoints
- [ ] Expand test coverage to frontend components
- [ ] Deploy staging environment

---

## User Stories

| Story ID | Story Title | Description | Points | Assignee | Status |
|----------|-------------|-------------|--------|----------|--------|
| SCRUM-11 | Merkle Ledger Integration | As a user, I want every image registration and analysis recorded in a tamper-proof Merkle ledger so provenance is cryptographically verifiable. | — | TBD | ⏳ To Do |
| SCRUM-12 | Results Dashboard | As a user, I want a React dashboard showing trust score, verdict, and detection breakdown so results are easy to understand. | — | TBD | ⏳ To Do |
| SCRUM-13 | Trust Score Visualization | As a user, I want the trust score displayed as a visual gauge/meter so I can instantly understand the authenticity level. | — | TBD | ⏳ To Do |
| SCRUM-14 | CLIP Performance Optimization | As a developer, I want CLIP inference time reduced to < 2 seconds per image so the system is responsive for end users. | — | TBD | ⏳ To Do |
| SCRUM-15 | Analysis History UI | As a user, I want to browse my past analysis history in the frontend so I can review previous results. | — | TBD | ⏳ To Do |
| SCRUM-16 | Frontend Test Coverage | As a team, we want frontend component tests so UI regressions are caught before merging. | — | TBD | ⏳ To Do |

**Total: TBD story points** _(to be finalized at sprint planning on March 18)_

---

## Acceptance Criteria

| Story ID | Acceptance Criteria |
|----------|---------------------|
| SCRUM-11 | Every POST /register and POST /analyze call is recorded in ledger.jsonl with SHA-256 hash linked to previous entry; GET /export/ledger returns full audit trail |
| SCRUM-12 | React dashboard renders verdict, trust score (0–100), and per-method breakdown (CLIP score, pHash score, ledger presence) |
| SCRUM-13 | Trust score displayed as animated gauge; color-coded green (≥85) / yellow (70–84) / red (<70) |
| SCRUM-14 | POST /analyze responds in < 2 seconds on standard hardware after model warm-up |
| SCRUM-15 | Frontend /history page fetches and paginates GET /analyses; shows timestamp, verdict, thumbnail |
| SCRUM-16 | Vitest/React Testing Library suite covers all dashboard components; ≥70% frontend coverage |

---

## Test Cases

| Test Case ID | User Story | Test Description | Expected Result | Actual Result | Status |
|--------------|------------|------------------|-----------------|---------------|--------|
| TC-13 | SCRUM-11 | Register image and verify ledger entry created | ledger.jsonl has new entry with correct hash | — | ⏳ Pending |
| TC-14 | SCRUM-11 | Tamper with ledger and verify integrity check fails | GET /export/ledger returns integrity error | — | ⏳ Pending |
| TC-15 | SCRUM-12 | Load results dashboard after analysis | Dashboard renders verdict and all score fields | — | ⏳ Pending |
| TC-16 | SCRUM-13 | Trust score ≥ 85 displays green gauge | Gauge color = green | — | ⏳ Pending |
| TC-17 | SCRUM-13 | Trust score < 70 displays red gauge | Gauge color = red | — | ⏳ Pending |
| TC-18 | SCRUM-14 | POST /analyze response time after warm-up | Response time < 2000ms | — | ⏳ Pending |
| TC-19 | SCRUM-15 | Load /history with 5 past analyses | All 5 records displayed with correct timestamps | — | ⏳ Pending |
| TC-20 | SCRUM-16 | Run frontend test suite | ≥70% component coverage; all tests pass | — | ⏳ Pending |

---

## Sprint Charts

### Burndown Chart
> _(To be added during sprint)_

![Sprint 2 Burndown Chart](assets/sprint2/graphs/burndown.jpeg)

---

### Velocity Chart
> _(To be added at sprint close)_

![Sprint 2 Velocity Chart](assets/sprint2/graphs/velocity.jpeg)

---

### Completed / Committed Ratio
> _(To be added at sprint close)_

![Sprint 2 Pie Chart](assets/sprint2/graphs/committed_ratio.jpeg)

---

## Sprint Summary

> _(To be filled in at sprint close — April 1, 2026)_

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
| 1 | Mar 18 | Sprint planning, story point assignment | | All |
| 2 | Mar 19 | | | |
| 3 | Mar 20 | | | |
| 4 | Mar 21 | | | |
| 5 | Mar 22 | | | |
| 6 | Mar 23 | | | |
| 7 | Mar 24 | | | |
| 8 | Mar 25 | | | |
| 9 | Mar 26 | | | |
| 10 | Mar 27 | | | |
| 11 | Mar 28 | | | |
| 12 | Mar 29 | | | |
| 13 | Mar 31 | | | |
| 14 | Apr 1 | Final testing, PR merges, sprint close prep | | All |

---

## Definition of Done

**Technical Criteria:**
- [ ] All Sprint 2 user stories implemented and merged to `main`
- [ ] Merkle ledger records all events with correct SHA-256 chain
- [ ] React dashboard renders correctly on desktop and mobile
- [ ] CLIP inference < 2 seconds after model warm-up
- [ ] Frontend + backend tests pass in CI
- [ ] No critical or major bugs open at sprint close

**Quality Criteria:**
- [ ] Every pull request reviewed by at least one team member
- [ ] Frontend coverage ≥ 70%
- [ ] All new API endpoints documented in Wiki
- [ ] Staging environment deployed and accessible

---

## Team Assignments

| Member | Role | Sprint 2 Responsibilities |
|--------|------|--------------------------|
| **Nikunj** | Backend / DevOps | SCRUM-11 Merkle Ledger, staging deployment, CI/CD |
| **Deepesh** | ML / AI | SCRUM-14 CLIP optimization, model caching |
| **Ayush** | Backend | SCRUM-15 History API, pagination, export endpoints |
| **Manas** | Testing | SCRUM-16 Frontend tests, Vitest setup, CI integration |
| **Parth** | Frontend Lead | SCRUM-12 Results Dashboard, SCRUM-13 Trust Score Visualization |

---

## Risks Identified

| Risk | Probability | Impact | Mitigation Strategy |
|------|------------|--------|---------------------|
| Merkle ledger state corruption on concurrent writes | Low | High | Use write locks; test with concurrent requests |
| CLIP optimization may require model quantization | Medium | Medium | Evaluate ONNX export and int8 quantization early |
| React dashboard complexity causing scope creep | Medium | Medium | Lock UI wireframes by Day 2 before coding begins |
| Frontend test setup unfamiliar to team | Medium | Low | Manas to create test scaffold by Day 3 |
| Staging deployment blocked by infra access | Low | Medium | Nikunj to set up cloud instance by Day 1 |

---

## Quick Links

- 📋 [Jira Board](https://nikunjshetye.atlassian.net/jira/software/projects/SCRUM/boards/1)
- ⬅️ [Sprint 1 (Completed)](Sprint-1)
- 🏠 [Home](Home)
- 📊 [Sprint Burndown Charts](Sprint-Burndown-Charts)
- 🐛 [GitHub Issues](https://github.com/NikunjS91/TrueSight/issues)

---

*Sprint In Progress | Started: March 18, 2026*
