# Schedules and expected income

**A schedule is a repeating payment or receipt the app looks after for you: a direct debit, a standing order, or money that arrives every month. Each one carries a fixed amount and a due day, and on that due date the schedule converts itself into an ordinary record — a real purchase or a real income entry — without anyone typing.** Until that morning it is only an expectation, which is why a schedule can be approximate and corrected later. The page that holds them is **Recurring payments**, and scheduled income has its own page too, **Money coming in**.

## The Recurring payments page

![The Recurring payments page: an October 2026 calendar on the left and the schedules list on the right, with projection figures and contracts panels beneath](images/schedules-overview.png)

The page is two columns. On the left, a month calendar shows every scheduled item on its due day — a filled dot for money out, a green dot for money coming in, and a hollow ring for something not yet converted. **Prev**, **Today** and **Next** move between months. On the right, the **Schedules** list gives the full detail in words: name, type, pot, amount, and a line such as *Next due: 2026-10-26 · active from 2026-04-27*. A filter box narrows the list as you type, and cancelled schedules can be hidden and shown again.

The page header says something worth reading twice: this calendar is a **read-only planning aid**. Editing a schedule changes the *records the app will make*. It never contacts your bank, and it cannot move a direct debit you agreed with them. The bank instruction and the app's expectation are two separate things, and only the second one is in your hands here.

### Opening a day

![The calendar with Sunday 18 October expanded, showing a converted £12 standing order and its Edit schedule link](images/schedules-calendar-day.png)

Click any day that holds items and the calendar opens a **Scheduled items** region beneath it, listing each one with its type, its state and an **Edit schedule** shortcut. The combined amount is shown as a single figure — income is included in it and is *not* offset against payments, so a day with money in and money out shows both honestly rather than netting them off. The calendar and the lists are drawn from the same calculation, so they can never disagree with each other.

## The three kinds of schedule

When you add a schedule, the **Type** field offers exactly three:

- **Direct debit** — money a company is authorised to pull from your account. A direct debit needs a supplier, and the form will ask for one.
- **Standing order** — a fixed payment your bank sends on your instruction. No supplier is required.
- **Expected receipt (income)** — money that repeats, such as a salary. It lands in a pot rather than leaving one.

![The Add a schedule form: name, amount, type, frequency, due day, excluded-months disclosure, pot, category, supplier, who it is for and the active-from date](images/schedules-add-form.png)

Each schedule is **monthly** or **annual**. A monthly one repeats on the same day of every month; an annual one also asks **which month** it falls in. The amount is a fixed figure you maintain yourself — the app never guesses it and never changes it for you.

### Months with no payment

A monthly schedule can skip chosen months. Open **Select any months with no payment** and tick the months where nothing should be taken — useful for something paid ten months out of twelve, or a standing order paused over the summer.

![The excluded-months picker with December ticked, and the helper text explaining the rule repeats every year and changes apply from the next instance](images/schedules-excluded-months.png)

The rule repeats every year, and the form asks you to leave at least one month with a payment. Switching a schedule to **annual** clears the ticked months, because an annual schedule names its single month instead. As the helper text says, changes here apply from the next instance — anything already recorded stays exactly as it was.

## What happens on the due date

At local midnight on a due date, the due instance stops being an expectation and becomes a record. The app is not running a timer through the night: the conversion happens the next time anyone opens the app on or after that day, and it is safe to run twice. The result is an ordinary direct-debit, standing-order or income record, dated that day, carrying a quiet **from schedule** badge. In All Transactions the badge also offers **Open the schedule**, and the same badge appears against scheduled income in its history list.

Two consequences follow from this:

- **One instance, one state.** An upcoming instance is counted in the projected low point before payday (explained on [[The payday projection and Horizon|The-payday-projection-and-Horizon]]), but it is not in any pot's balance yet. Once converted, it is a normal record that raises or lowers the pot estimate like anything else — see [[Pots and checkpoints]] for how estimates work.
- **The converted record is yours.** It can be edited, corrected or voided exactly like a purchase you typed by hand. If a payment is late, misses a month or comes out for a different amount, you fix the *record* — void it or edit it — rather than waiting on the schedule.

## You do not have to get the amount right first time

This is the idea that makes schedules relaxing. When you set one up, put in a sensible figure. If the real payment differs — a seasonal energy bill, a price rise mid-month — open the converted record after the due date and correct the amount in a few taps. The schedule itself keeps its configured figure until *you* change it, so one odd month does not silently rewrite anything.

When you do edit the schedule, the change applies **from the next instance onward**. A converted record is never rewritten, re-amounted or re-dated by an edit. History is history, on every page of the app.

## Editing a schedule, and the one edit that reaches backwards

![The Edit schedule panel for the BroadbandCo direct debit, with the active-from explanation, the backfill warning, the planning-boundary date and the Cancel schedule button](images/schedules-edit.png)

Open **Edit schedule** on any row and every field can be changed: name, amount, day, pot, category, supplier, who the spending is for. Ordinary edits — a new amount, a different day — affect upcoming instances only and never invent past records.

The **Active from** date is the single exception. It is the day the arrangement actually started, and moving it does something no other field can:

