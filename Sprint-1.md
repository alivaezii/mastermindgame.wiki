# 📌 Sprint 1 – Full Summary

## 1. Sprint Goal
Migrate the Mastermind game from Java to Python 3.11 and deliver a fully functional, test-covered CLI game engine with automated CI/CD pipeline and Python tooling.

---

## 2. Completed Stories (Sprint 1)

### **Story 1 – Core Game Engine**
**As a player**, I want accurate bulls and cows feedback so I can improve my next attempt.

**Acceptance Criteria**
- `engine.py` implements:
  - `Rules`
  - `validate_guess`
  - `score`
- Correct support for duplicates / non-duplicates  
- Invalid guesses raise `ValueError`  
- Unit tests ≥ 90% coverage  

**Tasks**
- [Dev1] Implement Rules, validate_guess, score  
- [Dev1] Write tests (`tests/test_engine.py`)  
- [Dev3] Add coverage report to CI  

**Status:** ✅ Done

---

### **Story 3 – Continuous Integration & Tooling**
**As a maintainer**, I want automated tests + linting to run on every PR.

**Acceptance Criteria**
- GitHub Actions run:
  - pytest  
  - black  
  - isort  
  - flake8  
- Pre-commit hooks added  
- CI green on `main` and `develop`  

**Tasks**
- [Dev3] Add `.github/workflows/ci.yml`  
- [Dev3] Configure environment.yml / requirements  
- [Dev3] Add badges to README  

**Status:** ✅ Done

---

### **Story 5 – Refactor & Code Quality**
**As a developer**, I want consistent formatting and imports.

**Acceptance Criteria**
- black, isort, flake8 configured  
- Code conforms to PEP 8  
- Pre-commit hooks pass  

**Tasks**
- [Dev3] Configure `.flake8`, `pyproject.toml`  
- [All] Apply formatting  

**Status:** ✅ Done

---

### **Story 8 – Process Improvement**
**As a team**, we want better workflow and alignment.

**Acceptance Criteria**
- Python onboarding session  
- Coding style documented  
- JIRA board migrated  

**Tasks**
- [Scrum Master] Training session  
- [Dev3] Update Workflow  
- [PO] Confirm Sprint Goal  

**Status:** ✅ Done

---

## 3. Sprint 1 Deliverables

| Area | Deliverable |
|------|---------------|
| Engine | Core game engine (`engine.py`) |
| Tests | Full engine test suite, >90% coverage |
| CI | GitHub Actions CI + pre-commit hooks |
| Tooling | PEP 8 formatting, import sorting |
| Documentation | Initial README and workflow notes |


---

![1WhatsApp Bild 2025-11-05 um 18 16 18_e2af1aa2](https://github.com/user-attachments/assets/5fec193a-58b3-4724-bef1-9e6770499250)

---

## 4. Definition of Done (Sprint 1)
- All tests green  
- Coverage ≥ 90%  
- Linting/formatting checks pass  
- CI workflow green  
- README updated  
- Code review approved  


