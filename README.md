# University of Utah Internship Database

A searchable list of business internships for University of Utah students. It covers Salt Lake and Silicon Slopes employers, the Big 4 and banks, campus programs, and national firms that recruit at the business school. It also includes:

- **Resume builder:** a guided, step-by-step builder. You can upload an existing resume and Claude polishes it to a formal standard.
- **Apply kits:** a tailored resume and cover letter for each internship, plus a button that opens the application and logs it.
- **Application tracker:** Saved / Applied / Interviewing / Offer, with follow-up reminders and CSV export.

## Open the app

**[Open the Utah Business Internship Base →](https://claude.ai/artifact/S2VF9HdsHfvYBDwfgNX9LT)**

The app is private until the owner shares it. If the link says you don't have access, ask the owner to share it with you (see [For the owner](#for-the-owner)).

## For students

### What you need

- A **claude.ai account**. Sign in before opening the link.
- Permission to save. Without it, you can browse internships but can't save a resume or track applications. The owner sets this up (see [Who can do what](#who-can-do-what)).

### Getting started

1. **Open the link above** and sign in to claude.ai.
2. **Browse internships.** Search by company or keyword, filter by business area (Finance, Accounting, Marketing…), category and season.
   - **Posting seen:** a current posting was found recently.
   - **Check site:** the employer hires interns here, but no current opening is confirmed.
   - **Needs recheck:** nobody has confirmed the listing in the last 45 days.
3. **Build your resume** on the **My resume** tab:
   - **Have a resume?** Drop in a PDF, Word or text file and click **Read & polish with Claude**. It fills in every step and polishes the wording.
   - **No resume?** Click **Start from scratch** and work through the 7 steps.
   - On the **Review** step:
     - fix anything marked **Fix**
     - replace every **[#]** with a real number
     - for each edit you'd rather undo, click **Keep original**
     - click **Download PDF**
4. **Apply** to any internship with its **Apply kit** button:
   1. **Tailor with Claude** writes a resume and cover letter for that role. Read them over and edit them.
   2. Download both PDFs.
   3. **Open application & mark applied** opens the employer's site and logs the application with today's date. Submit on their site.
5. **Track your applications** on the **My applications** tab:
   - update statuses
   - add notes
   - send a follow-up when one is due (10 days after you apply)
   - export everything to CSV

### Permission prompts you'll see

- **"Allow Claude"** appears the first time you use a Claude button (polish, tailor). Each use counts toward **your own** Claude usage.
- **"Save file"** appears when you download a PDF or CSV. Click allow to save it.

### Privacy

Your resume, cover letters and application tracker are stored privately to your account. Nobody else who opens the app can see them, including the owner. Uploaded resume files are read in your browser; only the text you save is kept.

## For the owner

### One-time setup

1. **Share the app.** Open the [app link](https://claude.ai/artifact/S2VF9HdsHfvYBDwfgNX9LT), open the **Share** menu, and add classmates. Read [Who can do what](#who-can-do-what) first: what they can do depends on how you share it.
2. **Open the app once and allow "Claude Code Remote"** when it asks. This lets the page start the daily listings refresh (see [Keeping listings fresh](#keeping-listings-fresh)). If you miss the prompt, a **Start today's refresh** button appears in the page header.
3. **Optional: a public, browse-only copy.** In this repo's GitHub settings, go to **Settings → Pages**, set the source to **Deploy from a branch**, and choose **`main` / root**. The site shows the listings from `data/opportunities.json` with search and filters. The resume builder, Apply kits and tracker only work on claude.ai.

### Who can do what

claude.ai decides access by sharing level **and** by whether the person is in your claude.ai organization. A Team or Enterprise plan is an organization; a personal account is an organization of one.

| How you share | Browse listings | Save resume, Apply kits, tracker | Add or remove listings |
| --- | --- | --- | --- |
| Member of your organization, as **Contributor** | Yes | Yes | No |
| Member of your organization, as **Viewer** | Yes | No | No |
| Anyone outside your organization, by link or email, as Viewer or Contributor | Yes | No (claude.ai treats them as Viewers) | No |
| Someone outside your organization, invited **by email as Editor**, with no public link on the app | Yes | Yes | **Yes**, and they can also republish the page |

How to choose:

- **Classmates in your Team or Enterprise organization:** share as **Contributor**.
- **Everyone else, browse only:** share by link. Or use the public GitHub Pages copy (step 3 below).
- **A few trusted friends who need the full app:** invite them by email as **Editors**, and don't turn on a public link. They can change listings too, so only do this for people you trust.

### Adding or removing listings

- **In the app:** as the owner or an Editor, use **Add an opportunity** at the top of the Internships tab, or **Remove** on any listing.
- **In this repo:** edit `data/opportunities.json` (fields below). The next refresh syncs your changes to the app.

### Troubleshooting

| What you see | What to do |
| --- | --- |
| "The opportunity list couldn't load in this view" | Sign in to claude.ai and reopen the link. |
| Students can't save their resume or tracker | They need save access, which depends on your plan and how you shared. See [Who can do what](#who-can-do-what). |
| Claude buttons are greyed out or say Claude isn't allowed | Allow Claude when the page asks, or turn it on in the artifact's **Permissions** menu. |
| "Connect Claude Code Remote in claude.ai Settings → Connectors" | Turn on that connector under **Settings → Connectors**, then reopen the app. |
| Listings show **Needs recheck** | The refresh hasn't reached them yet. It checks 15 listings per day, starting with the oldest. |
| The header says the refresh may not have started | Open **Routines** on claude.ai and check "Refresh internship listings (on app open)". You can run it by hand from there. |
| A scanned PDF resume reads as blank | Paste the resume text into **Or paste resume text** instead. |

## Keeping listings fresh

The listings refresh **once a day, the first time the owner opens the app on claude.ai** (Utah time). No visit means no refresh that day.

How a refresh runs:

1. The page starts the "Refresh internship listings (on app open)" routine through the Claude Code Remote connector. The page records the start under `meta/refresh` in the app's database, so a reload doesn't start a second run.
2. The routine re-checks the 15 listings that have gone longest without a check, using web searches. It updates `lastVerified`, `status` and `deadline`, marks expired listings `closed`, and adds up to 5 new openings that have a real posting.
3. It commits the changes to `data/opportunities.json` on `main`, then syncs them to the app's database.

Things to know:

- Visits from students don't start a refresh, because the routine belongs to the owner's account.
- Each refresh uses some of the owner's Claude usage.
- To refresh by hand, run the routine from **Routines** on claude.ai.

## For developers

### Files

| Path | What it is |
| --- | --- |
| `index.html` | The whole app: one self-contained page. |
| `data/opportunities.json` | The internship listings (source of truth for the data). |

### Run it locally (browse only)

```sh
python3 -m http.server
```

Then open http://localhost:8000. Outside claude.ai the page loads `data/opportunities.json` and supports search and filters only.

### Listing fields

Each listing in `data/opportunities.json` has these fields:

- `id`, `company`, `program`, `areas[]`, `category`, `location`, `season`, `recruiting`, `pay`, `link`, `notes`
- `status`: `posting-seen` (a current posting was found), `check-site` (the employer hires interns here, but no current opening is confirmed), or `closed`
- `lastVerified` (`YYYY-MM-DD`): when someone last confirmed the listing. Older listings use `checked` (`YYYY-MM`) instead.
- `deadline` (`YYYY-MM-DD`, optional): the application deadline

How these show up on the page:

- A listing not verified in the last 45 days is tagged **Needs recheck**.
- Closed listings, and listings past their deadline, are hidden by default.

### Publishing changes to the app

The live app is a claude.ai artifact. After you change `index.html`, ask Claude to republish it to https://claude.ai/artifact/S2VF9HdsHfvYBDwfgNX9LT so the link keeps working.

---

Independent student project, not affiliated with or endorsed by the University of Utah.
