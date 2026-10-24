# Purchases and All Transactions

**Two lists answer two different questions.** *Purchases* answers **"what did we spend money on?"** — every purchase across every pot, laid out receipt-style with its category lines, and where you correct, refund or void a record. *All Transactions* answers **"what happened to this one pot?"** — every kind of movement in and out of one account, in date order, with the running balance. This page covers both, and the filters they share.

## Purchases: every recorded purchase

Open **Purchases** and the newest entries come first, each one a row in a wide table:

![The Purchases page: the filter card above a table whose rows show when, the supplier link, receipt-style category lines with targets, the pot, who paid, the total and the status badge](images/purchases-overview.png)

The columns are deliberately plain:

- **When** — the date and time the purchase happened (records can be backdated, but never dated in the future).
- **Supplier** — a link through to that supplier's card on [[Suppliers]], with the note underneath when there is one. A purchase with no supplier reads *Unknown supplier*, and a bank payee captured at entry is shown beside the name.
- **Lines** — the allocation lines, receipt-style: each one reads `Parent / Child (target) amount`, for example *Groceries / Weekly Shop (household) £41.98* followed by *Vehicle Running / Fuel (Vehicle A) £21.49*. This is where a split payment is visible at a glance.
- **Pot** and **Paid by** — which account the money left from, and whose card or cash it was.
- **Total** — the whole payment, once.
- **Status** — a badge: **Active** for an ordinary entry, **From schedule** for one a direct debit or standing order converted itself, **Refund** for money that came back, or **Voided** for a record that should not exist. A partly or fully refunded purchase carries a second badge saying how much has come back.
- **Actions** — *Edit* opens the same correction, refund and void controls used at the till, plus an *Attach receipt* button, an *Add a task* control (for example "chase the refund") and a *History* entry listing every change with who made it.

Nothing is ever deleted from this list. A voided row stays, struck through and faint; a refund is its own negative record, linked both ways to the original so nobody processes the same refund twice.

### Filtering the list

A filter card sits above the table. On a phone it collapses behind **Show filters** and opens automatically when a filter is already applied; on larger screens it is always open.

- **Range** offers *Last 30 days, This month, Last Month, This Year* and *All*. Purchases starts on **All** — no date filter at all — and the two date boxes underneath stay editable for a custom window, after which the drop-down honestly reads *Custom dates*.
- **Target type** and **Target** narrow the list to spending for the household, one person or one vehicle — useful for "everything that was for Sam" or "every cost aimed at Vehicle A".
- Four tick boxes — **Purchases, From schedule, Refunds, Voided** — are all on by default, so the full history including mistakes is shown. Untick a kind to hide it.
- **Apply filters** puts the date, target and tick-box choices into effect; **Clear** returns to the whole history.

### One search over three columns

The search box is the exception to Apply: it filters **as you type**, matching the supplier column (including any bank payee), every category line on the record and the notes, with every word counted in any order.

![The search box filled with Greenfield: the heading now reads 34 entries matching "Greenfield" with a recomputed total, and every row shown is a Greenfield Market purchase](images/purchases-search.png)

The count and the total in the heading always describe the rows actually shown. The total is **net of refunds** — refunds subtract, voided rows add nothing, and a split purchase counts once rather than once per line. The search is applied to the full history before the list's 500-newest-rows cap, so a supplier you have not visited in years is still found. A no-match result offers a one-click **Clear the search**.

### "Also filtering" chips

Filters can arrive from a link rather than the form — a figure on Overview or a chart bar, a pot on All Transactions, a refund's own link. Because the form no longer has a control for every one of those, each link-borne filter appears as an **Also filtering** chip above the results:

![An Also filtering chip reading "Category: Groceries / all children ×" beneath the filter card, which is set to This month, with six matching entries below](images/purchases-also-filtering.png)

The chip names exactly what is being applied — a pot, a category (a parent means all its children), a supplier or a person — and clicking its × removes only that filter, leaving the date window and everything else in place.

## All Transactions: activity in one pot

