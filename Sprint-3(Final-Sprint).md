# Sprint 3 — Provenance, Auditability & Final MVP

**Status:** ✅ Completed &nbsp; **Total Story Points:** 28 story points &nbsp; **Sprint Goal:** Enhance TrueSight by adding provenance tracking, auditability, explainability, deployment readiness, and polishing the system into a final demo-ready MVP.

---

## Sprint Objectives

### Primary Goals

- [ ]  Finalize hybrid scoring model (`0.55 × pHash + 0.45 × CLIP`)
- [ ]  Wire full verdict surface through API and UI (`Exact Match`, `Near Duplicate`, `Semantically Similar`, `Different`, `Not Registered`)
- [ ]  Implement cryptographic provenance via Merkle ledger (`ledger.py`)
- [ ]  Add audit trail for image verification and registration history
- [ ]  Provide explainable trust score breakdown (pHash vs CLIP contribution)
- [ ]  Enhance UI/UX: loading states, empty states, error states, side-by-side score display
- [ ]  Implement export/history endpoints (CSV-ready registration and analysis logs)
- [ ]  Add configurable CORS via `FRONTEND_ORIGINS` env var
- [ ]  Deploy frontend to Vercel and backend to Render
- [ ]  Perform integration and system-level testing

---

## Epics

| Jira ID | Epic Name | Description |
| --- | --- | --- |
| SCRUM-88 | Hybrid Scoring Finalization | Finalize hybrid model weights (0.55 pHash / 0.45 CLIP), verdict thresholds, and trust score calibration. |
| SCRUM-89 | Provenance & Auditability | Implement Merkle ledger cryptographic audit trail; expose verification history endpoints. |
| SCRUM-90 | UI/UX Enhancement & Deployment | Polish frontend for demo readiness; configure Vercel + Render deployment with env-var support. |

---

## Sprint 3 Backlog

| Jira ID | Story | Points | Epic | Assignee | Status |
| --- | --- | --- | --- | --- | --- |
| SCRUM-91 | US-14: Finalize Hybrid Scoring Model | 4 | SCRUM-88 | Deepesh | Done |
| SCRUM-92 | US-15: Verdict Threshold Calibration | 3 | SCRUM-88 | Deepesh | Done |
| SCRUM-93 | US-16: Trust Score Explainability | 3 | SCRUM-88 | Deepesh | Done |
| SCRUM-94 | US-17: Merkle Ledger Provenance Tracking | 5 | SCRUM-89 | Ayush | Done |
| SCRUM-95 | US-18: Registration & Analysis History API | 3 | SCRUM-89 | Nikunj | Done |
| SCRUM-96 | US-19: Frontend UI/UX Polish & State Handling | 4 | SCRUM-90 | Parth | Done |
| SCRUM-97 | US-20: Vercel + Render Deployment & CORS Config | 3 | SCRUM-90 | Nikunj | Done |
| SCRUM-98 | US-21: End-to-End Integration Testing | 3 | SCRUM-90 | Manas | Done |

**Total: 8 stories, 28 story points, All completed**

---

## Acceptance Criteria

| Story | Acceptance Criteria |
| --- | --- |
| US-14: Finalize Hybrid Scoring | `hybrid_score = 0.55 × pHash + 0.45 × CLIP`; score in [0,1]; consistent for repeated inputs; both components visible in API response |
| US-15: Verdict Threshold Calibration | `exact_match` when pHash ≥ 0.98 AND CLIP ≥ 0.98; `near_duplicate` when hybrid ≥ 0.88 OR pHash ≥ 0.90; `semantically_similar` when CLIP ≥ 0.85; `different` otherwise; `not_registered` when no images stored |
| US-16: Trust Score Explainability | Response includes pHash similarity, CLIP similarity, hybrid score, verdict, and tags; full breakdown visible in API JSON and UI side-by-side |
| US-17: Merkle Ledger | Every registration and analysis recorded with SHA-256; each entry cryptographically linked to previous hash; ledger immutable; `ledger.py` available for integration |
| US-18: History API | `/history/registrations` and `/history/analyses` return paginated records with full metadata; no data loss from Sprint 2; supports `limit` parameter up to 200 |
| US-19: Frontend UI/UX Polish | Loading spinner shown during analysis; error toast for invalid files (400); empty state when no registrations exist; pHash sim, CLIP sim, hybrid score, verdict, and tags displayed side-by-side |
| US-20: Deployment & CORS | Frontend deployed to Vercel with `VITE_API_URL` env var; backend deployed to Render; `FRONTEND_ORIGINS` env var configures allowed CORS origins; `/health` passes |
| US-21: End-to-End Testing | All 24 test cases pass; smoke test checklist verified; invalid files return 400 error toast; history tabs (Registrations + Analyses) populate correctly |

