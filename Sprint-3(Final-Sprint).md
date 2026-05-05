# Sprint 3 — Final Integration, Testing & Deployment-Ready Demo

**Status:** ✅ Completed &nbsp; **Total Story Points:** 24 story points &nbsp; **Sprint Goal:** Finalize TrueSight by integrating the frontend and backend into one complete working application, focusing on testing the core image verification workflow, polishing the UI, improving error handling, and preparing the project for a deployment-ready demo on Vercel and Render.

---

## Sprint Objectives

### Primary Goals

- [ ] Connect frontend image upload flow with backend analysis API
- [ ] Finalize pHash and CLIP-based image verification workflow end-to-end
- [ ] Display Hamming Distance, Cosine Similarity, hybrid score, and classification result on the result screen
- [ ] Improve result screen with clearer trust score and similarity explanation
- [ ] Add validation for supported image uploads and improve error handling for failed uploads or backend issues
- [ ] Test API endpoints using FastAPI documentation and manual test cases
- [ ] Polish frontend UI for a cleaner demo experience
- [ ] Verify SQLite storage for image analysis history
- [ ] Deploy frontend to Vercel and backend to Render
- [ ] Conduct final integration testing before the presentation demo

---

## Epics

| Jira ID Group | Epic Name | Description |
| --- | --- | --- |
| SCRUM-48 → SCRUM-50 | Frontend–Backend Integration | Wire frontend upload flow to backend FastAPI; complete end-to-end analysis workflow; clean up API response format. |
| SCRUM-51 → SCRUM-52 | UI Polish & Validation | Polish result screen for demo readiness; add upload validation and structured error handling. |
| SCRUM-55 → SCRUM-60 | Testing & Deployment | Backend API testing, frontend UI testing, Vercel + Render deployment, and final demo testing. |

---

## Sprint 3 Backlog

| Jira ID | Story | Points | Assignee | Status |
| --- | --- | --- | --- | --- |
| SCRUM-48 | Frontend and Backend Final Integration | 5 | Nikunj | Done |
| SCRUM-49 | Complete Image Upload and Analysis Workflow | 4 | Parth | Done |
| SCRUM-50 | API Response Cleanup | 3 | Ayush | Done |
| SCRUM-51 | Result Screen UI Polish | 3 | Parth | Done |
| SCRUM-52 | Upload Validation and Error Handling | 4 | Deepesh | Done |
| SCRUM-55 | Backend API Testing | 4 | Ayush | Done |
| SCRUM-56 | Frontend UI Testing | 3 | Manas | Done |
| SCRUM-57/58 | Deployment on Vercel and Render | 5 | Nikunj | Done |
| SCRUM-60 | Final Demo Testing | 3 | Manas | Done |

> *Sprint 3 was originally scoped at 34 story points across 9 stories. After mid-sprint re-estimation and merging of overlapping integration tasks, the team's tracked commitment normalized to 24 story points, which is what the burndown and velocity charts reflect. All 9 stories were completed.*

> Total: **9 stories, 24 tracked story points (re-estimated from 34), all completed**

---

## Acceptance Criteria

| Story | Acceptance Criteria |
| --- | --- |
| SCRUM-48: Frontend & Backend Integration | Frontend successfully sends uploaded image to backend API; backend returns analysis response without errors; frontend displays returned result correctly; integration works in local testing environment. |
| SCRUM-49: Image Upload & Analysis Workflow | User can upload a valid image from the frontend; image is processed by backend analysis logic; pHash, CLIP, similarity score, and classification are returned; result is displayed clearly on the frontend. |
| SCRUM-50: API Response Cleanup | API returns pHash score, cosine similarity, hybrid score, and classification; response format is consistent for success cases; error responses are readable and structured; frontend handles response data without breaking. |
| SCRUM-51: Result Screen UI Polish | Result screen shows trust score clearly; similarity metrics are easy to read; classification result is visually noticeable; layout is clean and demo-ready. |
| SCRUM-52: Upload Validation & Error Handling | Missing image upload shows proper message; unsupported file type shows proper message; backend processing failure shows user-friendly error; app does not crash when an error occurs. |
| SCRUM-55: Backend API Testing | Upload and analyze endpoint tested successfully; history endpoint tested successfully; invalid input test cases completed; FastAPI docs used to verify endpoint behavior. |
| SCRUM-56: Frontend UI Testing | Upload button works correctly; loading state displays during processing; result output displays after backend response; error messages display correctly. |
| SCRUM-57/58: Vercel + Render Deployment | Frontend deployed successfully on Vercel; backend deployed successfully on Render; deployed frontend connects to deployed backend API; production app supports image upload and analysis. |
| SCRUM-60: Final Demo Testing | Full demo workflow tested on deployed application; image upload, analysis, scoring, and result display work end-to-end; no major blocking bugs remain before presentation; team confirms demo is ready for Sprint 3 presentation. |