- Moving it **earlier** backfills every due date between that date and today, materialising the payments the app had never been told about. They convert into ordinary *from schedule* records, so a direct debit that left your bank before you started recording does not have to be typed in as a purchase. The app tells you in plain words what it did — for example, *one payment the app had not been told about is now expected*.
- Moving it **later** drops upcoming instances before that date. Anything already converted stays.
- A date that already has a record is skipped, never duplicated. If you previously typed one of these payments in by hand, the form asks you to **void that purchase first**, so the same payment cannot appear twice.

Backfill cannot stretch back forever. Instances are kept inside a window of roughly three years; ask for a start date beyond it and the app refuses and names the earliest date it can accept, rather than failing with a technical error.

### "App expects payments through"

Under the active-from date sits an optional end date for the app's *expectation* — blank means indefinitely. It is a planning boundary only, so the projection stops counting the payment after that day. It is not a cancellation mechanism and it knows nothing about your deal with the supplier: renewal, review and fee-free switch dates live in the [[Contracts and renewals|Contracts-and-renewals]] register.

### Cancelling

A schedule that has genuinely ended is cancelled with an effective date. The button asks twice — **Cancel schedule**, then **Yes, cancel it** — and you choose the local date to cancel from. Instances from that date simply stop existing; everything before it remains in your history. The row then reads **Cancelled from … — history kept**, and it can be restored if the cancellation was a mistake. Nothing a schedule ever recorded is deleted.

## Weekends: one rule for payments, another for income

The app deliberately handles weekends differently depending on which way the money moves:

- **Direct debits and standing orders keep their configured date, even at a weekend.** If a standing order is due on Sunday the 18th, Sunday the 18th is where it stays in the calendar, as the screenshot above shows. Banks may move the actual money to a working day; the app does not presume to know your bank's convention, and it only ever changes its own expectation.
- **Expected receipts move to the previous Friday.** Pay lands before the weekend, so a salary whose configured day is a Saturday or Sunday is expected on the Friday before. The shift can pull a receipt into the previous calendar month, and occasionally mean two receipts in one month. The income summary warns you in writing when this has happened: *The configured day falls on a weekend, so this is expected on the Friday before.*

Bank holidays are deliberately not handled at all — only weekends move, and only for receipts.

## Money coming in

![The Income page: three summary cards, the scheduled salary row, the one-off income form and the income history list](images/income-page.png)

The **Money coming in** page covers both kinds of income, and it opens with a sentence worth keeping: income is not spending. It never appears in an insight, never carries a category, and borrowed money is never income — a loan is money you owe, not money you earned, and [[Borrowing]] is where those IOUs live.

### Scheduled income

A receipt schedule behaves exactly like a payment schedule: it converts into an income record on its due date (Friday-shifted at a weekend), edits apply from the next instance, and a salary already paid is never rewritten. Each row names the amount, the day, the pot it lands in, the next expected date and how many receipts have been recorded.

Three summary cards sit at the top:

- **Next scheduled receipt** — amount, schedule, date and pot, with the Friday warning when the weekend rule applies.
- **Received this month** — income recorded since the 1st, across all pots. The card is explicit that this is a figure *you recorded*, not a bank feed.
- **Where income shows up** — every income record raises its pot's estimate and appears in [[Purchases and All Transactions|Purchases-and-All-Transactions]] with the activity code **BAC**. Scheduled income also feeds [[The payday projection and Horizon|The-payday-projection-and-Horizon]].

### One-off income

Something sold, a refund, a gift, a one-off job: the **Record one-off income** form takes an amount, the pot it reached, the date, an optional description of what it was and who it was from, and an optional note. Cash goes into the cash pot; a transfer goes into the bank account it reached. There is no category field and no target — the app does not analyse income, it only accounts for it.

### The history list

**Income received** mixes scheduled and one-off records together, newest first. A payslip — a PDF or a photo, up to 10 MB — can be attached to any record, now or later. Voided income is not removed: it stays in the list struck through with its reason, so the audit trail is complete. Nothing here is ever deleted.

## Good to know

- The **Projection figures** panel at the bottom of Recurring payments holds the weekly grocery and monthly fuel figures that drive the cash-flow projection. [[Insights]] checks those figures against what you actually spend, in the panel nicknamed the honesty loop.
- A yearly schedule payment aimed at a vehicle is spread ÷ 12 across its twelve months **inside Insights only**; everywhere else, including this calendar, it stays on its real due date.
- A schedule can be linked to a supplier and to an agreement — the BroadbandCo row above links both — which is how [[Contracts and renewals|Contracts-and-renewals]] connects the paperwork to the payments.
- Cancelled schedules are hidden by default once you choose to hide them; the list tells you how many are hidden and brings them back with one click.
- The app sends no reminders or notifications. Upcoming payments wait for you on this page and in the [[bell|Tasks-and-the-bell]]; nothing will email you about a due date.

### Related pages

- [[Start here|Home]] — the four questions and the vocabulary, including what a schedule is
- [[Pots and checkpoints]] — estimates, and why an upcoming payment is not in your balance yet
- [[Purchases and All Transactions|Purchases-and-All-Transactions]] — where converted records and **BAC** income lines live, and how to correct them
- [[Insights]] — the honesty loop that tests the projection figures against real spending
- [[Suppliers]] — the supplier card a direct debit schedule links to
- [[Contracts and renewals|Contracts-and-renewals]] — the agreement a schedule can be linked to, with its review and switch dates
- [[The payday projection and Horizon|The-payday-projection-and-Horizon]] — where upcoming instances and scheduled receipts feed the low-point forecast
