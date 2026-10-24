# Insights

**Where [[Charts]] draws the pictures, Insights lays out the same figures as tables — exact, copyable, and every one clickable.** The two pages read the same records with the same arithmetic, so they can never disagree. Insights contains nothing projected: this is recorded spending only. Transfers never appear (they move money between your own pots rather than spending it), income is not spending, and voided records add nothing while refunds net off their own category.

The page is five panels, each answering one question.

## Three months side by side

![The month panel: August, September and October totals, October marked in progress, and a by-parent table with a Change column after each of the newer months](images/insights-month-panel.png)

The top panel always shows the three most recent calendar months, oldest first, so two complete months can always be compared even at the very start of a new one. The month being lived is labelled **(in progress)** and is never read as a finished figure; a household that began recording mid-window simply sees earlier months blank until the gap self-cures.

Each of the newer month columns carries a **Change** against the month before it — green for lower, red for higher, `±0` for unchanged. Under the three totals, the same comparison is repeated row by row for every parent category that saw spending. The counting rules are simple: calendar months, refunds netted, voided and transferred money excluded.

### Every figure opens its line items

Every non-zero figure is a link. Clicking a **category cell** opens the purchase lines behind it in a panel immediately beneath that row, so the line you were reading stays in view:

![The same panel with a Line items card open under Entertainment & Eating Out, listing the one purchase behind the £27.12 figure with Open these purchases and Close line items](images/insights-line-items.png)

The panel lists each allocation line with its date, supplier, child category, who it was for and amount, and its total matches the clicked figure to the penny. **Open these purchases** carries the same filters through to the full Purchases list, where the whole purchase comes back with all of its lines — a split shop is never shown as one fragment. Clicking a **month total** instead opens its lines at the foot of the panel and scrolls to them, and **Close line items** returns you to exactly where you started. The open state is part of the web address (`?show=…`), so a drilled-in view can be bookmarked or sent to the other person and works with JavaScript switched off. A **£0.00** figure is greyed out and opens nothing, because there is nothing behind it.

## By person

![The By person panel for October, with Prev and Next month navigation and cards for Alex and Sam listing the for-person lines behind each total](images/insights-by-person.png)

One card per person for the selected month, with **Prev / Next** moving a month at a time while keeping your place on the page. The rule is the same one the rest of the app lives by: only lines explicitly marked **for that person** are attributed, whatever category they sit in — so a grocery shop line marked for Sam appears on Sam's card, not just clothing and hobbies. Household-marked spending is never attributed to whoever happened to pay, and vehicle-marked lines stay with the vehicle rather than a person.

This is slightly wider than the personal-spending chart on the Charts page: **Chart C** deliberately limits itself to the Personal and Entertainment & Eating Out parents to compare discretionary spending, while this panel counts *every* for-person line. Each figure opens its line items in the same way, and the card names the categories behind the total.

## Vehicle running costs

![The Vehicle running costs panel: per-vehicle rolling 12-month total, this month and previous month figures, and the child-category breakdown](images/insights-vehicles.png)

Each vehicle gets a card with its spending on fuel, insurance, maintenance, road tax and parking: this month (marked in progress when applicable), the previous month, and a rolling 12-month total with the date the window starts. Every figure opens the lines behind it, scoped to that vehicle.

### The one reconciliation exception: annual payments spread ÷ 12

A yearly premium would make one month look dreadful and eleven months look free, so **in this panel only**, an annual schedule payment aimed at a vehicle is shown as one twelfth in each of the twelve months it covers, starting in the month it is paid. The rolling 12-month total therefore counts the premium exactly once, while this month and last month each show their share; a spread row is labelled **(annual ÷ 12)** and the panel's subtitle names this as the single place where Insights does not reconcile penny-for-penny with the purchase history. Everywhere else — Purchases, All Transactions, Charts, the month comparison above — the payment stays on its real due date. The shares are whole pence worked out when the figures are read, never stored, and the rule follows the schedule's yearly cadence and vehicle target rather than its category, so an annual road-tax payment is spread the same way.

## Fuel economy

The fourth panel holds the mpg and cost-per-mile figures worked out from the litres and odometer readings recorded with fuel purchases — full-tank to full-tank stretches in UK gallons, with honest "cannot be measured yet" explanations when a reading is missing. That panel and its rules are covered in full on [[Fuel and vehicles]], including the "worth checking the readings" guard and the default-off full-tank tick.

## Are your configured figures honest?

![The honesty loop panel: groceries configured at £85 against a £100.06 actual average with an 18% over verdict, and the per-vehicle fuel comparisons, each with the week or month figures underneath](images/insights-honesty.png)

The projection engine estimates future spending from a small set of figures you configure — most importantly the **weekly grocery figure** and, per vehicle, the **monthly fuel figure**. The honesty loop checks those assumptions against real life:

- groceries are compared with the average of the **last 8 complete Monday–Sunday weeks**;
- fuel is compared, per vehicle, with the **last 3 complete calendar months**;
- the week or month being lived is never counted, so an in-progress period cannot skew the average; before enough complete periods exist, the panel says recording began partway and simply counts fewer.

Drift within **15% under to 10% over** the configured figure is treated as normal life and the verdict stays reassuring — "within the usual range", with no percentage shouted at you. Once the drift leaves that band the wording strengthens and names the percentage (for example "18% over"), because a projection built on a figure that wrong will be wrong too:

- spending **well above** the configured figure suggests raising it, or cutting back;
- spending **well below** means the projection is being pessimistic, and suggests lowering it;
- **Adjust in Settings** links straight to the place to change the figures, and every week or month used in the average is listed underneath for checking.

With no configured figure set, the panel asks for one rather than inventing a comparison.

## Good to know

- The "See this as a chart" link on the month panel opens Charts F, which draws these same three-month figures — another instance of the no-disagreement rule.
- On Overview, parent-category names and vehicle names link into Purchases already filtered to that category or vehicle and window, each arriving as an **Also filtering** chip (see [[Purchases and All Transactions|Purchases-and-All-Transactions]]).
- Everything here is URL state: the month, the person month and every drilled-in line-items panel can be revisited or shared via the address bar.
- The figures reflect non-voided purchases only; removing a receipt file does not remove the purchase, and a refund always stays in its original category.

### Related pages

- [[Charts]] — the same seven families of figures as drawings
- [[Purchases and All Transactions|Purchases-and-All-Transactions]] — the lists every drill-down opens into
- [[Fuel and vehicles]] — full detail on mpg, cost per mile and full-tank stretches
- [[Categories]] — the parent/child structure behind every row
