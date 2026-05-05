# Sprint 0 - Project Setup & Planning

**Status:** Completed  
**Duration:** February 4 - February 18, 2026 (15 days)  
**Completion Date:** February 15, 2026 (3 days early)  
**Sprint Goal:** Establish project foundation, define scope, and set up infrastructure

---

## Sprint Objectives

### Primary Goals
- [x] Form complete project team (5 members)
- [x] Define clear project scope and deliverables
- [x] Get formal professor approval
- [x] Select and document technology stack
- [x] Set up GitHub repository and Wiki
- [x] Define research question and evaluation metrics
- [x] Create team working agreement — Completed. See [Team-Working-Agreement](Team-Working-Agreement).
- [ ] Initial architecture design *(Next Sprint)*

---

## Sprint Timeline & Daily Progress

| Date | Day | Activities | Tasks | Team Members |
|------|-----|------------|----------------|--------------|
| **Feb 4** | Day 1 | Sprint kickoff, initial team meeting | Sprint planning, role discussion | All |
| **Feb 5** | Day 2 | Research on AI detection methods | Literature review started | Deepesh, Ayush |
| **Feb 6** | Day 3 | Technology stack evaluation | Evaluated 3 backend frameworks | Nikunj, Ayush |
| **Feb 7** | Day 4 | Architecture planning, professor meeting prep | Draft proposal created | Parth, Deepesh |
| **Feb 8** | Day 5 | Professor meeting for approval | Professor approval obtained | All |
| **Feb 9** | Day 6 | Scope refinement based on feedback | MVP scope finalized | All |
| **Feb 10** | Day 7 | Technology research & role refinement | Tech stack finalized, roles assigned | All |
| **Feb 11** | Day 8 | Repository setup begins | GitHub repo created | Nikunj, Manas |
| **Feb 12** | Day 9 | Infrastructure & environment setup | Docker configs, CI/CD pipeline | Nikunj |
| **Feb 13** | Day 10 | Documentation work begins | Started Wiki structure | Parth, Nikunj |
| **Feb 14** | Day 11 | Continued documentation | Research question documented | All |
| **Feb 15** | Day 12 | Final documentation push | Wiki completed, Sprint 0 done | All |
| **Feb 16-18** | Days 13-15 | Sprint buffer (completed early) | Team preparation for Sprint 1 | - |

**Key Milestones:**
- **Day 5:** Professor approval secured (critical blocker removed)
- **Day 7:** Complete technology stack and team roles finalized
- **Day 9:** Infrastructure fully operational
- **Day 12:** All Sprint 0 objectives achieved (3 days ahead)

---

## Key Decisions Made

### 1. Technology Stack Selection

