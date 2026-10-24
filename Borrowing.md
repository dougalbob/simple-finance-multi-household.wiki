# Borrowing

**Borrowed money is spendable money that you also owe, and this page keeps both facts in one glance. It holds the household's informal IOUs — who the money is between, which way round, and what is still owed — together with a bank-statement-style ledger of every borrow, repayment and loan. A support plan from family projects into the forecasts flagged *expected — never received*. Nothing here is ever income, and a repayment is never spending.**

## One card per person

![The Borrowing page: five person cards — Dave and Maggie awaiting a first payment with a bounded plan and a Delete option, Mum we owe £1,000.00 with an open-ended plan, Our son owed to us £50.00, Sam's brother Nothing owing with the repayment greyed out, and The neighbour awaiting with every movement voided — above the ledger's filter chips and its first rows](images/borrowing-page-top.png)

Every arrangement gets a card, and the card leads with honest words rather than a sign to decode: *we owe £1,000.00*, *owed to us £50.00*, *Nothing owing*, *Awaiting first payment*, or *overpaid £…* when more came back than went out. The balance is never stored — it is added up from the movements in the ledger below, so it cannot drift away from what actually happened.

Two details on the cards are worth knowing:

- **Nothing owed is not the same as nothing started.** An arrangement with no effective movements yet says *Awaiting first payment* (or *Awaiting first loan* when you are the lender), and the card says whether that means *no movements yet* or *no effective movements — all voided*. Only a completely empty setup can be deleted; once any movement exists, even a voided one, the arrangement stays as history.
- **An arrangement that owes nothing offers no repayment.** Sam's brother's card greys the repayment action out rather than inviting a payment the app would refuse.

