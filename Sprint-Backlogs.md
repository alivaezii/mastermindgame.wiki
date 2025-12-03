# 📂 Sprint Backlogs — Overview

This page provides a consolidated view of all Sprint Backlogs for Sprint 1, Sprint 2, and Sprint 3.  
Each Sprint Backlog contains selected user stories, their associated tasks, and acceptance criteria.  
This page complements the **Product Backlog** and individual **Sprint documentation pages**.

---

# 🟦 Sprint 1 Backlog
**Goal:** Establish Python project foundation, implement core game logic, setup CLI, and integrate CI/CD.

### 📝 Selected User Stories (from Product Backlog)
1. **As a player**, I want to see the number of bulls and cows after each guess.  
2. **As a user**, I want to run the game from the command line.  
3. **As a maintainer**, I want each pull request to trigger automated tests and linting.

### ✅ Acceptance Criteria
- Game logic correctly returns bulls & cows  
- CLI executable through command line  
- CI pipeline triggered on PR  
- Test coverage ≥ 80% for core logic  
- Code formatted using black, isort, flake8  

### 🔧 Sprint Tasks
- Implement `engine.py` (rules, scoring, validation)  
- Implement CLI (`cli.py`) using Typer/argparse  
- Set up pytest & coverage  
- Configure GitHub Actions for linting + tests  
- Add environment.yml  
- Initial documentation in README  

---

# 🟩 Sprint 2 Backlog
**Goal:** Improve code quality, refine CLI, enhance test coverage, and stabilize CI/CD pipeline.

### 📝 Selected User Stories
1. **As a developer**, I want the code to follow a consistent structure so future changes are easier.  
2. **As a user**, I want improved CLI behavior and clearer validations.  
3. **As a maintainer**, I want CI/CD to run reliably on all branches.

### ✅ Acceptance Criteria
- Refactored project structure (engine/cli/tests separation)  
- Improved test coverage  
- Enhanced CLI validation + UX messages  
- Linting & formatting automated on PR  
- CI pipeline stable  
- Wiki updated for Sprint 2  

### 🔧 Sprint Tasks
- Refactor CLI and engine modules  
- Improve unit tests + integration tests  
- Add GitHub Actions enhancements  
- Improve error handling in CLI  
- Update documentation and Wiki  
- Align coding conventions  

---

# 🟨 Sprint 3 Backlog
**Goal:** Deliver initial GUI prototype, finalize documentation, and Dockerize the project.

### 📝 Selected User Stories
1. **As a player**, I want a GUI prototype so I can play the game visually.  
2. **As a maintainer**, I want to Dockerize the project so it runs consistently across devices.  
3. **As a student**, I want complete sprint documentation so the project is presentable for submission.

### ✅ Acceptance Criteria
- GUI prototype runs (input + output area)  
- GUI connected to engine logic  
- Dockerfile builds and runs CLI version  
- Wiki documentation complete (Sprint 1–3 + Retrospectives)  
- Sidebar restructured  
- Project folder cleaned  

### 🔧 Sprint Tasks
- Implement `gui/` module structure  
- Integrate GUI with engine  
- Create Dockerfile  
- Test Docker build locally  
- Add Sprint 3 documentation + retro  
- Consolidate project structure  
- Improve CLI/engine consistency  

---

# 📌 Summary Table (Backlog Selection per Sprint)

| Sprint | Core Focus | Selected Backlog Themes | Status |
|--------|------------|--------------------------|---------|
| **Sprint 1** | Foundation, CLI, Engine | Game logic, CLI, CI/CD | ✅ Completed |
| **Sprint 2** | Quality & Cleanup | Refactoring, testing, CI | ✅ Completed |
| **Sprint 3** | GUI & Docker | GUI prototype, Docker, docs | ✅ Completed |

---

