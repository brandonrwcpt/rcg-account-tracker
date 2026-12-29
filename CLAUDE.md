# RCG Tracker: notes for Claude

Brandon Willey's personal work tool at Response Computer Group (RCG) for tracking client accounts, daily notes and meetings. Read this before changing anything.

## What it is
- A single-page web app: plain HTML, CSS and JavaScript in `index.html`. No frameworks, no build step. Keep it that way.
- Hosted on GitHub Pages at https://brandonrwcpt.github.io/rcg-account-tracker/ and installed as a desktop app from Microsoft Edge.
- `sw.js` is a network-first service worker. **Bump `CACHE` in `sw.js` (rcg-tracker-vN) on every change** so the installed app picks it up.
- `manifest.webmanifest` and `icons/` make it installable. `assets/rcg-logo.svg` is the oval RCG logo.

## Where the data lives (do not change this without Brandon's OK)
- All data is in `RCG Accounts Data.json` in Brandon's work OneDrive (`OneDrive - Response Computer Group, Inc > Account Tracker`).
- The app reads and writes that file through Edge's File System Access API. It keeps a backup copy in localStorage (`rcg-account-tracker-cache`) and remembers the file handle in IndexedDB (`rcg-tracker`).
- The file can change outside the app (Claude edits it directly). The app checks the file's contents (not just lastModified, since a file written by Claude from another machine can carry an older timestamp) before every save and when the window regains focus: it reloads automatically and has a **Reload from file** button. If the file can't be read or parsed at save time (mid-sync), the save waits and retries instead of writing blind. It keeps `base` (the file as last loaded or saved); if the file changed outside the app before a save or reload, `merge3(base, data, file)` keeps both sides' changes (records matched by id, or by acct for MSP clients; other lists by content) and writes the result. No overwrite prompt.
- **No client data ever goes in this repo.** The repo is public. `.gitignore` blocks `.json` files except the manifest. Never add sample data with real client names, prices or costs.
- The app makes no network calls with data. Don't add any analytics, APIs or uploads.
- Keep the data format backward compatible. Add new fields as optional; never rename or drop existing ones.

## Data shape
```
{ version: 1,
  accounts: [{ id, name, title, status, nextStep, nextDate, contact, deal, filesLink, updated,
               timeline:[{d,t}], decisions:[{d,t,w}], docs:[{d,t,u?}], questions:[{t,done}],
               notes:[{d,ts,t,edited?}],
               emails?:[{d, dir:"Sent"|"Received", to?, from?, subject, body, attach?, u?, p?}],   // Email Log: exact client emails kept as proof
               projects?:[{ id, name, status, nextStep, nextDate, deal, created, closedOn?, prep?, amount?, mrr?, wonOn?, lostWhy?, lostNote? }],   // amount = one-time sell $, mrr = monthly MSP $ (number strings)
               prep? }],   // prep = { meeting, bg, means, qs, updated }: Meeting Prep text, one point per line
  // timeline, decisions, docs, questions and emails rows can carry an optional p: project id
  todos?: [{ id, n?, t, added, done, doneOn?, due?, acct?, p?, pri?: "High", src?, u?, hold?: "later"|"paused", holdOn?, holdWhy?, q? }],   // n = permanent to-do number shown as #n (next = max n + 1, never reused); q = quote id for quote follow-ups   // Brandon's To-Do list; src = where it came from (usually an email)
  purchases?: [{ id, item, vendor?, qty?, cost?, sell?, status, acct?, p?, quote?, orderNo?, approvedBy?, approvedOn?, ordered?, received?, billed?, notes?, u?, added }],
     // status: Needs approval | Approved, to order | Ordered | Received | Billed to client | On hold | Cancelled. cost/sell are per-unit strings
  msp?: { periods:["Dec 2026",...], current: index of the live column, rows:[{id, desc, mark?, prices:[per period, monthly $ strings]}], notes:[footnotes], included: text,
          clients:[{acct, items:{rowId:qty}, override?: agreed $/mo string, note?, status?: Pitched|Quoted|Signed|Declined, d, contract?, billed?: $/mo OSAS bills, review?: date}] },
  quotes?: [{ id, acct, p?, d: sent date, no?, title, to?: first name, days, valid, lines:[{k:"labor"|"item"|"msp", desc, qty, price}], status: Draft|Sent|Won|Lost, closedOn?, why?, whyNote?, email }],
  sops?: [{ id, title, cat?, keys?: comma-separated match words, sections:[{h, t}], updated }],   // How-To tab; t is one point per line like Meeting Prep, URLs become links
  settings?: { rate?: labor $/hr, default 172 },   // MSP Pricing tab; RCG's price list lives ONLY in the data file, never in the repo
  daily: [{ id, d, ts, type: "Task"|"Note"|"Meeting", acct, t, done, notes:[{t,ts}], carried?, logged?, seen?, kind?: "action"|"update"|"office" }] }
```
Dates are `YYYY-MM-DD` strings. Account statuses: Active, Waiting on client, Waiting on us, Quoted, On hold, Won, Lost.
Project statuses: Upcoming, Quoting, Quoted, In progress, Waiting on client, Waiting on us, On hold, Complete, Lost.

