# Specs: the Accountable MVP

Requirements derived from `docs/intent.md`. Stack is in `docs/TECH_STACK.md`, brand in `docs/BRAND.md`, screen design in `docs/design.md`. Each requirement has an ID so tests and `docs/STATUS.md` can refer to it. "Must" is required for the MVP.

## 1. Decisions made here

The intent left these open. These are the defaults used until changed.

| Topic | Decision |
|---|---|
| Deal organization and main contact | Both optional (needed for detach-on-delete). |
| Stage probabilities | New 10%, Qualified 25%, Proposal 50%, Negotiation 75%, Won 100%, Lost 0%. |
| Dates and timezone | Close dates and follow-up dates are calendar dates with no time. "Today", "overdue" and "upcoming" use the browser's local date. Activity "happened at" is a timestamp stored in UTC and shown in local time. |
| Upcoming window | A follow-up is "upcoming" if due today or within the next 14 days; "overdue" if before today. |
| Backup | No automatic backup. The database is one SQLite file whose path is documented in `docs/STATUS.md`; copying it is the backup. |
| Money | Whole or fractional US dollars stored as integer cents. Always shown with the currency, for example `$12,500 USD`. |
| Pipeline order | Each deal has a position within its stage; the board shows open stages (New, Qualified, Proposal, Negotiation) plus Won and Lost as columns. |
| Expected revenue | Sum of value × probability over deals. Open totals include only deals not Won or Lost. |

## 2. Data model

### 2.1 Organization
- `id`, `name` (required, unique ignoring case), `website`, `industry`, `notes`, `created_at`, `updated_at`.

### 2.2 Contact
- `id`, `first_name` and `last_name` (required), `email`, `phone`, `job_title`, `organization_id` (optional), `status` (`lead`, `qualified`, `customer`; required, default `lead`), timestamps.
- Email, when given, must look like an email address.

### 2.3 Deal
- `id`, `name` (required), `organization_id` (optional), `contact_id` (optional, the main contact), `stage` (`new`, `qualified`, `proposal`, `negotiation`, `won`, `lost`; required, default `new`), `value_cents` (required, ≥ 0), `probability` (integer 0–100), `close_date` (optional date; expected for open deals, actual for Won/Lost), `position` (order within the stage), timestamps.
- A deal's contact should belong to the deal's organization when both are set; the UI offers only that organization's contacts once an organization is chosen. The API does not reject a mismatch.

### 2.4 Activity
- `id`, `type` (`note`, `call`, `email`), `contact_id` (optional), `deal_id` (optional), `description` (required), `occurred_at` (required, default now), `follow_up_date` (optional), `done` (boolean, default false), `kind` (`manual` or `stage_change`), timestamps.
- At least one of `contact_id` and `deal_id` must be set.
- `done` only has meaning when `follow_up_date` is set.
- Stage-change entries are created by the system with `kind = stage_change`, type `note`, and a description like `Moved from Proposal to Negotiation`. They can be deleted but not edited.

### 2.5 Delete behaviour (FR-DEL)
| Deleting | Effect on linked records |
|---|---|
| Organization | Its contacts and deals get no organization. Nothing else is removed. |
| Contact | Its deals get no main contact. Activities that also have a deal stay on that deal with no contact. Activities with only that contact are deleted. |
| Deal | Its contacts and organization are untouched. Activities that also have a contact stay on that contact with no deal. Activities with only that deal are deleted. |
| Activity | Only that activity. |

Each confirmation dialog states the exact counts, for example "2 contacts and 3 deals will be kept and show No organization." Deleting must be atomic: all effects happen or none do.

## 3. Functional requirements

### 3.1 App shell
- FR-NAV-1: A persistent left navigation with Dashboard, Organizations, Contacts, Deals, Pipeline. The current section is highlighted.
- FR-NAV-2: The app opens on the Dashboard.
- FR-NAV-3: Every record has a stable URL (for example `/organizations/12`) that survives refresh and can be bookmarked. Unknown IDs show a "not found" page with a link back.
- FR-NAV-4: Loading, empty and error states exist for every screen. Failed saves show a message and keep the user's input.