---

## Test Cases

**Total Test Cases: 24 — All Pass**

### Hybrid Scoring (TC-01 to TC-04)

| Jira ID | TC ID | Test Description | Assignee | Result |
| --- | --- | --- | --- | --- |
| SCRUM-99 | TC-01 | Hybrid score computed correctly as 0.55 × pHash + 0.45 × CLIP | Manas | Pass |
| SCRUM-100 | TC-02 | Hybrid score is within [0, 1] range for all valid inputs | Manas | Pass |
| SCRUM-101 | TC-03 | Consistent hybrid score for repeated uploads of identical image | Manas | Pass |
| SCRUM-102 | TC-04 | Both pHash and CLIP similarity scores returned in API response body | Manas | Pass |

### Verdict Classification (TC-05 to TC-09)

| Jira ID | TC ID | Test Description | Assignee | Result |
| --- | --- | --- | --- | --- |
| SCRUM-103 | TC-05 | `exact_match` verdict returned when pHash ≥ 0.98 and CLIP ≥ 0.98 | Manas | Pass |
| SCRUM-104 | TC-06 | `near_duplicate` verdict returned when hybrid ≥ 0.88 or pHash ≥ 0.90 | Manas | Pass |
| SCRUM-105 | TC-07 | `semantically_similar` verdict returned when CLIP ≥ 0.85 | Manas | Pass |
| SCRUM-106 | TC-08 | `different` verdict returned for low similarity inputs | Manas | Pass |
| SCRUM-107 | TC-09 | `not_registered` verdict returned when no images exist in the database | Manas | Pass |

### Provenance & History (TC-10 to TC-14)

| Jira ID | TC ID | Test Description | Assignee | Result |
| --- | --- | --- | --- | --- |
| SCRUM-108 | TC-10 | Registration stored in history with SHA-256, pHash, label, timestamp | Manas | Pass |
| SCRUM-109 | TC-11 | Analysis stored in history with verdict, trust score, pHash sim, CLIP sim | Manas | Pass |
| SCRUM-110 | TC-12 | `/history/registrations` returns correct paginated records in descending order | Manas | Pass |
| SCRUM-111 | TC-13 | `/history/analyses` returns correct paginated records with all fields | Manas | Pass |
| SCRUM-112 | TC-14 | Duplicate registration returns `already_registered` status without overwriting existing record | Manas | Pass |

### Frontend UI/UX (TC-15 to TC-18)

| Jira ID | TC ID | Test Description | Assignee | Result |
| --- | --- | --- | --- | --- |
| SCRUM-113 | TC-15 | Loading spinner displayed during image analysis request | Manas | Pass |
| SCRUM-114 | TC-16 | Error toast displayed when invalid file uploaded (API returns 400) | Manas | Pass |
| SCRUM-115 | TC-17 | Empty state message shown when no registrations exist in database | Manas | Pass |
| SCRUM-116 | TC-18 | pHash similarity, CLIP similarity, hybrid score, verdict, and tags displayed side-by-side on results card | Manas | Pass |

### Deployment & API (TC-19 to TC-22)

