# Final summary: Kaggle Replays

This file explains the whole project in plain English: what it does, how it works, what I tried, and what the results are. The facts come from the code, the README and the commit history in this repo.

## 1. Summary

- **Problem:** Kaggle simulation competitions (game-playing agents) make thousands of matches. The Kaggle site shows match replays 1 at a time, with no bulk download and no filter by win or loss.
- **What I built:** A local web app that lists my competitions, submissions and matches, filters matches by outcome, and downloads replays in bulk. It also shows the leaderboard and the daily top 100 players.
- **Key design:** The app reads from a local database. It calls Kaggle only on a schedule or when I press "Sync now". This keeps it under Kaggle's rate limit.
- **Type of project:** Software engineering. There is no machine-learning model.

## 2. Final algorithm and design

| Part | Design |
|---|---|
| Kaggle access | Playwright (a browser-control library) logs in with a real browser session and calls Kaggle's internal web endpoints. Kaggle has no public API for replays. |
| Rate-limit safety | All page reads come from a MySQL cache. Live calls run in a daily scheduler or after "Sync now", 1 at a time with pauses, and stop on the first `429 Too Many Requests` reply. |
| Match outcome | Read from each agent's final reward in the match list. This costs 0 extra requests. |
| Submission score | The agent skill rating (`updatedScore`) from the latest match, because Kaggle shows 0 for these competitions. |
| Bulk download | Background jobs download replays in batches with retry and resume, then pack them as JSON or ZIP. A WebSocket sends live progress to the page. |

## 3. Inputs and outputs

| | What it is |
|---|---|
| **Input** | My Kaggle browser session, a competition, a submission, and an outcome filter (win, loss, draw). |
| **Output** | Lists and tables in the browser, and replay files (JSON or ZIP). The top-100 exporter makes 1 resumable ZIP for each player and day, and can upload it to Google Drive with `rclone`. |

## 4. Libraries and frameworks

- **Backend:** Python 3.12, FastAPI, SQLAlchemy 2.0, Alembic (database changes), MySQL, Playwright, JWT login, bcrypt
- **Frontend:** React 18, TypeScript 5, Vite 5, React Router 6, Tailwind CSS 4, Axios
- **Other:** WebSockets, Docker and Docker Compose files (`deploy/`), GitHub Pages (project page), GitHub Actions

## 5. Build pipeline (how the project grew)

1. **Phase 1:** A command-line downloader with async Playwright: list, filter, download, retry, resume, ZIP.
2. **Phase 2:** A FastAPI backend around the downloader, with MySQL, login, a security layer, and WebSocket progress.
3. **Phase 3:** A React and TypeScript frontend with 3 design versions and a dark theme.
4. **Phase 4:** Leaderboard, top-100 replays, collections, and the daily exporter.
5. **Release:** Secret audit, `.gitignore`, licence, contribution guide, issue and pull request templates.

## 6. What I tried

| What I tried | Result | What it taught me |
|---|---|---|
| Fetch all episode counts at once (`Promise.all`) | Kaggle blocked the burst (`429`) | Send calls 1 at a time with a pause. |
| A short in-memory cache | Fewer calls, but still live calls on page loads | Not enough. |
| All reads from MySQL, live calls only on schedule or on request | No more rate-limit errors in normal use | This became the final design. |
| Resolve replay IDs for every top-10% team | Hundreds of calls, blocked, nothing saved | Limit the work to the players that a user studies, and pace it. |
| Score from `publicScoreFormatted` | Always 0 for simulation competitions | Read the skill rating from the match data. |

## 7. Problems and fixes

| Problem | Fix |
|---|---|
| Kaggle rate limit (`429 RESOURCE_EXHAUSTED`). | Database cache, scheduler, "Sync now" button, pauses, and stop-on-429. |
| Leaderboard was empty and top-replay history failed. | The routes used the internal database ID, not Kaggle's competition ID. Use the Kaggle ID in those routes. |
| 2 "too many requests" pop-ups at login. | React StrictMode ran the login check twice. Join the 2 checks into 1 and hide 429 pop-ups for login calls. |
| A blocked request saved "0 episodes". | Allow an empty value, show a dash, and fill it in later. |
| Every login crashed. | A version clash between `passlib` and `bcrypt`. Call `bcrypt` directly. |
| Table headers and rows did not line up. | Use the same column grid for both. |

## 8. My own contribution

- I designed and built most of the project: 49 of the 51 commits on the main branch are mine.
- The other 2 commits come from a collaborator (GitHub user Kr0issant). They made the downloader faster with Playwright's `APIRequestContext` and added download choices on the top-10% page.

## 9. Impact and results

| Result | Value | Source |
|---|---|---|
| Rate-limit blocks in normal use | None after the cache design (from the README notes) | [README.md](README.md) |
| Users, stars or measured time saved | Not recorded in the repo | - |
| Size | 158 files, 10 database migrations | This repo |

## 10. Lessons learned

- Design around the limits of an outside service first.
- Read cached data. Call the live service only when the user asks or on a schedule.
- Treat "unknown" and "0" as different values.
- Use 1 type of ID across all routes.
- Audit for secrets before you make a repo public.