### 3.2 Tables (Organizations, Contacts, Deals)
- FR-TBL-1: Every table has a search box that filters rows as the user types, matching any visible text column, ignoring case.
- FR-TBL-2: Clicking a column heading sorts ascending, again descending; the sorted column shows an indicator. Sorting works for text, numbers, dates and money.
- FR-TBL-3: An "Add" button opens a form to create a record. Each row has Edit and Delete actions. Delete always asks first (see 2.5).
- FR-TBL-4: Clicking a row's name opens the record's page.
- FR-TBL-5: No pagination; all rows render and stay responsive at 50 organizations, 200 contacts and 100 deals.
- FR-TBL-6: Records with no organization or main contact show "No organization" / "No main contact" in a muted style.
- FR-TBL-7: Empty results from a search show "No matches" and a way to clear the search.

Columns:
- **Organizations**: Name, Industry, Website, Contacts (count), Open deals (count).
- **Contacts**: Name, Organization, Job title, Email, Phone, Status. A status filter (All, Lead, Qualified, Customer) sits beside the search box and combines with it.
- **Deals**: Name, Organization, Main contact, Stage, Value, Probability, Close date. Overdue open deals are visibly marked (FR-DEAL-3).

### 3.3 Forms
- FR-FORM-1: Required fields are marked and validated before saving, with the message next to the field.
- FR-FORM-2: Organization and contact pickers are searchable dropdowns and have an empty option ("No organization", "No main contact") so a link can be removed.
- FR-FORM-3: Value is entered in dollars. Probability is a 0–100 number. Close date uses a date picker.
- FR-FORM-4: On save the form closes, the table updates without a page reload, and the new or edited row is easy to spot (for example a brief highlight).
- FR-FORM-5: Creating a record from a record's own page pre-fills the link (a contact added from an organization starts with that organization; a deal added from a contact starts with that contact and its organization).

### 3.4 Organization page
- FR-ORG-1: Shows details (name, website as a link, industry, notes) with Edit and Delete.
- FR-ORG-2: Lists its contacts and its deals, each linking to the record, with "Add contact" and "Add deal" actions.

### 3.5 Contact page
- FR-CON-1: Shows details, status, and the organization (linked, or "No organization") with Edit and Delete.
- FR-CON-2: Lists the contact's deals (where they are the main contact).
- FR-CON-3: Shows a timeline of everything with the contact, newest first: activities logged on the contact, and activities on deals where this contact is the main contact, labeled with the deal.
- FR-CON-4: "Log activity" opens a form for type, description, date and time (default now), optional follow-up date.

### 3.6 Deal page
- FR-DEAL-1: Shows name, organization and main contact (linked), stage, value, probability, expected revenue (value × probability), and close date, with Edit and Delete.
- FR-DEAL-2: Shows a timeline of the deal's activities and stage changes, newest first, with "Log activity".
- FR-DEAL-3: A deal that is not Won or Lost and whose close date is before today is "late". Late deals show a Raspberry marker and "N days late" in the deals table, on the deal page and on the pipeline card. The cue must not rely on color alone.

### 3.7 Stage and probability rules (FR-STAGE)
- FR-STAGE-1: Changing a deal's stage by any route (drag, edit form, deal page) sets its probability to the new stage's default (2.1 table) and records a stage-change activity.
- FR-STAGE-2: A probability the user sets by hand is kept until the stage next changes. Saving an edit without changing the stage never resets the probability.
- FR-STAGE-3: Moving a deal to Won or Lost does not change its close date unless the user edits it. Moving to Won or Lost via the edit form proposes today's date for the close date, which the user can change.
- FR-STAGE-4: Moving a deal back out of Won or Lost is allowed and behaves like any other stage change.
- FR-STAGE-5: Reordering within a stage records no activity and does not change probability.

