# Sprint 2 — CLIP Integration & Hybrid Scoring

**Status:** ✅ Completed
**Total Story Points:** 26 story points
**Sprint Goal:** Enhance TrueSight beyond the basic pHash MVP by adding CLIP-based semantic similarity, hybrid scoring, improved classification, and API enhancements.

---

## Sprint Objectives

### Primary Goals
- [ ] Extract CLIP (ViT-B-32) neural embeddings from uploaded images
- [ ] Compute semantic similarity using cosine similarity
- [ ] Combine pHash and CLIP results for hybrid similarity scoring
- [ ] Improve image classification (Exact Match, Near Duplicate, Semantically Similar, Different)
- [ ] Display enhanced trust score with semantic contribution
- [ ] Update API to return CLIP and hybrid results
- [ ] Update SQLite schema and history to store semantic similarity metrics
- [ ] Perform end-to-end testing for integrated system behavior

---

## Epics

| Jira ID | Epic Name | Description |
|---------|-----------|-------------|
| SCRUM-56 | CLIP Embedding & Semantic Similarity | CLIP-based image embedding extraction and cosine similarity for semantic verification. |
| SCRUM-57 | Hybrid Scoring & Classification | Hybrid pHash + CLIP scoring and enhanced image classification categories. |
| SCRUM-58 | API Enhancement & Storage | API updates for CLIP/hybrid results, SQLite schema updates, history enhancements. |

---

## Sprint 2 Backlog

| Jira ID | Story | Points | Epic | Assignee | Status |
|---------|-------|--------|------|----------|--------|
| SCRUM-59 | US-7: CLIP Embedding Extraction | 5 | SCRUM-56 | Ayush | Done |
| SCRUM-60 | US-8: Semantic Similarity using Cosine Similarity | 5 | SCRUM-56 | Ayush | Done |
| SCRUM-61 | US-9: Hybrid Similarity Model | 4 | SCRUM-57 | Deepesh | Done |
| SCRUM-62 | US-10: Enhanced Image Classification | 3 | SCRUM-57 | Deepesh | Done |
| SCRUM-63 | US-11: Trust Score Enhancement | 3 | SCRUM-57 | Deepesh | Done |
| SCRUM-64 | US-12: API Enhancement (CLIP + Hybrid Output) | 3 | SCRUM-58 | Nikunj | Done |
| SCRUM-65 | US-13: SQLite Update + History Enhancement | 3 | SCRUM-58 | Nikunj | Done |

**Total: 7 stories, 26 story points, All completed**

---

## Acceptance Criteria

| Story | Acceptance Criteria |
|-------|---------------------|
| US-7: CLIP Embedding Extraction | Generate embeddings for valid JPG/PNG; error for unsupported types; consistent embeddings for same image; no system failure |
| US-8: Semantic Similarity | High cosine similarity for related images; low for unrelated; correct score range; handles multiple comparisons |
| US-9: Hybrid Similarity Model | Both pHash and CLIP scores computed; hybrid score calculated; output reflects combined result; no conflicts |
| US-10: Enhanced Classification | Show Exact Match, Near Duplicate, Semantically Similar, Different based on scores |
| US-11: Trust Score Enhancement | Trust score includes both pHash and CLIP; updates correctly; consistent across runs; included in response |
| US-12: API Enhancement | Returns pHash similarity, cosine similarity, hybrid score; includes classification; handles invalid requests; no breaking changes |
| US-13: SQLite Update | Stores CLIP embeddings and cosine scores; history displays both; records saved correctly; no data loss from Sprint 1 |

---

## Test Cases

**Total Test Cases: 22 — All Pass**

### CLIP Embeddings (TC-01 to TC-04)

| Jira ID | TC ID | Test Description | Assignee | Result |
|---------|-------|-----------------|----------|--------|
| SCRUM-66 | TC-01 | Generate embeddings for valid JPG/PNG image | Manas | Pass |
| SCRUM-67 | TC-02 | Reject unsupported file types for embedding | Manas | Pass |
| SCRUM-68 | TC-03 | Handle embedding generation with no file selected | Manas | Pass |
| SCRUM-69 | TC-04 | Consistent embeddings for same image | Manas | Pass |

### Semantic Similarity — Cosine (TC-05 to TC-08)

| Jira ID | TC ID | Test Description | Assignee | Result |
|---------|-------|-----------------|----------|--------|
| SCRUM-70 | TC-05 | High similarity for semantically similar images | Manas | Pass |
| SCRUM-71 | TC-06 | Low similarity for unrelated images | Manas | Pass |
| SCRUM-72 | TC-07 | Correct cosine similarity value range (0-1) | Manas | Pass |
| SCRUM-73 | TC-08 | Compare uploaded image with multiple registered images | Manas | Pass |

### Hybrid Scoring (TC-09 to TC-12)

