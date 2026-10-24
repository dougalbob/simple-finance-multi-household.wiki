# How do I…?

**Six everyday questions, each answered with buttons that already exist — no new feature and no jargon. A recipe is a path: where to click, what the app says back, and the honest limit of what it can do. Each one ends with a link to the page that explains the whole mechanism. These were written in October 2026; if a screen has moved since, the app and its topic page outrank this one.**

## How do I correct a direct debit that came out for the wrong amount?

Two different things can be wrong, and they are corrected in two different places: the payment that already happened, and the arrangement that makes it happen each month.

Start with the payment. On All Transactions, find the row — a payment a schedule made carries its **DD** code, a quiet *From schedule "…"* note and an **Open the schedule** link. Click the supplier's name and the row opens in place, without leaving the page. Under **Correct it** you can change the amount, the date, who the spending is for, the category, the note and the paid-via line, then **Save purchase**. The panel says the important sentence itself: *a payment the schedule made itself — correcting it here never rewrites the schedule*. If the payment should not exist at all — a duplicate, or spending that never happened — **Void it** with a reason instead; the row stays, struck through, and nothing is deleted.

![A converted BroadbandCo direct-debit row on All Transactions opened in place: the row keeps its DD code, its Open the schedule link and its From-schedule note, while the panel beneath offers Correct it (date, spent for, amount, category, note, paid via, save, attach receipt) beside Void it with its reason, and states that correcting here never rewrites the schedule](images/recipes-dd-in-place.png)

Then the arrangement, if every month is now wrong. Open **Edit schedule** and change the amount there; the new figure applies from the next instance onward, and a record that has already converted is never re-amounted, re-dated or rewritten. If the amount genuinely differs each month — an energy bill, say — leave the schedule at a sensible figure and correct the record each month. That rhythm is the design, not a workaround.

The limit, plainly: a correction changes one record and keeps its before-and-after in the history. It never reaches back into other months, and it never reaches forward into the schedule.

## How do I start using the app in the middle of a month?

There is no bank import, so mid-month is the normal way to start. Two moves cover it.

First, tell the app what each pot really holds. On the till's **Checkpoint** tab, enter one figure per pot — the balance the bank or your count shows — with today's date and, if you like, a note such as "started here". From that moment the pot's estimate is your figure plus everything recorded since.

Second, add each repeating payment once, with **Active from** set to the day the arrangement actually began. Moving that date earlier backfills every due date between then and today as ordinary *from schedule* records, so payments that left your bank before you arrived do not have to be typed in by hand; the app tells you in words what it did. Backfill reaches back roughly three years — ask for more and it refuses, naming the earliest date it will accept. A date that already has a record is skipped, never duplicated; if you typed one of these payments in by hand first, the form asks you to void your copy before it adds its own.

![The Add a schedule form with its name, amount, type, frequency, due day, the excluded-months disclosure, pot, category, supplier, who it is for, and the active-from date that decides where history begins](images/schedules-add-form.png)

Anything older than the backfill window simply stays unrecorded, and that is fine. Estimates, charts and insights begin where your records begin, and each of them says so.

## How do I pause a payment for the summer?

The built-in tool is **excluded months** on a monthly schedule. Open *Select any months with no payment* and tick the months in which nothing should be taken — the form's own example is a standing order paused over the summer. The rule repeats every year, the form asks you to leave at least one month paying, and changes apply from the next instance: months already recorded stay exactly as they were.

![The excluded-months picker with December ticked and the helper text explaining that the rule repeats every year and that changes apply from the next instance](images/schedules-excluded-months.png)

A pause for this year only is the same tool twice: tick the months now, and untick them when the season returns, each change taking effect from the next instance. If the arrangement has genuinely ended rather than paused, that is **Cancel schedule** with an effective date — history kept, and restorable if the cancellation turns out to be a mistake.

What there is not: a pause button that suspends a schedule for a named span and resumes by itself. Excluded months and cancellation are the two tools, and both are visible on the schedule's row.

## How do I record a cash gift?

