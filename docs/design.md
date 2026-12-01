# Design: the Accountable MVP

How the screens look and behave. Brand rules in `docs/BRAND.md` take priority over anything here. Requirements are in `docs/specs.md`. Light mode, laptop and desktop (1280 px and up).

**Chosen direction: mockup B (Midnight)**, decided 2026-12-01. The reference is `docs/mockups/b-midnight-dashboard.html` and `b-midnight-pipeline.html` with their screenshots. Where this document and the mockup differ, this document wins. The mockup uses made-up data and a hand-built funnel, so it shows the look, not the final numbers. Options A and C are kept in the same folder for reference only.

One deliberate step beyond `BRAND.md`: the sidebar is Midnight `#073B4C` with Sea Mist `#CDD8DB` text. The page itself stays light, with white panels, so this is not a dark mode.

## 1. Design tokens

Define once as CSS variables and reuse.

| Token | Value | Use |
|---|---|---|
| `--bg` | `#F0F4F5` | Page background |
| `--panel` | `#FFFFFF` | Panels, cards, tables |
| `--ink` | `#073B4C` Midnight | Text, icons |
| `--ink-muted` | Midnight at about 65%, at least 4.5:1 on white | Secondary text |
| `--primary` | `#06D6A0` Sea Green | Primary buttons, positive figures, stage 1 |
| `--secondary` | `#FFC145` Marigold | Stage 2, warnings |
| `--tertiary` | `#F78C6B` Coral | Stage 3 |
| `--info` | `#118AB2` Cerulean | Stage 4, links, info |
| `--alert` | `#EF476F` Raspberry | Late and overdue, destructive actions, stage 5 |
| `--primary-text` | Sea Green darkened to 4.5:1 on white | Sea Green used as small text |
| `--secondary-text` | Marigold darkened to 4.5:1 on white | Marigold used as small text |

- **Type**: Instrument Sans for everything. JetBrains Mono for money, percentages, dates in tables, counts and IDs. Instrument Serif only for one accent, such as the tagline on the sidebar or the empty-state headline.
- **Scale**: 12 / 14 (body) / 16 / 20 / 28 (page title) / 36 (big dashboard numbers).
- **Shape**: panels and cards rounded 12 px, buttons and inputs 8 px. No panel outlines. Separation comes from white panels on the gray background and a soft shadow (`0 1px 2px` at low opacity). No one-edge borders, no top-of-page line, no heavy gradients.
- **Spacing**: 4 px grid. Panel padding 20 px, gap between panels 16 px.
- **Stage colors** (also used for chart series, in this order): New Sea Green, Qualified Marigold, Proposal Coral, Negotiation Cerulean, Lost Raspberry. Won uses Midnight with a Sea Green accent so it reads as an outcome rather than a fifth stage. Stage pills use the color as a fill with Midnight text (white on Cerulean and Raspberry).
- **Text on color**: Midnight on Sea Green, Marigold and Coral. White on Cerulean and Raspberry.

## 2. Layout

- **Sidebar** (left, 236 px, full height, Midnight background): app mark (Sea Green circle with an "A") and "Accountable" in white Instrument Sans bold, then Dashboard, Organizations, Contacts, Deals, Pipeline with icons in Sea Mist. The active item is filled Sea Green with Midnight text (not a left border). Tagline in Instrument Serif, Sea Mist, at the bottom.
- **Content area**: page title (28 px) with the primary action at the right, then content on the gray background. Maximum content width 1440 px, centered on wider screens.
- **Topbar**: none. Each page's title row is enough.

## 3. Shared components

- **Buttons**: Primary (Sea Green fill, Midnight text), Secondary (white with Midnight text on gray hover), Destructive (Raspberry fill, white text, only in the delete dialog). Icon buttons for row actions with tooltips and labels for screen readers.
- **Tables**: white panel, header row in muted small caps text, no vertical lines, thin horizontal row separators in a very light tint, row hover tint. Sortable headings show an arrow for the active sort. A search box (with magnifier icon) sits top left of the panel, filters and the Add button top right. Edit and Delete icons at the end of each row, visible on hover and on keyboard focus. Numbers right-aligned in JetBrains Mono.
- **Status pills**: Lead (Cerulean tint), Qualified (Marigold tint), Customer (Sea Green tint). Tinted fill with Midnight text, a small dot for color-independent meaning plus the word.
- **Forms**: slide-in panel from the right (480 px) for add and edit, so the table stays visible. Labels above fields, errors in Raspberry text under the field with an icon. Save is primary, Cancel is secondary. Esc closes after a prompt if there are unsaved changes.
- **Delete dialog**: centered modal. Title "Delete {name}?", then the plain sentence of what will happen to linked records (specs 2.5), then Cancel and Delete.
- **Empty states**: small Sea Green illustration or icon, one line of text, and the add action.
- **Toasts**: bottom right, short, no exclamation marks. Errors stay until closed.
- **Late marker**: Raspberry pill with a clock icon and "N days late".
- **Missing links**: "No organization" and "No main contact" in muted italic text, with a link to assign on record pages.

