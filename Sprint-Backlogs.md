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
