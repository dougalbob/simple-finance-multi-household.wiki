# Charts

**The Charts page turns the records on [[Purchases and All Transactions|Purchases-and-All-Transactions]] into seven pictures, each answering one plain question.** Six of the seven are *reported* — drawn only from money already spent. One, the forecast, is *projected*; every chart says which it is, in a badge and in words, so the two kinds of figure are never mistaken for each other. The drawings use the same arithmetic over the same records as the tables on Insights, so the two pages can never disagree.

Every chart keeps the same house rules:

- a **verdict sentence** above the drawing says the headline in words — the same words a screen reader hears;
- a **Show the numbers** control opens a table twin with the exact, copyable figures, so nothing depends on reading a bar's height;
- a period still in progress is **hatched** as well as labelled "(so far)"; colour is never the only signal, because every series is named in a legend;
- every choice — preset, window, person, slice — lives in the web address, so a chart can be bookmarked or sent to the other person, and everything works with JavaScript switched off;
- the drawings are server-rendered SVG with no chart library, so they appear in the first paint on a phone.

## A · Forecast — where liquid funds go, today to a month ahead

![Chart A, a step area of projected household liquid funds over a month, with the lowest point labelled and the warning-level dashed line marked](images/charts-forecast.png)

The only projected chart. Today's point is the household's own reported figure plus recorded activity; every later point applies expected receipts, scheduled commitments and day-to-day estimates. The axis always includes zero and the space below it — going under zero is a real place on the drawing, not a clipped line. The lowest point is labelled with its amount and date, income days are ticked along the axis, and the overdraft limit is drawn as a dashed line when the projection reaches that far down (when it does not, the caption says the room is simply off the bottom). A laptop view also lists what lands on each day. This same engine drives the Horizon page, which looks further ahead; that belongs to the "looking ahead" part of this guide.

## B · Groceries — is the weekly shop creeping up?

