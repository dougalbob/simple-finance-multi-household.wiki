# The payday projection and Horizon

**Everything on this page is arithmetic on the figures you have already recorded — never a bank forecast.** The app asks two different questions about the days ahead. The **payday projection** asks *"will we reach the next payday without dipping below zero, and how low do we go?"* **Horizon** asks the same question over any window you choose, up to 400 days ahead: *"if we only paid what is already expected, where would we land on that date — and how low would we go on the way?"* Both run on one engine, so they can never disagree.

## First, set the household payday

The whole planning cycle follows a payday day-of-month that you configure yourself — a whole number from 1 to 31, set in **Settings**. It is deliberately separate from your income schedules: a salary arriving on the 25th does not move the cycle, and receipt schedules never create one on their own.

![The Household payday settings form: day 27 entered, with the short-month clamp and weekend rules written underneath and a Save payday button](images/projection-payday-setting.png)

The same calendar rules you met on the schedules page apply here. A 31 in a 30-day month clamps to that month's last day, and a payday that lands on a Saturday or Sunday moves back to the Friday before. Leave the box blank and save to clear the setting — with no payday configured, the projection is simply paused and the app says so, rather than inventing a date.

## Two different "money now" figures

Before any future day is counted, the projection needs a starting figure — and there are two, because a credit card is not cash you can pay a direct debit from:

- **Household total now (net).** Every pot added together, with a credit-card balance counted as the negative liability it is. This is the headline net-worth-style figure.
- **Liquid funds now.** Bank accounts and cash pots only. This is the figure every projection on this page starts from. Card debt stays visible in the household total above it, but card money never enters a liquidity projection, and a card-only checkpoint cannot start one.

Both are estimates built from your last checkpoint plus everything recorded since — see [[Pots and checkpoints]] for how that works. With no checkpoint recorded, the app shows no figure at all, not a misleading zero.

## The home card: four facts and a door

The home page keeps the projection deliberately short. Its **Payday projection** card says when the next pay day is and how many days away it is, names the liquid balance it starts from, and states the household low — the lowest point the running balance reaches inside the window.

![The home payday card: next pay day 27th October, three days away, with the household low sentence and a link to the Horizon page](images/projection-home-card.png)

That sentence has a careful phrase in it: *"and no additional unplanned spending"*. The projection counts what is already expected — scheduled payments, scheduled income and the projected shops and fills described below. A surprise purchase is not in there, because the app cannot know about it yet.

## The Overview panel: every ingredient listed

**Overview** keeps the same figures but shows the working, in a panel beside the till. The verdict line at the top gives the tier in plain words, and the rows beneath list every ingredient of the window.

![The Overview payday projection panel: the stay-above-zero verdict, household and liquid totals, projected day-to-day with grocery and fuel split, upcoming commitments and expected receipts](images/projection-overview-panel.png)

The window runs from tomorrow through the configured payday, and four things move the running balance inside it:

- **Upcoming commitments** — direct-debit and standing-order instances that have not converted yet. Once a payment converts on its due date it is already inside the estimate, so it is never counted twice.
- **Expected receipts** — scheduled income landing in the window, counted on its own due date, including a receipt due on payday itself.
- **Projected day-to-day spending** — the weekly food shop and each vehicle's fuel fill, explained in the next section.
- **Expected support from a debt** — money someone has agreed to lend you. It counts as expected money, flagged as borrowed and never received; it is not income. The arrangement itself — the IOU, the ledger, the plan — lives on [[Borrowing]].

Within a single day, money out is applied before money in. So a salary paid on payday does count in the final balance, but it cannot lift the *lowest point* that occurs before it lands. The low point's date is meaningful: it lands on a commitment day, a projected shop day or a fill day, never a generic "today".

### Projected shops and fills: anchored to your real habits

The app does not smooth grocery money across the month. A weekly shop happens on one day, and a fuel fill resets the car's clock for a month — so the projection models them as dated events, using the amounts you configure in Settings and dates derived from your ledger:

- the **weekly shop** repeats every 7 days from the most recent recorded *Weekly Shop* purchase — a top-up shop deliberately does not reset the week;
- each vehicle's **fill** repeats every 30 days from that vehicle's most recent fuel purchase, and filling one car never resets the other's clock;
- if no anchor exists yet, or the next event is already overdue, the next one is projected for **tomorrow** and the cadence resumes from there — the projection would rather understate than overstate;
- shops and fills can fall on any day of the week, and nothing is projected on an actual configured payday, so the regular bills and the payday receipt stay the whole story on that day.

[[Insights]] runs the honesty loop on these same configured figures, comparing them with what you actually spend, so a figure that has drifted from real life gets noticed.

### The two warning tiers

The verdict line has exactly two levels, evaluated against the low point of liquid funds across the household:

1. **Heads-up** — the low would go below £0. The wording says you would dip below zero but, if applicable, stay inside your configured bank warning threshold.
2. **Warning** — the low would pass the warning threshold configured on a bank pot, naming that threshold in pounds and asking you to review before payday.

Thresholds come from bank pots only; a credit card near its limit can never trigger an overdraft warning about a bank account. Colour is never the only signal — every tier is also written out in words.

