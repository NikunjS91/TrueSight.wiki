# Sprint Burndown Charts

A burndown chart visually tracks the remaining work (story points) throughout a sprint, helping the team monitor progress and identify potential delays early.

---

## What is a Burndown Chart?

A burndown chart shows:
- **Y-axis:** Story points or tasks remaining
- **X-axis:** Days in the sprint
- **Ideal line:** Expected linear progress (gray/dotted)
- **Actual line:** Real progress (blue/solid)

### Visual Example

```
Story Points
     ↑
 50  |●................................ Ideal burndown
     |  ●
 40  |    ●●
     |        ●
 30  |          ●                     ← Actual progress
     |            ●●
 20  |                ●
     |                  ●
 10  |                    ●
   0 |______________________●_______→ Days
     1   3   5   7   9   11  13  14
     
Sprint Status: ✅ Completed on time
Velocity: 50 story points in 14 days
```

---

## Sprint 0 - Burndown Chart

**Sprint Duration:** February 4 - February 18, 2026 (15 days)  
**Total Tasks:** 4  
**Status:** ✅ Completed

| Day | Date | Tasks Completed | Tasks Remaining | Notes |
|-----|------|----------------|------------------|-------|
| 1 | Feb 4 | Sprint planning meeting | 4 | Sprint kickoff |
| 2 | Feb 5 | Team formation complete | 3 | -1 task |
| 3-7 | Feb 6-9 | Technology stack research, role refinement | 3 | Planning & research phase |
| 8 | Feb 10 | GitHub repo setup, initial configuration | 2 | -1 task |
| 9 | Feb 11 | Repository structure established | 2 | Infrastructure phase |
| 10 | Feb 12 | Wiki page creation started | 1 | -1 task |
| 11-13 | Feb 13-14 | Documentation and wiki development | 1 | Content creation |
| 14 | Feb 15 | Sprint retrospective & wiki completion | 0 | -1 task, ✅ Sprint complete |
| 15 | Feb 16-18 | Buffer period, final reviews | 0 | Sprint closed |

### Sprint 0 Metrics

**Planned Tasks:** 4  
**Completed Tasks:** 4  
**Completion Rate:** 100%  
**Velocity:** 0.27 tasks/day  
**Days Ahead/Behind:** Completed 3 days early (on Feb 15)  

### Enhanced Sprint 0 Burndown Chart

