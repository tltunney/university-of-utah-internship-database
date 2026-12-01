# University of Utah Internship Database

A searchable list of business internships for University of Utah students. It covers Salt Lake and Silicon Slopes employers, the Big 4 and banks, campus programs, and national firms that recruit at the business school. It also includes:

- **Resume builder:** a guided, step-by-step builder. You can upload an existing resume and Claude polishes it to a formal standard.
- **Apply kits:** a tailored resume and cover letter for each internship, plus a button that opens the application and logs it.
- **Application tracker:** Saved / Applied / Interviewing / Offer, with follow-up reminders and CSV export.

## Files

| Path | What it is |
| --- | --- |
| `index.html` | The whole app: one self-contained page. |
| `data/opportunities.json` | The internship listings (source of truth for the data). |

## Where it runs

- **On claude.ai (full app):** the published artifact keeps the listings in its database, and stores each student's resume and tracker privately to their account. The resume builder, Apply kits and tracker only work there.
- **Anywhere else (browse only):** opened from any static host such as GitHub Pages, the page loads `data/opportunities.json` and lets you search and filter. To try it locally, run `python3 -m http.server` in this folder and open http://localhost:8000.

## Listing fields

Each listing in `data/opportunities.json` has these fields:

- `id`, `company`, `program`, `areas[]`, `category`, `location`, `season`, `recruiting`, `pay`, `link`, `notes`
- `status`: `posting-seen` (a current posting was found), `check-site` (the employer hires interns here, but no current opening is confirmed), or `closed`
- `lastVerified` (`YYYY-MM-DD`): when someone last confirmed the listing. Older listings use `checked` (`YYYY-MM`) instead.
- `deadline` (`YYYY-MM-DD`, optional): the application deadline

How these show up on the page:

- A listing not verified in the last 45 days is tagged **Needs recheck**.
- Closed listings, and listings past their deadline, are hidden by default.

## Keeping listings fresh

The listings refresh **once a day, the first time the app's owner opens it on claude.ai** (Utah time). No visit means no refresh that day.

How a refresh runs:

1. The page starts the "Refresh internship listings (on app open)" routine through the Claude Code Remote connector. The page records the start under `meta/refresh` in the artifact's database, so a reload doesn't start a second run.
2. The routine re-checks the 15 listings that have gone longest without a check, using web searches. It updates `lastVerified`, `status` and `deadline`, marks expired listings `closed`, and adds up to 5 new openings that have a real posting.
3. It commits the changes to `data/opportunities.json` on `main`, then syncs them to the artifact's database.

Things to know:

- Visits from other people don't start a refresh, because the routine belongs to the owner's account.
- The first automatic run asks the owner to allow the connector.
- If you allow it but the run doesn't start, a "Start today's refresh" button appears in the page header.
- To refresh by hand instead, run the routine from Routines on claude.ai, or edit `data/opportunities.json` yourself.

Independent student project, not affiliated with or endorsed by the University of Utah.
