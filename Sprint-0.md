# Sprint 0 - Project Setup & Planning

**Status:** ✅ Completed  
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
- [ ] Create team working agreement *(In Progress)*
- [ ] Initial architecture design *(Next Sprint)*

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
- ✅ Approved topic as "timely and academically relevant"
- ⚠️ Narrow scope to core MVP features
- ⚠️ Focus on functional over feature-rich
- ⚠️ Define clear evaluation metrics
- ⚠️ Emphasize building and validation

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
- ✅ GitHub repository created and configured
- ✅ Comprehensive Wiki home page
- ✅ Project description with technical details
- ✅ Research question formally defined
- ✅ Team roster with contact information
- ✅ Technology stack documented

### Infrastructure
- ✅ Repository: https://github.com/NikunjS91/TrueSight
- ✅ Wiki initialized with navigation
- ✅ Issue tracking enabled
- ✅ Project board structure planned

---

## Challenges & Learnings

### Challenges Encountered
1. **Scope Definition:** Initial project scope was too ambitious with 10+ advanced features. Required narrowing to core MVP.
2. **Research vs Implementation Balance:** Finding the right balance between academic research requirements and practical software development.
3. **Technology Selection:** Evaluating multiple ML frameworks and deciding on the optimal stack for the project timeline.

### Key Learnings
1. **Importance of Early Scope Control:** Professor feedback emphasized focusing on 4 core features done excellently rather than 10 features done poorly.
2. **Measurable Success Criteria:** Need for concrete evaluation metrics (Accuracy, Precision, Recall, F1) to validate research hypothesis.
3. **Collaborative Tools:** Setting up proper infrastructure (GitHub, Wiki, Project Board) early saves time later.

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

**Sprint 1 Goals (Upcoming):**
1. Implement basic FastAPI backend with health check endpoint
2. Set up Docker development environment (backend + frontend containers)
3. Integrate CLIP model and generate test embeddings
4. Create React frontend shell with routing structure
5. Implement pHash generation for uploaded images
6. Design and implement SQLite database schema

**Definition of Done for Sprint 1:**
- Backend API responds to health check requests
- Docker Compose successfully starts both frontend and backend
- CLIP model loads and generates embeddings for test images
- Frontend displays basic upload interface
- pHash generates correctly for sample images
- Database tables created with proper schema

---

## Sprint Retrospective

### What Went Well ✅
- Team formed quickly and all members committed
- Professor approval obtained on first submission
- Clear research question defined
- Technology stack selected with team consensus
- Comprehensive documentation created

### What Could Be Improved ⚠️
- Earlier engagement with professor for scope validation
- More detailed initial timeline planning
- Clearer role definitions from day one

### Action Items for Next Sprint 🎯
- [ ] Schedule weekly team sync meetings (fixed time)
- [ ] Create GitHub project board with Sprint 1 tasks
- [ ] Set up Slack/Discord channel for daily updates
- [ ] Assign specific components to each team member
- [ ] Download CIFAKE dataset and validate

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