![Sprint 0 Burndown - Enhanced](https://raw.githubusercontent.com/NikunjS91/TrueSight/main/docs/images/charts/sprint0_burndown_enhanced.png)

**Chart Features:**
- **Blue Line with Dots:** Ideal burndown trajectory (linear decline from 4 to 0)
- **Orange Line with Dots:** Actual task completion progress
- **Green Star (⭐):** Sprint completion marker on February 15, 2026
- **Green Dashed Line:** Vertical completion date indicator
- **Gray Shading:** Weekend periods (Saturdays & Sundays)
- **Status Box:** Real-time sprint completion information (upper left)

**Key Insights:**
- Sprint maintained steady velocity after initial 3-day planning phase (Feb 4-6)
- Consistent progress during weekdays with expected slowdown on weekends (Feb 8-9, 15-16)
- Completed 3 days ahead of schedule, demonstrating efficient planning and execution
- No significant blockers or delays encountered during sprint

### Standard Sprint 0 Burndown Chart

For reports and presentations requiring a simpler visualization:

![Sprint 0 Burndown - Standard](https://raw.githubusercontent.com/NikunjS91/TrueSight/main/docs/images/charts/sprint0_burndown.png)

**Download Options:**
- [Enhanced Version (PNG, 300 DPI)](https://raw.githubusercontent.com/NikunjS91/TrueSight/main/docs/images/charts/sprint0_burndown_enhanced.png)
- [Enhanced Version (PDF)](https://raw.githubusercontent.com/NikunjS91/TrueSight/main/docs/images/charts/sprint0_burndown_enhanced.pdf)
- [Standard Version (PNG, 300 DPI)](https://raw.githubusercontent.com/NikunjS91/TrueSight/main/docs/images/charts/sprint0_burndown.png)
- [Standard Version (PDF)](https://raw.githubusercontent.com/NikunjS91/TrueSight/main/docs/images/charts/sprint0_burndown.pdf)

---

## Sprint 1 - Burndown Chart

**Sprint Duration:** March 4 - March 18, 2026 (14 days)  
**Total Story Points:** 21  
**Status:** � In Progress

### Planned Tasks

| User Story | Story Points | Assignee | Status |
|------------|--------------|----------|--------|
| US-1 Image Registration | 3 | Nikunj | ⏳ To Do |
| US-2 Image Analysis | 5 | Nikunj + Deepesh | ⏳ To Do |
| US-3 SQLite Storage + History | 2 | Ayush | ⏳ To Do |
| US-4 Hamming Distance | 3 | Deepesh | ⏳ To Do |
| US-5 Image Classification | 3 | Deepesh | ⏳ To Do |
| US-6 Backend API Testing | 5 | Manas | ⏳ To Do |

**Total: 21 story points**

### Daily Progress (Updated Daily)

| Day | Date | Tasks Completed | Points Remaining | Notes |
|-----|------|----------------|------------------|-------|
| 1 | Mar 4 | - | 21 | Sprint start |
| 2 | Mar 5 | - | - | *Update daily* |
| 3 | Mar 6 | - | - | - |
| 4 | Mar 7 | - | - | - |
| 5 | Mar 8 | - | - | - |
| 6 | Mar 9 | - | - | - |
| 7 | Mar 10 | - | - | - |
| 8 | Mar 11 | - | - | - |
| 9 | Mar 12 | - | - | - |
| 10 | Mar 13 | - | - | - |
| 11 | Mar 14 | - | - | - |
| 12 | Mar 15 | - | - | - |
| 13 | Mar 16 | - | - | - |
| 14 | Mar 17 | - | - | - |
| 15 | Mar 18 | - | 0 | Sprint end |

*This table will be updated at the end of each day during the sprint.*

---

## Sprint 2 - Burndown Chart

**Sprint Duration:** TBD  
**Total Story Points:** TBD  
**Status:** 📋 Planned

*Chart will be populated during Sprint 2.*

---

## How to Read Burndown Charts

### ✅ Healthy Sprint Patterns

**Steady Downward Slope:**
```
●
  ●●
    ●●
      ●●
        ●  ← Team working consistently
```
**Meaning:** Team is making steady progress, on track to finish.

**Ahead of Schedule:**
```
●
  ●●●●
        ●
          ●  ← Actual below ideal
```
**Meaning:** Team is working faster than expected, might finish early.

---

### ⚠️ Warning Patterns

**Flat Line (No Progress):**
```
●●●●●●
        ●●  ← Sudden drop at end
```
**Meaning:** Team procrastinating or blocked. Risk of late delivery.

**Rising Line (Scope Creep):**
```
●
  ●
    ●●  ← Points increasing!
```
**Meaning:** New tasks being added mid-sprint. Need scope control.

---

### 🚨 Critical Patterns

**Staying Above Ideal:**
```
●
  ●
    ●●  ← Consistently behind
      ●●
```
**Meaning:** Team is behind schedule. Needs immediate action:
- Remove low-priority tasks
- Request help from team
- Extend sprint deadline (last resort)

---

## Sprint Velocity Tracking

Tracking velocity helps predict future sprint capacity.

| Sprint | Planned Points | Completed Points | Velocity | Notes |
|--------|---------------|------------------|----------|-------|
| Sprint 0 | 13 | 13 | 100% | Setup phase, smaller scope |
| Sprint 1 | 21 | TBD | TBD% | First development sprint |
| Sprint 2 | TBD | TBD | TBD% | - |
| Sprint 3 | TBD | TBD | TBD% | - |
| Sprint 4 | TBD | TBD | TBD% | - |

**Average Velocity:** Will be calculated after Sprint 2

**Velocity Trend:**
```
Points
    ↑
 40 |
 30 |     ■
 20 |
 10 | ■
  0 |___________→ Sprints
    S0  S1  S2
```

---

## Story Point Estimation Guide

For TrueSight project, we use the following scale:

| Points | Complexity | Time Estimate | Example |
|--------|-----------|---------------|---------|
| 1 | Trivial | < 2 hours | Update README, fix typo |
| 2 | Simple | 2-4 hours | Add new API endpoint (CRUD) |
| 3 | Easy | 4-8 hours | Implement basic UI component |
| 5 | Medium | 1-2 days | Integrate external library (CLIP) |
| 8 | Complex | 2-3 days | Design and implement database schema |
| 13 | Very Complex | 3-5 days | Build complete feature (pHash + tests) |
| 20+ | Epic | 1+ week | Should be broken into smaller tasks |

**Rule:** If a task is >13 points, break it down into smaller subtasks.

---

## Burndown Best Practices

### Daily Updates
- Update the chart at the **same time each day** (e.g., end of day standup)
- Mark tasks as "Done" only when **fully tested and merged**
- Be honest about progress - don't hide delays

### Sprint Planning
- Use average velocity from past sprints to plan capacity
- Don't overcommit - better to under-promise and over-deliver
- Leave 10-20% buffer for unexpected issues

### Mid-Sprint Adjustments
- **Day 3-4:** Review chart - are we on track?
- **If behind:** Remove lowest priority tasks or extend hours
- **If ahead:** Pull in additional tasks from backlog

### Sprint Retrospective
- Review final burndown chart
- Discuss what caused flat periods or delays
- Identify process improvements for next sprint

---

## Tools for Burndown Charts

### Manual Tracking
- **Excel/Google Sheets:** Simple, flexible, good for small teams
- **Template:** Create your own based on tables above

### GitHub Projects
- **Built-in burndown charts** when using story point labels
- Automatically updates as issues move to "Done"
- Integration with repository

### Third-Party Tools
- **Jira** - Industry standard, free for students
- **Trello + Burndown Power-Up** - Visual kanban + charts
- **ZenHub** - GitHub extension with sprint tracking

---

## Current Sprint Status

**Active Sprint:** Sprint 1  
**Started:** March 4, 2026  
**Days Remaining:** 14 days  
**Points Remaining:** 21 / 21  
**Burn Rate:** 0 points/day (sprint just started)  
**Projected Completion:** On track (pending updates)

---

## Quick Links

- [Sprint 0 Retrospective](Sprint-0)
- [Sprint 1 Planning](Sprint-1)
- [GitHub Project Board](https://github.com/NikunjS91/TrueSight/projects)
- [Task Tracking](https://github.com/NikunjS91/TrueSight/issues)

---

*Last Updated: February 16, 2026*  
*Page maintained by: Project Team*  
*Update frequency: Daily during active sprints*