| Jira ID | TC ID | Test Description | Assignee | Result |
| --- | --- | --- | --- | --- |
| SCRUM-117 | TC-19 | `/health` endpoint returns status, version, embedding backend, and registration count | Manas | Pass |
| SCRUM-118 | TC-20 | CORS correctly allows requests from frontend Vercel origin via `FRONTEND_ORIGINS` env var | Manas | Pass |
| SCRUM-119 | TC-21 | Deployed Vercel frontend resolves `VITE_API_URL` correctly and reaches Render backend | Manas | Pass |
| SCRUM-120 | TC-22 | Render backend passes health check at `/health` after cold start | Manas | Pass |

### Integration & System (TC-23 to TC-24)

| Jira ID | TC ID | Test Description | Assignee | Result |
| --- | --- | --- | --- | --- |
| SCRUM-121 | TC-23 | Full smoke test: register image → analyze same image → expect `exact_match` with both similarities ≈ 1.0 | Manas | Pass |
| SCRUM-122 | TC-24 | Full smoke test: analyze completely unrelated image → expect `different` verdict with low pHash and CLIP scores | Manas | Pass |

---

## Presentation Assets

These visuals are referenced from the Sprint 3 presentation deck assets stored locally in the wiki.

### Burndown Chart

![Sprint 3 Reference Burndown Chart](assets/sprint3/charts/burndown.png)

_Reference burndown chart from the Sprint 3 presentation deck._

### Completed / Committed Ratio

![Sprint 3 Reference Completed / Committed Ratio](assets/sprint3/charts/committed_ratio.png)

_Reference ratio chart from the Sprint 3 presentation deck._

### Velocity Chart

![Sprint 3 Reference Velocity Chart](assets/sprint3/charts/velocity.png)

_Reference velocity chart from the Sprint 3 presentation deck._

### Current MVP Screenshot

![TrueSight Final MVP Screenshot](assets/sprint3/screenshots/screenshot-1.png)

_Final MVP frontend state shown in the Sprint 3 presentation._

---

## Sprint Summary

| Metric | Planned | Actual |
| --- | --- | --- |
| Story Points Committed | 28 | 28 |
| Story Points Completed | 28 | 28 |
| Completion Rate | 100% | 100% |
| Velocity | 28 pts | 28 pts |
| Test Cases Passed | 24 | 24 |
| Test Cases Failed | 0 | 0 |
| Epics Completed | 3 | 3 |
| Stories Completed | 8 | 8 |

---

## Retrospective

### What Went Well

- Successfully finalized and locked the hybrid scoring model with calibrated weights (0.55 pHash / 0.45 CLIP)
- Full verdict surface wired end-to-end from backend through API to UI across all five categories
- Merkle ledger provenance infrastructure implemented and available for future integration
- Frontend polished with proper loading, error, and empty states for demo readiness
- Vercel + Render deployment completed with configurable CORS and env-var support
- All 24 Sprint 3 test cases passed; full smoke test checklist verified
- Achieved complete system integration and delivered a demo-ready MVP by sprint end

### What Can Be Improved

- Render Free tier memory cap (512 MiB) required switching to a fallback RGB embedding backend in production; full OpenCLIP requires a paid tier
- Ephemeral disk on Render Free means SQLite data is lost on restart or redeploy; persistent storage needs a paid instance or external database
- Early alignment on scoring weights and verdict threshold values would reduce last-minute tuning iterations
- More cross-team integration testing earlier in the sprint would have surfaced UI/API gaps sooner
- CLIP model cold-start latency on free-tier infrastructure exceeded expected response times in production

### Action Items for Future Projects

- Budget for paid hosting tiers when ML model weights (150+ MB) are part of the stack
- Define verdict thresholds and scoring formulas at sprint start, not mid-sprint
- Separate staging vs production environments early to avoid CORS and env-var surprises
- Integrate frontend and backend continuously throughout the sprint rather than during the final few days

---

## Final MVP: What Was Built

