# Meal Planner in the home system

Written 2026-11-29. Part of the "Personal Data & Home System Plan". Meal Planner owns dinners
and the shopping list; Daily Dashboard shows tonight's dinner from `GET /api/dashboard`.

## Requirements

1. **Storage stays SQLite** (`data/planner.db`, WAL mode). It doesn't move to the home cluster.
2. **Nightly online backup** of `planner.db` (SQLite `.backup`, not a file copy) to the external
   drive and Google Drive, 14 days kept. `data/` stays outside the Google Drive sync folder.
3. **`GET /api/dashboard` stays a contract** with Daily Dashboard: add fields, never rename or
   remove them.
4. **Shopping list stays in Google Keep.** It is not a task list and never goes into Google Tasks.
5. **Hosting.** Moves to the Ubuntu VM with Daily Dashboard, starts on boot, reachable over
   Tailscale. It listens on 127.0.0.1 today, so it needs a Tailscale route for the phone.

## Tasks

Filed as GitHub issues on 2026-11-29 (#7 to #10): [open issues](https://github.com/shawn-learn/meal-planner/issues). Issues labelled `needs-shawn` are waiting on Shawn. Moving this repo's other TODO lists into issues is #6.
Filed as GitHub issues on 2026-11-29 (#7 to #10): [open issues](https://github.com/shawn-learn/meal-planner/issues). Issues labelled `needs-shawn` are waiting on Shawn.
