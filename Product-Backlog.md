# 📘 Product Backlog – Final Version
This Product Backlog summarizes all functional and technical requirements of the **Mastermind Game** project.  
Backlog items are grouped by **Epics** and prioritized using the **MoSCoW** method:

- **M (Must-have)** – Essential for core functionality
- **S (Should-have)** – Important but not critical
- **C (Could-have)** – Optional enhancements
- **W (Won’t-have)** – Out of scope for this version

A ✔ symbol indicates completed items.

---

# 🧩 EPIC 1 — Game Logic (Engine)

### **MUST**
- ✔ Implement core bulls & cows logic  
- ✔ Validate input values (length, alphabet, duplicates)  
- ✔ Generate secret code dynamically  
- Add edge-case validation (e.g., empty input, special characters)

### **SHOULD**
- Add difficulty modes (easy / medium / hard)  
- Add configurable attempt limits  

### **COULD**
- Support custom rule sets  
- Add “learning mode” with hints  

### **WON’T**
- AI-based solver (future research)

---

# 💻 EPIC 2 — CLI & User Interaction

### **MUST**
- ✔ Implement CLI interface  
- ✔ Add arguments: `--length`, `--alphabet`, `--allow-duplicates`  
- ✔ Validate CLI inputs  
- ✔ Display bulls & cows results properly  

### **SHOULD**
- Improve error messages & UX feedback  

### **COULD**
- Add colorized CLI output  
- Add history of guesses (scrollable)

### **WON’T**
- Full TUI (text UI with animations)

---

# 🖥️ EPIC 3 — GUI (Graphical User Interface)

### **MUST**
- ✔ Create initial GUI prototype (input + output area)  
- ✔ Integrate GUI with engine logic  

### **SHOULD**
- Finalize GUI design and layout (Sprint 4)  
- Add restart & exit buttons  
- Add validation prompts  

### **COULD**
- Add color themes  
- Add animations / transitions  
- Add sound effects  

### **WON’T**
- Mobile app version (out of scope)

---

# 🧪 EPIC 4 — Quality Assurance (Tests, Linting, CI/CD)

### **MUST**
- ✔ Implement unit tests for engine  
- ✔ Integrate pytest & pytest-cov  
- ✔ Set up GitHub Actions for CI  
- ✔ Enforce black, isort, and flake8 formatting  
- ✔ Maintain ≥80% coverage for core logic  

### **SHOULD**
- Add integration tests (CLI ↔ engine)  
- Implement GUI smoke tests  

### **COULD**
- Add full E2E GUI tests  
- Add mutation testing  

### **WON’T**
- Full performance testing

---

# 🐳 EPIC 5 — Deployment & Dockerization

### **MUST**
- ✔ Create Dockerfile  
- ✔ Ensure CLI works inside container  
- ✔ Document Docker usage in README  

### **SHOULD**
- Add optional GUI support in Docker (X11/VNC)  

### **COULD**
- Multi-stage build optimization  
- Docker Compose for extended scenarios  

### **WON’T**
- Kubernetes deployment

---

# 📝 EPIC 6 — Documentation & Project Structure

### **MUST**
- ✔ Sprint 1, 2, and 3 documentation  
- ✔ Create Agile Hub as Home page  
- ✔ Add Retrospectives (Retro 0–3)  
- ✔ Move team section to Footer  
- ✔ Improve Wiki navigation (Sidebar)  

### **SHOULD**
- Add Agile metrics (burndown, velocity)  
- Add architecture diagram (high-level)  

### **COULD**
- Add contributor guidelines  
- Add code architecture deep-dive page  

### **WON’T**
- Multi-language Wiki support

---

# 📊 Backlog Completion Summary

| Epic | Status |
|------|---------|
| EPIC 1 – Game Logic | 80% |
| EPIC 2 – CLI & UX | 90% |
| EPIC 3 – GUI | 40% (prototype complete) |
| EPIC 4 – QA & CI | 85% |
| EPIC 5 – Docker | 90% |
| EPIC 6 – Documentation | 100% |

---

# ✔ Overall Project Status
- **Core features:** Completed  
- **Documentation:** Completed  
- **Dockerization:** Completed  
- **GUI prototype:** Completed (Final GUI in Sprint 4 if needed)  
- **Project ready for submission.**