## Screens
- **Nav and side panel**: the top nav has only the main tabs (plus the open client's name while on its page). Clients no longer list across the top. **Clients and lists** button opens a right-side panel (docks beside the page at 1500px+, overlays below): Clients tab (find box, Pinned with a star, Recently opened, then grouped by status, "!" when overdue or quiet), How-To tab (by category, find box), Lists tab (counts that jump to To-Do overdue/today/high/later/paused, email to review, purchases, quotes, tasks). Open state, tab, pins and recents live in localStorage (`rcg-side-open`, `rcg-side-tab`, `rcg-pins`, `rcg-recent`), not the data file.
- **Dashboard** (default): quick capture to Daily Notes, five summary counts. Left column: From Email (unreviewed "Email scan:" daily notes grouped Needs you / Client updates / Office and process by optional `kind`: "action"|"update"|"office", else client if acct set, office if not; Got it sets optional `seen:true`; client rows have To-Do, office rows have How-To which opens a prefilled new SOP; scan notes are left out of Recent Activity), My To-Do (Now = overdue, today and high / This week / All, remembered in `rcg-dash-todo`), Due This Week (each next step has **Done** and **+1 week**: Done logs "Done: step" to the timeline and clears it), Needs Attention. Right column: Open Quotes, Open Tasks, Open Questions (Answered button), Recent Activity, Accounts by Status. Every section header collapses (localStorage `rcg-dash-fold`) and long lists show a few rows with Show more.
- **All accounts**: summary strip and account list.
- **Daily Notes**: day-by-day tasks, notes and meetings with account tags, bullet notes, carry-forward of open tasks, Send to timeline. Modeled on Brandon's OptiTask app.
- **To-Do**: Brandon's own list. Every item shows a permanent number (#n, field `n`) so Brandon can reference it by number; search finds "#12". The app fills in missing or duplicate numbers on render. Tabs: Open, Later (not pressing), Paused (stuck, optional reason), Done. Each row has Done / Later / Pause buttons (Back to open when held). Later and Paused items drop out of Open, the counts, the Dashboard, account pages and Print Brief. Open is grouped Overdue (with Move all to today), Today, This week, Coming up, No date, or By client / By priority (`rcg-todo-by`). Filter box (words or #12) and client filter. Open rows have +1 day / +1 week buttons. Each item can be tied to a client and project (or left loose), has a due date, High flag, a source line, and an optional email link `u` (Outlook on the web `https://outlook.cloud.microsoft/mail/id/...` URL) that opens the thread. Shows on the Dashboard (My To-Do panel and count), on each account page (filtered by the selected project), and in Print Brief as "On Our Plate".
- **Purchasing**: tab for Brandon's orders and licensing. Grouped by status with a "Next:" hint, vendor, quote #, order #, approvals, dates, cost, sell and margin. Inline edit form. Shows on the account page (filtered by project) and in Print Brief.
- **MSP Pricing**: tab with RCG's MSP price list (per-device monthly prices by price-list date, current column highlighted, Edit prices / New price list), footnotes and What's included, a Quote calculator (qty per device line, monthly and yearly totals, save to a client with optional agreed $/mo override and note), Contract check (contract #, billed $/mo from OSAS vs the current list for the plan's devices, under-list gap per month and year, 90-day review with Mark reviewed today), and Client MSP plans (status Pitched/Quoted/Signed/Declined). A plan's monthly is the override, else billed, else list. A saved plan shows as an MSP plan box under the account Snapshot.
- **Quotes**: on the account page under Projects (filtered by project) with **Build quote**. The quote builder (`view="quote"`) has labor (default $172/hr), hardware/other and MSP lines from the price list, one-time and monthly totals, and writes the email in Brandon's voice (ends at "Thanks,", Outlook adds the signature). **Save as sent** logs the timeline and Email Log, sets the project Quoted with amount/mrr and next step, and adds 3 follow-up to-dos (day 3, day 10, 5 days before it expires) tagged `q`. **Won** sets the project In progress + wonOn; **Lost** asks why (Price, Timing, Went with someone else, Doing it themselves, No response, Other) and sets the project Lost. Either closes the open follow-ups. Setting a project to Lost by hand also asks why; moving it from an open stage to In progress/Complete sets wonOn.
- **Pipeline**: tab with open pipeline $, open MSP/mo, won this month/year, 90-day win rate, Open Quotes, open projects by stage with value and age, Won last 60 days, Why we lose. **Weekly report** prints a one-pager for Colin and Randy (won, quotes sent/out, lost, stuck, next 7 days, MSP gap); **Copy weekly email** puts the same as text on the clipboard. The Dashboard shows an Open Quotes section and an Open pipeline tile.
- **Account page**: Snapshot box, Projects (tabs: All plus one per project; picking a project filters Timeline, Decisions, Documents and Open Questions and tags new entries to it), Client Notes (shared across projects), Timeline, Decisions, Documents (with OneDrive links), Email Log (full text of client emails, expand/copy/open in Outlook, **Save as PDF** prints one email as a clean one-pager named "Client - Project - Email - date - subject", + Log an email form). Timeline entries with a `u` link show a ✉ Email link that opens it in Outlook, Open Questions, From Daily Notes.
- **Meeting Prep**: on the account page under Projects, per project (or account-level on All). Background, What It Means, Questions?. Write the Questions? section in Brandon's voice, asked directly to whoever the meeting is with (Colin, Randy, the Hardware team, Bryan, etc., by name when it fits). Lines: "Label: text" bolds the label, "- " makes a sub-point. Own **Print meeting prep** one-pager and **Save as PDF** button (opens the print window with the page title set to "Client - Project - Meeting Prep - date" so the PDF gets that file name, plus a toast to pick Save as PDF), and included at the top of Print Brief.
- **How-To**: tab of step-by-step SOPs for things that don't come up often (first one: BackupAssist purchasing). List, view, Edit/New (sections with heading + one point per line, URLs clickable), Print and Save as PDF. Any purchase or open to-do whose text has one of an SOP's match words shows a "How-To" link to it, and the SOP page lists what's open right now that matches. Search covers them. SOP content lives only in the data file.
- **Print brief**: button in the Projects box. **Brief with emails** prints the same brief plus the full text of every logged email (filtered by project) on its own page, for Colin and Randy, who can't open Brandon's Outlook links. Prints a one-page Project Brief (selected project) or Account Brief (All) for meetings with Colin and Randy. Built in `#print` and shown only by `@media print`.
- **Search** covers everything.

## Design rules
- Matches RCG's MSP Overview document: Source Sans 3, navy `#001942`, slate `#435D78`, rules `#C9D1DA`, gray callouts `#F3F5F7`.
- Header: logo left, uppercase "RCG TRACKER" label right, 2px navy rule. Navy footer bar with company name and address.
- Tables: 2px navy top border, uppercase 12px slate column headers, thin gray row lines, bold navy first column.
- Square corners everywhere. Status markers are small rotated diamonds from the logo. No rounded pills, no gradients, no shadows.
- Titles use a small uppercase eyebrow over a large navy heading.

## Working with Brandon
- Direct, casual, no filler. No em dashes in UI text.
- Prefers complete working changes over instructions to edit by hand.
- Test changes (Playwright against `index.html` with sample data injected into localStorage) before pushing.
- Commit and push to `main` when a change is done and tested. Tell him to reopen the app to get it.