### The weekly allowance, and "plan a transfer"

Two more places use the same engine. The **till** card shows the low alongside a weekly pace — something like *"About £120 a week spare until 26 Oct, on top of the planned shop and fuel — rounded down."* It is floored to whole pounds, never rounded up, because spending the full allowance would touch zero at the lowest point. The app protects zero, not the overdraft. A negative low replaces the allowance with a shortfall sentence instead.

A household's liquid total can look healthy while one bank pot alone cannot cover the bills due from it — the money is sitting in a different account and transfers are manual. So each bank and cash pot is separately watched on a **bills-only** basis: its estimate minus the commitments due from it before payday. The worst-off pot appears once, in a calm amber **Plan a transfer?** notice that names the pot, the shortfall, the bills and their due date, and asks for the money to be moved at least five days before the earliest debit. Long lists name three bills and count the rest. Groceries and fuel are deliberately excluded from this signal — it exists to plan a transfer for bills, not to guess which pot a sandwich comes from. The same per-pot figure appears, more quietly, on the pot's own card.

## Horizon: the same engine, a window you choose

Open **Horizon** and the window is freed from the payday. It opens on the day before your next configured payday — or five weeks ahead if no payday is set — and you can move the end date to any day up to 400 days away.

![The Horizon look-ahead form: four bank and cash pot checkboxes all ticked, the day-to-day select set to include groceries and fuel, and the look-ahead date with its button](images/horizon-form.png)

The form reads top to bottom: which pots count, whether day-to-day spending is included, then the **Look ahead to** date. Every bank and cash pot is ticked by default and credit-card pots are not listed; unticking every pot counts every pot again, as the helper text says. Changing the date applies the whole form immediately, while the **Look ahead** button applies changes to pots and the day-to-day choice. The date, pots and toggle all ride in the web address, so a look-ahead can be bookmarked or sent to the other person, and the whole form works without JavaScript.

### Three headline answers

![Three Horizon cards: free to spend up to a date, the lowest point with its date, and the scope card listing available now minus commitments plus money in and day-to-day](images/horizon-headline-cards.png)

- **Free to spend up to {date}** — where the money would land on the final day: liquid funds now, plus expected money in, minus commitments and day-to-day events.
- **Lowest point** — the minimum balance anywhere in the window, with its date. A long window can look healthy at both ends and still dip hard in the middle when the bills leave, and this card always says so.
- **Scope** — how many days ahead, how many pots, and the full ingredient list in one line.

### The honest inputs, one tap away

Beneath the headlines, four disclosure blocks show exactly what the engine counted, each with its own count and money total. For windows of 60 days or fewer they open automatically; beyond that they start collapsed so the page does not become a spreadsheet.

![The four Horizon detail blocks: commitments, expected money in with the expected-support line, projected day-to-day events, and the day-by-day table with its out and in totals](images/horizon-detail-blocks.png)

- **Commitments in the window** — every unconverted direct debit and standing order, dated and named with its pot.
- **Expected money in** — real scheduled income shown with a green plus, and expected debt support shown with a wavy **≈** and the tag *expected — never received*. Borrowed money is owed, not earned, and only becomes real when it is actually borrowed and recorded.
- **Projected day-to-day spending** — each dated shop and fill, with a note explaining the anchor dates and that the amounts are your Settings figures.
- **Day by day** — the running balance at the end of every date, headed with the window's total out and total in. Any underlined figure in the table opens an inline panel listing exactly what makes it up, and closes again with one tap.

![The day-by-day table with the 26 October commitments figure expanded to show the BroadbandCo fibre direct debit behind it](images/horizon-day-drill.png)

### Bills only

Switch **Day-to-day** to *Bills only (leave out day-to-day)* and the headline relabels itself **Free to spend on bills up to {date}**, so the bigger figure can never be mistaken for the full answer. The ingredient line drops the day-to-day subtraction, and the lowest point changes with it — in the example below, removing the projected shops and fills raises the low from £2,803.08 to £2,848.08.

![The three Horizon cards in bills-only mode: the relabelled free-to-spend-on-bills headline and the scope line without a day-to-day figure](images/horizon-bills-only.png)

## The limits, stated honestly

- This is a projection of the records already in the app, not a bank forecast and never a bank balance. Nothing here predicts an unexpected bill or an impulse purchase.
- A card purchase made just before a checkpoint may still be pending at the bank, so the estimate can briefly overstate available money by a day or two of card spending. The household chose this trade-off to keep checkpoints effortless; the app shows each pot's last checkpoint time so staleness is always visible.
- Expected support is an expectation of borrowed money. It lands only if it is actually borrowed and recorded, and it is never income.
- The app sends no reminders. If a low point or a transfer deadline needs acting on, the figure waits for you here — nothing will email or notify you.

### Related pages

- [[Schedules and expected income|Schedules-and-income]] — the commitments and receipts that fill these windows, and the Friday weekend rule
- [[Pots and checkpoints]] — estimates, liquid funds and why checkpoints are the anchor for every figure
- [[Insights]] — the honesty loop that tests the grocery and fuel figures against real spending
- [[Start here|Home]] — the four questions and the vocabulary behind the projection
