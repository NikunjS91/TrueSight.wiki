# Sprint 1 - Core MVP Development

**Status:** 🔄 In Progress  
**Duration:** March 4 - March 18, 2026 (14 days)  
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

| Story ID | Description | Points | Assignee | Status |
|----------|-------------|--------|----------|--------|
| [SCRUM-5](https://nikunjshetye.atlassian.net/browse/SCRUM-5) / US-1 | Image Registration | 3 | Nikunj | ⏳ To Do |
| [SCRUM-6](https://nikunjshetye.atlassian.net/browse/SCRUM-6) / US-2 | Image Analysis | 5 | Nikunj + Deepesh | ⏳ To Do |
| [SCRUM-7](https://nikunjshetye.atlassian.net/browse/SCRUM-7) / US-3 | SQLite Storage + History | 2 | Ayush | ⏳ To Do |
| [SCRUM-8](https://nikunjshetye.atlassian.net/browse/SCRUM-8) / US-4 | Hamming Distance | 3 | Deepesh | ⏳ To Do |
| [SCRUM-9](https://nikunjshetye.atlassian.net/browse/SCRUM-9) / US-5 | Image Classification | 3 | Deepesh | ⏳ To Do |
| [SCRUM-10](https://nikunjshetye.atlassian.net/browse/SCRUM-10) / US-6 | Backend API Testing | 5 | Manas | ⏳ To Do |

**Total: 21 story points**

---

## Sprint Timeline & Daily Progress

| Day | Date | Activities | Completed Tasks | Team Members |
|-----|------|------------|----------------|--------------|
| 1 | Mar 4 | Sprint kickoff, task assignment | | All |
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
| 14 | Mar 17 | | | |
| 15 | Mar 18 | Sprint close, retrospective prep | | All |

---

## Definition of Done

**Technical Criteria:**
- [ ] All six user stories implemented and merged to `main`
- [ ] Docker Compose brings up both services without errors
- [ ] Backend API endpoints return expected JSON responses
- [ ] pHash generates correct 64-bit hashes for sample images
- [ ] CLIP model loads and generates 512-dimensional embeddings
- [ ] SQLite tables created with proper schema; history queries work
- [ ] Automated tests achieve >=80% backend code coverage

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

## Sprint 1 Burndown Chart

*(See [Sprint Burndown Charts](Sprint-Burndown-Charts) page for visualizations and daily updates.)*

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
