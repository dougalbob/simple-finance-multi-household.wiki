# Pots and checkpoints

**This page explains the two ideas everything else is built on:** a *pot* is any place your household's money sits, and a *checkpoint* is you telling the app what that pot really holds. Get these two habits right and every other figure in the app looks after itself.

## What a pot is

A pot is any container of money the household tracks separately: a bank account, a credit card, or cash counted by hand. The app calls them "pots" rather than "accounts" because they do not all behave like bank accounts.

Every pot is independent. Each has its own checkpoints, its own estimated balance and its own history. When you record a purchase you say which pot it came out of, so the right pot's estimate moves and the others are untouched.

The fictional example household used in this guide has four pots:

| Pot | Type | Role |
|---|---|---|
| Main account | Bank | The busy account — direct debits, card payments and online shopping all leave from here |
| Salary account | Bank | Salary lands here and is moved across when needed |
| Alex's cash | Cash | Personal cash, counted by hand and owned by Alex |
| Sam's cash | Cash | Personal cash, counted by hand and owned by Sam |

![The Accounts, Pots & Checkpoints page, headed "Where the money sits": the checkpoint and add-pot cards first, then a card per pot with its estimate and last-reported time](images/pots-where-the-money-sits.png)

## The three kinds of pot

### Bank pots

Bank accounts hold the money you pay bills from. A bank pot can carry two optional figures:

- an **overdraft limit**, stored for context so the distance to it stays visible;
- a **warning threshold**, which drives the household's two-tier warnings. If the projected low before payday dips below zero you get a calm heads-up; if it is projected to fall further than the threshold, the warning strengthens.

Warnings are based only on bank-pot thresholds. A credit card can never make the app say a bank account is overdrawn.

### Cash pots

Cash is counted, not connected. A cash pot has no overdraft and no warning threshold — those describe a bank facility, not notes in a wallet — so those fields simply do not appear.

A cash pot can have an **owner**, one of the household's people. The link does one job: the till's **Checkpoint cash** shortcut opens *your* cash pot without making you pick from a list. A pot with no owner is shared. Owners are set deliberately when the pot is added or edited; the app never guesses one from a name.

### Credit-card pots

A card's balance is normally entered as a negative figure, because it represents money owed. It counts in the household total, but it is deliberately excluded from the *liquid* money the payday projection and Horizon say is available to pay bills. A card's limit and near-limit threshold are shown as card-usage context only.

## Checkpoints: the app's anchor to reality

A checkpoint is you saying: **"this pot holds this much, right now."**

- For a bank pot, enter the bank's **current/ledger balance** — the figure before pending items are deducted.
- For cash, enter the amount you counted.
- For a credit card, enter the amount owed as a negative figure (for example, `-123.45`).

Checkpoints are the only anchor to reality the app has, because there is no bank connection. They are immutable history: saving a new checkpoint never edits or deletes an old one, and never deletes any spending record. It simply re-anchors the running arithmetic from that moment. Every pot card has a **Checkpoint history** disclosure so the sequence of reported figures is always inspectable.

You can record a checkpoint from two places: the **Record a balance checkpoint** card at the top of Accounts, Pots & Checkpoints, or the till's **Checkpoint** tab.

![The till's Checkpoint tab: pick the pot, enter the balance now, and optionally an effective date and a note](images/till-checkpoint-tab.png)

### The optional effective date

If you checked the bank last night but only get round to entering it this morning, set the **effective date** to yesterday. A date-only checkpoint takes effect at the end of that local day, so records dated before it are treated as already inside the reported figure. Leaving the field blank means the checkpoint takes effect now.

### What "assume cleared" means

Purchases dated *before* a checkpoint are assumed to be included in the balance you reported — the app does not ask you to mark anything as pending. The one practical consequence: if you count the money and *then* record a credit that arrived on the same day, that credit is added on top of the checkpoint rather than assumed to be inside it. If an estimate and the bank ever disagree, the honest fix is always a fresh checkpoint — and when they disagree often, Insights shows which configured figure is drifting.

## Estimates, and why a pot can have no figure

Between checkpoints the app keeps the score itself. An **estimate** is the last checkpoint plus everything recorded since: purchases out, refunds in, transfers between pots, and money crossing the household boundary — swaps and other money are recorded here, while loans have their own page ([[Borrowing]]). Every balance shown in the app is an estimate, which is why pot badges carry an "approximately" symbol and the wording says *reported figures plus recorded activity — never a bank balance*.

A pot with no checkpoint shows **no estimate at all**. The app will not invent a starting figure, no matter how much activity has been recorded. Each pot card also shows the age of its last checkpoint ("last reported 23 minutes ago", with the exact time), so stale figures are always visible rather than hidden.

The **household total now** on the home page is the sum of every pot's estimate. Because a transfer moves one pot down and another up by the same amount, moving money between your own pots can never distort the household total.

## Choosing which pot appears first

If one pot does most of the work, make it the default in **Settings → Pots**. Each pot can be the default for up to three separate uses:

- **Till** — the pot the quick-entry panel assumes for a new purchase or checkpoint;
- **Transactions** — the pot All Transactions opens on;
- **New DD/SO** — the pot preselected when you set up a new direct debit or standing order schedule.

Only one pot can hold each use; ticking a second pot moves the default there, and the settings say so on the card. A pot you choose explicitly on a page always wins over the default — the default only saves you a tap.

![The Settings Pots card: every pot has an owner and type, bank pots carry overdraft and threshold fields, and three ticks choose the Till, Transactions and New DD/SO defaults](images/settings-pot-defaults.png)

## Good to know

- Add only the pots you actually use. A typical setup is a couple of bank accounts and a cash pot each — the labels and counts are yours, not a template.
- Moving money between pots is a **transfer**, recorded on the till's Move tab, and it is never counted as spending. A later page in this guide covers the till in full.
- A note on a checkpoint (for example, "counted the cash") is optional but useful when two people are both entering figures.

### Related pages

- [[Start here|Home]] — the four questions and the app's vocabulary
- *The till and quick entry* — recording purchases, splits, fuel and moves (coming next)