### 3.8 Pipeline board
- FR-PIPE-1: One column per stage, in order: New, Qualified, Proposal, Negotiation, Won, Lost. Each column header shows the stage name, deal count, total value and expected revenue.
- FR-PIPE-2: A board summary shows total value and expected revenue of open deals (not Won or Lost).
- FR-PIPE-3: Each card shows deal name, organization (or "No organization"), main contact, value, probability, close date, and the late marker if late.
- FR-PIPE-4: A card can be dragged to any position in any column, including a different position in its own column. The drop position persists (stored `position`) across refresh and restart.
- FR-PIPE-5: Column and board totals update immediately on drop, before the server responds. If the save fails, the card returns to where it was and an error message appears.
- FR-PIPE-6: Each column has an "Add deal" action. The new deal starts at that column's stage with that stage's default probability, and appears at the bottom of the column.
- FR-PIPE-7: Dragging works with the mouse and has a keyboard alternative (pick up, move, drop) so the board is usable without a pointer.
- FR-PIPE-8: Clicking a card opens the deal page.
- FR-PIPE-9: Dropping a card produces the stage-change activity of FR-STAGE-1 when the stage changed.

### 3.9 Activities and follow-ups
- FR-ACT-1: Activities can be logged from a contact page or a deal page. When logged from a deal page the contact defaults to the deal's main contact (changeable, can be none); from a contact page the deal is optional.
- FR-ACT-2: Timeline entries show type icon, description, date and time, linked records, and a follow-up badge when set. Manual activities have Edit and Delete; delete asks first.
- FR-ACT-3: A follow-up can be marked done and un-done from the timeline and from the dashboard. Marked-done follow-ups disappear from the dashboard's follow-up list and show as done in the timeline.
- FR-ACT-4: Timelines are ordered newest first by `occurred_at`; ties break by id descending.

### 3.10 Dashboard
All figures are computed from the stored data and recalculated whenever the page loads or any record changes.
- FR-DASH-1 **Summary tiles**: open pipeline value, open expected revenue, deals won this month (count and revenue), follow-ups overdue (count).
- FR-DASH-2 **Line chart**: revenue won per month for the last 12 months (by close date of Won deals), months with no wins shown as zero.
- FR-DASH-3 **Bar chart**: number of deals won per month for the same 12 months. Lost deals per month may be shown as a second series.
- FR-DASH-4 **Pipeline visual**: a funnel of the open stages showing the total value that has reached each stage, plus Won. A deal "reaches" a stage if it is in that stage or any later one (Won counts as reaching all open stages). Lost deals are not counted.
- FR-DASH-5 **Open pipeline by stage**: value and expected revenue per open stage (may be combined with the funnel in one visual).
- FR-DASH-6 **Recent activity**: the 10 most recent activities and stage changes across all records, newest first, each linking to its deal or contact.
- FR-DASH-7 **Follow-ups**: not-done follow-ups, overdue first (oldest first), then upcoming (soonest first), each with a mark-done control and a link to its record. Overdue items are visibly distinct (not by color alone).
- FR-DASH-8 Charts have tooltips, labeled axes with currency, and a text summary or table available for accessibility.
- FR-DASH-9 Marking a deal won, or adding or completing a follow-up, changes the relevant figures without a manual refresh once the user returns to the dashboard.

## 4. API requirements

JSON over HTTP from FastAPI, under `/api`. The frontend uses only this API.

