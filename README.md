# My Expenses

A simple, installable expense & subscription tracker. No backend, no build step —
just static files. All your data is saved locally in your browser (localStorage).

## Files in this folder

- `index.html` — the whole app (structure, styling, and logic in one file)
- `manifest.json` — makes the app installable ("Add to Home Screen")
- `icon-192.png`, `icon-512.png` — app icons used by the manifest
- `.nojekyll` — tells GitHub Pages to publish the folder as-is

## How to publish it on GitHub Pages

1. Create a new repository on GitHub (public or private both work for Pages on
   most plans — private repos need GitHub Pro/Team/Enterprise for Pages).
2. Upload **all the files in this folder, at the root of the repo** — don't put
   them inside a subfolder unless you also adjust the paths in `index.html`/
   `manifest.json` to match.
3. In the repo, go to **Settings → Pages**.
4. Under **Build and deployment → Source**, choose **Deploy from a branch**.
5. Under **Branch**, choose `main` (or whichever branch you uploaded to) and
   folder `/ (root)`, then click **Save**.
6. Wait 1–2 minutes, then refresh the Pages settings page — it will show your
   live URL, something like `https://<your-username>.github.io/<repo-name>/`.

## If it's not loading, check these

- **Pages isn't enabled yet, or is pointed at the wrong branch/folder.** This is
  the most common cause — re-check step 4/5 above.
- **It can take a couple of minutes after enabling Pages (or after a new push)
  before the site updates.** Check the "Actions" tab in your repo — there
  should be a "pages build and deployment" run; wait for it to finish (green
  check), then hard-refresh the page (Ctrl/Cmd+Shift+R).
- **File names must match exactly, including case.** GitHub Pages is
  case-sensitive (unlike some local setups) — `Index.html` won't work,
  it must be `index.html`.
- **Files must be at the path you're visiting.** If you uploaded everything
  into a subfolder in the repo, your URL needs that folder in it too, e.g.
  `https://<user>.github.io/<repo>/subfolder/`.
- **Browser console errors.** Open the page, press F12 (or Cmd+Opt+I on Mac),
  and check the Console tab for red errors — that'll usually point at the
  exact problem (e.g. a 404 for a missing file).

## What's new in this version

- Fully in English.
- Two tabs: **Expenses** and **Subscriptions**.
- **Edit** — tap any expense or subscription row (not the toggle/delete) to
  edit it instead of having to delete and re-add.
- **Paid / Unpaid tracking** — each expense has a toggle, with a monthly
  paid vs. unpaid breakdown.
- **Subscriptions** — track name, amount, billing day, and a full payment
  history per subscription. Each one shows Paid / Due soon / Overdue /
  Upcoming, and a banner on top warns you about anything due soon or overdue.
- **This Month Overview** — combined expenses + subscriptions total for the
  current month, always visible regardless of which filter you're using below.
- **Monthly budget** — set an overall budget in Settings (⚙) and a progress
  meter shows how much of it you've used, turning orange near the limit and
  red once you're over.
- **Spending by category** — a simple bar breakdown of where the (filtered)
  money went.
- **Last 6 months trend** — a small bar chart of total expenses per month.
- **Backup & restore** — in Settings (⚙), export all your data to a `.json`
  file, or import one back in. Since everything lives only in this browser,
  exporting occasionally is the only way to avoid losing data if you clear
  your browser storage or switch devices/browsers.

## Ideas for later

- Cloud sync across devices (would need a small backend, e.g. Firebase/Supabase)
- Dark mode
- Push notifications for upcoming subscription renewals
- Per-category budgets (currently it's one combined monthly budget)
