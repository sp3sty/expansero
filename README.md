# My Expenses

A simple, installable expense & subscription tracker. No backend, no build step —
just static files. All your data is saved locally in your browser (localStorage).

**Look & feel:** "Espresso Gold" — a warm cream page background (`#faf7f2`) with
deep espresso-brown cards (`#241c15`), cream text, and a muted gold accent
(`#d4a84b`) driving buttons, the active tab, totals, and progress meters. Paid
(green), overdue/unpaid (red), and due-soon (amber) still use the same color
logic as before, just retuned to sit well against the dark cards. All of this
lives in a small set of CSS variables at the top of `index.html`'s `<style>`
block (`--bg`, `--card-bg`, `--accent`, etc.) if you ever want to nudge the
palette yourself.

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

## What's in this version

- Fully in English.
- Three tabs: **Expenses**, **Subscriptions**, and **Budget**.
- **Edit** — tap any expense, subscription, or wishlist row (not the
  toggle/delete) to edit it instead of having to delete and re-add.
- **One-time vs. Recurring expenses** — when adding an expense, choose
  "One-time" (a single purchase, tied to the day you added it) or "Recurring"
  (things like rent that repeat every month — pick a billing day and it
  automatically reappears each month, the same way Subscriptions work, with
  its own Paid/Unpaid toggle *per month*). Recurring items are marked with a
  small "Recurring" tag in the list. Deleting one removes it from every month,
  not just the one you're looking at.
- **Paid / Unpaid tracking** — each expense has a toggle, with a monthly
  paid vs. unpaid breakdown.
- **Subscriptions** — track name, amount, billing day, and a full payment
  history per subscription. Each one shows Paid / Due soon / Overdue /
  Upcoming, and a banner on top warns you about anything due soon or overdue.
- **This Month Overview** — combined expenses + subscriptions total for the
  current month, always visible regardless of which filter you're using below.
- **Budget tab** —
  - **Monthly Salary**: enter what you earn; the app shows **Left This Month**
    (salary minus every expense and subscription committed this month, whether
    or not it's been marked paid yet — so it's the cautious, "what's already
    spoken for" number, not just cash currently in hand).
  - **Spending Cap** (optional): a separate self-imposed limit if you want to
    track progress toward spending less than your full salary, shown as a
    progress meter that turns orange near the limit and red past it.
  - **Wishlist**: add things you're thinking about buying with a price — the
    app instantly compares the price to your current "Left This Month" and
    tells you whether you can afford it right now, or how much more you'd
    need.
- **Currency** — pick Euro, US Dollar, or Czech Koruna in Settings (⚙); every
  amount across all three tabs reformats immediately. Easy to add more
  currencies later if you need them (it's a two-line change in `index.html`).
- **Spending by category** — a simple bar breakdown of where the (filtered)
  money went.
- **Last 6 months trend** — a small bar chart of total expenses per month.
- **Backup & restore** — in Settings (⚙), export all your data (expenses,
  subscriptions, wishlist, salary, spending cap, currency) to a `.json` file,
  or import one back in. Since everything lives only in this browser,
  exporting occasionally is the only way to avoid losing data if you clear
  your browser storage or switch devices/browsers.

## A couple of notes on how things are calculated

- **"Left This Month"** subtracts *all* of this month's expenses and
  subscriptions, paid or not — so it reflects money that's already committed,
  not just what's left in your account right now.
- **Editing a recurring expense's amount** (e.g. your rent goes up) changes it
  for every month shown, including past months in the "Last 6 Months" chart —
  it doesn't keep a history of the old amount. If you want the chart to
  reflect the old vs. new rent accurately, delete the old recurring entry and
  add a new one instead of editing.

## Ideas for later

- Cloud sync across devices (would need a small backend, e.g. Firebase/Supabase)
- Dark mode
- Push notifications for upcoming subscription renewals
- Per-category budgets or per-category spending caps
- More currencies (Intl.NumberFormat already supports nearly any ISO currency
  code — the app just needs a couple more `<option>`s and a locale mapping)