## 4. Screens

### Dashboard
A main column with a fixed right rail (360 px) beside it, to the right of the sidebar. Title row on top: "Dashboard", today's date, and the "Add deal" button.

Main column, top to bottom:
1. **Four colored summary tiles**, equal width, 16 px radius: Open pipeline (Sea Green, Midnight text), Expected revenue (Marigold, Midnight text), Won this month (Cerulean, white text), Overdue follow-ups (Raspberry, white text). Label on top, the number in JetBrains Mono at about 26 px (shown with its currency, `$802,000 USD`; the tile may put "USD" in the caption), and a caption below ("16 open deals", "Value × probability", "1 deal", "Oldest is 7 days overdue"). Colors are fixed by meaning, so a tile stays Raspberry even when overdue is zero (it then reads "0" and "Nothing overdue").
2. **Revenue won by month** (7/12 width) and **Deals won and lost** (5/12 width), side by side.
   - Revenue: line chart, last 12 months, Cerulean line with a soft area fill (the one gradient allowed, kept subtle), dots on the points, a label on the latest month, axis labels abbreviated (`$120k`).
   - Deals: grouped bars per month, Sea Green for won and Raspberry for lost, with a legend.
3. **Sales funnel** (5/12 width) and **Open pipeline by stage** (7/12 width), side by side.
   - Funnel: centered trapezoids narrowing from New to Won, each in its stage color, each labelled with stage, deal count and the value that reached it. Won is Midnight with white text.
   - Open pipeline by stage: two stacked bars, one for open value and one for expected revenue, split by stage in stage colors (segments too narrow for a label stay unlabelled), and below them a table with Stage, Deals, Value and Expected.

Right rail, top to bottom:
4. **Follow-ups**: checkbox to mark done, description, contact and deal, due date. An "Overdue" group first, each with a Raspberry clock icon and "N days overdue", then an "Upcoming" group with a calendar icon and the date. Shows the 3 overdue and the next few upcoming.
5. **Recent activity**: the latest entries with a type icon, description, linked deal and relative time ("2 hours ago", full date on hover). Stage changes show as "Moved from [Proposal] → [Negotiation]" with the two stage pills.

Charts have a short text summary beneath or a "View as table" toggle.

### Organizations, Contacts, Deals
Table screen as described in section 3. The Contacts page has a segmented control for status (All, Lead, Qualified, Customer) next to the search box. The Deals table shows a stage pill, value, probability as a number with a thin bar, and the late marker next to the close date.

### Record pages
Header panel: name, key facts, status or stage pill, Edit and Delete buttons. Below, a two-column layout: left (about 5/12) holds linked records (contacts and deals on an organization, deals on a contact), right (about 7/12) holds the timeline. Each "Add" action appears in the heading of its list.
- **Timeline**: vertical list, newest first, with a round icon per type (note, call, email, stage change), the description, date and time, a follow-up badge, and Edit, Delete and Mark done on hover and focus. Stage changes render in a quieter style with the two stage pills ("Proposal → Negotiation").
- **Log activity** button at the top of the timeline opens the right-hand panel.

### Pipeline
- **Summary strip** above the board: three colored tiles like the dashboard's (Open value in Sea Green, Expected revenue in Marigold, Closing this month in Cerulean).
- **Board**: six columns that share the width and scroll horizontally below 240 px each. Each column is a rounded panel tinted with its stage color at about 15% opacity, with white cards inside. Column header: the stage as a filled pill, deal count, an Add (plus) button, then total value and expected revenue on one line below. At 1440 px the six columns need horizontal scrolling; at 1920 px they all fit.
- **Card**: white, 12 px radius, soft shadow. Deal name (semibold), organization, value in JetBrains Mono, probability, close date, main contact avatar initials. Late cards show the late marker and a Raspberry tint behind it.
- **Dragging**: lifted card with a larger shadow and a slight tilt, a drop indicator line (Cerulean) between cards, column highlight on hover. Totals animate to new numbers when the card lands.

## 5. Motion and feedback
- Short transitions only (120 to 200 ms): panel slide-in, hover tints, number changes.
- Optimistic updates on drag and mark done, with a toast and a rollback if the save fails.
- Respect "reduce motion": no tilt or animated numbers when it's set.

## 6. Copy
Short labels and plain English per `docs/BRAND.md`. Money always shows its currency, for example `$12,500 USD` in detail views and in tables. Chart axes may use the abbreviation with a `USD` axis title. Buttons say what they do: "Add organization", "Log activity", "Delete deal". No exclamation marks.

## 7. Accessibility
Contrast at least 4.5:1 for text. Visible focus ring (Cerulean, 2 px, offset) on every interactive element. Every icon button has a label. Late, overdue and status are shown with text or icons as well as color. The pipeline board can be used with the keyboard.

## 8. Check list for the final review
- Each screen matches the layout above and the brand tokens.
- Charts render with real data and have tooltips.
- No panel has a one-edge border, and gradients appear only as the subtle area fill in the revenue chart.
- No console errors on any screen.
