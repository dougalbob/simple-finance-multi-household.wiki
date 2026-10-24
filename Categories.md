# Categories

**This page explains the household's bespoke category tree — the answer to "what was that money spent on?" — how it's managed in Settings, and how the till searches it at speed.** Categories describe *what* something was; the **For** target describes *who or what* it was for. Keeping those two questions separate is what lets one honest category work for every person and vehicle in the household.

## Two levels, and why

Every allocation line on a purchase lands on a **child category** — also called a *leaf*, the deepest level there is. Parents exist to group leaves and to roll figures up: Insights and charts can say "Housing cost £X" at the parent level and then open into "Council Tax £Y, DIY £Z" at the child level.

There are exactly two levels, deliberately. A third level would make picking at the till slower without adding insight, and the app refuses nothing by missing it:

- each purchase line needs one leaf and one target;
- schedules for direct debits and standing orders also reference a child category;
- every saved purchase keeps its category even when the tree changes.

![The Category tree section in Settings: the operation form at the top and the nine seeded parents with their children laid out as cards](images/settings-category-tree.png)

## The starting tree

A new household gets nine parents and a set of children — a sensible beginning, not a template it is stuck with:

| Parent | Children (starting leaves) |
|---|---|
| **Housing** | Mortgage/Rent · Council Tax · Buildings & Contents Insurance · DIY & Improvements · Gardening |
| **Utilities** | Energy · Water · Broadband · Mobile Phones |
| **Groceries** | Weekly Shop · Top-up Shops |
| **Household Goods** | Cleaning & Consumables · Homeware & Furnishings · Appliances |
| **Vehicle Running** | Seeded leaves: Fuel · Insurance · Maintenance & Repairs · Road Tax · Parking & Tolls |
| **Personal** | Clothing & Shoes · Health & Toiletries · Hair & Grooming · Hobbies |
| **Entertainment & Eating Out** | Dining Out & Takeaways · Cinema & Events · Holidays & Day Trips · Subscriptions & Streaming |
| **Gifts & Donations** | Gifts · Charity |
| **Other** | Uncategorised — the honest "not yet decided" leaf for a purchase whose category is genuinely unclear |

These are *your* categories. The seeded ones can be renamed, extended and retired exactly like ones you add yourself — the app treats them no differently.

## Managing the tree in Settings

The whole tree is edited from one form on the **Category tree** section of Settings, driven by an **Operation** drop-down with four choices:

1. **Add a parent category** — a new top-level group.
2. **Add a child category** — asks *under which parent*, then takes the leaf name (2–60 characters), for example *Pet Care* under Groceries.
3. **Rename a category** — pick the parent or child from the grouped list and give it a new name.
4. **Retire a child category** — the household change you will use most.

![The editor set to "Add a child category", with Groceries chosen as the parent and Pet Care typed as the new leaf, above the same tree cards](images/settings-category-add-child.png)

### Rename and retire preserve history

A rename changes the label across the whole tree but keeps the same underlying category, so every past purchase in that category shows the new name without anything being re-filed.

Retiring is the app's alternative to deletion — **no category is ever deleted**, because old records point at it:

- a retired leaf is shown struck through in Settings and labelled *(retired)* in the pickers;
- it cannot be assigned to any new purchase line — the app says so plainly, *"…is retired — pick a current category for the new line"*;
- every historical purchase, chart and total that used it stays intact and reportable;
- parents cannot be retired while history points at them — retire their children instead, and the parent card remains as long as records need it.

![The Housing card after Gardening was retired: the leaf appears struck through while the rest of the card is unchanged](images/settings-category-retired.png)

## Picking a category at the till

The tree has outgrown a simple drop-down, so each till line uses a **searchable combobox**:

- click the field or start typing — "shop groc" finds *Groceries / Weekly Shop*, matching the **parent or the child**, in any word order;
- a hint beneath the field names the current choice, e.g. *Currently Groceries / Weekly Shop*;
- arrow keys and Enter pick a row, Escape closes the list without changing anything;
- a pinned row, **No category — clear this line**, empties the choice; a line with no leaf cannot be saved (the Save button stays greyed until every line has a leaf), so a purchase is never stored unfiled.

![The till's category combobox filtered to "shop": the pinned clear row, the two Groceries leaves with their parent shown on the right, and the current-choice hint](images/till-category-picker.png)

When a supplier has a remembered category — the ASDA-style memory described on [[The till and quick entry]] — that leaf arrives preselected, and this same search box is how you override it in a few keystrokes.

## Category versus target

These are independent dimensions, and confusing them is the only way to misuse the tree:

| | Answers | Values |
|---|---|---|
| **Category** | What was it? | Parents and leaves — Weekly Shop, Energy, Fuel… |
| **For (target)** | Who or what was it for? | Household · a Person · a Vehicle |

*Fuel* is a category; *Vehicle A* is a target. That separation is why "everything Vehicle A cost us this year" is one honest query — fuel, insurance, road tax and parking all aim at the same target while keeping their own categories — instead of a duplicated tree per car. The target defaults follow the category's character: shared categories such as Groceries and Utilities aim at Household, Personal/* leaves aim at the payer, and Vehicle Running leaves aim at the payer's vehicle.

## Categories in the rest of the app

- **Insights** rolls spending up to parents and drills into leaves, complete weeks and months only, so an in-progress period never skews an average.
- **Charts** can scope a drawing to chosen leaves; named groups of leaves can be saved as **presets** in Settings (*Spending trends — category presets*), shared across the household, to answer questions like "what do groceries and fuel cost as a share of everything else?" The charts page of this guide covers that in full.
- **Purchases and All Transactions** search every allocation line's parent and child as you type, so finding "all the Broadband payments" is one search away.
- **Schedules** carry a leaf category too, so a direct debit converts into a correctly categorised purchase on its due date without anyone re-filing it.

## Good to know

- Names must be 2–60 characters and edits are version-guarded, so two people editing at once cannot silently overwrite each other.
- The **Other / Uncategorised** leaf is an ordinary leaf: it can be renamed or retired like any other once the household has built leaves that fit its spending better.
- Retiring a leaf used by an active schedule is allowed — the schedule itself is unaffected until its next edit, at which point a current leaf must be chosen.
- Adding or renaming categories writes an audit entry recording who made the change and when.

### Related pages

- [[Start here|Home]] — the four questions and the app's vocabulary
- [[The till and quick entry]] — supplier memory, split lines and the entry flow around this picker
- [[Pots and checkpoints]] — where categorised money actually leaves from