![Chart B's weekly grocery bars with the configured £85 and trailing 8-week average reference lines, and a line-items panel open for the current week](images/chart-groceries-drill.png)

Monday-to-Sunday weeks of everything under the Groceries parent — 26 weeks on a laptop, 12 on a phone — measured against two reference lines: the weekly figure the household configured, and the trailing 8-week average of what was actually spent. The honesty rules are printed under the drawing:

- a week with no shop is a **zero week, not a missing one** — treating it as missing would flatter the average;
- the week being lived is hatched and **never counts** towards the average;
- weeks before the household started recording are labelled "not counted" rather than read as shopping-free.

Tapping a bar (or a week in the table twin) opens that week's **line items beneath the chart** — the exact allocation lines the bar summed, to the penny — with **Open these purchases** carrying on through to the filtered Purchases list and **Close line items** putting the chart back.

## C · Personal spending — hers, his, household

![Chart C, stacked monthly bars split into Alex, Sam and Household series with person filter chips](images/chart-personal.png)

Stacked monthly bars, six or twelve months depending on the screen, split into one series per person plus a Household series. The attribution rule matters: this is the **"For" target** on each line, never "Paid by". Whose card was used says nothing about whose spending it was — clothes Alex bought for Sam sit in Sam's series, whatever category they were filed under. Household-marked spending, such as a joint takeaway or a shared subscription, is its own bar and is never split between people. The chips filter the drawing by person, the choice lives in the URL, and tapping a segment opens that person's month in the same line-items panel.

## D · Spending trends — how one group of categories changes month by month

![Chart D, monthly bars for the Fixed commitments preset with the category preset dropdown, the Sync to Spending mix toggle and the create/edit link](images/chart-trends.png)

Monthly bars of **recorded net spending** in a chosen category preset — actual money spent, never a projection. A drop-down picks the preset; the latest complete month is compared in the headline with the complete month immediately before it ("£46.99 in September 2026 — level with August 2026"), and the month being lived is hatched. Each bar links to that month's purchases in the preset's categories.

The **Sync to Spending mix** toggle is a one-way bridge into Chart E: while it is on, tapping a month hands the whole of that calendar month, with the preset's categories ticked, to the spending-mix pie instead of opening Purchases. It changes nothing until a month is tapped, it never writes to Settings, and switching it off restores the purchase links.

### Category presets in Settings

![The Settings preset manager showing a saved Everyday essentials preset with four child categories ticked across Groceries and Utilities, partial parent ticks and the save/delete controls](images/settings-presets.png)

A preset is a named, saved group of categories, managed in **Settings → Spending trends — category presets** and shared across the household:

- tick parents and children in an expandable tree; a parent with only some children ticked shows a partial tick and a `(ticked/total)` count;
- shortcuts select all categories, select just the categories used by DD/SO schedules, or clear the selection;
- saving a parent stores the **current** child ids — a new category added later is not silently pulled into old presets;
- retired categories stay available, so historical spending can always be drawn;
- deleting needs a confirmation, never alters a purchase, and a preset that has vanished makes the chart fall back honestly rather than showing "all spending" by accident;
- names are unique within the household (case-insensitive), up to 60 characters, and every change is audited and included in the household backup.

A household begins with one built-in preset, **Fixed commitments**, seeded from the categories its schedules use; everything else is yours to create, rename or delete.

## E · Spending mix — where the money went

![Chart E's pie with the Change chart scopes panel open, showing the three quick-window buttons, custom date boxes and the parent/child category tree](images/chart-mix-scopes.png)

A pie of **net spending by parent category** over a window the household chooses — money already spent, so no window ever runs past today. The scopes panel opens from **Change chart scopes** and offers three quick windows:

- **Since last payday** — the default, from the most recent payday to today (a weekend payday counts as the Friday before);
- **Last full payday cycle** — the payday before that, up to the day before the most recent one;
- **Month to date** — from the 1st to today.

Custom windows use the two date boxes and **Show**; typing dates that match a quick window lights that window's button. The payday windows come from the household's configured payday day-of-month — with none set, the chart shows month to date, explains why, and links to Settings.

The category tree beside the dates works tick-by-tick: untick a parent or a child and it leaves the pie and the total. Two refinements keep the picture honest: **Personal is split per person** — "Personal — Alex", "Personal — Sam", plus a third slice for household-marked personal spending that is never divided — and a category netting to zero or below (refunds can do that) is **not drawn** as a slice, but stays in the table with its real figure and a "not drawn" note. Tapping a slice opens its line items, and the slice is itself a shareable link.

## F · Three months by category

![Chart F's grouped bars, one band per parent category with three month bars each, the current month hatched, and the Exclude Housing toggle](images/chart-months.png)

Grouped bars: one band per parent category, one bar for each of the last three calendar months, oldest first, ordered biggest first. It uses the same read as the Insights comparison table, so the two always match. When Housing alone is around a third of all spending it flattens every other band — **Exclude Housing** removes just that parent from the drawing and its total, and the verdict says so while the toggle is on. A zero month still gets an honest zero bar, while categories the household never used are left out entirely. Axis names are shortened with an apostrophe ("Grocer'", "Person'") and the full name appears on hover and in the table twin; when the category list grows, the drawing scrolls sideways rather than crushing the bars. Each bar opens its month-and-category line items.

## G · Spending pace — how spending builds through two months

![Chart G's two overlapping cumulative lines, the current month solid and the comparison month dashed, with month selectors and the categories scope](images/chart-pace.png)

Two overlapping lines, each a month's recorded net spending added up day by day from the 1st, drawn over each other so the pace of this month reads against a past one — "by day 15 we had already spent more than by day 15 last month". The current month runs only to today and is labelled "(so far)"; a finished month's total is stated separately rather than compared as if the two were the same kind of figure. Refunds net off on the day they land, so a line can dip.

Only months recording **covered from the 1st** can be chosen: the part-recorded month in which the household began keeping records can never be selected, because it would forever look artificially cheap, and before any full month exists the card draws nothing and says exactly when the comparison will become available. A **Categories** selector applies the same scope to both lines — the built-in *All spending* or any household preset — and the table twin, one row per day, is where a day's purchases are opened.

## Drilling down, in one rule

Every reported figure is a doorway. A chart bar, segment or slice opens the exact lines behind it **in place, beneath its own chart**; **Open these purchases** then carries those same date and category filters through to the Purchases list, where the full purchase comes back with all of its lines even when only one line matched. The same principle works elsewhere: a spending figure on Overview links into Purchases with an **Also filtering** chip (described on [[Purchases and All Transactions|Purchases-and-All-Transactions]]), and a supplier's name anywhere links through to its card on [[Suppliers]]. Because every drill is URL state, the view you arrive at can be sent straight to the other person.

## Good to know

- Every chart draws twice internally — a phone-sized and a laptop-sized figure, one hidden by CSS — so the right size appears without a page reload.
- A cap of 500 rows applies to the drill-downs, exactly as on the lists; when older rows are hidden the page says so.
- Charts count recorded, non-voided purchases; voided history adds nothing and refunds net off their own category.
- The figures here and on Insights are produced from one shared read — if they ever appeared to differ, that would be a fault, not a setting.
- None of this is a bank feed: the inputs are the household's own records and configured estimates, and every projected figure is labelled as such.

### Related pages

- [[Start here|Home]] — the four questions and the app's vocabulary
- [[Purchases and All Transactions|Purchases-and-All-Transactions]] — the lists, filters and line-item drill-downs behind every bar
- [[Categories]] — the parent/child tree the presets and slices are built from
- [[Pots and checkpoints]] — what the forecast's "reported figure" is anchored to
