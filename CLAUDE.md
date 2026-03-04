# CLAUDE.md — AI Assistant Guide for STEAM_Project

This file provides guidance for AI assistants (Claude Code and others) working in this repository. Keep this document updated as the project evolves.

---

## Project Overview

**STEAM_Project** is a repository under the GitHub account `sullng102102-cpu`. STEAM stands for Science, Technology, Engineering, Arts, and Mathematics — a multidisciplinary educational framework.

> **Note:** This repository is currently in initial setup. As the project grows, update this file with technology specifics, architecture details, and established conventions.

---

## Repository Status

| Attribute | Value |
|-----------|-------|
| Repository | `sullng102102-cpu/STEAM_Project` |
| Remote | `http://local_proxy@127.0.0.1:18651/git/sullng102102-cpu/STEAM_Project` |
| Primary Branch | `main` (or `master`) |
| Current State | Fresh repository — no source files yet |

---

## Git Workflow

### Branch Naming

- Feature branches: `feature/<short-description>`
- Bug fix branches: `fix/<short-description>`
- AI/Claude branches: `claude/<task-id>-<session-id>` (auto-assigned by Claude Code)
- Hotfixes: `hotfix/<short-description>`

### Commit Message Convention

Follow [Conventional Commits](https://www.conventionalcommits.org/):

```
<type>(<scope>): <short description>

[optional body]

[optional footer]
```

**Types:**
- `feat` — new feature
- `fix` — bug fix
- `docs` — documentation changes only
- `style` — formatting, whitespace (no logic change)
- `refactor` — code restructuring without feature/fix
- `test` — adding or updating tests
- `chore` — build tooling, dependency updates, CI changes

**Examples:**
```
feat(auth): add user login endpoint
fix(ui): correct button alignment on mobile
docs: update setup instructions in CLAUDE.md
test(api): add unit tests for data parser
```

### Push Instructions for AI Assistants

- Always push to the designated `claude/` branch, not directly to `main`.
- Use: `git push -u origin <branch-name>`
- If push fails due to network errors, retry with exponential backoff (2s, 4s, 8s, 16s — max 4 retries).
- Never force-push without explicit user instruction.
- Never push to `main`/`master` directly.

---

## Development Workflow

### Starting New Work

1. Pull the latest changes from the upstream branch.
2. Create or switch to the appropriate feature branch.
3. Make focused, incremental commits as you work.
4. Push the branch and open a pull request when ready.

### Before Committing

- Ensure all tests pass (once tests are set up).
- Lint and format code per project conventions.
- Review staged changes with `git diff --cached` before committing.
- Do not commit secrets, credentials, `.env` files, or large binaries.

### Pull Request Checklist

- [ ] Branch is up to date with the base branch
- [ ] All tests pass
- [ ] Code is linted/formatted
- [ ] PR description explains *what* and *why*
- [ ] No debug code, console.log, or print statements left in
- [ ] CLAUDE.md updated if project structure/conventions changed

---

## Project Structure (To Be Updated)

As the project is populated, document the directory layout here. Example:

```
STEAM_Project/
├── CLAUDE.md             # This file
├── README.md             # Human-facing project overview
├── src/                  # Source code
│   ├── components/       # UI or module components
│   └── utils/            # Shared utilities
├── tests/                # Test files
├── docs/                 # Additional documentation
├── scripts/              # Build, deploy, or utility scripts
└── .github/
    └── workflows/        # CI/CD pipeline definitions
```

Update this section once the actual structure is established.

---

## Technology Stack (To Be Updated)

Once the technology choices are made, document them here:

| Layer | Technology | Notes |
|-------|-----------|-------|
| Language | TBD | |
| Framework | TBD | |
| Database | TBD | |
| Testing | TBD | |
| CI/CD | TBD | |
| Linter/Formatter | TBD | |

---

## Code Conventions (To Be Updated)

Document language/framework-specific conventions as they are established. Common guidelines for any language:

- **Naming:** Use descriptive, unambiguous names. Prefer clarity over brevity.
- **Functions:** Keep functions small and single-purpose.
- **Comments:** Comment the *why*, not the *what*. Self-documenting code is preferred.
- **Error handling:** Handle errors explicitly; never silently swallow exceptions.
- **Tests:** Write tests alongside new features. Aim for meaningful coverage, not 100% line coverage.
- **Dependencies:** Add dependencies intentionally. Prefer well-maintained, widely-used libraries.
- **Security:** Never hardcode credentials. Validate all user input. Follow OWASP guidelines.

---

## Environment Setup (To Be Updated)

Once the project is initialized, document setup steps here:

```bash
# Example (replace with actual commands once stack is chosen)
git clone https://github.com/sullng102102-cpu/STEAM_Project.git
cd STEAM_Project

# Install dependencies
# <package manager> install

# Configure environment
cp .env.example .env
# Edit .env with your local values

# Run the project
# <run command>
```

---

## Testing (To Be Updated)

Document how to run tests:

```bash
# Example
# <test runner> run
```

Include guidance on:
- Unit tests location and naming conventions
- Integration test setup
- How to run a specific test or test suite

---

## AI Assistant Instructions

When working in this repository, AI assistants should:

1. **Read this file first** before making changes — it is the source of truth for conventions.
2. **Minimize scope** — make only the changes necessary to complete the task. Do not refactor unrelated code.
3. **Do not commit secrets** — check for `.env`, credentials, or API keys before staging files.
4. **Update CLAUDE.md** whenever:
   - New technology choices are made
   - Project structure changes significantly
   - New conventions or workflows are established
5. **Ask before destructive actions** — deleting files, force-pushing, dropping data.
6. **Run tests before committing** — once tests exist, always verify they pass.
7. **Use the correct branch** — always develop on the `claude/` branch specified in the task.
8. **Write clear commit messages** following the Conventional Commits format above.

---

## Maintenance

This file should be kept current. After significant changes to the project:

- Update the directory structure section
- Update the technology stack table
- Add any new conventions discovered
- Revise setup/test instructions as tooling changes

*Last updated: 2026-03-04 (initial creation — empty repository)*
