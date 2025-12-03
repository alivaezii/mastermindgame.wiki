# 📝 Sprint Retrospectives

This page documents all retrospectives conducted throughout the Mastermind Game project.  
Retrospectives follow a consistent SCRUM format: *What went well, What didn’t go well, Lessons learned, Action items.*

---

# 🔄 Retro 0 – Pre-Sprint / Technology Migration Decision  
**Date:** 03.11.2025  
**Scope:** Transition phase before Sprint 1  
**Source:** Team discussion + Retrospective notes from initial Java version

## Summary  
The project originally started in Java, but the team struggled due to low experience with Java, inconsistent progress, and a sudden Product Owner change.  
After a full discussion, the team decided to migrate from **Java → Python** to enable faster development, better testing, and higher quality.

## What Went Well  
- Open and transparent discussion among all team members  
- Team alignment toward a single technology choice  
- Agreement on adopting CI/CD and testing from the very beginning  

## What Didn’t Go Well  
- Java slowed down delivery significantly  
- Code inconsistencies due to uneven Java knowledge  
- First sprint goals became unrealistic  
- Late PO replacement caused planning issues  

## Lessons Learned  
- Technology must match the team's strengths  
- Establish quality tools (CI/CD, linting, testing) before feature development  
- Avoid continuing with a tech stack that harms velocity  

## Action Items  
- Initialize Python repository  
- Move backlog items into new context  
- Align coding/style guidelines  
- Prepare environment.yml + testing framework  

---

# 🔄 Retro 1 – End of Sprint 1 (Python Foundations)

**Date:** 15.11.2025  
**Sprint Focus:** Core logic, initial CLI, test environment, CI  
**Context Note:** Team was simultaneously preparing for university exams, which impacted capacity.

## What Went Well  
- Successful migration to Python completed  
- Core game engine implemented cleanly  
- CLI prototype created  
- pytest + coverage integrated  
- GitHub Actions pipeline successfully configured  

## What Didn’t Go Well  
- Team exam schedule reduced working capacity  
- Delays in code reviews due to overlapping deadlines  
- Limited time for documenting decisions  
- Developers learned Typer/argparse in parallel with implementation → slowed initial progress  

## Lessons Learned  
- Capacity planning must consider exam weeks  
- Smaller, more frequent merges are easier to review  
- Clear division of responsibilities improves speed  

## Action Items  
- Improve documentation during development  
- Refine CLI structure  
- Increase unit test coverage  
- Start GUI discussion for next sprints  

---

# 🔄 Retro 2 – End of Sprint 2 (Testing, CI/CD, Refactoring)

**Date:** 28.11.2025  
**Sprint Focus:** Refactoring, improved CLI, coverage, linting, CI enhancements  
**Context Note:** Team was working on **Master thesis disposition**, group assignments, and exam preparation → reduced team availability.

## What Went Well  
- Codebase fully refactored and stabilized  
- Testing coverage improved significantly  
- Formatting/linting automated across all PRs  
- CI workflow became reliable and predictable  
- Contribution workflow clearer (branching, PRs, reviews)

## What Didn’t Go Well  
- Time pressure due to disposition + exam workload  
- Some tasks postponed to Sprint 3 (GUI, UX improvements)  
- Few PR conflicts because of parallel work  
- Limited time for pair programming or technical discussion  

## Lessons Learned  
- During high-load academic periods, sprint goals must be smaller  
- Early communication avoids merge conflicts  
- CI pipeline must run before large PRs  
- GUI tasks should be planned in a separate sprint (Sprint 3)

## Action Items  
- Prepare GUI architecture for Sprint 3  
- Strengthen PR discipline (small, frequent commits)  
- Add more tests for edge cases  
- Document Sprint 2 decisions in Wiki  

---

# 🔄 Retro 3 – End of Sprint 3 (GUI Prototype, Documentation & Integration)

**Date:** 12.12.2025  
**Sprint Focus:** GUI prototype, Wiki documentation, integration improvements  
**Context Note:** Team had limited availability due to university exams, group project deadlines, and Master thesis disposition preparation.

## What Went Well
- Initial GUI prototype created and connected with core game logic  
- All Sprint pages (Sprint 1, 2, and 3) documented in the Wiki  
- Retrospective history and project timeline consolidated  
- Stable integration of CLI, engine, and GUI structure  
- Good collaboration despite heavy academic workload  
- Codebase now cleaner and more consistent

## What Didn’t Go Well
- Limited team capacity due to exams and academic workload  
- GUI implementation progressed slower than planned  
- Some planned UX improvements postponed  
- Occasional merge conflicts from parallel work on GUI/CLI  
- Reduced time for testing and pair programming

## Lessons Learned
- During exam-heavy periods, sprint goals must be significantly reduced  
- GUI/UX development requires dedicated design time  
- More frequent small PRs help avoid merge conflicts  
- Sync meetings are essential when GUI and CLI evolve together

## Action Items
- Finalize GUI structure and improve layout for Sprint 4  
- Add additional unit tests for GUI-related logic  
- Improve alignment between CLI flow and GUI interactions  
- Schedule earlier coordination sessions for design-heavy tasks

---
# ✔ Summary of Retrospective Evolution

| Retro | Focus | Key Outcome |
|-------|--------|-------------|
| **Retro 0** | Migration decision | Java → Python transition approved |
| **Retro 1** | First Python sprint | Core engine, CLI, CI setup completed |
| **Retro 2** | Quality & refactoring | Testing, linting, CI/CD matured |
| **Retro 3** | GUI & documentation | GUI prototype + full Wiki documentation |

