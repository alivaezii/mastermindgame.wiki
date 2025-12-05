# 🟦 Sprint 1 Backlog  
**Goal:** Establish Python project foundation, implement core game logic, provide a working CLI, and integrate CI/CD.  
**Total Story Points:** **23 SP**

---

## 📝 Selected User Stories (from Product Backlog)

| # | User Story | Story Points |
|---|------------|--------------|
| **1** | As a player, I want to see the number of bulls and cows after each guess. | **8 SP** |
| **2** | As a user, I want to run the game from the command line. | **5 SP** |
| **3** | As a maintainer, I want each pull request to trigger automated tests and linting. | **10 SP** |

**Total: 8 + 5 + 10 = 23 SP**

---

## ✅ Acceptance Criteria
- Game logic correctly calculates bulls & cows  
- CLI executable through command line (`mastermind` command)  
- CI pipeline automatically runs tests & linting on all PRs  
- Test coverage ≥ 80% for core engine logic  
- Code is formatted using **black**, **isort**, and validated with **flake8**

---

## 🔧 Sprint Tasks (Counted Inside Story Points)

### Core Functionality  
- Implement `engine.py` (rules, scoring, validation)  
- Implement CLI (`cli.py`) using `argparse`  

### Testing & Quality  
- Set up `pytest` + coverage configuration  
- Add unit tests for scoring, rules, and CLI behavior  

### CI/CD & Tooling  
- Configure GitHub Actions pipeline (lint + tests workflow)  
- Add `environment.yml`  

### Documentation  
- Add basic usage instructions to README  
- Document Sprint 1 progress and results  

---

## 🏁 Sprint Outcome
- Functional Python-based Mastermind engine delivered  
- CLI working end-to-end  
- Test coverage > 80%  
- Automated CI/CD established  
- Coding standards enforced

---


# 🟩 Sprint 2 Backlog  
**Goal:** Improve architecture, refine CLI behavior, enhance test coverage, and stabilize the CI/CD pipeline.  
**Total Story Points:** **22 SP**

---

## 📝 Selected User Stories

| # | User Story | Story Points |
|---|------------|--------------|
| **1** | As a developer, I want the project to follow a consistent structure so that future changes become easier. | **8 SP** |
| **2** | As a user, I want improved CLI behavior and clearer validations. | **6 SP** |
| **3** | As a maintainer, I want CI/CD to run reliably on all branches. | **8 SP** |

**Total: 8 + 6 + 8 = 22 SP**

---

## ✅ Acceptance Criteria
- Refactored and improved project structure (clear engine/cli/tests separation)  
- Improved unit test coverage beyond Sprint 1  
- CLI has better input validation and more informative error messages  
- All GitHub Actions workflows run reliably and consistently  
- Wiki updated with Sprint 2 documentation  
- Coding conventions unified and enforced  

---

## 🔧 Sprint Tasks (Included Inside Story Points)

### Refactoring & Architecture  
- Restructure CLI and engine modules for clarity  
- Clean unused imports, dead code, and reorganize directory structure  

### Testing Improvements  
- Add more unit tests (edge cases, invalid inputs, scoring variations)  
- Add integration tests for CLI workflow  

### CI/CD Enhancements  
- Improve GitHub Actions workflow (matrix, caching, stability fixes)  
- Add pre-commit hooks (optional)  

### CLI Improvements  
- Add richer validation and user-friendly error handling  
- Improve command messages and usability  

### Documentation  
- Update Sprint 2 progress in Wiki  
- Add clearer explanations in README  
- Maintain consistency across all documents  

---

## 🏁 Sprint Outcome
- Codebase is cleaner, more modular, and easier to maintain  
- CLI experience improved with better messages and validation  
- Test suite expanded and more robust  
- CI/CD pipeline stabilized and consistently green  
- Documentation updated and aligned with project progress  

---
# 🟨 Sprint 3 Backlog  
**Goal:** Deliver the initial GUI prototype, finalize project documentation, and Dockerize the project.  
**Total Story Points:** **23 SP**

---

## 📝 Selected User Stories

| # | User Story | Story Points |
|---|------------|--------------|
| **1** | As a player, I want a GUI prototype so I can visually play the game. | **13 SP** |
| **2** | As a maintainer, I want the project Dockerized so it runs consistently across all environments. | **5 SP** |
| **3** | As a student, I want complete documentation so I can submit a professional final project. | **5 SP** |

**Total: 13 + 5 + 5 = 23 SP**

---

## ✅ Acceptance Criteria
- GUI prototype runs successfully (input + output area)  
- GUI communicates correctly with the engine  
- Dockerfile builds a working CLI container  
- Complete Wiki documentation (Sprint 1–3 + Retrospectives)  
- Sidebar structure reorganized and cleaned  
- Project folder structure cleaned and consistent  

---

## 🔧 Sprint Tasks (Included Inside Story Points)

### GUI Development  
- Create initial `gui/` module layout  
- Implement basic GUI components (input field, output log, submit button)  
- Connect GUI logic to engine scoring functions  

### Dockerization  
- Write Dockerfile for CLI version  
- Test Docker build locally  
- Add instructions to README for running the Dockerized app  

### Documentation & Project Cleanup  
- Add Sprint 3 summary and retrospective to Wiki  
- Finalize full project documentation for submission  
- Restructure sidebar for clarity  
- Clean non-used files, reorganize project folders  
- Ensure consistency between CLI, GUI, and engine  

---

## 🏁 Sprint Outcome
- GUI prototype delivered and functioning  
- Dockerized project ready for reproducible execution  
- Full documentation package delivered  
- Overall project structure cleaned and finalized  
- Ready for course submission and demonstration  

---