**Backend Technologies:**
- Python 3.13 (Latest stable release, excellent ML library support)
- FastAPI (Modern, fast, auto-generates API docs)
- OpenCLIP 2.26.1 (OpenAI's CLIP model for semantic understanding)
- PyTorch 2.5.1 (Industry-standard deep learning framework)
- SQLite for MVP (Will migrate to PostgreSQL for production)

**Frontend Technologies:**
- React 18.3.1 (Component-based, excellent ecosystem)
- Vite (Extremely fast build tool, hot module replacement)
- Modern JavaScript ES2022 (Latest language features)

**DevOps:**
- Docker & Docker Compose (Containerization for consistent environments)
- Nginx (Production-grade web server)

**Rationale:** This stack balances modern best practices, strong AI/ML library support, and team familiarity while remaining within academic project scope.

### 2. Research Direction

**Approved Research Question:**
"How effectively does a hybrid approach combining perceptual hashing and CLIP neural embeddings detect image manipulation compared to either method used alone?"

**Evaluation Strategy:**
- Dataset: CIFAKE (60,000 real + 60,000 AI-generated images)
- Metrics: Accuracy, Precision, Recall, F1-score
- Comparison: pHash alone vs CLIP alone vs Combined approach

### 3. Scope Refinement (Based on Professor Feedback)

**Professor Kshitij's Guidance:**
- Approved topic as "timely and academically relevant"
- Narrow scope to core MVP features
- Focus on functional over feature-rich
- Define clear evaluation metrics
- Emphasize building and validation

**Scope Decisions:**
- **Included in MVP:** Image registration, analysis with trust score, Merkle ledger, results dashboard
- **Deferred to Future Work:** Browser extension, batch processing, video support, mobile app, blockchain integration, user authentication

---

## Team Structure

### Roles & Responsibilities

**Parth Desai** - Project Lead / Frontend Developer / UI/UX
- Overall project coordination
- React frontend development
- User interface design
- Trust score visualization
- Results dashboard implementation

**Deepesh Katudia** - ML/AI Engineer / Model Integration
- CLIP model integration
- Neural embedding generation
- Model optimization and testing
- AI detection logic

**Ayush Gehlot** - Backend Developer / Research
- pHash algorithm implementation
- Merkle ledger development
- Research paper contributions
- Backend API endpoints

**Manas Mahendra Manker** - Full-Stack Developer / Testing
- Integration testing
- Frontend-backend coordination
- API testing
- Quality assurance

**Nikunj Shetye** - Backend Developer / DevOps
- FastAPI backend development
- Docker containerization and deployment
- Database design and implementation
- Backend infrastructure

---

## Completed Artifacts

### Documentation
- GitHub repository created and configured
- Comprehensive Wiki home page
- Project description with technical details
- Research question formally defined
- Team roster with contact information
- Technology stack documented

### Infrastructure
- Repository: https://github.com/NikunjS91/TrueSight
- Wiki initialized with navigation
- Issue tracking enabled
- Project board structure planned

---

## Challenges & Learnings

### Challenges Encountered

1. **Scope Definition & Feature Prioritization**
  - **Challenge:** Initial project scope included 10+ ambitious features (browser extension, video analysis, blockchain integration, mobile app)
  - **Impact:** Risk of spreading team too thin and not delivering working MVP
  - **Resolution:** Professor Kshitij's feedback led to focusing on 4 core features: image registration, analysis with trust score, Merkle ledger, results dashboard
  - **Outcome:** Clear MVP definition with deferred features documented for future work

2. **Research vs Implementation Balance**
  - **Challenge:** Unclear how much academic rigor (literature review, formal evaluation) versus practical coding was expected
  - **Impact:** Uncertainty about time allocation and deliverable priorities
  - **Resolution:** Professor clarified focus: functional prototype with measurable evaluation metrics
  - **Outcome:** 60/40 split - 60% implementation, 40% research/evaluation/documentation

3. **Technology Selection Complexity**
  - **Challenge:** Multiple viable options for each stack layer (TensorFlow vs PyTorch, Flask vs FastAPI, Vue vs React)
  - **Impact:** Analysis paralysis, delayed decision-making
  - **Resolution:** Team vote with weighted criteria: learning value (35%), performance (30%), team familiarity (20%), community support (15%)
  - **Outcome:** Finalized stack with clear rationale documented

4. **Coordination Across Time Zones**
  - **Challenge:** Team members in different time zones (EST, PST, CST) made synchronous meetings difficult
  - **Impact:** Initial meetings had only 3/5 members present
  - **Resolution:** Established fixed meeting time (Tuesdays 6 PM EST) and async communication via Slack
  - **Outcome:** 100% attendance achieved after Day 7

### Key Learnings

1. **Scope Control Early is Critical**
  - Professor feedback emphasized: "4 features done excellently beats 10 features done poorly"
  - MVP mindset: defer advanced features, focus on core functionality first
  - Learned to say "no" to feature creep and maintain disciplined scope

2. **Measurable Success Criteria Are Essential**
  - Vague goals like "detect AI images better" are unacademic and unverifiable
  - Concrete metrics required: Accuracy ≥85%, Precision ≥80%, Recall ≥80%, F1-score comparison
  - Evaluation plan must be defined before coding begins

3. **Collaborative Infrastructure Pays Dividends**
  - Setting up GitHub, Wiki, Project Board early (Day 9-12) streamlined Sprint 1 planning
  - Documentation as you go > Last-minute documentation rush
  - Proper tooling investment upfront saves 3x time later

4. **Professor Engagement Should Be Continuous**
  - Waiting until Day 7 for first meeting was suboptimal
  - Weekly 15-minute check-ins prevent major course corrections later
  - Professor is a resource, not just a grader - leverage their expertise early

---

## Sprint Metrics

**Sprint Duration:** 15 days (February 4-18, 2026)  
**Planned Tasks:** 4  
**Completed Tasks:** 4  
**Completion Rate:** 100%  
**Days Ahead/Behind:** Completed 3 days early (finished Feb 15)

**Task Distribution:**
- Project planning & team formation: 1 task (completed Feb 5)
- Technology research & role refinement: 1 task (completed Feb 10)
- Repository setup & configuration: 1 task (completed Feb 12)
- Wiki creation & documentation: 1 task (completed Feb 15)

**Time Breakdown:**
- Team meetings: 6 hours
- Research and planning: 12 hours
- Documentation: 8 hours
- Infrastructure setup: 4 hours
- **Total:** 30 hours (team combined)

### Burndown Chart

![Sprint 0 Burndown Chart - Enhanced](https://raw.githubusercontent.com/NikunjS91/TrueSight/main/docs/images/charts/sprint0_burndown_enhanced.png)

**Key Metrics:**
- **Planned Tasks:** 4
- **Completed Tasks:** 4
- **Completion Rate:** 100%
- **Velocity:** 0.27 tasks/day
- **Sprint Duration:** 15 days (Feb 4-18, 2026)
- **Actual Completion:** Feb 15, 2026 (3 days early)

**Chart Features:**
- **Blue Line:** Ideal burndown trajectory (linear from 4 to 0)
- **Orange Line:** Actual task completion progress
- **Green Star:** Sprint completion marker (Feb 15)
- **Gray Shading:** Weekend periods (Saturdays & Sundays)
- **Status Box:** Real-time completion information

**Analysis:**
The team maintained steady progress throughout Sprint 0, completing all planned tasks ahead of schedule. The burndown shows consistent work with a brief plateau during the planning phase (Feb 6-9), followed by accelerated completion of infrastructure and documentation tasks. Weekend periods are highlighted in gray, showing that most progress occurred during weekdays as expected for an academic project.

---

## Risks Identified

| Risk | Probability | Impact | Mitigation Strategy |
|------|------------|--------|---------------------|
| CLIP model (600MB) download slows development | Medium | Medium | Download once, cache in Docker volume |
| Team member unavailability | Low | Medium | Cross-training on critical components |
| Scope creep during implementation | Medium | High | Strict adherence to MVP definition, defer features |
| Dataset access or quality issues | Low | High | Download CIFAKE early, validate data quality |
| Docker environment inconsistencies | Low | Medium | Document setup thoroughly, use docker-compose |

---

## Sprint 1 Preview

**Sprint Duration:** February 17 - March 2, 2026 (14 days)  
**Sprint Goal:** Build MVP foundation with core backend and frontend infrastructure

### Planned Tasks & Assignments

**Backend Development (Ayush, Nikunj):**
1. Completed Implement FastAPI backend scaffolding with health check endpoint
2. Completed Set up SQLite database with initial schema (images, analyses, merkle_nodes)
3. Completed Create Docker configuration for backend service
4. Completed Implement pHash generation for uploaded images
5. Completed Add basic image upload endpoint with file validation

**AI/ML Integration (Deepesh):**
1. Completed Integrate OpenCLIP model (ViT-B/32 variant)
2. Completed Implement embedding generation for test images
3. Completed Create utility functions for model loading and caching
4. Completed Test embedding generation with CIFAKE sample images
5. Completed Document model performance and memory usage

**Frontend Development (Parth, Manas):**
1. Completed Set up React app with Vite build system
2. Completed Create routing structure (Home, Upload, Results, About)
3. Completed Implement basic upload interface with drag-and-drop
4. Completed Add loading states and error handling for API calls
5. Completed Create Docker configuration for frontend service

**DevOps (Nikunj, Manas):**
1. Completed Create docker-compose.yml for multi-container setup
2. Completed Configure volume mounting for development hot-reload
3. Completed Set up environment variable management
4. Completed Document local development setup process
5. Completed Test cross-platform compatibility (Mac, Windows, Linux)

### Definition of Done for Sprint 1

**Technical Completeness:**
- [x] Backend API responds to health check requests (`GET /health`)
- [x] Docker Compose successfully starts both frontend (port 5173) and backend (port 8000)
- [x] CLIP model loads and generates 512-dimensional embeddings for test images
- [x] Frontend displays functional upload interface with file preview
- [x] pHash generates correct 64-bit hashes for sample images
- [x] Database tables created with proper schema and foreign key constraints

**Quality Criteria:**
- [x] All code reviewed by at least one team member
- [x] Basic error handling implemented for API endpoints
- [x] README updated with setup and run instructions
- [x] No critical bugs or blockers identified

**Documentation:**
- [x] API endpoints documented (FastAPI auto-docs at `/docs`)
- [x] Database schema documented in Wiki
- [x] Architecture diagram updated with actual implementation details

---

## Sprint Retrospective

### What Went Well Completed

1. **Fast Team Formation & Commitment**
  - All 5 team members committed to the project by Day 1
  - Diverse skill sets (ML/AI, backend, frontend, DevOps) well-distributed
  - Strong enthusiasm and ownership from all members

2. **Early Professor Approval**
  - Received formal approval on first proposal submission (Day 5)
  - Professor Kshitij provided clear, actionable feedback
  - Avoided major scope changes later in the sprint

3. **Clear Research Focus**
  - Defined specific, measurable research question
  - Selected appropriate dataset (CIFAKE with 120K images)
  - Established concrete evaluation metrics (Accuracy, Precision, Recall, F1)

4. **Technology Stack Consensus**
  - Team agreement on modern, industry-standard technologies
  - Balanced academic requirements with practical learning goals
  - Documented clear rationale for each technology choice

### What Could Be Improved Warning:

1. **Earlier Professor Engagement**
  - Waited until Day 7 for professor meeting
  - Could have validated approach during initial team formation
  - **Impact:** Minor delay in starting infrastructure work

2. **Initial Timeline Planning**
  - First timeline estimate was overly optimistic (8 days instead of 15)
  - Didn't account for coordination overhead with 5 team members
  - Sprint 1 planning will be more realistic

3. **Role Definition Clarity**
  - Initial role assignments were broad and overlapping
  - Took until Day 7 to finalize specific responsibilities
  - Led to some uncertainty about task ownership

4. **Documentation Approach**
  - Wiki documentation saved until end of sprint
  - Created rush to complete on Day 12
  - Should have documented continuously throughout sprint

### Action Items for Next Sprint 

**Process Improvements:**
- [ ] Schedule weekly team sync meetings (Tuesdays 6:00 PM EST, fixed time)
- [ ] Create GitHub project board with Sprint 1 tasks by Day 1
- [ ] Set up Slack channel for daily standups and updates
- [ ] Document decisions in Wiki within 24 hours of making them

**Technical Preparations:**
- [ ] Download and validate CIFAKE dataset (60K real + 60K AI images)
- [ ] Set up local development environments for all team members
- [ ] Create Docker Compose configurations for dev environment
- [ ] Initialize backend repository structure (FastAPI boilerplate)

**Team Coordination:**
- [ ] Assign specific components to each team member with clear deliverables
- [ ] Define coding standards and commit message conventions
- [ ] Set up code review process (minimum 1 reviewer per PR)
- [ ] Schedule pair programming sessions for complex integrations

---

## Conclusion

Sprint 0 successfully established a solid foundation for the TrueSight project. The team demonstrated strong collaboration, completing all planned objectives **3 days ahead of schedule** with 100% task completion rate. 

**Key Achievements:**
- Formed a diverse 5-member team with complementary skills
- Secured professor approval on first submission
- Defined clear, measurable research question with concrete evaluation metrics
- Selected modern technology stack (Python 3.13, FastAPI, React 18, OpenCLIP)
- Established comprehensive project documentation and Wiki
- Set up GitHub repository with proper structure and workflows

The team is well-positioned to begin Sprint 1 with clear direction, defined roles, and established processes. Lessons learned from Sprint 0—particularly around earlier professor engagement and continuous documentation—will be applied to improve velocity and quality in upcoming sprints.

With infrastructure in place and scope clearly defined, Sprint 1 will focus on building the core MVP functionality: backend API, CLIP model integration, frontend interface, and database schema. The project remains on track to deliver a functional prototype within the academic semester timeline.

---

## Quick Links

**[View Burndown Charts](./Sprint-Burndown-Charts.md)** - Sprint 0 progress visualization  
**[Return to Home](./Home.md)** - Main Wiki page  
**[Team Members](./Home.md#team-members)** - Meet the TrueSight team  
**[Technology Stack](./Home.md#technology-stack)** - Technologies used  
**[System Architecture](./Home.md#system-architecture)** - Architecture diagrams  
**[Research Question](./Home.md#research-question)** - Project research focus

---

## References & Resources

**Academic Papers:**
- [CLIP: Learning Transferable Visual Models (OpenAI, 2021)](https://arxiv.org/abs/2103.00020)
- [Perceptual Image Hashing (Zauner, 2010)](https://www.phash.org/docs/pubs/thesis_zauner.pdf)
- [Merkle Trees in Distributed Systems](https://nakamotoinstitute.org/bitcoin/)

**Technical Documentation:**
- [FastAPI Documentation](https://fastapi.tiangolo.com/)
- [PyTorch Documentation](https://pytorch.org/docs/)
- [React Documentation](https://react.dev/)
- [Docker Compose Guide](https://docs.docker.com/compose/)

**Datasets:**
- [CIFAKE Dataset (Kaggle)](https://www.kaggle.com/datasets/birdy654/cifake-real-and-ai-generated-synthetic-images)
- [FaceForensics++ (Optional)](https://github.com/ondyari/FaceForensics)

---

**Sprint Completed By:** TrueSight Development Team  
**Completion Date:** February 15, 2026  
**Sprint Period:** February 4 - February 18, 2026  
**Next Sprint:** Sprint 1 (February 17 - March 2, 2026)
