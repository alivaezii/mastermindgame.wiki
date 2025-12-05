# 📘 Product Backlog

This Product Backlog summarizes all functional and technical requirements of the **Mastermind Game** project.  
Items are grouped by **Epics**, prioritized with the **MoSCoW** method, and aligned with official **Story Points** used in Sprint 1–3.

Story Points reference:  
- Sprint 1 → **23 SP**  
- Sprint 2 → **22 SP**  
- Sprint 3 → **23 SP**

A ✔ symbol indicates completed items.

---

# 🧩 EPIC 1 — Game Logic (Engine)
**Total Story Points in this Epic: 8 SP (completed in Sprint 1)**

### MUST
| Item | Status | SP |
|------|--------|----|
| Implement core bulls & cows logic | ✔ | **8 SP** |
| Validate input values (length/alphabet/duplicates) | ✔ | included |
| Generate secret code dynamically | ✔ | included |
| Add edge-case validation (empty input, invalid symbols) | Pending | – |

### SHOULD
- Add difficulty modes (easy/medium/hard)  
- Add configurable attempt limits  

### COULD
- Support custom rule sets  
- Add “learning mode” with hints  

### WON’T
- AI-based solver  

---

# 💻 EPIC 2 — CLI & User Interaction
**Total Story Points: 5 SP (Sprint 1) + 6 SP (Sprint 2)**

### MUST
| Item | Status | SP |
|------|--------|----|
| Implement CLI interface | ✔ | **5 SP** |
| Add CLI arguments (`--length`, `--alphabet`, `--allow-duplicates`) | ✔ | included |
| Validate CLI inputs | ✔ | included |
| Display bulls & cows results | ✔ | included |

### SHOULD
| Item | Status | SP |
|------|--------|----|
| Improve error messages & UX | ✔ | **6 SP** |

### COULD
- Add colored CLI output  
- Add guess history display  

### WON’T
- Full animated TUI  

---

# 🖥️ EPIC 3 — GUI (Graphical Interface)
**Total Story Points: 13 SP (Sprint 3)**

### MUST
| Item | Status | SP |
|------|--------|----|
| Create GUI prototype (input/output) | ✔ | **13 SP** |
| Integrate GUI with engine | ✔ | included |

### SHOULD
- Final GUI layout  
- Add restart & exit buttons  
- Add validation dialogs  

### COULD
- Color themes  
- Animations / transitions  
- Sound effects  

### WON’T
- Mobile version  

---

# 🧪 EPIC 4 — Quality Assurance (Tests, Linting, CI/CD)
**Total Story Points: 10 SP (Sprint 1) + 8 SP (Sprint 2)**

### MUST
| Item | Status | SP |
|------|--------|----|
| Implement unit tests | ✔ | included in **10 SP** |
| Integrate pytest / pytest-cov | ✔ | included |
| Setup GitHub Actions CI (lint + tests) | ✔ | included |
| Enforce black, isort, flake8 | ✔ | included |
| Maintain ≥80% test coverage | ✔ | included |

### SHOULD
| Item | Status | SP |
|------|--------|----|
| Add integration tests | ✔ | **8 SP** |
| Add GUI smoke test | Pending | – |

### COULD
- Mutation testing  
- Full E2E GUI tests  

### WON’T
- Performance testing  

---

# 🐳 EPIC 5 — Deployment & Dockerization
**Total Story Points: 5 SP (Sprint 3)**

### MUST
| Item | Status | SP |
|------|--------|----|
| Create Dockerfile | ✔ | **5 SP** |
| Ensure CLI runs inside container | ✔ | included |
| Add Docker usage in README | ✔ | included |

### SHOULD
- Add GUI support in Docker (optional X11/VNC)

### COULD
- Multi-stage build optimization  
- Docker Compose scenarios  

### WON’T
- Kubernetes deployment  

---

# 📝 EPIC 6 — Documentation & Project Structure
**Total Story Points: 5 SP (Sprint 3)**

### MUST
| Item | Status | SP |
|------|--------|----|
| Sprint 1–3 documentation | ✔ | **5 SP** |
| Create Agile Hub Home page | ✔ | included |
| Add Retrospectives (0–3) | ✔ | included |
| Move team section to Footer | ✔ | included |
| Improve Sidebar navigation | ✔ | included |

### SHOULD
- Add Agile metrics (velocity, burndown)  
- Add architecture diagram  

### COULD
- Contributor guidelines  
- Code architecture deep-dive  

### WON’T
- Multi-language Wiki  

---

# 📊 Backlog Completion Summary

| Epic | Completion |
|------|------------|
| EPIC 1 – Game Logic | 80% |
| EPIC 2 – CLI & UX | 90% |
| EPIC 3 – GUI | 40% |
| EPIC 4 – QA & CI | 85% |
| EPIC 5 – Docker | 90% |
| EPIC 6 – Documentation | 100% |

---

# ✔ Overall Project Status
- **Core engine:** Completed  
- **CLI:** Completed  
- **Dockerization:** Completed  
- **GUI prototype:** Delivered  
- **Documentation:** Fully completed  
- **Project ready for submission.**