| Jira ID | TC ID | Test Description | Assignee | Result |
|---------|-------|-----------------|----------|--------|
| SCRUM-74 | TC-09 | Combine pHash and CLIP scores correctly | Manas | Pass |
| SCRUM-75 | TC-10 | Hybrid score reflects structural and semantic similarity | Manas | Pass |
| SCRUM-76 | TC-11 | Handle edge case when one score is missing | Manas | Pass |
| SCRUM-77 | TC-12 | Consistent hybrid score for repeated inputs | Manas | Pass |

### Enhanced Classification (TC-13 to TC-16)

| Jira ID | TC ID | Test Description | Assignee | Result |
|---------|-------|-----------------|----------|--------|
| SCRUM-78 | TC-13 | Classify Exact Match correctly | Manas | Pass |
| SCRUM-79 | TC-14 | Classify Near Duplicate correctly | Manas | Pass |
| SCRUM-80 | TC-15 | Classify Semantically Similar correctly | Manas | Pass |
| SCRUM-81 | TC-16 | Classify Different correctly | Manas | Pass |

### Trust Score (TC-17 to TC-19)

| Jira ID | TC ID | Test Description | Assignee | Result |
|---------|-------|-----------------|----------|--------|
| SCRUM-82 | TC-17 | Trust score includes pHash and CLIP contribution | Manas | Pass |
| SCRUM-83 | TC-18 | Trust score updates based on similarity values | Manas | Pass |
| SCRUM-84 | TC-19 | Trust score consistency across repeated runs | Manas | Pass |

### Backend API Testing (TC-20 to TC-22)

| Jira ID | TC ID | Test Description | Assignee | Result |
|---------|-------|-----------------|----------|--------|
| SCRUM-85 | TC-20 | Analyze API returns pHash + CLIP + hybrid score | Manas | Pass |
| SCRUM-86 | TC-21 | API handles invalid image input correctly | Manas | Pass |
| SCRUM-87 | TC-22 | API response includes classification and trust score | Manas | Pass |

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

| Metric | Planned | Actual |
|--------|---------|--------|
| Story Points Committed | 26 | 26 |
| Story Points Completed | 26 | 26 |
| Completion Rate | 100% | 100% |
| Velocity | 26 pts | 26 pts |
| Test Cases Passed | 22 | 22 |
| Test Cases Failed | 0 | 0 |
| Epics Completed | 3 | 3 |
| Stories Completed | 7 | 7 |

---

## Retrospective

### What Went Well
- Successfully integrated CLIP embeddings (ViT-B-32) into the existing system
- Achieved a working hybrid model combining pHash and semantic similarity
- Improved overall image verification accuracy and classification quality
- Smooth collaboration between frontend and backend for API enhancements
- All planned Sprint 2 stories were completed on time
- Better alignment with project goals compared to Sprint 1

### What Can Be Improved
- CLIP integration and dependency setup took longer than expected
- Initial difficulty in tuning thresholds for hybrid scoring and classification
- Need earlier testing of combined pHash + CLIP pipeline
- Some parts of implementation required rework after integration
- Could improve planning for model-related tasks and complexity estimation

### Action Items for Sprint 3
- Break ML-related tasks into smaller, well-defined subtasks
- Perform early integration testing instead of waiting until final stage
- Define clear thresholds and evaluation criteria earlier in sprint
- Improve task estimation for AI/ML components
- Schedule regular checkpoints for integration progress

---

## Sprint 3 Planned Work

**Sprint 3 Goal:** Enhance TrueSight by adding provenance, auditability, and explainability.

- Implement provenance tracking using Merkle ledger
- Add audit trail for image verification history
- Provide explainable trust score breakdown (pHash vs CLIP contribution)
- Enhance UI/UX for better result visualization and usability
- Add detailed logs for verification and analysis workflows
- Improve system reliability and error handling
- Implement export functionality (CSV logs and forensic reports)
- Perform integration and system-level testing

---

## Team Assignments

| Member | Role | Sprint 2 Responsibilities |
|--------|------|--------------------------|
| Nikunj Shetye | Backend / DevOps | API enhancement (SCRUM-64), SQLite updates (SCRUM-65), deployment |
| Ayush Gehlot | Backend / Research | CLIP embedding integration (SCRUM-59), cosine similarity (SCRUM-60) |
| Deepesh Katudia | ML / AI Engineer | Hybrid scoring (SCRUM-61), classification (SCRUM-62), trust score (SCRUM-63) |
| Parth Desai | Project Lead / Frontend | Frontend UI updates, enhanced result display |
| Manas Mankar | Full-Stack / Testing | All 22 test cases (TC-01 to TC-22), end-to-end validation |

---

## Quick Links

- [Jira Board](https://nikunjshetye.atlassian.net/jira/software/projects/SCRUM/boards/1)
- [Sprint 1](Sprint-1)
- [Home](Home)
- [GitHub Issues](https://github.com/NikunjS91/TrueSight/issues)

---

Sprint Completed | Velocity: 26 pts | 100% Completion Rate