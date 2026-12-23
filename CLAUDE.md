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
- The file can change outside the app (Claude edits it directly). The app tracks the file's lastModified: it reloads automatically when the window regains focus and has a **Reload from file** button. It keeps `base` (the file as last loaded or saved); if the file changed outside the app before a save or reload, `merge3(base, data, file)` keeps both sides' changes (records matched by id, or by acct for MSP clients; other lists by content) and writes the result. No overwrite prompt.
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
               projects?:[{ id, name, status, nextStep, nextDate, deal, created, closedOn?, prep? }],
               prep? }],   // prep = { meeting, bg, means, qs, updated }: Meeting Prep text, one point per line
  // timeline, decisions, docs, questions and emails rows can carry an optional p: project id
  todos?: [{ id, t, added, done, doneOn?, due?, acct?, p?, pri?: "High", src?, u?, hold?: "later"|"paused", holdOn?, holdWhy? }],   // Brandon's To-Do list; src = where it came from (usually an email)
  purchases?: [{ id, item, vendor?, qty?, cost?, sell?, status, acct?, p?, quote?, orderNo?, approvedBy?, approvedOn?, ordered?, received?, billed?, notes?, u?, added }],
     // status: Needs approval | Approved, to order | Ordered | Received | Billed to client | On hold | Cancelled. cost/sell are per-unit strings
  msp?: { periods:["Dec 2026",...], current: index of the live column, rows:[{id, desc, mark?, prices:[per period, monthly $ strings]}], notes:[footnotes], included: text,
          clients:[{acct, items:{rowId:qty}, override?: agreed $/mo string, note?, status?: Pitched|Quoted|Signed|Declined, d}] },   // MSP Pricing tab; RCG's price list lives ONLY in the data file, never in the repo
  daily: [{ id, d, ts, type: "Task"|"Note"|"Meeting", acct, t, done, notes:[{t,ts}], carried?, logged?, seen? }] }
```
Dates are `YYYY-MM-DD` strings. Account statuses: Active, Waiting on client, Waiting on us, Quoted, On hold, Won, Lost.
Project statuses: Upcoming, Quoting, Quoted, In progress, Waiting on client, Waiting on us, On hold, Complete, Lost.

## Screens
- **Dashboard** (default): quick capture to Daily Notes, five summary counts, From Email (unreviewed "Email scan:" daily notes with Got it / To-Do buttons; Got it sets optional `seen:true` on the daily entry; scan notes are left out of Recent Activity), Needs Attention, Due This Week (each next step has **Done** and **+1 week** buttons: Done logs "Done: step" to the timeline and clears the next step/date; +1 week pushes the due date), Open Tasks, Open Questions (each with an Answered button), Recent Activity, Accounts by Status. Every section header collapses (remembered in localStorage `rcg-dash-fold`) and long lists show a few rows with Show more.
- **All accounts**: summary strip and account list.
- **Daily Notes**: day-by-day tasks, notes and meetings with account tags, bullet notes, carry-forward of open tasks, Send to timeline. Modeled on Brandon's OptiTask app.
- **To-Do**: Brandon's own list. Tabs: Open, Later (not pressing), Paused (stuck, optional reason), Done. Each row has Done / Later / Pause buttons (Back to open when held). Later and Paused items drop out of Open, the counts, the Dashboard, account pages and Print Brief. Open is grouped Overdue, Today, This week, Coming up, No date. Each item can be tied to a client and project (or left loose), has a due date, High flag, a source line, and an optional email link `u` (Outlook on the web `https://outlook.cloud.microsoft/mail/id/...` URL) that opens the thread. Shows on the Dashboard (My To-Do panel and count), on each account page (filtered by the selected project), and in Print Brief as "On Our Plate".
- **Purchasing**: tab for Brandon's orders and licensing. Grouped by status with a "Next:" hint, vendor, quote #, order #, approvals, dates, cost, sell and margin. Inline edit form. Shows on the account page (filtered by project) and in Print Brief.
- **MSP Pricing**: tab with RCG's MSP price list (per-device monthly prices by price-list date, current column highlighted, Edit prices / New price list), footnotes and What's included, a Quote calculator (qty per device line, monthly and yearly totals, save to a client with optional agreed $/mo override and note), and Client MSP plans (status Pitched/Quoted/Signed/Declined). A saved plan shows as an MSP plan box under the account Snapshot.
- **Account page**: Snapshot box, Projects (tabs: All plus one per project; picking a project filters Timeline, Decisions, Documents and Open Questions and tags new entries to it), Client Notes (shared across projects), Timeline, Decisions, Documents (with OneDrive links), Email Log (full text of client emails, expand/copy/open in Outlook, + Log an email form), Open Questions, From Daily Notes.
- **Meeting Prep**: on the account page under Projects, per project (or account-level on All). Background, What It Means, Questions?. Write the Questions? section in Brandon's voice, asked directly to whoever the meeting is with (Colin, Randy, the Hardware team, Bryan, etc., by name when it fits). Lines: "Label: text" bolds the label, "- " makes a sub-point. Own **Print meeting prep** one-pager and **Save as PDF** button (opens the print window with the page title set to "Client - Project - Meeting Prep - date" so the PDF gets that file name, plus a toast to pick Save as PDF), and included at the top of Print Brief.
- **Print brief**: button in the Projects box. Prints a one-page Project Brief (selected project) or Account Brief (All) for meetings with Colin and Randy. Built in `#print` and shown only by `@media print`.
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