Money that arrived once and is yours to keep is **one-off income**. The Income page's *Record one-off income* form names a gift among its examples, beside something sold, a refund and a one-off job. Enter the amount, the pot it landed in — the cash pot if it was notes in your hand, the bank account it reached if it was a transfer — and the date; *What was it / who from?* and a note are optional. "Cash or bank?" is not a separate question on this form: it is simply which pot you choose.

![The Income page with its three summary cards, the scheduled salary row, the Record one-off income form and the income history list beneath](images/income-page.png)

The record lifts that pot's estimate from its date, and counts as money in inside the payday projection and Horizon. It is never spending, it never carries a category, and it never appears in an insight.

Two things a gift is not. Money you will have to give back is borrowing, and belongs on [[Borrowing]] as an arrangement with its own ledger. And your own cash moving from one pot to another is a transfer on the till's Move tab — never income, never spending.

## How do I check a pot against the bank?

On the till's **Checkpoint** tab: pick the pot, type the balance the bank or your count actually shows, optionally backdate it with the effective date, and add a note if two people are both entering figures ("counted the cash on the 24th"). Save, and the pot's estimate resets to that reported figure plus everything recorded since it. Do this as often or as rarely as you like; between checkpoints the app keeps the score itself.

![The till's Checkpoint tab: the pot picker, the balance-now field, and the optional effective date and note](images/till-checkpoint-tab.png)

Be clear about what a checkpoint is not. It does not explain a difference — it resets the score to reality. If the gap surprises you, the explanation lives in All Transactions and Charts: a forgotten purchase, an unrecorded split, a transfer typed against the wrong pot. Correcting those records is what makes next month's estimate right; the checkpoint is what makes today's figure honest. And the pot's badge keeps its "approximately" wording afterwards, because every balance on screen is still an estimate until the next checkpoint says otherwise.

## The payday card says the low point is tight. What now?

First read exactly what it claims. The home card names the lowest point the running balance reaches before payday, counting only what is already expected — scheduled payments, scheduled income, and the projected weekly shop and fuel fills — and it says *and no additional unplanned spending*, because a surprise is not in there yet. The wording comes in two tiers, always written out: a heads-up when the low dips below £0 but stays inside your bank warning threshold, and a warning when it passes a threshold the sentence names in pounds.

![The home payday card: next pay day 27th October, three days away, the household low sentence, and the link through to Horizon](images/projection-home-card.png)

Then look at the day itself. Horizon's day-by-day table opens the low date and shows which commitments land on it — often one direct debit doing the damage rather than a month of spending.

![Horizon's day-by-day table with the 26 October commitments figure expanded to show the BroadbandCo fibre direct debit behind it](images/horizon-day-drill.png)

Then check the pots, not just the household. A calm amber **Plan a transfer?** notice appears when one bank or cash pot cannot cover the bills due from it before payday; it names the pot, the shortfall and the bills, and asks for the move at least five days before the earliest debit. A transfer between your own pots never changes the household figure — it changes which pot the money sits in, which is precisely what that notice is for. The move itself happens on the till's Move tab.

Finally, record anything the projection cannot know: a one-off income that has arrived, or support someone has promised, which counts as expected money on [[Borrowing]], flagged *expected — never received* rather than as income.

Two things the card will never do: count a pending debit your bank has not sent, and move or delay a payment on your behalf. It shows the arithmetic. The decision stays yours.

## If a recipe does not fit

Every mechanism above has a page of its own, listed below, and each of those pages says what the feature deliberately does not do. The house rules behind all six recipes are the same three: the records are yours to correct; history is never rewritten, only added to or voided with a reason; and nothing is ever deleted. When a screen and this guide disagree, the screen wins — it is the newer of the two.

### Related pages

- [[Purchases and All Transactions|Purchases-and-All-Transactions]] — in-place correction and void, filters and search
- [[Schedules and expected income|Schedules-and-income]] — active-from backfill, excluded months, cancellation
- [[Pots and checkpoints]] — estimates, checkpoints and the "approximately" badge
- [[The till and quick entry]] — the Checkpoint and Move tabs
- [[The payday projection and Horizon|The-payday-projection-and-Horizon]] — the low point, the two tiers and the day-by-day drill
- [[Borrowing]] — money that must be given back, and expected support
- [[Start here|Home]] — the four questions and the vocabulary behind the app
