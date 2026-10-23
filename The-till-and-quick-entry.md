# The till and quick entry

**This page covers the home page's Quick Entry panel — the "till" — where almost everything gets recorded.** It is designed for the moment you walk out of a shop: fast, thumb-friendly entry on a phone, with the same two-card layout on a laptop. The panel's own heading says it best — *record it while it is fresh*.

## The four tabs

The till has four tabs, and each one records a different kind of thing:

| Tab | What it records |
|---|---|
| **Purchase** | Money out — a shop, an online order, anything on a card or in cash |
| **Fuel** | A fuel fill, with optional litres and odometer for miles-per-gallon (its own page in this guide) |
| **Checkpoint** | A pot's real balance, read from the bank or counted in cash (see [[Pots and checkpoints]]) |
| **Move** | Money moving between your own pots, or across the household boundary — never spending |

![The till's Purchase tab: the record-it card on the left and the Category & allocation card on the right, with the pot's last checkpoint and lowest-before-payday figures above the supplier field](images/till-purchase-tab.png)

## Recording a purchase, card by card

The Purchase tab is deliberately split into two cards, so nothing important is hidden below a fold.

**Card 1 — record it.** You choose the **pot** the money came out of (preselected from your Till default), and the card shows two figures before you type anything: that pot's last checkpoint with its age, and the household's projected lowest point before payday — so you can see the effect of what you are about to record. Then the **supplier** (optional — leave it blank for a shop you cannot name), the **amount**, and two collapsed extras, **+ Note** and **+ Paid via**. There is no Save button on this card: **Next: category →** moves you on, because the category the app remembered for this supplier must be seen before anything is saved.

**Card 2 — Category & allocation.** Here you confirm the category, say who or what the purchase was **for**, check **Paid by**, set the **date** (blank means today; back-dating is allowed), and press **Save purchase**. The button stays greyed out until every line is complete and the lines add up to the total exactly.

After a successful save the form hands itself back blank for the next purchase — but the **pot and Paid by stay put**, since the same pot and the same person usually pay for the next thing too. A failed save clears nothing, so a mistake can be corrected and retried.

## How the app "remembers" a supplier

When you pick a supplier from the suggestions, the app looks at that supplier's past purchases and finds the category you have used **most often** with them. That remembered category is shown in two places: as a small label beside the supplier's name in the dropdown (for example, *Weekly Shop* next to a grocer), and then preselected on card 2.

![The supplier typeahead with "Cor" typed: both matching suppliers show their remembered category, Weekly Shop, beside their names](images/till-supplier-memory.png)

So in a real household, a shop typed as **ASDA** will offer **Groceries / Weekly Shop** ready-made next time, because that is what previous ASDA shops were — one tap to accept, no re-typing. Three rules keep this honest:

- The supplier **never forces** a category. It is a visible suggestion with one-tap overrides; the same shop can be fuel, household goods or clothing whenever that is what this particular trip was.
- If the counts ever tie, the most recently used category wins, so the answer never changes arbitrarily between visits.
- A supplier you have never used before has no memory — the app falls back to a sensible starting category rather than guessing.

The same idea applies to the **For** target, using the *type* of category rather than the supplier:

- shared categories such as Groceries, Utilities or Housing default to **Household**;
- personal categories (anything under **Personal/***) default to the **person paying**;
- Fuel and vehicle running costs default to the **payer's own vehicle**.

Every default is shown as a tappable chip, so buying clothes for the other person is a one-tap change rather than an interrogation. One deliberate limit: a target you change by hand applies to *this* purchase only — the till does not remember a manually chosen target for next time, because a one-off would otherwise quietly become a habit.

## Splitting one payment across categories

A single payment does not have to be one category. Press **+ Add split** and the purchase grows a second **allocation line**, each with its own amount, its own category and its own target. A mixed £63.47 shop might be £46.97 of groceries for the household and £16.50 of clothing for one person — one payment at the till, two lines in the app, and every chart and insight then puts each part in the right place.

Two rules keep splits trustworthy:

- **The lines must total the payment exactly.** A badge at the top of the card tracks this live: *Enter amount*, *Remaining £X*, *Over by £X*, and finally a green **Matches exactly**, which is the only state in which Save works. There is no rounding residue and no unallocated bucket — money is stored to the penny.
- **Line 1 follows the total automatically** until you take it over, labelled *Amount (auto remainder)*. If you give later lines fixed amounts, line 1 simply becomes whatever is left. If you would rather fill every line yourself, the **Assign remaining** helper writes the unallocated amount into a chosen line in one tap.

There is no "split 50/50" option and no percentage sharing: couple activities such as a meal out or cinema tickets are recorded as straightforward Household lines, which keeps every line refundable and analysable. A genuinely half-and-half personal case is just two explicit lines.

## The built-in "+" calculator: several items, one category

A split is for different *categories*. A large, varied order from one place — say an Amazon order with a charger, a kitchen gadget and a birthday gift — is often several **items in the same category**, and nobody wants to do that addition on a separate calculator.

That is what the **+** beside a split line's amount is for. Tap it, choose **Add item**, type the first item's amount and press **Add**; the box clears ready for the next one, and each addition is totalled into the line in place. The panel spells out what it does — *Adds to this line — same category, no extra split* — and **Done** closes it. The line ends with one combined amount, the total still has to match exactly, and no arithmetic leaves the app.

![A split purchase showing two lines that match the £63.47 total, with the Add item calculator open on line 2 after a £4.50 item was added to the £12.00 already there, making £16.50](images/till-split-calculator.png)

## Who paid, and what it was for

Three different questions are kept deliberately separate, even though they can look similar:

- **Entered by** — who typed the record. The app fills this itself as an audit detail; you never set it.
- **Paid by** — whose card or cash actually paid at the till. One tap-button per person, defaulting to whoever is signed in.
- **For** — on each allocation line: the Household, a Person, or a Vehicle. This is what lets Insights and Charts separate household spending from individual and vehicle running costs.

Changing Paid by re-aims any line still sitting on that payer's default (their car, themselves); lines you pointed somewhere by hand stay exactly where they are.

## Notes and "Paid via"

- **+ Note** stays collapsed out of the way because most purchases need no note. When one is useful — "school trip", "refund coming" — it is searchable later from All Transactions.
- **+ Paid via / Bank payee** records the name that will appear on a bank statement when it differs from the supplier — a PayPal checkout, a shared meal paid through a friend, a marketplace seller. It helps match the app's records to a statement without polluting your supplier directory.

## A quiet word about duplicates

If either person saves a record with the same pot, supplier (or category) and amount as something saved within the last couple of hours, a **non-blocking** notice appears: someone recorded a matching entry a few minutes ago — is this a duplicate? It never stops a legitimate second purchase (two identical coffees are perfectly legal); it just makes the common accident visible immediately, with a link to review or void the earlier entry.

## The Move tab

Not everything that moves is spending. The Move tab has four sub-tabs:

![The Move tab showing its four kinds of movement, with Between pots open: a from-pot, a to-pot, an amount and an optional note](images/till-move-tab.png)

- **Between pots** — an internal transfer such as salary account to main account, or bank to your own credit card. One pot goes down, another up, the household total does not move, and no chart ever counts it as spending.
- **Borrow & repay** — informal IOUs across the household boundary. Borrowing raises what is owed; repayments reduce it. It is never income and never spending.
- **Swap** — for example, cash handed over in exchange for a bank transfer, where the two legs are recorded as a pair.
- **Other** — anything else crossing the boundary that needs a note, moving the estimates honestly without becoming income or spending.

## Good to know

- **Suppliers are optional and free-text.** Type a new name and it is created when the purchase saves; the typeahead simply offers existing ones first, recent suppliers at the top.
- **The category box searches, not just scrolls.** Type any fragment of a parent or child name, in any word order — "shop groc" finds *Groceries / Weekly Shop*.
- **Back-dating is normal.** A purchase remembered the next morning gets yesterday's date; the date box even says *Today if blank*.
- **Receipts can be attached** to a purchase — including after the event — and they travel inside the household's encrypted backup. See [[Receipts, attachments and backups|Receipts-attachments-and-backups]].
- **Mistakes are corrected, not hidden.** A saved purchase opens in place on All Transactions for an audited edit or a void; a purchase is never silently deleted.

### Related pages

- [[Start here|Home]] — the app's vocabulary and the four questions
- [[Pots and checkpoints]] — where recorded money actually lands
- [[Fuel and vehicles]] — the dedicated fuel tab, litres, odometer and miles-per-gallon
- *Receipts and attachments* — attaching photos and PDFs and how backups keep them
