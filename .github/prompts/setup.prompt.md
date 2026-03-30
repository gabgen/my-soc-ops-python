---
agent: agent
description: Get my development workspace ready
tools: ['execute/runTask', 'execute/runInTerminal', 'read', 'search', 'todo']
---

Your goal is to successfully build and run the workspace as local dev environment.

## Mandatory dev checklist
- [ ] lint (`uv run ruff check .`)
- [ ] build/deps (`uv sync`)
- [ ] test (`uv run pytest`)

## Quick run checklist
- [ ] Required dependencies (Python 3.13+, uv) installed and verified
- [ ] Dev server running (`uv run uvicorn app.main:app --reload --host 0.0.0.0 --port 8000`)
- [ ] App opened in external browser (`$BROWSER http://localhost:8000`)

## Important
- Do NOT use VS Code Simple Browser to preview the site. HTMX requires a full browser.
- Use `"$BROWSER" http://localhost:8000` in the terminal to open the site in the default browser.