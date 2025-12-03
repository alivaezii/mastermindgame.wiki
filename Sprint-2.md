
# 📌 Sprint 2 – Full Summary

## 1. Sprint Goal
Achieve ≥ 90% total test coverage, complete CLI testing, finalize CI workflow, and improve project documentation for onboarding.

## 2. Completed Stories (Sprint 2)

### **Story 2 – Command Line Interface (CLI)**
**As a user**, I want to play Mastermind from the command line with configurable options.

**Acceptance Criteria**
- CLI supports:
  - `--length`
  - `--alphabet`
  - `--allow-duplicates` / `--no-duplicates`
  - `--seed`
- Display attempts + win message  
- Full `--help` support  
- CLI tests ≥ 85% coverage  

**Tasks**
- [Dev2] Implement CLI logic (argparse)  
- [Dev2] Create `tests/test_cli.py`  
- [Dev3] Integrate CLI tests into CI  

**Status:** ✅ Done

---

### **Story 4 – Test Coverage Improvement**
**As a maintainer**, I want overall coverage ≥ 90%.

**Acceptance Criteria**
- Engine + CLI ≥ 90%  
- pytest-cov enabled  
- Failing tests block merge  

**Tasks**
- [Dev1] Add missing tests  
- [Dev2] Mock input() and generate_secret  
- [Dev3] Add coverage flags in CI  

**Status:** ✅ Done

---

### **Story 6 – Documentation & Onboarding**
**As a new contributor**, I want clear setup and testing instructions.

**Acceptance Criteria**
- README updated  
- Contribution workflow described  
- Test guide added  

**Tasks**
- [Dev2] Update README (Python 3.11)  
- [SM] Add workflow to Wiki  

**Status:** ✅ Done

---

### **Story 3 – CI & Tooling (Enhancements in Sprint 2)**
**Acceptance Criteria**
- CI runs pytest + coverage + lint  
- Pre-commit hooks validated  

**Status:** ✅ Done

---

## 3. Sprint 2 Deliverables

| Category | Deliverable |
|----------|-------------|
| CLI | Full argparse CLI + tests |
| Tests | Complete engine + CLI test suite |
| Coverage | >90% coverage across modules |
| CI | Updated workflow with pytest-cov |
| Documentation | Updated README + onboarding guide |

---

## 4. Sprint 2 Burndown Summary

| Day | Remaining Points |
|----------|-------------|
| 1   | 16 |
| 3   | 12 |
| 5   | 10 |
| 7   | 6 |
| 10  | 2 |
| 14  | 0 |

---

## 5. Sprint 2 Retrospective

### What went well
- Stable CI/CD process  
- Strong test suite  
- Code quality significantly improved  

### What could be improved
- Earlier test alignment  
- Reduce manual testing  
- Better developer workflow documentation  

### Action Items
- Short Python onboarding video  
- Create coding style guide  
- Update Definition of Done  

---

## 6. Definition of Done (Sprint 2)
- Tests pass (≥90% coverage)  
- Linting & formatting clean  
- CI workflow green  
- README updated  
- PR reviewed & merged  

---
![WhatsApp Bild 2025-12-02 um 18 19 14_cbebc59a](https://github.com/user-attachments/assets/21f21850-7180-4a75-83d7-4cb8152aa3a7)

---

# 📦 Combined Deliverables (Sprint 1 + Sprint 2)

### Core Codebase
- `engine.py`  
- `cli.py`

### Test Suite
- `tests/test_engine.py`  
- `tests/test_cli.py`

### CI/CD Pipeline
- `.github/workflows/ci.yml`  
- `pre-commit-config.yaml`

### Documentation
- README  
- Wiki pages  
- Developer workflow  
- Environment setup (Python 3.11)

---

# 🎯 Project Status After Sprint 2
The Mastermind Python project is now stable, fully tested, CI-enabled, documented, and ready for feature expansion.  
Sprint 3 will focus on:
- Colored output  
- Scoreboard JSON storage  
- Packaging for PyPI  