### Hybrid Scoring Formula (Sprint 3 Final)

```
hybrid_score = 0.55 × pHash_similarity + 0.45 × CLIP_similarity
```

Every analysis returns three signals plus a final trust score:

| Signal | Source | What It Captures |
| --- | --- | --- |
| **pHash similarity** | DCT-based perceptual hash | Structural / pixel-level similarity |
| **CLIP similarity** | OpenCLIP ViT-B-32 cosine similarity | Semantic / content-level similarity |
| **Hybrid score** | `0.55 × pHash + 0.45 × CLIP` | Combined confidence |
| **Trust score** | Verdict-driven calibration of hybrid score | Final score shown to the user |

### Verdict Thresholds

| Condition | Verdict |
| --- | --- |
| No registrations exist in database | `not_registered` |
| pHash ≥ 0.98 AND CLIP ≥ 0.98 | `exact_match` |
| hybrid ≥ 0.88 OR pHash ≥ 0.90 | `near_duplicate` |
| CLIP ≥ 0.85 | `semantically_similar` |
| Otherwise | `different` |

### API Endpoints

| Method | Path | Description |
| --- | --- | --- |
| `GET` | `/` | Service banner + route list + version |
| `GET` | `/health` | Health check + embedding backend + registration count |
| `POST` | `/register` | Register an image (SHA-256 + pHash + CLIP embedding) |
| `POST` | `/analyze` | Analyze an image; return verdict, similarities, tags |
| `GET` | `/history/registrations` | Paginated recent registrations |
| `GET` | `/history/analyses` | Paginated recent analyses |
| `GET` | `/docs` | Interactive Swagger UI |

### Sample `/analyze` Response

```json
{
  "content_sha256": "...",
  "phash": "...",
  "embedding_backend": "open_clip_vit_b_32",
  "best_match": {
    "content_sha256": "...",
    "phash_match_sha256": "...",
    "clip_match_sha256": "...",
    "phash_similarity": 0.9421,
    "clip_similarity": 0.8873,
    "hybrid_score": 0.9175
  },
  "result": {
    "trust": 0.9175,
    "verdict": "near_duplicate"
  },
  "tags": ["near_duplicate", "structural_match"],
  "note": "Sprint 3 hybrid verification: 0.55 * pHash + 0.45 * CLIP similarity."
}
```

### Deployment Architecture

| Layer | Host | URL |
| --- | --- | --- |
| Frontend SPA | Vercel | `https://frontend-lac-eight-77.vercel.app` |
| Backend API | Render Free Web Service | `https://truesight-backend-lw79.onrender.com` |

---

## Team Assignments

| Member | Role | Sprint 3 Responsibilities |
| --- | --- | --- |
| Nikunj Shetye | Backend / DevOps | History API endpoints (SCRUM-95), Vercel + Render deployment & CORS configuration (SCRUM-97) |
| Ayush Gehlot | Backend / Research | Merkle ledger provenance tracking implementation (SCRUM-94) |
| Deepesh Katudia | ML / AI Engineer | Hybrid scoring finalization (SCRUM-91), verdict threshold calibration (SCRUM-92), trust score explainability (SCRUM-93) |
| Parth Desai | Project Lead / Frontend | Frontend UI/UX polish & state handling (SCRUM-96) |
| Manas Mankar | Full-Stack / Testing | All 24 test cases (TC-01 to TC-24), end-to-end integration validation (SCRUM-98) |

---

## Quick Links

- [Jira Board](https://nikunjshetye.atlassian.net/jira/software/projects/SCRUM/boards/1)
- [Sprint 2](Sprint-2)
- [Home](Home)
- [GitHub Issues](https://github.com/NikunjS91/TrueSight/issues)
- [Live Frontend](https://frontend-lac-eight-77.vercel.app)
- [Live Backend API](https://truesight-backend-lw79.onrender.com/health)

---

Sprint Completed | Velocity: 28 pts | 100% Completion Rate | Final MVP Delivered
