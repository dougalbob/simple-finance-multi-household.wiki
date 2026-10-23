# Fuel and vehicles

**This page covers the parts of the app built specifically for running a car:** the dedicated Fuel tab on the till, the litres and odometer readings behind miles-per-gallon, and the two places in Insights that tell you what a vehicle actually costs. Fuel is a purchase like any other — it leaves a pot, it has a category and it can carry a receipt — but because it is metered at the pump, it can answer questions an ordinary category cannot.

## Why fuel has its own tab

Fuel looks different from a normal purchase for three reasons:

- its category is fixed to **Vehicle Running / Fuel**, so you never have to pick one — the tab says so at the bottom;
- it must be aimed at exactly one **vehicle**, which is itself a first-class target alongside Household and Person;
- it can carry the two numbers printed on the pump receipt — **litres** and the **odometer** reading.

The supplier box only offers fuel stations you have used before, rather than every supplier in the household. A new station can still be typed by hand, and the supplier remains optional — a fill recorded in a hurry can simply say *unknown supplier*.

## Recording a fill

Only one number is actually required: the **fuel amount**. Everything else can be added now or later.

![The Fuel tab with £60.00, 42.00 litres and 30,000 miles entered: the price per litre appears as 142.9p/L as soon as both figures exist, and the Filled to full tick explains when to use it](images/fuel-tab.png)

- **Litres (optional).** Type the litres from the pump or receipt and the **price per litre** is worked out immediately underneath — the example above works out to 142.9p/L.
- **Odometer (optional).** The miles on the dashboard at the time of the fill. This is what makes mpg possible.
- **Filled to full.** Left unticked by default, on purpose. Tick it only when the pump clicked off at a full tank, because mpg is measured between two full tanks. The asymmetry matters: forgetting to tick a genuine full tank only lengthens the next measurement and the figures stay sound, whereas ticking a part fill by mistake produces a wrong mpg.
- **Vehicle, Paid by and Pot.** The vehicle defaults to the payer's own car until you tap a different one; paid-by and pot work exactly as they do on the Purchase tab and stay put between fills.

## How mpg is worked out: full tank to full tank

The app measures a **stretch**, not individual fills. A stretch begins at a full tank with an odometer reading and ends at the next full tank. Any part fills in between simply contribute their litres to the same stretch. Everything uses UK gallons:

> mpg = miles driven ÷ (total litres ÷ 4.54609)
> fuel cost per mile = the stretch's total fuel cost ÷ its miles

The worked example used in this guide's screenshots: two full tanks 450 miles apart, with 14 litres of part-fill and 36 litres at the closing fill — 50 litres, or about 11 gallons. That gives **40.9 mpg**, and £70.00 of fuel over those 450 miles gives **15.6p a mile**.

The app is deliberately honest about when it *cannot* measure a stretch, and says why rather than guessing:

- the closing full tank has no odometer reading;
- any fill inside the stretch is missing its litres;
- the odometer did not go up between the two full tanks.

A result below 8 or above 150 mpg is still shown, but flagged as *worth checking the readings* rather than quietly accepted. And only genuine fuel counts: a fuel purchase's fuel lines all go to one vehicle, so a split payment that also contains a shop item never distorts the price per litre. Refunds and voided fills are ignored.

## Catching up later

Nothing is demanded at the pump. A fill with no litres or odometer still saves, and two mechanisms make sure the missing details are not forgotten:

- **Insights** lists recent fills missing details — *add odometer & litres* — each one a direct link to the purchase.
- On **Purchases**, the fill's row carries a **Fuel details** disclosure where litres, odometer and the full-tank tick can be filled in or corrected afterwards. Saving them produces the mpg there and then, and it appears on Insights as well.

When the last three or more fills have none marked full, Insights says so plainly: *mpg needs one — tick "Filled to full" next time the pump clicks off, or fix a past fill from Purchases*.

![A fuel purchase on the Purchases page with its Fuel details open: the row already shows 40.9 mpg over 450 miles and 15.6p a mile, while litres, odometer and the full-tank tick remain editable, with Attach receipt beneath](images/purchases-fuel-details.png)

## Where the answers live: Insights

Two panels on the Insights page do the reporting.

**Fuel economy** gives one card per vehicle: the latest measured stretch, a last-12-months figure, fuel cost per mile and the latest price per litre with its date. The twelve-month figure is total miles divided by total gallons — a ratio of totals — never an average of separate mpg figures, which would mislead. A vehicle with no completed stretch simply says *no measured stretch yet*, and a vehicle with no fuel at all says so rather than showing zeros.

![The Insights Fuel economy panel: the example vehicle shows 40.9 mpg over 450 miles, 15.6p per mile and its latest price, while the seeded vehicles show the honest empty states and a missing-details warning](images/insights-fuel-economy.png)

**Vehicle running costs** answers the bigger question — *what is this car costing us altogether?* Every allocation aimed at the vehicle is rolled up: fuel, insurance, maintenance and repairs, road fund licence, parking and tolls, including direct debits that target the vehicle directly. Each card shows this month, the previous month and a rolling twelve-month total, and every figure opens into its line items.

![The Vehicle running costs panel with per-vehicle cards showing this month, previous month and the rolling 12-month window, broken down by category](images/insights-vehicle-running-costs.png)

Two details are worth knowing:

- A yearly payment such as an insurance premium is spread as one twelfth across the twelve months it covers in the running-cost view, while the purchase itself stays a single payment on its real date.
- Costs stay with the vehicle no matter who paid or drove it. For personal reporting, an owner's totals are shown as their personal spending *plus* their vehicle's costs, always separately rather than silently merged.

## Managing vehicles, and the app's boundaries

Vehicles are added in **Settings** with just a name; no registration number, no make or model. The app deliberately does not track vehicle valuation or depreciation, trip or business mileage, or maintenance reminders — a vehicle here is a running-cost target, not an asset record.

One last connection: the household sets a **monthly fuel figure per vehicle** in Settings, and that is the number the payday projection and Horizon use for day-to-day fuel spending between checkpoints. Insights compares that configured figure against what fills actually cost, so if real fuel use drifts from the assumption, the projection's honesty loop surfaces it.

### Related pages

- [[Start here|Home]] — the four questions and the app's vocabulary
- [[The till and quick entry]] — where the Fuel tab sits, and how purchases, splits and supplier memory work
- [[Receipts, attachments and backups|Receipts-attachments-and-backups]] — attaching a pump receipt to a fill and how backups keep it
