# Meal Planner

Plans a household's week of dinners from calendars, Flipp flyer deals (Costco, Safeway, Calgary
Co-op) and learned tastes, and syncs the shopping list to Google Keep. Runs on Shawn's Windows
PC ("Prime") beside Daily Dashboard, which reads `GET /api/dashboard`.

- The app does the work in plain code: no LLM calls anywhere in `meals/`. Keep it that way.
  Claude talks to it only through the small MCP tools in `meals/mcp_server.py`.
- `meals/service.py` is the one place use cases live; the API, CLI and MCP all call it.
- Keep only ever changes items ending in the marker (🍽) that aren't ticked.
- Google Keep reuses Daily Dashboard's keyring entries (`daily-dashboard` / `keep`, `keep-email`).
- `GET /api/dashboard` is a contract with Daily Dashboard (`dash/sources/meals.py` there): add
  fields freely, don't rename or remove them.
- Checks: `uv run pytest`, `uv run ruff check meals tests`, `uv run ruff format --check meals tests`,
  `uv run mypy`.

## Tasks, bugs and ideas (shared rules for Shawn's projects)

- Bugs, features and chores are GitHub Issues in `shawn-learn/meal-planner`, labelled `bug`,
  `feature` or `chore`. No TODO files, TODO sections in docs, or TODO comments for planned work.
- Needs Shawn (a decision, a login, hardware, a review, a test on his phone): assign the issue
  to `shawn-learn` and add the label `needs-shawn`. Its first line says exactly what he has to
  do. Use it only when the work can't continue without him; remove the label once he's done it.
  Daily Dashboard's "Needs you" card shows these, so don't copy them anywhere else.
- Every item lives in one place. Link to it; never copy it into a second list.
- Life and home tasks with no repo go in Google Tasks, not here.
- Out-of-scope finds become a new item, not part of the current PR. If you can't reach
  GitHub, list them under "Proposed issues" (title + labels) in the PR description.
- PRs name their issue: `Fixes #12`.
- `docs/` holds requirements, design and decisions (what and why), not to-do lists.