- API-1: REST resources `organizations`, `contacts`, `deals`, `activities`, each with list, get, create, update (PATCH) and delete.
- API-2: List endpoints return all rows (no pagination). Search, sort and filter happen in the frontend, except `contacts?status=` which may be applied either side.
- API-3: Detail endpoints return what the record page needs: organization with its contacts and deals; contact with organization, deals and timeline; deal with organization, contact and timeline.
- API-4: `POST /api/deals/{id}/move` takes `stage` and `position` and performs the stage change, probability reset, reorder of the target (and source) column, and stage-change activity in one transaction.
- API-5: `GET /api/dashboard` returns every figure in 3.10 so the frontend does no aggregation.
- API-6: Delete endpoints implement 2.5 in one transaction. A `GET .../delete-impact` (or equivalent) returns the counts shown in the confirmation dialog.
- API-7: Validation errors return 422 with field-level messages; missing records return 404. Errors never expose stack traces.
- API-8: The API binds to localhost only.

## 5. Sample data (FR-SEED)
- SEED-1: A new database is filled with sample data on first start; an existing database is never overwritten by starting the app.
- SEED-2: Volume: about 12 organizations across at least 6 industries, 40 contacts, 30 deals, 60 activities. (Roughly a quarter of the maximum sizes, enough to look alive and quick to read.)
- SEED-3: Contacts at all three statuses, including several leads with no organization-linked deals.
- SEED-4: Deals at every stage; at least 6 Won and 3 Lost spread across the previous 12 months so the charts have a shape; open deals with close dates in the next 1–6 months; at least 3 open deals with close dates in the past (late); at least one deal with no organization and one with no main contact.
- SEED-5: Activities of all three types, some follow-ups due within 14 days, some overdue, some done. Stage-change entries exist for some deals.
- SEED-6: Dates in the sample data are generated relative to the day of seeding so the dashboard always looks current. Company and people names are fictional. Values suit B2B services/SaaS ($5,000 – $250,000 USD).
- SEED-7: `npm run seed` deletes all data and re-creates the sample data, after a clear warning in the terminal that data will be lost.

## 6. Non-functional requirements

### 6.1 Running
- NFR-RUN-1: `npm run dev` starts backend and frontend together and prints the URL to open. It works on Mac, Linux and Windows with only Node and uv installed (uv provides Python).
- NFR-RUN-2: First start creates the database and seeds it; later starts keep all earlier changes.
- NFR-RUN-3: No internet is needed at run time. Fonts (Instrument Sans, Instrument Serif, JetBrains Mono) are bundled with the app, not loaded from Google at run time. Icons and chart libraries are bundled.
- NFR-RUN-4: `docs/STATUS.md` documents how to run, seed, test and where the database file lives.

### 6.2 Persistence
- NFR-DATA-1: Every change is committed before the API responds, so it survives refresh and restart, including an abrupt process stop.
- NFR-DATA-2: SQLite foreign keys are enforced. Schema creation is automatic on first start.
- NFR-DATA-3: All database access uses SQLAlchemy Core with no raw SQL strings.

### 6.3 Performance
- NFR-PERF-1: With the size in the intent (50 organizations, 200 contacts, 100 deals) every list screen is interactive in under 1 s on a laptop, search and sort respond in under 100 ms, and dragging a card feels immediate.
- NFR-PERF-2: The dashboard endpoint responds in under 300 ms at that size.

### 6.4 Look and feel
- NFR-UI-1: Follows `docs/BRAND.md`: Instrument Sans for headings and body, JetBrains Mono for numbers and identifiers, Instrument Serif only for an accent such as a tagline. Colors from the brand palette; stage and chart colors follow the order Sea Green, Marigold, Coral, Cerulean, Raspberry.
- NFR-UI-2: Light mode only. Page background `#F0F4F5`, white rounded panels with no outline, Midnight `#073B4C` ink.
- NFR-UI-3: No one-edge panel borders, no single-line borders at the top of the page, no heavy gradients.
- NFR-UI-4: Bright colors (Sea Green, Marigold) are darkened when used for small text on light backgrounds.
- NFR-UI-5: Layout designed for laptop and desktop (1280 px wide and up). No phone layout is required.
- NFR-UI-6: Copy is plain business English: short labels, no exclamation marks, money always with currency.
- NFR-UI-7: Basic accessibility: text contrast of at least 4.5:1, visible keyboard focus, labelled form fields, state never conveyed by color alone.

