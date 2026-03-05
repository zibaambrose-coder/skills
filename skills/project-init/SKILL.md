---
name: project-init
description: Initialize a new Python project with the full standard setup. Use this whenever the user starts a new project, says "set up a new project", "create a new project", "start a project called X", or wants to scaffold a project directory. Also trigger when the user mentions needing a GitHub repo, requirements.txt, .env setup, or planning folder for a fresh project — even if they don't say "project-init" explicitly.
---

# Project Init

Sets up a complete, ready-to-code Python project following the user's established conventions.

## What this skill creates

Every project gets:
- `.planning/` folder with 4 required docs
- Project-scoped `CLAUDE.md`
- `.env` + `python-dotenv` wired up
- `requirements.txt` with pinned versions
- `.gitignore` covering Python + secrets
- `git init` + GitHub repo created via `gh`
- `main.py` with pathlib imports ready

## Steps

### 1. Confirm project name and purpose
Ask the user for the project name if not already given. Derive the GitHub repo name from it (lowercase, hyphens). Confirm the one-line purpose — you'll need it for PROJECT.md.

### 2. Create the directory structure

```
{project-name}/
├── .planning/
│   ├── PROJECT.md
│   ├── REQUIREMENTS.md
│   ├── STATE.md
│   └── ROADMAP.md
├── .claude/
│   └── CLAUDE.md
├── src/
├── tests/
├── .env
├── .env.example
├── .gitignore
├── requirements.txt
└── main.py
```

Use `pathlib.Path` for all directory/file creation.

### 3. Write .planning/ files

**PROJECT.md**
```markdown
# {Project Name}

## Purpose
{one-line purpose}

## Stack
- Python 3.12
- [add libraries as decided]

## Owner
zibaambrose-coder

## Started
{today's date}
```

**REQUIREMENTS.md**
```markdown
# Requirements

## Core Requirements
- [ ] {first requirement — fill in with user}

## Non-Requirements (out of scope)
- TBD

## Open Questions
- TBD
```

**STATE.md**
```markdown
# Current State

## Status
🟡 In Progress

## What's working
- Project initialized

## What's next
- Define requirements in REQUIREMENTS.md
- Begin Wave 1 implementation

## Blockers
None
```

**ROADMAP.md**
```markdown
# Roadmap

## Wave 1 — Foundation
- [ ] Core setup
- [ ] [fill in with user]

## Wave 2 — Features
- [ ] TBD

## Wave 3 — Polish
- [ ] TBD
```

### 4. Write CLAUDE.md (project-scoped)

```markdown
# {Project Name} — Claude Instructions

## Project Purpose
{one-line purpose}

## Stack
- Python 3.12
- APScheduler (if automation needed)
- python-dotenv for secrets

## File Paths
Always use pathlib.Path — never hardcode string paths.

## Workflow
- Read existing code before making changes
- Plan first (update .planning/STATE.md), then implement
- Run tests before creating any PR

## Commands
- Tests: `pytest tests/`
- Install: `pip install -r requirements.txt`
- Run: `python main.py`

## Critical Rules
**Important**: Never hardcode secrets — always use .env + python-dotenv
**Required**: Pin all package versions in requirements.txt
**Required**: All tests must pass before committing
```

### 5. Write .gitignore

```
# Secrets
.env
*.key
*.pem

# Python
__pycache__/
*.pyc
*.pyo
.venv/
venv/
env/
*.egg-info/
dist/
build/
.pytest_cache/

# IDE
.vscode/
.idea/

# OS
.DS_Store
Thumbs.db
```

### 6. Write .env and .env.example

**.env** (never committed):
```
# Add your secrets here
# EXAMPLE_API_KEY=your-key-here
```

**.env.example** (committed as reference):
```
# Copy this to .env and fill in your values
# EXAMPLE_API_KEY=
```

### 7. Write requirements.txt

Start with the baseline. Pin all versions:
```
python-dotenv==1.0.1
```
Add others as the user specifies. Always pin with `==` not `>=`.

### 8. Write main.py

```python
from pathlib import Path
from dotenv import load_dotenv
import os

# Load environment variables
load_dotenv()

# Project root (use this for all file paths)
ROOT = Path(__file__).parent


def main():
    print("Project ready.")


if __name__ == "__main__":
    main()
```

### 9. Initialize git and create GitHub repo

```bash
cd {project-dir}
git init
git add .
git commit -m "chore: initial project setup"
gh repo create zibaambrose-coder/{project-name} --private --source=. --push
```

After pushing, confirm the repo URL to the user.

### 10. Report back

Tell the user:
- What was created (directory tree)
- The GitHub repo URL
- What to do next: fill in REQUIREMENTS.md, then start Wave 1

## Output format

End with a summary like this:

```
✓ Project initialized: {project-name}
✓ GitHub: https://github.com/zibaambrose-coder/{project-name}

Next steps:
1. Fill in .planning/REQUIREMENTS.md with your core requirements
2. Update .planning/ROADMAP.md Wave 1 tasks
3. Add any API keys to .env
4. Run: pip install -r requirements.txt
```