![Mum's card: we owe £1,000.00 and one movement, the expectation sentence for £1,000.00 on day 12 of each month until you stop it, the note "helping with the bills until spring", and the Record borrowing and Record a repayment actions above Edit](images/borrowing-card-mum.png)

The blue sentence is the support plan, and it says exactly what it is: *Expecting £1,000.00 on day 12 of each month (a weekend day lands on the Friday before), until you stop it. Expected, never received: it shows in the projections and in All Transactions, and the pot moves only when you record the borrowing.*

![Dave and Maggie's card: Awaiting first payment, no movements yet, a plan of £500.00 on day 13 of each month until 2027-02-11 inclusive, and a Delete option because nothing has been recorded yet](images/borrowing-card-dave.png)

A plan can carry an **until date**, inclusive — the last month it will expect — or run open-ended. A day that falls on a weekend is expected on the Friday before, the same rule salary follows. Editing a plan only changes what is still expected; months already recorded stay exactly as they were.

![The neighbour's card: Awaiting first payment with "no effective movements — all voided" — the voided borrow stays in the ledger as history and leaves the balance where it started](images/borrowing-card-neighbour.png)

Voiding is for a row that should never have existed. The row stays, struck through with its reason, and the balance behaves as if it had not been recorded — while the history stays visible.

## Recording money across the boundary

Each card carries its own recording actions: **Record borrowing** and **Record a repayment** for someone you owe, mirrored as **Record a loan out** and **Record what they repaid** for someone who owes you. Clicking one opens a small inline panel inside the card — pot, amount, date, note — and it closes itself a moment after a successful save. Following an expected row's *Record this month's £…* link opens the same panel with the amount already filled in.

The panel checks what it can before saving: a repayment larger than what is owed is refused with the two figures; a cash pot without enough in it is refused with the shortfall; a bank pot that would go below zero warns you in writing but lets you continue, because only you know what is really there.

"Was it handed over in cash or did it arrive by bank transfer?" is answered by the pot and the note, not by an extra field: a borrow into your cash pot reads *Came in as cash to Alex's cash.*, and banking it afterwards is an ordinary pot-to-pot transfer on its own date. The row's detail panel links straight to that pot's history around the day, so both dates stay one click apart.

## The ledger

![The ledger with Mum's £1,000.00 row open beneath itself: the panel says Borrowed from Mum, +£1,000.00 · 2026-10-19, came in as cash to Alex's cash, no note, who recorded it and when, a Show-Alex's-cash link, then the correction form and the void form side by side; above sit the two greyed expected rows and the neighbour's voided row struck through](images/borrowing-ledger-open.png)

One history for everyone, newest first, with the columns a statement would use: **Date · From/To · Money in · Money out · Balance**. The balance is that person's arrangement after each row — **− we owe · + owed to us** — so you can read the story downwards: £75 lent, £25 back, £50 still owed. *Oldest first* is one click away, and changing the order (or the person filter) keeps your place on the page instead of throwing you back to the top.

Three kinds of row appear:

- **Movements** — real borrows, repayments, loans and paybacks. Click the amount and a panel opens beneath that row: which pot the money landed in or left, in plain words; the note; who recorded it and when; a link to that pot's history around the date; and side by side, the correction (pot, amount, date, note) and the void. What happened and when it was entered stay separate — the record time is never editable.
- **Expected rows** — greyed, badged *expected — not recorded yet*, with a *Record this month's £…* shortcut. A plan on a cadence shows only its **next** payment here; the rest of the plan is on the person's card.
- **Voided rows** — struck through with their reason, carrying no balance, keeping their place in the story.

What cannot be corrected is the meaning: kind, direction and the debt link are immutable, because a repayment must never silently become a borrow. To fix those, void the row and record it again.

![The ledger filtered to Our son: the person's chip highlighted, the column captions turned personal — Amt in (repaid to us) and Amt out (lent) — and the two rows' own running balances, £75.00 (owed) then £50.00 (owed)](images/borrowing-ledger-son.png)

The chips above the ledger are the From/To filter, and each one carries that person's position in words (*Mum · we owe £1,000.00*, *Sam's brother · Nothing owing*). Filtering to one person also turns the column captions personal, and the choice lives in the page's address, so a filtered view can be bookmarked or sent to the other half of the household.

## Expected support: a plan, not a promise

An expectation moves no pot, adds nothing to the Income page, produces no bank-style row and appears in no insight. It feeds the projections and Horizon only, flagged so nobody mistakes it for money in hand: a wavy **≈** and the tag *expected — never received*.

![Horizon's Expected money in list, looked ahead to 20 November: the salary as +£2,450.00 on 27 October, then support from Mum ≈£1,000.00 into Alex's cash on 12 November and support from Dave and Maggie ≈£500.00 into Main account on 13 November, both tagged expected — never received](images/borrowing-horizon.png)

The rules that keep it honest:

- **Recording the borrow is what silences the month.** Money in recorded from up to two days before an expected date simply *is* that month's payment, so the same £1,000 is never counted twice — and if the parents are late, the projection is late with them rather than moving a pot on a promise.
- **No month is ever flagged late.** The expectation is a plan; stopping it is an edit, or the until date passing.
- **A settled arrangement expects nothing** — movements recorded and the balance at zero. An arrangement with no movements yet is not settled: it is exactly the arrangement the plan was made for, so it projects from the day you set it.
- On All Transactions the same expectation appears as an **EXP<** row, *expected — not recorded yet*, outside the totals, giving way to the real loan row the moment that month's money is recorded.

And the headline numbers keep the owing in view: the home page prints the owed figure beside what is available, in words that leave no room for doubt.

![The home page's money line: Owe others £1,000.00 (borrowed, not income) · Owed to us £50.00, with a Details link](images/borrowing-owe-others.png)

## Setting someone new up

![The open setup card below the ledger: Their name, Which way round? (We owe them / They owe us), Is this a recurring arrangement? with its three answers, an optional note, Expected each month and On day, Until (optional, inclusive) or continuing for this many payments with a Fill the end date helper, and Start tracking](images/borrowing-setup.png)

**Setup new Borrowing or lending** sits collapsed below the ledger and only ever sets up someone new — there is no dropdown of existing people to misfire. Three outcomes in one flow: a recurring arrangement (amount, day, optional until date or a payment count with *Fill the end date*), a one-off payment recorded as part of setup, or *Not yet — just track the person*. The card confirms in words ("expecting £500.00 on day 13…") and folds itself away again, so the page returns to being a ledger.

## Good to know

- **Formal borrowing is not this page.** A loan agreement lives under [[Contracts and renewals|Contracts-and-renewals]], and a credit card is a credit-card pot repaid by transfer. The page says so at its foot, in one place, so "which kind of borrowing is this?" has one answer.
- **Swaps and other money stay put.** Cash-for-a-bank-transfer swaps and miscellaneous boundary money remain on [[Pots and checkpoints]] (the app's Accounts, Pots & Checkpoints); only loans live here. Old links to a loan from that page are forwarded on.
- **Borrowing moves two numbers together.** A borrow raises the pot estimate and the owed balance at once; a repayment lowers both and is never spending. Insights see neither, by construction.
- **The ledger cannot drift.** Balances are derived from movements on every read, so a card, a chip and a row can never disagree.
- **History keeps.** A debt with any movement — including voided ones — cannot be deleted; voided rows stay struck through with their reason.
- **The weekend rule is shared with income.** An expected day that lands on Saturday or Sunday is expected on the Friday before, and the row says so when it happens.

### Related pages

- [[Pots and checkpoints]] — estimates, checkpoints, and the credit-card pots formal borrowing uses
- [[The payday projection and Horizon|The-payday-projection-and-Horizon]] — where expected support lands in the forecast, and what the low point means
- [[Schedules and expected income|Schedules-and-income]] — real scheduled income, the other half of "money coming in"
- [[Purchases and All Transactions|Purchases-and-All-Transactions]] — the EXP< and loan rows behind this ledger
- [[Start here|Home]] — the four questions and the vocabulary behind the app