### 6.5 Quality and security
- NFR-QA-1: No errors or warnings in the browser console on any screen during normal use.
- NFR-QA-2: User-entered text is escaped on display. Website links open safely (`rel="noopener noreferrer"`) and only `http`/`https` URLs are made clickable.
- NFR-QA-3: Input is validated on the backend regardless of frontend checks.
- NFR-QA-4: Popular libraries are used for tables, charts and drag and drop (per `docs/TECH_STACK.md`). No bespoke versions of those.

## 7. Testing requirements

Per `docs/TECH_STACK.md`. `npm test` runs all three layers, fails if any fails, and needs nothing else running. Tests use their own database and never touch the user's data.

- TEST-1 **Backend (pytest)**: model validation; every endpoint; each row of the delete table in 2.5 including atomicity; stage change rules FR-STAGE-1..5; move/reorder positions for same-column and cross-column drops; dashboard figures against a small hand-computed dataset (including the funnel's "reached" rule and expected revenue); seeding is idempotent on start and `seed` resets.
- TEST-2 **Frontend (Vitest)**: table search and sort; form validation; money and date formatting; late-deal logic; pipeline total calculation and optimistic update with rollback on failure.
- TEST-3 **End-to-end (Playwright, Chrome)**: one scenario per success criterion in `docs/intent.md` (1–7), run through the real UI:
  1. Start, land on the dashboard, sample data on every screen.
  2. Add, search, sort, edit and delete an organization, a contact and a deal; refresh and restart persistence; delete confirmation text; seed reset.
  3. Contact status filter; linked records on each record's page.
  4. Drag a deal across columns and within a column; stage, probability and totals change; order persists after reload; add a deal from a column; late deals marked.
  5. Log an activity with a follow-up; timeline order; stage-change entry; mark follow-up done.
  6. Dashboard figures change after marking a deal Won and after adding a follow-up.
  7. Every e2e run asserts there are no console errors.
- TEST-4 **Manual end-to-end review** (criterion 8): before the work is called done, someone walks through every section and action in a real browser, looks at each screen, and confirms the console is clean. Results are written in `docs/STATUS.md`.

## 8. Traceability to the intent's success criteria

| Intent criterion | Covered by |
|---|---|
| 1. Start with one command, land on dashboard with sample data | NFR-RUN-1..2, FR-NAV-2, SEED-1..6, TEST-3.1 |
| 2. CRUD, search, sort, persistence, delete confirmation, reset | 3.2, 3.3, 2.5, NFR-DATA, SEED-7, TEST-3.2 |
| 3. Status filter and linked records | 3.2 (Contacts), 3.4–3.6, TEST-3.3 |
| 4. Pipeline drag, probability, persisted order, totals, add in column, late deals | 3.7, 3.8, FR-DEAL-3, API-4, TEST-3.4 |
| 5. Timelines and follow-ups | 3.9, 3.5, 3.6, FR-DASH-7, TEST-3.5 |
| 6. Dashboard figures match data | 3.10, API-5, TEST-1, TEST-3.6 |
| 7. Sharp, modern, on-brand | 6.4, FR-DASH-2..4, TEST-4 |
| 8. Used end to end in a real browser | TEST-3, TEST-4, NFR-QA-1 |

## 9. Out of scope
As listed in `docs/intent.md`: sign-in and users, dark mode, phone layout, AI features, email/calendar/phone integrations, currencies other than USD, reports beyond the dashboard, tags and custom fields, editable pipeline stages, import and export.

## 10. Open items for review
- Default stage probabilities (2.1) are a proposal; adjust if the salesperson's cycle differs.
- The "upcoming" window of 14 days.
- Seed volume (about 12 / 40 / 30) is smaller than the sizing target on purpose. Raise it if you want the tables to look full on first start.
