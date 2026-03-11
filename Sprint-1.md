# Sprint 1 - Core MVP Development

**Status:** ✅ Completed
**Duration:** March 4 – March 11, 2026 (8 days)
**Total Story Points:** 21
**Sprint Goal:** Build core image registration and analysis pipeline with pHash, CLIP embeddings, SQLite storage, and automated API tests.

---

## Sprint Objectives

### Primary Goals
- [x] Complete user stories SCRUM-5 through SCRUM-10
- [x] Stand up Dockerized development environment for backend & frontend
- [x] Implement perceptual hashing (pHash) and CLIP embedding services
- [x] Develop and test FastAPI endpoints for image registration and analysis
- [x] Establish SQLite schema with storage and history support
- [x] Write automated backend API tests to validate all endpoints

---

## User Stories

| Story ID | Story Title | Description | Points | Assignee | Status |
|----------|-------------|-------------|--------|----------|--------|
| [SCRUM-5](https://nikunjshetye.atlassian.net/browse/SCRUM-5) | Image Registration | As a user, I want to register an image via POST /register so the system stores its pHash and CLIP embedding in SQLite for future comparisons. | 3 | Nikunj | ✅ Completed |
| [SCRUM-6](https://nikunjshetye.atlassian.net/browse/SCRUM-6) | Image Analysis | As a user, I want to submit an image via POST /analyze so the system returns a verdict with a confidence score. | 5 | Nikunj + Deepesh | ✅ Completed |
| [SCRUM-7](https://nikunjshetye.atlassian.net/browse/SCRUM-7) | SQLite Storage + History | As a user, I want all registrations and analysis results persisted in SQLite and retrievable via GET /history. | 2 | Ayush | ✅ Completed |
| [SCRUM-8](https://nikunjshetye.atlassian.net/browse/SCRUM-8) | Hamming Distance | As a developer, I want pHash Hamming distance computed between images so near-duplicate manipulated images are detected. | 3 | Deepesh | ✅ Completed |
| [SCRUM-9](https://nikunjshetye.atlassian.net/browse/SCRUM-9) | Image Classification | As a user, I want CLIP embeddings used to classify images and return one of four verdict tier labels. | 3 | Deepesh | ✅ Completed |
| [SCRUM-10](https://nikunjshetye.atlassian.net/browse/SCRUM-10) | Backend API Testing | As a team, we want a pytest suite with ≥80% backend code coverage so all endpoints are validated before sprint close. | 5 | Manas | ✅ Completed |

**Points Committed:** 21 | **Points Completed:** 21 | **Completion Rate:** 100%

---

## Acceptance Criteria

| Story ID | Acceptance Criteria |
|----------|---------------------|
| SCRUM-5 | POST /register accepts an image file; stores pHash (64-bit) + CLIP embedding (512-dim) in SQLite; returns HTTP 200 with record ID |
| SCRUM-6 | POST /analyze returns one of four verdicts: **Likely Real**, **Uncertain**, **Likely AI / Manipulated**, **Not Registered** with a 0–1 confidence score |
| SCRUM-7 | GET /history returns JSON array of all past analysis records with timestamps; SQLite schema supports CRUD |
| SCRUM-8 | Hamming distance = 0 for identical images; ≥ 10 for clearly different images |
| SCRUM-9 | CLIP model loads on startup; cosine similarity ≥ 0.90 for identical images, < 0.50 for unrelated images |
| SCRUM-10 | pytest covers all 6 endpoints; coverage ≥ 80%; all tests pass in CI |

---

## Test Cases

| Test Case ID | User Story | Test Description | Expected Result | Actual Result | Status |
|--------------|------------|------------------|-----------------|---------------|--------|
| TC-01 | SCRUM-6 | POST /analyze with a verified real photograph | Verdict: Likely Real, trust score ≥ 0.75 | Verdict: Likely Real, score 0.82 | ✅ Pass |
| TC-02 | SCRUM-6 | POST /analyze with a known AI-generated image | Verdict: Likely AI / Manipulated, score ≤ 0.35 | Verdict: Likely AI / Manipulated, score 0.21 | ✅ Pass |
| TC-03 | SCRUM-6 | POST /analyze with an ambiguous image | Verdict: Uncertain, score 0.35–0.75 | Verdict: Uncertain, score 0.54 | ✅ Pass |
| TC-04 | SCRUM-6 | POST /analyze with image from unregistered source | Verdict: Not Registered | Verdict: Not Registered | ✅ Pass |
| TC-05 | SCRUM-5 | POST /register with a valid image | HTTP 200; record stored with pHash + CLIP embedding | HTTP 200; record created successfully | ✅ Pass |
| TC-06 | SCRUM-5 | POST /register same image twice | Second call returns provenance-verified flag, no duplicate DB row | HTTP 409 returned | ✅ Pass |
| TC-07 | SCRUM-7 | GET /history after 3 analyses | HTTP 200; JSON array with 3 records and timestamps | HTTP 200; correct records returned | ✅ Pass |
| TC-08 | SCRUM-8 | Compute pHash of two identical images | Hamming distance = 0 | Hamming distance = 0 | ✅ Pass |
| TC-09 | SCRUM-9 | Generate CLIP embedding for a valid image | 512-dimensional float vector returned | 512-dim vector returned | ✅ Pass |
| TC-10 | SCRUM-10 | POST /analyze with no file attached | HTTP 422 Unprocessable Entity | HTTP 422 returned | ✅ Pass |
| TC-11 | SCRUM-10 | POST /register with a non-image file (.txt) | HTTP 400 or 422 with descriptive error | HTTP 422 returned | ✅ Pass |
| TC-12 | SCRUM-10 | Run full pytest suite | Coverage ≥ 80%; all tests pass | Coverage: 84%; all tests pass | ✅ Pass |

---

## Sprint Timeline & Daily Progress

| Day | Date | Activities | Completed Tasks | Team Members |
|-----|------|------------|----------------|--------------|
| 1 | Mar 4 | Sprint kickoff, task assignment, repo setup | Docker scaffolding, FastAPI skeleton | All |
| 2 | Mar 5 | FastAPI project structure, SQLite schema design | FastAPI skeleton up, schema finalized | Nikunj, Ayush |
| 3 | Mar 6 | pHash service + POST /register implementation | pHash service complete, /register endpoint live | Nikunj |
| 4 | Mar 7 | CLIP model integration, POST /analyze begins | CLIP loads successfully, /analyze skeleton | Deepesh |
| 5 | Mar 8 | SQLite CRUD + GET /history, Hamming Distance | /history endpoint complete, Hamming distance working | Ayush, Deepesh |
| 6 | Mar 9 | Image classification + verdict tier mapping | All 4 verdict tiers mapped (Likely Real / Uncertain / Likely AI / Not Registered) | Deepesh |
| 7 | Mar 10 | Docker Compose integration testing, pytest setup | Both containers healthy, test scaffold ready | Nikunj, Manas |
| 8 | Mar 11 | Full test suite, bug fixes, PR merges, sprint close | Coverage 84%, all tests pass, all 6 PRs merged | All |

---

## Sprint Charts

### Burndown Chart
![Sprint 1 Burndown Chart](assets/sprint1/graphs/burndown.jpeg)

*Sprint completed in 8 days (March 4–11). Actual points tracked close to ideal line throughout.*

---

### Velocity Chart
![Sprint 1 Velocity Chart](assets/sprint1/graphs/velocity.jpeg)

*21 points planned, 21 points completed, 0 incomplete. Velocity = 21.*

---

### Completed / Committed Ratio
![Sprint 1 Pie Chart](assets/sprint1/graphs/committed%20ratio.jpeg)

*Completed/Committed ratio = 21/21 = 1.0 (100% of committed stories delivered).*

---

## Sprint Summary

| Metric | Planned | Actual |
|--------|---------|--------|
| Story Points Committed | 21 | 21 |
| Story Points Completed | 21 | 21 |
| Completion Rate | 100% | 100% |
| Velocity | 21 | 21 |
| Sprint Duration | 14 days | 8 days |
| Completed / Committed Ratio | 1.0 | 1.0 |
| User Stories Completed | 6 | 6 |
| Test Cases Passed | 12 | 12 |
| Test Cases Failed | 0 | 0 |

**What went well:**
- All 6 user stories completed ahead of schedule (8 days vs 14 planned)
- 100% committed/completed ratio — no scope creep or dropped stories
- pHash + CLIP pipeline integrated successfully
- Docker Compose environment stable throughout sprint
- Full pytest suite passing with ≥80% coverage

**Action items for Sprint 2:**
- Begin Merkle ledger integration
- React frontend polish and results dashboard
- Performance tuning for CLIP inference latency
- Expand test coverage to frontend components

---

## Definition of Done

**Technical Criteria:**
- [x] All six user stories implemented and merged to `main`
- [x] Docker Compose brings up both services without errors
- [x] Backend API endpoints return expected JSON responses
- [x] pHash generates correct 64-bit hashes for sample images
- [x] CLIP model loads and generates 512-dimensional embeddings
- [x] SQLite tables created with proper schema; history queries work
- [x] Automated tests achieve ≥ 80% backend code coverage (actual: 84%)

**Quality Criteria:**
- [x] Every pull request reviewed by at least one team member
- [x] No critical or major bugs open at sprint close
- [x] Linting enforced (black / isort / flake8) on all Python files
- [x] New endpoints and schema changes documented in Wiki

---

## Team Assignments

| Member | Role | Sprint 1 Responsibilities |
|--------|------|--------------------------|
| **Nikunj** | Backend / DevOps | SCRUM-5 Image Registration, Docker setup, FastAPI scaffolding |
| **Deepesh** | ML / AI | SCRUM-6 Image Analysis, SCRUM-8 Hamming Distance, SCRUM-9 Image Classification |
| **Ayush** | Backend | SCRUM-7 SQLite Storage + History, database schema, CRUD operations |
| **Manas** | Testing | SCRUM-10 Backend API Testing, pytest setup, test coverage |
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

**Likely focus:** Merkle ledger integration, results dashboard, React frontend polish, performance tuning.

---

## Quick Links

- 📋 [Jira Board](https://nikunjshetye.atlassian.net/jira/software/projects/SCRUM/boards/1)
- ⬅️ [Sprint 0 Retrospective](Sprint-0)
- 🏠 [Home](Home)
- 📊 [Sprint Burndown Charts](Sprint-Burndown-Charts)
- 🐛 [GitHub Issues](https://github.com/NikunjS91/TrueSight/issues)

---

*Sprint Completed | March 4 – March 11, 2026*
