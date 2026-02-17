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

**Sprint Duration:** February 10 - February 16, 2026 (7 days)  
**Total Story Points:** 13  
**Status:** ✅ Completed

| Day | Date | Tasks Completed | Points Remaining | Notes |
|-----|------|----------------|------------------|-------|
| 1 | Feb 10 | Sprint planning meeting | 13 | Sprint kickoff |
| 2 | Feb 11 | Team formation, role assignments | 10 | -3 points |
| 3 | Feb 12 | Technology stack research | 8 | -2 points |
| 4 | Feb 13 | Professor meeting, scope refinement | 5 | -3 points |
| 5 | Feb 14 | GitHub repo setup | 3 | -2 points |
| 6 | Feb 15 | Wiki creation, documentation | 1 | -2 points |
| 7 | Feb 16 | Sprint retrospective | 0 | ✅ Sprint complete |

### Sprint 0 Metrics

**Planned Velocity:** 13 story points  
**Actual Velocity:** 13 story points  
**Completion Rate:** 100%  
**Days Ahead/Behind:** On schedule  

**Burndown Visualization:**

```
Points
  13 |●
     |  ●●
  10 |      ●
   8 |        ●●
   5 |            ●
   3 |              ●
   1 |                ●
   0 |__________________●
      1  2  3  4  5  6  7  (Days)
      
Trend: Steady progress, no blockers
```

---

## Sprint 1 - Burndown Chart

**Sprint Duration:** February 17 - March 2, 2026 (14 days)  
**Total Story Points:** 30 (estimated)  
**Status:** 🚧 In Progress

### Planned Tasks

| Task | Story Points | Assignee | Status |
|------|--------------|----------|--------|
| Docker environment setup | 3 | Nikunj | ⏳ Not started |
| CLIP model integration | 8 | Deepesh | ⏳ Not started |
| pHash implementation | 5 | Ayush | ⏳ Not started |
| Basic FastAPI endpoints | 4 | Nikunj/Ayush | ⏳ Not started |
| React frontend shell | 5 | Parth | ⏳ Not started |
| SQLite database schema | 3 | Ayush | ⏳ Not started |
| Integration testing | 2 | Manas | ⏳ Not started |

**Total:** 30 story points

### Daily Progress (Updated Daily)

| Day | Date | Tasks Completed | Points Remaining | Notes |
|-----|------|----------------|------------------|-------|
| 1 | Feb 17 | - | 30 | Sprint start |
| 2 | Feb 18 | - | - | *Update daily* |
| 3 | Feb 19 | - | - | - |
| 4 | Feb 20 | - | - | - |
| 5 | Feb 21 | - | - | - |
| ... | ... | - | - | - |
| 14 | Mar 2 | - | - | Sprint end |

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
| Sprint 1 | 30 | TBD | TBD% | First development sprint |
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
**Days Remaining:** 14 days  
**Points Remaining:** 30 / 30  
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
