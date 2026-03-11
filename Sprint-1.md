# Sprint 1 - Core MVP Development

**Status:** 🔄 In Progress
**Duration:** March 4 – March 18, 2026 (14 days)
**Total Story Points:** 21
**Sprint Goal:** Build core image registration and analysis pipeline with pHash, CLIP embeddings, SQLite storage, and automated API tests.

---

## Sprint Objectives

### Primary Goals
- [ ] Complete user stories US-1 through US-6 (see table below)
- [ ] Stand up Dockerized development environment for backend & frontend
- [ ] Implement perceptual hashing (pHash) and CLIP embedding services
- [ ] Develop and test FastAPI endpoints for image registration and analysis
- [ ] Establish SQLite schema with storage and history support
- [ ] Write automated backend API tests to validate all endpoints

---

## User Stories

| Story ID | Title | Description | Points | Assignee | Status |
|----------|-------|-------------|--------|----------|--------|
| [SCRUM-5](https://nikunjshetye.atlassian.net/browse/SCRUM-5) / US-1 | Image Registration | As a user, I want to register an image into the provenance ledger so that its authenticity can be verified in the future. | 3 | Nikunj | ⏳ To Do |
| [SCRUM-6](https://nikunjshetye.atlassian.net/browse/SCRUM-6) / US-2 | Image Analysis | As a user, I want to upload an image and receive a trust score so that I can determine whether it has been manipulated. | 5 | Nikunj + Deepesh | ⏳ To Do |
| [SCRUM-7](https://nikunjshetye.atlassian.net/browse/SCRUM-7) / US-3 | SQLite Storage + History | As a user, I want my registration and analysis history stored persistently so that I can review past results at any time. | 2 | Ayush | ⏳ To Do |
| [SCRUM-8](https://nikunjshetye.atlassian.net/browse/SCRUM-8) / US-4 | Hamming Distance | As a developer, I want pHash Hamming distance computed between images so that visual similarity can be quantified efficiently. | 3 | Deepesh | ⏳ To Do |
| [SCRUM-9](https://nikunjshetye.atlassian.net/browse/SCRUM-9) / US-5 | Image Classification | As a user, I want CLIP-based neural embeddings used in analysis so that semantically similar but visually altered images are detected. | 3 | Deepesh | ⏳ To Do |
| [SCRUM-10](https://nikunjshetye.atlassian.net/browse/SCRUM-10) / US-6 | Backend API Testing | As a developer, I want automated pytest tests covering all API endpoints so that regressions are caught before merging. | 5 | Manas | ⏳ To Do |

**Total: 21 story points**

---

## Acceptance Criteria

### US-1 — Image Registration
- [ ] `POST /register` accepts a valid image file and returns HTTP 200
- [ ] Response includes `content_sha256`, `phash`, and `merkle_root`
- [ ] Image record is persisted to the SQLite registrations table
- [ ] Duplicate registration of the same image returns provenance-verified flag

### US-2 — Image Analysis
- [ ] `POST /analyze` accepts a valid image file and returns HTTP 200
- [ ] Response includes `score.trust` (0–1 float) and `score.verdict` string
- [ ] Both `matches.best_phash` and `matches.best_embedding` fields are present
- [ ] Trust score >= 0.70 for a previously registered original image

### US-3 — SQLite Storage + History
- [ ] `GET /history/analyses?limit=N` returns last N analysis records
- [ ] `GET /history/registrations?limit=N` returns last N registration records
- [ ] Schema includes `id`, `timestamp`, `sha256`, `phash`, `trust_score` columns
- [ ] Both endpoints return valid JSON with an `items` array

### US-4 — Hamming Distance
- [ ] pHash produces a 64-bit hex string for any valid JPEG/PNG input
- [ ] Hamming distance = 0 for identical images
- [ ] Hamming distance >= 10 for clearly different images
- [ ] Function handles edge cases: corrupt file, zero-byte file

### US-5 — Image Classification
- [ ] CLIP model loads successfully on container startup
- [ ] Embedding output is a 512-dimensional float vector
- [ ] Cosine similarity >= 0.90 for identical images
- [ ] Cosine similarity < 0.50 for semantically unrelated images

### US-6 — Backend API Testing
- [ ] pytest suite covers `/register`, `/analyze`, `/history/analyses`, `/history/registrations`
- [ ] Tests achieve >= 80% backend code coverage (measured via `pytest-cov`)
- [ ] CI pipeline runs tests on every pull request to `main`
- [ ] All tests pass in < 60 seconds on a cold Docker build

---

## Test Cases

| Test Case ID | User Story | Test Description | Expected Result | Actual Result | Status |
|--------------|------------|------------------|-----------------|---------------|--------|
| TC-01 | US-2 | Upload a known original image and run `/analyze` | Trust score >= 70%, verdict "Likely Real" | — | ⏳ Pending |
| TC-02 | US-2 | Upload a heavily edited/AI-generated image | Trust score < 45%, verdict "Likely AI / Manipulated" | — | ⏳ Pending |
| TC-03 | US-1 + US-2 | Register image then re-analyze the same image | Provenance verified flag = true, trust boosted | — | ⏳ Pending |
| TC-04 | US-4 | Compute pHash of identical image twice | Hamming distance = 0 | — | ⏳ Pending |
| TC-05 | US-4 | Compute pHash of two completely different images | Hamming distance >= 10 | — | ⏳ Pending |
| TC-06 | US-5 | Generate CLIP embedding for a valid image | 512-dimensional float vector returned | — | ⏳ Pending |
| TC-07 | US-5 | Compare CLIP embeddings of identical images | Cosine similarity >= 0.90 | — | ⏳ Pending |
| TC-08 | US-3 | Call `/history/analyses` after 3 analyses | Returns 3 records with correct fields | — | ⏳ Pending |
| TC-09 | US-3 | Call `/history/registrations` with `limit=2` | Returns exactly 2 most-recent registrations | — | ⏳ Pending |
| TC-10 | US-6 | Submit `/register` with no file attached | HTTP 422 Unprocessable Entity returned | — | ⏳ Pending |
| TC-11 | US-6 | Submit `/analyze` with a non-image file (e.g. `.txt`) | HTTP 400 or 422 with descriptive error message | — | ⏳ Pending |
| TC-12 | US-1 | Register same image twice | Second call returns provenance-verified response, no duplicate DB row | — | ⏳ Pending |

---

## Sprint Timeline & Daily Progress

| Day | Date | Activities | Completed Tasks | Team Members |
|-----|------|------------|----------------|--------------|
| 1 | Mar 4 | Sprint kickoff, task assignment, repo setup | | All |
| 2 | Mar 5 | | | |
| 3 | Mar 6 | | | |
| 4 | Mar 7 | | | |
| 5 | Mar 8 | | | |
| 6 | Mar 9 | | | |
| 7 | Mar 10 | | | |
| 8 | Mar 11 | | | |
| 9 | Mar 12 | | | |
| 10 | Mar 13 | | | |
| 11 | Mar 14 | | | |
| 12 | Mar 15 | | | |
| 13 | Mar 16 | | | |
| 14 | Mar 17 | Final testing, PR merges, sprint close prep | | All |

---

## Sprint Charts

### Burndown Chart
![Sprint 1 Burndown Chart](https://github.com/NikunjS91/TrueSight/wiki/assets/sprint1/graphs/burndown.jpeg)

*Tracks remaining story points day-by-day across the 14-day sprint.*

### Velocity Chart
![Sprint 1 Velocity Chart](https://github.com/NikunjS91/TrueSight/wiki/assets/sprint1/graphs/velocity.jpeg)

*Compares story points committed vs. completed for Sprint 1.*

### Stories Completed vs. Not Completed
![Sprint 1 Pie Chart](https://github.com/NikunjS91/TrueSight/wiki/assets/sprint1/graphs/committed%20ratio.jpeg)

*Proportion of user stories completed by sprint end.*

---

## Sprint Summary

> *(To be filled in at sprint close — March 18, 2026)*

| Metric | Planned | Actual |
|--------|---------|--------|
| Story Points Committed | 21 | — |
| Story Points Completed | — | — |
| Velocity | — | — |
| Test Coverage | >= 80% | — |
| PRs Merged | — | — |
| Bugs Found | — | — |
| Bugs Closed | — | — |

**What went well:**
- *(To be completed at retrospective)*

**What could be improved:**
- *(To be completed at retrospective)*

**Action items for Sprint 2:**
- *(To be completed at retrospective)*

---

## Definition of Done

**Technical Criteria:**
- [ ] All six user stories implemented and merged to `main`
- [ ] Docker Compose brings up both services without errors
- [ ] Backend API endpoints return expected JSON responses
- [ ] pHash generates correct 64-bit hashes for sample images
- [ ] CLIP model loads and generates 512-dimensional embeddings
- [ ] SQLite tables created with proper schema; history queries work
- [ ] Automated tests achieve >= 80% backend code coverage

**Quality Criteria:**
- [ ] Every pull request reviewed by at least one team member
- [ ] No critical or major bugs open at sprint close
- [ ] Linting enforced (black / isort / flake8) on all Python files
- [ ] New endpoints and schema changes documented in Wiki

---

## Team Assignments

| Member | Role | Sprint 1 Responsibilities |
|--------|------|--------------------------|
| **Nikunj** | Backend / DevOps | US-1 Image Registration, Docker setup, FastAPI scaffolding |
| **Deepesh** | ML / AI | US-2 Image Analysis, US-4 Hamming Distance, US-5 Image Classification |
| **Ayush** | Backend | US-3 SQLite Storage + History, database schema, CRUD operations |
| **Manas** | Testing | US-6 Backend API Testing, pytest setup, test coverage |
| **Parth** | Frontend (Lead) | Project coordination, frontend-backend integration support |

---

## Risks Identified

| Risk | Probability | Impact | Mitigation Strategy |
|------|------------|--------|---------------------|
| CLIP model download & first-load time (~600 MB) | Medium | Medium | Pre-download and cache in Docker volume before Day 1 |
| Integration bugs between pHash & CLIP results | Medium | High | Define clear function interfaces; add unit tests immediately |
| Database schema changes mid-sprint | Low | Medium | Finalize schema by Day 3; use migrations if changes needed |
| Insufficient test coverage by sprint end | Medium | High | Dedicate Days 11-14 to testing; Manas leads from Day 1 |
| CLIP model memory footprint in container | Medium | Medium | Profile early; cap container memory in docker-compose.yml |

---

## Sprint 2 Preview

*Details to be fleshed out once Sprint 1 completes.*

**Likely focus:** Merkle ledger integration, results dashboard, React frontend polish, performance tuning.

---

## Quick Links

- 📋 [Jira Board](https://nikunjshetye.atlassian.net/jira/software/projects/SCRUM/boards/1)
- ⬅️ [Sprint 0 Retrospective](Sprint-0)
- 🏠 [Home](Home)
- 📊 [Sprint Burndown Charts](Sprint-Burndown-Charts)
- 🐛 [GitHub Issues](https://github.com/NikunjS91/TrueSight/issues)

---

*Sprint In Progress | Started: March 4, 2026*
