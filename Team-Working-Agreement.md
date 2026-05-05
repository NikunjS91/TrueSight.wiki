# Team Working Agreement

This agreement defines how the TrueSight team collaborated during the CS 691 Capstone Project (Spring 2026). It documents communication norms, meeting cadence, roles, decision-making, and Definition of Done.

**Effective Period:** Sprint 0 through Sprint 3 (Jan 2026 – May 2026)  
**Project Advisor:** Professor Kshitij Sharma  
**Course:** CS 691 — Computer Science Capstone Project, Pace University

---

## 1. Team & Roles

| Member | Primary Role | Secondary Responsibilities |
|--------|--------------|----------------------------|
| **Parth Desai** | Project Lead · Frontend · UI/UX | Stakeholder communication, demo prep, sprint reviews |
| **Deepesh Katudia** | ML/AI Engineer · Model Integration | Hybrid scoring, threshold calibration, CLIP integration |
| **Ayush Gehlot** | Backend Developer · Research | Audit trail, Merkle ledger, logging |
| **Manas Mahendra Manker** | Full-Stack Developer · Testing | All test cases (TC-01 onwards), integration validation |
| **Nikunj Shetye** | Backend Developer · DevOps | API endpoints, deployment, CI/CD, history endpoints |

Roles are primary, not exclusive — any member may contribute to any area as needed.

---

## 2. Communication

### Primary channels
| Purpose | Channel |
|---------|---------|
| Daily async updates | Team chat (Discord/Slack) |
| Code review | GitHub Pull Requests |
| Issue tracking | GitHub Issues + Jira (SCRUM project) |
| Documentation | This Wiki |
| Formal advisor sync | Email + scheduled meeting |

### Response expectations
- **Working hours (9 AM – 6 PM ET, Mon–Fri):** respond within 4 hours
- **Off-hours / weekends:** respond by next working day
- **Blockers:** flag immediately in team chat, do not wait for stand-up

### Meeting cadence
| Meeting | Frequency | Duration | Purpose |
|---------|-----------|----------|---------|
| Daily Standup | Mon–Fri | 15 min | Yesterday / Today / Blockers |
| Sprint Planning | First day of sprint | 60 min | Backlog grooming, story-point estimation |
| Sprint Review | Last day of sprint | 45 min | Demo + acceptance |
| Sprint Retrospective | After review | 30 min | What went well / improve / action items |
| Advisor Sync | Bi-weekly | 30 min | Progress + course-correction |

---

## 3. Workflow & Process

### Branching strategy
- `main` — protected, production-ready
- `feature/<short-description>` — individual feature branches
- `fix/<issue-number>` — bug fixes referencing GitHub issues

### Pull Request rules
- Every PR must be reviewed by **at least one** other team member before merge
- PR title format: `<type>: <short description>` (e.g. `feat: add Merkle ledger endpoint`)
- All CI checks must pass before merge
- The author merges their own PR after approval

### Commit message convention
- Use imperative mood: `Add Merkle ledger endpoint` not `Added` or `Adding`
- Reference issues where applicable: `Fix CORS validation (#42)`

### Issue triage
- All bugs and feature requests filed as GitHub Issues
- Story-pointed issues mirrored to Jira
- Critical bugs (production-blocker) jump the queue regardless of sprint

---

## 4. Definition of Done

A task is **Done** only when ALL of the following are true:

### Technical
- [ ] Code is merged to `main`
- [ ] All unit tests pass in CI
- [ ] Integration tests pass for end-to-end workflows
- [ ] No critical or major bugs open against the feature
- [ ] Code reviewed and approved by at least one other member

### Quality
- [ ] Logging added for new endpoints/flows
- [ ] Error handling covers edge cases (invalid input, missing data)
- [ ] Documentation updated in Wiki for any user-facing change
- [ ] API changes reflected in Swagger (`/docs`)

### Acceptance
- [ ] Acceptance criteria from the user story are demonstrably met
- [ ] Test case linked from the work item passes

---

## 5. Decision-Making

### Day-to-day
Individual member decides within their area; commits the decision via code or doc.

### Cross-cutting (architecture, scope, scheduling)
Decided in standup or planning meeting. **Default rule:** majority vote among present members. Project Lead (Parth) breaks ties.

### Technical conflicts (e.g. library choice, API shape)
1. Discuss in chat with reasoning
2. If unresolved in 24 hours, escalate to Project Lead
3. If still unresolved, ask the advisor

### Scope changes mid-sprint
Story points may be added only if removed elsewhere. Pulling work into a future sprint requires team consensus and is captured in the retrospective.

---

## 6. Conflict Resolution

| Stage | Action |
|-------|--------|
| **1.** Direct conversation between involved members |
| **2.** Bring to standup if not resolved within 1 day |
| **3.** Escalate to Project Lead |
| **4.** Escalate to Advisor (Professor Sharma) |

Treat disagreements as a problem to solve, not a person to defeat. Critique code, not people.

---

## 7. Sprint Capacity & Workload

- Each member commits to **6–8 productive hours per week** on TrueSight (in addition to other coursework)
- Story points are sized so 26–28 points per 14-day sprint distributes ~5 points per member
- If a member is overloaded by external commitments (exams, etc.), flag in standup before sprint start so work is redistributed

---

## 8. Tooling & Standards

| Area | Tool / Standard |
|------|-----------------|
| Backend language | Python 3.13 |
| Frontend framework | React 18 + Vite |
| Code style (Python) | PEP 8, type hints encouraged |
| Code style (JS/JSX) | Prettier defaults |
| Testing (backend) | pytest |
| Testing (frontend) | Manual via smoke checklist (Sprint 3) |
| Diagrams | Mermaid (in markdown) |
| Project board | Jira `SCRUM` project |

---

## 9. Retrospective Commitments

After every retrospective, each member commits to **at least one** behavioral change for the next sprint. Action items from past retros:

| Sprint | Action Item | Owner |
|--------|-------------|-------|
| Sprint 1 | Start API documentation earlier in the sprint | Nikunj |
| Sprint 2 | Lock score format before frontend work begins | Deepesh |
| Sprint 3 | Set up paid hosting for ML projects from day 1 (lesson learned) | Team |

---

## 10. Sign-off

By contributing to this repository, all team members acknowledge and commit to this working agreement.

| Member | Acknowledged |
|--------|--------------|
| Parth Desai | Completed |
| Deepesh Katudia | Completed |
| Ayush Gehlot | Completed |
| Manas Mahendra Manker | Completed |
| Nikunj Shetye | Completed |

---

*Last revised: May 4, 2026 — finalized at end of Sprint 3*

[Home](Home)