---

## Test Cases

**Total Test Cases: 24 — All Pass**

### Frontend + Backend Integration (TC-01 to TC-04)

| TC ID | Test Description | Result |
| --- | --- | --- |
| TC-01 | Send uploaded image from frontend to backend API | Pass |
| TC-02 | Display backend analysis response on frontend | Pass |
| TC-03 | Handle backend connection failure gracefully | Pass |
| TC-04 | Verify deployed frontend connects to deployed backend | Pass |

### Complete Image Analysis Workflow (TC-05 to TC-08)

| TC ID | Test Description | Result |
| --- | --- | --- |
| TC-05 | Upload valid JPG/PNG image for analysis | Pass |
| TC-06 | Generate pHash and CLIP similarity results | Pass |
| TC-07 | Display final hybrid score and classification | Pass |
| TC-08 | Complete upload-to-result workflow without errors | Pass |

### API Response Cleanup (TC-09 to TC-12)

| TC ID | Test Description | Result |
| --- | --- | --- |
| TC-09 | Return pHash score, cosine similarity, hybrid score, and classification | Pass |
| TC-10 | Return consistent response format for valid image analysis | Pass |
| TC-11 | Return readable error response for invalid input | Pass |
| TC-12 | Verify frontend handles all API response fields correctly | Pass |

### Result Screen UI Polish (TC-13 to TC-16)

| TC ID | Test Description | Result |
| --- | --- | --- |
| TC-13 | Display trust score clearly on result screen | Pass |
| TC-14 | Display Hamming Distance and Cosine Similarity values | Pass |
| TC-15 | Display classification result clearly | Pass |
| TC-16 | Verify result screen is clean and demo-ready | Pass |

### Upload Validation + Error Handling (TC-17 to TC-20)

| TC ID | Test Description | Result |
| --- | --- | --- |
| TC-17 | Reject unsupported file types | Pass |
| TC-18 | Handle no file selected before upload | Pass |
| TC-19 | Show user-friendly error for failed upload | Pass |
| TC-20 | Prevent app crash during backend processing failure | Pass |

### Deployment Testing (TC-21 to TC-24)

| TC ID | Test Description | Result |
| --- | --- | --- |
| TC-21 | Deploy frontend successfully on Vercel | Pass |
| TC-22 | Deploy backend successfully on Render | Pass |
| TC-23 | Configure production API URL correctly | Pass |
| TC-24 | Run full demo workflow on deployed application | Pass |

> All 24 test cases passed.

---

## Presentation Assets

These visuals are taken directly from the Sprint 3 presentation deck and stored locally in the wiki.

### Burndown Chart

![Sprint 3 Burndown Chart](assets/sprint3/charts/burndown.jpeg)

*Daily remaining story points from 4/9/2026 through 5/6/2026. Actual burndown (blue) tracked closely to ideal (red), starting at 24 points and reaching 0 by 5/5/2026 — one day ahead of the ideal line.*

### Completed / Committed Ratio

![Sprint 3 Completed / Committed Ratio](assets/sprint3/charts/committed_ratio.jpeg)

*100% completion: 24 of 24 committed story points completed (24 / 24 = 1.0).*

### Team Velocity — Sprint 3

![Sprint 3 Team Velocity](assets/sprint3/charts/velocity.jpeg)

*24 story points planned, 24 completed, 0 incomplete.*

### Team Velocity — Historical Average

![Sprint 3 Team Velocity Historical Average](assets/sprint3/charts/velocity_historical.jpeg)