Where Purchases looks across all pots at one kind of record, All Transactions stays inside **one pot** and shows every kind of movement. Choose the pot with the **Target** drop-down (the household's saved default pot is used until you choose otherwise), then a **Range** — here the default is the **last 30 days**, with the same presets and editable start and end dates.

![All Transactions for Main account: the filter bar, a checkpoint divider reporting £1,612.35, then PUR and SO rows with type codes, signed red amounts, notes and a balance column](images/transactions-overview.png)

Every row carries a **type code** so the different money movements are told apart at a glance:

| Code | Meaning |
|---|---|
| **PUR** | A purchase entered by hand |
| **DD** / **SO** | A purchase converted from a direct debit or standing order schedule, with an *Open the schedule* link |
| **TX>** / **TX<** | A transfer out of, or into, this pot — the other pot is named in the row |
| **BAC** | Other money in or out that is none of the above |
| **EXP<** | *Expected support* from a borrowing — an expectation, shown but deliberately **not counted** in the totals; it gives way when the real borrow is recorded ([[Borrowing]]) |

Checkpoints appear as full-width **divider rows**, not movements: *Checkpoint · reported £1,612.35*, with the note if one was given. Amounts are signed and coloured — green money in, red money out — and colour is never the only signal because the + or − sign is always printed too. The footer tallies the window: **Movements shown** as money in, money out and a net figure, with expected support listed separately underneath.

### The running balance

The far-right **Balance** column is the pot's running balance *after* each movement, anchored on checkpoints rather than reconstructed from the dawn of time:

- a movement after a checkpoint takes that checkpoint's reported figure and adds the movements since;
- where there is no checkpoint to anchor from, the cell honestly shows **—** rather than a guess;
- a checkpoint row shows its own reported figure, and the words *not a movement* make clear it changes nothing by itself.

That anchoring is how a corrected bank statement never forces history to be rewritten: everything before the next checkpoint stays as it was.

### Correcting without leaving the list

Most rows link through to the page that owns them. Two kinds open **in place**, in a panel directly beneath the row: a purchase (hand-entered or schedule-converted) and a transfer between the household's own pots.

![The in-place panel for a Corner Foods purchase: "Correct it" on the left with the two split lines, note and paid-via fields, and "Void it" on the right with its reason box](images/transactions-in-place.png)

The purchase panel splits the two ways a record can be put right:

- **Correct it** — the wrong amount, category, date, target or note, fixed in place with the before-and-after kept in the history. On a schedule-converted payment, only *this* record changes; the schedule itself keeps making future payments untouched.
- **Void it** — only for something that should not exist at all, such as a duplicate. Give a reason (at least four characters) and confirm; the record is kept but no longer counts anywhere.

A **refund is not edited here** — its form belongs beside the original purchase, so a refund row keeps its link back to Purchases. If a correction or void moves a record out of the current date window, the panel stays pinned at its old position with a short explanation until you close it, so the thing you just did does not vanish from under you.

![The same Corner Foods row after voiding: struck through with "voided — not counted" beneath the code, its balance cell emptied, and a panel confirming the reason with a link to see it on Purchases](images/transactions-voided.png)

### Searching one pot

The second box, **Search supplier or notes**, works exactly like the Purchases search but over this table's *Supplier / transfer / loan* column and notes — every word, in any order, as you type. The row count, the footer totals and the "older ones hidden" note all respond to it, because the server does the filtering rather than the browser hiding rows. If a window holds more than 500 movements, the heading says how many older ones are hidden and suggests narrowing the range or the search.

## Which list do I want?

| If you want to… | Open |
|---|---|
| Find a purchase, whatever pot it came from | Purchases |
| See the category lines and targets of a payment | Purchases |
| Refund, correct or void a purchase | Purchases (or All Transactions, in place) |
| See everything that touched one account, including transfers and income | All Transactions |
| Reconstruct a pot's running balance against a checkpoint | All Transactions |
| Review what a direct debit schedule has been paying | All Transactions (the DD/SO rows link to the schedule) |

## Good to know

- Every filter lives in the page's web address — dates, pot, search words and all — so a filtered view can be bookmarked or shared, and the back button behaves itself (the search box deliberately uses replace-style navigation, so one history entry is not spent per keystroke).
- A reversed date window (start after end) does not error: All Transactions falls back to the last 30 days and says so with a warning.
- The light-touch **duplicate warning** lives at entry time on the till, not in these lists — if two matching entries do get saved, resolve them by voiding one, and both rows keep their history.
- Both lists cap at the 500 newest matching rows; they never silently page through older data, and they tell you when something has been cut off.
- Removing a receipt file is an audited action on the purchase row; the purchase itself can never be deleted, and an older backup is the only way to get a removed file back.

### Related pages

- [[Start here|Home]] — the four questions and the app's vocabulary
- [[Pots and checkpoints]] — what a pot is and why checkpoints anchor the balances
- [[The till and quick entry]] — where purchases, splits and the duplicate warning begin
- [[Categories]] and [[Suppliers]] — the two names every line and row are built from
- [[Receipts, attachments and backups|Receipts-attachments-and-backups]] — the files attached to these rows
