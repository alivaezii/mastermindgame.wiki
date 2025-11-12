
EPIC — Mastermind Game (Python Migration & Enhancement)
Goal: Build a fully functional, test-covered CLI Mastermind game in Python 3.11 with automated CI/CD and maintainable code quality.

Story 1 – Core Game Engine
As a player, I want to get accurate bulls and cows feedback after each guess, so that I can improve my next attempt.
Acceptance Criteria:
•	engine.py defines Rules, validate_guess, and score.
•	Handles duplicates / non-duplicates correctly.
•	Raises ValueError for invalid guesses.
•	Unit tests achieve ≥ 90 % coverage.
Tasks
•	[Dev1] Implement Rules, validate_guess, score.
•	[Dev1] Write tests/test_engine.py.
•	[Dev3] Add coverage report to CI.
Status: ✅ Done (Sprint 1)

Story 2 – Command Line Interface (CLI)
As a user, I want to play Mastermind from the command line with configurable options, so that I can quickly start a game.
Acceptance Criteria:
•	cli.py provides main() and play() with options --length, --alphabet, --allow-duplicates, --no-duplicates, --seed.
•	Displays results and win message.
•	--help works globally and for play.
•	Tests cover help, valid, and invalid input paths (≥ 85 %).
Tasks
•	[Dev2] Implement CLI logic using argparse.
•	[Dev2] Create tests/test_cli.py (help, quick win, validation).
•	[Dev3] Integrate CLI execution into CI (test job).
Status: ✅ Done (Sprint 2)

Story 3 – Continuous Integration & Tooling
As a maintainer, I want automated testing + linting to run on every PR to ensure consistent code quality.
Acceptance Criteria:
•	GitHub Actions configured (pytest, black, isort, flake8).
•	Pre-commit hooks added.
•	Build passes on main and develop.
Tasks
•	[Dev3] Add .github/workflows/ci.yml.
•	[Dev3] Configure environment.yml / requirements.txt.
•	[Dev3] Set up badges in README.
Status: ✅ Done (Sprint 1)

Story 4 – Testing & Coverage Improvement
As a maintainer, I want automated tests with > 90 % coverage to prevent regressions.
Acceptance Criteria:
•	All core modules (engine, cli) ≥ 90 % coverage.
•	pytest-cov reports uploaded in CI.
•	Failing tests block merge.
Tasks
•	[Dev1] Add missing CLI unit tests.
•	[Dev2] Mock input() and generate_secret.
•	[Dev3] Update ci.yml with pytest --cov.
Status: 🚧 In Progress (Sprint 2)

Story 5 – Refactor & Code Quality
As a developer, I want consistent code style and imports to simplify maintenance.
Acceptance Criteria:
•	black, isort, flake8 configured and run locally and in CI.
•	Codebase conforms to PEP 8.
•	Pre-commit hook passes on every commit.
Tasks
•	[Dev3] Configure .flake8, pyproject.toml sections.
•	[All] Apply formatting.
Status: ✅ Done

Story 6 – Documentation & Onboarding
As a new contributor, I want clear instructions to set up the environment and run tests.
Acceptance Criteria:
•	README.md contains setup steps, usage, test instructions.
•	Short guide for CI workflow and branch strategy.
Tasks
•	[Dev2] Update README.md for Python version.
•	[Scrum Master] Add workflow chart to Wiki.
Status: 🚧 In Progress

Story 7 – Future Enhancements (Sprint 3 Backlog)
As a player, I’d like richer feedback and better UX.
Acceptance Criteria:
•	Add colored output (bulls / cows highlights).
•	Add optional scoreboard (persist to JSON).
•	Package CLI for PyPI installation.
Tasks
•	[Dev1] Refactor engine to support JSON logging.
•	[Dev2] Integrate colorama for terminal colors.
•	[Dev3] Add build step for PyPI distribution.
Status: 🕓 To Do (Sprint 3)

Story 8 – Process Improvement (Action Items from Retro)
As a team, we want to improve workflow and learning alignment.
Acceptance Criteria:
•	Short Python onboarding session recorded.
•	Coding style guide documented and shared.
•	JIRA board migrated to Python context.
Tasks
•	[Scrum Master] Schedule training meeting.
•	[Dev3] Migrate tickets and update definitions of done.
•	[Product Owner] Confirm Sprint 2 goal and scope.
Status: ✅ Done

Definition of Done (Updated for Python Stack)
•	✅ All tests pass (coverage ≥ 90 %).
•	✅ Linting & formatting checks pass.
•	✅ CI workflow green on pull request.
•	✅ README updated & reviewed.
•	✅ Code review approved & merged to main.