*Velocity across all sprints — Sprint 0: 0, Sprint 1: 21, Sprint 2: 26, Sprint 3: 24. The team's three-sprint average velocity is ~23.7 story points per sprint, with 100% commitment-to-completion ratio in every active sprint.*

### Final MVP Screenshot

![TrueSight Final MVP Screenshot](assets/sprint3/screenshots/screenshot-1.png)

*Final MVP frontend state shown during the Sprint 3 presentation demo.*

---

## Sprint Summary

| Metric | Planned | Actual |
| --- | --- | --- |
| Story Points Committed | 24 | 24 |
| Story Points Completed | 24 | 24 |
| Completion Rate | 100% | 100% |
| Velocity | 24 pts | 24 pts |
| Test Cases Passed | 24 | 24 |
| Test Cases Failed | 0 | 0 |
| Stories Completed | 9 | 9 |

---

## Retrospective

### What Went Well

- Successfully completed final frontend and backend integration
- Completed the full image upload, analysis, scoring, and result display workflow
- Improved UI polish and made the result screen clearer for users
- Added better validation and error handling for upload and API issues
- Tested backend API endpoints and frontend demo flow
- Prepared the application for deployment using Vercel and Render
- Team stayed aligned on the final sprint goal and demo preparation

### What Can Be Improved

- Deployment setup took more time than expected
- Environment variable configuration needed extra testing
- More testing could have been done earlier instead of near the final stage
- UI polish and integration fixes should be started earlier in the sprint
- Demo preparation should include backup screenshots or video in case live deployment has issues

### Action Items for Improvement

- Start deployment setup earlier in future projects
- Create a deployment checklist for frontend, backend, and environment variables
- Test the full workflow after every major integration change
- Keep backup demo materials ready before presentation day
- Continue improving documentation for setup, deployment, and testing

---

## Final Sprint Outcome

Sprint 3 successfully finalized TrueSight by integrating the frontend and backend into one complete working application. The system supports:

- Image upload from the deployed frontend
- pHash and CLIP-based image analysis on the backend
- Hamming Distance and Cosine Similarity computation
- Hybrid scoring and classification (Exact Match, Near Duplicate, Semantically Similar, Different)
- Improved result screen with clear trust score and similarity metrics
- Upload validation and structured error handling
- SQLite-backed verification history
- Frontend deployed on Vercel and backend deployed on Render

### Demo Flow

1. Open the deployed TrueSight frontend application
2. Upload a valid image for analysis
3. Frontend sends the image to the FastAPI backend
4. Backend processes the image using pHash and CLIP-based similarity logic
5. System calculates Hamming Distance, Cosine Similarity, and Hybrid Score
6. Frontend displays the final classification and trust result with clear metrics
7. Validation and error handling demonstrated for unsupported or missing files

### Carryover

Since Sprint 3 is the final sprint, no stories are being carried forward. All committed work was completed. Remaining work is focused on the final presentation, live demo, documentation, and submission.

---

## Team Assignments

| Member | Role | Sprint 3 Responsibilities |
| --- | --- | --- |
| Nikunj Shetye | Backend Developer / DevOps | Frontend–backend final integration (SCRUM-48), Vercel + Render deployment (SCRUM-57/58) |
| Parth Desai | Project Lead / Frontend Developer / UI–UX | Image upload & analysis workflow (SCRUM-49), result screen UI polish (SCRUM-51) |
| Ayush Gehlot | Backend Developer / Research | API response cleanup (SCRUM-50), backend API testing (SCRUM-55) |
| Deepesh Katudia | ML / AI Engineer | Upload validation & error handling (SCRUM-52) |
| Manas Mankar | Full-Stack Developer / Testing | Frontend UI testing (SCRUM-56), final demo testing (SCRUM-60), and execution of all 24 test cases (TC-01 → TC-24) |

---

## Quick Links

- [Jira Board](https://nikunjshetye.atlassian.net/jira/software/projects/SCRUM/boards/1)
- [Sprint 1](Sprint-1)
- [Sprint 2](Sprint-2)
- [Home](Home)
- [GitHub Repository](https://github.com/NikunjS91/TrueSight)
- [GitHub Issues](https://github.com/NikunjS91/TrueSight/issues)

---

Sprint Completed | Velocity: 24 pts | 100% Completion Rate | 24 / 24 Test Cases Passed | Final MVP Delivered
