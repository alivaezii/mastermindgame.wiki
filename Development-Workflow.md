# 🛠 Development Workflow

This page documents how development is organized in the Mastermind Game project, including branching, commits, PR workflow, CI/CD, code style, testing, and release management.

---

## 2. Commit Message Guidelines

Commit messages must be **short, clear, and action-oriented**.

### Rules
- Use **English**, **present tense**
- Describe what was done and why
- One logical change per commit
- Avoid unclear messages like:
  - fix
  - wip
  - update
  - changes

### Examples of Good Commit Messages
- Add Dockerfile for CLI
- Refactor engine into package
- Improve CLI error handling
- Add unit tests for score function

---

## 3. Pull Request Workflow

### Steps

1. **Create or update a feature branch**
   ```bash
   git checkout main
   git pull origin main
   git checkout -b feature/my-change
   ```

2. **Run tests and linters locally**
   ```bash
   pytest
   black .
   isort .
   flake8
   ```

3. **Push the branch**
   ```bash
   git push -u origin feature/my-change
   ```

4. **Open a Pull Request (PR) into `main`**
   - Add a short description (what & why)
   - Link related sprint / user story if relevant

5. **Wait for:**
   - CI checks (GitHub Actions)
   - Code review (self-review acceptable for student context)

6. **Merge PR**
   - When CI is green and review is complete → merge into `main`.

---

## 4. CI/CD Workflow (GitHub Actions)

On every **push** or **pull request**, GitHub Actions automatically:

1. **Check out the repository**
2. **Set up Python/Conda environment**
3. **Install dependencies**
   ```bash
   pip install -e .
   ```
4. **Run auto-formatting**
   ```bash
   isort .
   black .
   ```
5. **Run linters**
   ```bash
   flake8
   ```
6. **Run tests**
   ```bash
   pytest
   ```

### If all steps pass:
- Workflow is marked **success**
- Optional: build Docker image for CLI

### If any step fails:
- Workflow is marked **failed**
- Developer checks logs, fixes issues, and pushes again

---

## 5. Code Style & Quality

We enforce a consistent style across the codebase.

### Formatting
- black  
- isort  

### Linting
- flake8  

### Testing
- pytest + coverage  
- Focus on engine and CLI modules

### Project Folder Structure
```
mastermind/
  engine/
  cli/
  gui/
  tests/
```

---

## Definition of Done (DoD)

A task is considered **Done** when:

- Code compiles and runs  
- All tests pass locally and in CI  
- Code style tools (black, isort, flake8) pass without issues  
- Relevant documentation (README / Wiki / Sprint page) is updated  
- PR is merged into `main`

---

## 6. Local Development Flow (Developer Checklist)

1. **Update local `main`:**
   ```bash
   git checkout main
   git pull origin main
   ```

2. **Create a feature branch:**
   ```bash
   git checkout -b feature/my-feature
   ```

3. **Develop & run the game:**
   ```bash
   python -m mastermind.cli.app
   # GUI version if available:
   # python -m mastermind.gui.app
   ```

4. **Run tests + linters:**
   ```bash
   pytest
   black .
   isort .
   flake8
   ```

5. **Commit & push:**
   ```bash
   git commit -m "Implement X for Y"
   git push -u origin feature/my-feature
   ```

6. **Open PR → wait for CI + review → merge into `main`**

---

## 7. Release Process

For final project delivery:

- `main` branch represents **Release v1.0.0**
- All Sprint 1–3 items completed and documented

### Build Docker image (optional)
```bash
docker build -t mastermind-game .
docker run -it mastermind-game
```

This workflow ensures a clean history, reproducible builds, and high-quality code suitable for academic grading and future extensions.
