# 📌 Sprint 3 – Full Summary

---

## 1. Sprint Goal

Deliver the initial GUI prototype, improve integration between CLI, engine, and GUI components, and **Dockerize the entire project** to ensure consistent and reproducible execution across environments.

This sprint also aimed to finalize documentation (Wiki), consolidate retrospectives, and prepare the project for final demonstration.

---

## 2. Completed Stories (Sprint 3)

---

### **Story 1 – GUI Prototype (v1)**  
**As a player**, I want a basic graphical interface so that I can interact with the game more easily than using the CLI.

**Acceptance Criteria**
- GUI window opens without errors  
- User can enter guesses  
- Bulls & cows feedback displayed  
- Engine logic connected to GUI  
- Basic layout (input box + feedback area)

**Deliverables**
- `gui/` module created  
- Basic event loop (Tkinter or PyQt)  
- Integration with existing `engine.py`  

---

### **Story 2 – Dockerize the Mastermind Project**  
**As a maintainer**, I want the project to run in a Docker container so that any user can execute the game without installation issues.

**Acceptance Criteria**
- Dockerfile builds without errors  
- CLI can run via `docker run`  
- GUI can run in supported environments (instructions provided)  
- Image includes all dependencies  
- README contains a Docker usage section  
- Optional: CI validates Docker build

**Deliverables**
- `Dockerfile` created  
- Multi-stage build for smaller image  
- Command to run the CLI version:
  ```bash
  docker build -t mastermind-game .
  docker run -it mastermind-game

### Optional GUI Instructions  
*(if X forwarding or container GUI support was tested)*  
- GUI execution inside Docker may require enabling X11 forwarding or using a VNC-enabled container.  
- GUI support is optional and environment-dependent.  
- Instructions added only if the team successfully tested GUI rendering inside a container.

---

### Story 3 – Documentation Completion (Wiki)

**As a student**, I want complete sprint documentation so that the project can be presented professionally.

#### Acceptance Criteria
- Sprint 1, 2, and 3 documented  
- Retrospectives added (Retro 0–3)  
- Home page transformed into Agile Hub  
- Team information moved to Footer  
- Sidebar navigation structured  

#### Deliverables
- Updated Wiki pages  
- Full Sprint history  
- Finalized Sidebar  

---

### Story 4 – Project Integration & Cleanup

**As a developer**, I want the codebase to be consistent so that future development is easier.

#### Acceptance Criteria
- Engine, CLI, and GUI modules follow the same structure  
- Linting (black, flake8, isort) passes  
- No unused modules  
- Clear folder structure  

#### Deliverables
- Folder cleanup  
- Common formatting rules applied  
- Updated imports & modules  

---

## 3. Technical Improvements (Sprint 3)

- Added Docker support  
- Improved project structure:


- Documented development workflow  
- Enhanced integration testing  
- Updated CI workflow (optional Docker build test)  
- Prepared branch structure for Sprint 4 (GUI improvement sprint)

---

## 4. Out-of-Scope Items (Moved to Backlog)

- Full GUI design (final UX not completed)  
- Color themes and visual enhancements  
- Advanced game modes  
- Full E2E GUI tests  
- Final packaging (PyInstaller)  

![WhatsApp Bild 2025-12-05 um 01 15 47_a3c33d8f](https://github.com/user-attachments/assets/1147345d-3f56-436b-beba-aefbc95b825d)


<img width="1600" height="1568" alt="Screenshot 2025-12-05 140747" src="https://github.com/user-attachments/assets/046ac75a-4490-4bf7-8ff9-5aff99d2f85f" />

<img width="1602" height="1558" alt="Screenshot 2025-12-05 140838" src="https://github.com/user-attachments/assets/0a837867-4669-4987-89e2-3c5049cafdcf" />
<img width="1594" height="1556" alt="Screenshot 2025-12-05 141830" src="https://github.com/user-attachments/assets/c70577d6-affe-4da6-b039-66f4c5c3b4ff" />
<img width="1590" height="1564" alt="Screenshot 2025-12-05 141855" src="https://github.com/user-attachments/assets/5e2b3e1d-7190-49a9-b481-7d6ce2f16436" />
<img width="1594" height="1560" alt="Screenshot 2025-12-05 141915" src="https://github.com/user-attachments/assets/0648add3-8664-4a1d-8c7b-a74380b3e1ca" />
<img width="1592" height="1544" alt="Screenshot 2025-12-05 142001" src="https://github.com/user-attachments/assets/c6f83d5a-d195-41a9-9ea9-6ee58e9ee23c" />





---

## 5. Notes – Sprint Limitations

Team capacity was significantly reduced by:
- University final exams  
- Group assignments  
- Master thesis disposition preparation  

These factors pushed certain GUI tasks into Sprint 4.

---

## ✔ Sprint 3 Deliverable Summary

| Area | Status |
|-------|---------|
| GUI Prototype | ✅ Completed |
| Docker Integration | ✅ Completed |
| Wiki Documentation | ✅ Completed |
| Engine/CLI Refactor | ✅ Completed |
| UX Enhancements | 🔄 Partially completed |
| Final GUI Version | ⏳ Moved to Sprint 4 |

