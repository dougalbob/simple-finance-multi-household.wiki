# Long-term forecast

**Horizon asks whether the money reaches payday. This page asks the slower questions: what income looks like in 2030, what it looks like when one of you turns 62, and whether the capital lasts to the end of the forecast. It answers with arithmetic on assumptions you set — every fund value, rate, amount and date is an editable field, and every date is shown as both an age and a year. It is not a bank forecast and not financial advice, and it says so on every screen.**

## This part of the app is still being built

Read this before the figures. The long-term forecast is the newest and least settled part of the app. It reached its first version in October 2026 (v1.26.0) and was reworked the same month (v1.27.0). Its design record, `LONGTERM_FORECASTING.md` at the root of the repository, is still an open working plan with a session-by-session log, and further work is expected.

What that means for you:

- **The page may change.** Wording, layout, defaults and even the figures can move as the feature develops. The screenshots on this page were taken on 24 October 2026 from the demo household, and a later version may not match them. If the app and this page ever disagree, the app is right and this page is waiting to catch up.
- **Named follow-up work exists.** The v1.27.0 release notes say plainly that "survivor transfer and mortality modelling remain follow-up work": undrawn pension capital simply stays invested after a person's plan-to age. Named saved scenarios are not in the first version either — one plan per household, for now.
- **Some things are deliberately absent.** The spec's own list: no bank connection, no Monte Carlo, no "bad early years" stress run, no inheritance-tax or care-cost modelling, and no real annuity quote — the annuity figure comes from a rate you type in.
- **Two approximations are recorded as such.** Tax thresholds and allowances rise each January, while UK tax years actually start on 6 April. And the rate card is the 2026/27 one; Scotland's rates are not modelled.
- **An update can change what a saved plan means.** When v1.27.0 changed the defaults, the release notes warned that existing saved forecasts show different numbers on loading, and asked people to review their assumptions. Expect to do the same after future updates.

None of this makes the page unsafe to use. It makes it a tool that shows its workings and expects you to check them — which is what the rest of this page is about.

## The draft it starts from

![The Long-term forecast page as first drafted: the heading "Your money across the years", a yellow "Before you read the figures" box with two flags, the "Ask a year, or an age" form, the two answer cards for 2030 and for age 62 in 2032, the "Does the money last?" card saying it covers every year to 2070, and the 2030 line-by-line table](images/longterm-page-top.png)

Open the page for the first time and it drafts a plan from what the records already know: your people, your active direct debits and standing orders (an end-dated one, like a mortgage, becomes an end-dated commitment that drops out at payoff), and the groceries and fuel basis. Active receipt schedules become earnings with a stop date you can correct. Everything the records cannot know arrives as a reviewed default, and **every one of those defaults is an editable field**.

In the demo household that draft is honest but obviously unfinished, and the page says so before any figures:

![The "Before you read the figures" box as drafted: other spending is £0.00 a year, and Pension A and Pension B have no value yet, with a link to the assumptions and the note that each flag clears as soon as its figure is filled in](images/longterm-warnings.png)

These flags are warnings, not gates — the page still answers every question while they are up. Look closely at a fresh draft and you will also find numbers that are placeholders rather than yours: birth years of 1970 and 1980, an "Inheritance" windfall of £250,000 landing on 1 January 2027, two pension pots dated 2030 and 2035 at £0.00, and a sex left unchosen for each person. They are the design record's own household, used to seed every draft. Correct them, or the forecast is arithmetically perfect about somebody else's life.

## Ask a year, or an age

![The two answer cards and the sustainability card after the pension pots, the drawdown, the annuity and the everything-else line were entered: £36,028.01 a year in 2030, £37,284.52 at age 62 in 2032, and "It covers every year to 2070" at all three comparison rates](images/longterm-cards.png)

The form at the top is the household's own questions, typed in: *Income in the year*, *Whose age*, *turns age*, and **Show**. Two cards answer — the year you asked for, and the year that person turns the age you asked for — each with net income a year, the same figure in today's money, the estimated tax on the gross, a line per person with their age that year, the spending and the capital at the year end.

The third card is the one people open the page for. It says either *The money runs out during {year}*, *It covers every year to {year}*, or *It covers every year from {year} to {year}* — and then the sentence that keeps it honest: *It says nothing about years beyond it.*

The whole page lives in the address bar — `?year=2030&rate=middle&person=…&age=62` — and every link keeps the parameters it does not change, so switching the rate never moves the year you are reading. An answer can be bookmarked, shared, and survives a refresh.

## Does the money last?

![The three-rate comparison table after the same edits: cautious 4.00%, middle 6.00% (shown) and optimistic 8.00%, each covering to 2070, with net income in 2030 and capital at the end of 2030 and of 2070 — £7.2m, £12.8m and £24.5m respectively](images/longterm-rates.png)

Three return assumptions — cautious, middle and optimistic, read as net of charges — are always shown side by side, because a single smooth line is the most flattering lie a forecast can tell. Each row says whether the money lasts, the net income in the year you are reading, and the capital at that year and at the end of the forecast. Clicking a rate makes it the one the rest of the page reads at.

Two details stop the comparison from misleading you. The chosen rate replaces **the investment accounts'** growth only — pension pots keep their own rates, and the page says so twice. And the headline distinguishes a **gap** from a **run-out**: a year that cannot be met but is followed by covered years is named as a gap, while "the money runs out during {year}" is reserved for the start of the final uncovered run.

## A year, line by line

![2040, line by line, after the same edits: Alex at 70 with State Pension £20,310.72, a £9,000.00 drawdown and a £9,686.04 annuity; Sam at 60 with earnings £41,541.48; estimated income tax and NI per person; then investment income, estimated capital gains tax, income after tax in future and today's money, the spending baseline, the surplus, and capital at year end split ISA, GIA and pensions](images/longterm-year-detail-2040.png)

Below the cards, the selected year is set out like a statement. One row per person: earnings, State Pension, pension drawdown, annuity, estimated income tax, estimated NI, net. Beneath that, the household's lines — investment income, estimated capital gains tax, the spending baseline, end-dated commitments while they run, the surplus or shortfall, unmet spending when nothing is left to draw on, and the capital at the year end split into ISA, GIA and pensions. Every money figure appears twice: in that year's prices, and in today's money.

A pension or the State Pension starting part-way through a year is labelled as a part-year — *starts in July 2037, so 2037 is a part-year: 6 of 12 months* — with the first full year named, so a small first figure is never mistaken for a small pension.

## Drawdown or annuity — the same pot, two routes

![The drawdown-or-annuity section after the same edits: Pension A (2030, age 60) with its projected pot of £218,649.76 shown as flexible drawdown — £54,662.44 tax-free cash re-invested, £9,000.00 a year taxable from a £163,987.32 remaining fund — beside the indicative annuity of £12,025.74 a year; Pension B (2035, age 65) with the annuity highlighted instead, £8,561.04 a year rising 2.50% a year](images/longterm-pensions.png)

Each pension pot gets both routes on the same card, and the route you have chosen in the assumptions is the one highlighted. Flexible drawdown keeps the fund invested and at risk: the 25% tax-free cash is re-invested by the forecast, and the taxable withdrawal comes from a remaining fund that keeps growing and can run out. The indicative annuity is a guaranteed income for life, level or rising, computed from the rate you entered per £100,000 of pot.

The section's own sentence is the whole policy: the tool compares the arithmetic and never recommends, and a real quote belongs to a provider and your adviser.

## Every calendar year

![The every-calendar-year table after the same edits, 2026 to 2070: each row a year with both people's ages beside it, gross income, estimated tax, spending, surplus or shortfall and capital at year end, each figure in future money with today's money beneath; 2030 highlighted as the selected year, and the panel scrolls inside itself](images/longterm-table.png)

The last table lists every year of the forecast — 2026 to 2070 in the demo — with both people's ages beside each year, because neither anchor alone means the same thing to two people born ten years apart. Years the money cannot cover carry an *unmet* or *ran out* marker in the year column. Each year links to its own line-by-line detail, and the panel scrolls inside itself so forty-four rows never push the page around. The first row is a part year: it begins today, not on 1 January.

## The assumptions are yours to change

![The assumptions editor's "The people" group as drafted: Alex, birth year 1970, sex left to choose, plan-to age 100; State Pension ticked at £241.30 a week from 01/01/2037 rising 3.50% a year; Pension A and Pension B with current value £0.00, growth 6.00%, start dates 2030 and 2035, take-up, drawdown and annuity-rate fields; then Sam, birth year 1980, still earning £2,450.00 a month until 31/12/2047 with "Rises with inflation" ticked, and no pension pots](images/longterm-assumptions-people.png)

One panel holds the whole plan: **The people** (name, birth year, sex, life expectancy, plan-to age, earnings with a stop date, State Pension, up to eight pots each), **Investments** (ISA, GIA, wrappers, values, cost, growth), **Windfalls**, **Spending** (the monthly baseline and the yearly "everything else"), **End-dated commitments**, **Inflation, sheltering and the forecast's end**, and **The comparison rates**. Rows can be added and removed — people up to four, pots up to eight each.

Choosing a sex seeds an editable life expectancy (84 for a man, 87 for a woman, ONS period averages) and a plan-to age five years beyond it; the hint says what that means: *Life expectancy is an average — about half of people live longer.* The forecast ends on the later plan-to year, and the end date moves when a plan-to age changes. Earnings are today's pay rising each January — with inflation while *Rises with inflation* is ticked, or at an override you type — until the last-paid date. The State Pension is today's weekly rate, grown each January from the first one after today, before and after its start date; its uprating defaults to a fixed, editable 3.50%.

**Save assumptions** writes the one plan this household holds, versioned and audited, and the forecast below updates immediately. **Reset to a draft from records** rebuilds everything from today's records behind a confirmation — and the audit trail keeps the old values. A read-only support session can look at the plan and cannot save it. The panel opens itself only while a warning is asking for a figure, and otherwise stays exactly where you left it.

## The honesty line, on every screen

![The page's footer: "A projection of the assumptions above — arithmetic, not a bank forecast, not financial advice, and not a promise. Tax figures are estimated with the 2026/27 rate card, with allowances and bands rising 1.00% a year from 2027; future tax law, inflation and investment returns will all differ. A real annuity quote comes from a provider and depends on your health and the rates at the time." with the link to the guide's long-term section](images/longterm-footer.png)

Every screen ends with the sentence the payday projection carries: a projection of the assumptions, not a bank forecast, not financial advice, and not a promise. Tax figures say **estimated** wherever they appear, because they are — worked per person per year from the editable 2026/27 rate card, in HMRC's stacking order, with the personal-allowance taper, the savings allowances, the dividend allowance, capital gains on realised GIA gains and employee NI. The footer names the rate card's year and the indexation it is using, and links to the guide's explanation of the same idea.

## Good to know

- **It reads nothing it drafts.** After the first draft, the forecast lives entirely on its own saved plan. It does not follow your pots, your checkpoints or the borrowing ledger; expected support from a debt appears in Horizon, not here. Changing a schedule later does not move the forecast until you reset or edit it.
- **Borrowed money is not modelled.** A loan that lands in twenty years is a windfall you add yourself, with its date — the forecast has no opinion about it until you do.
- **Surplus never vanishes.** Money left over is invested rather than ignored: a general investment account is created when needed, and the 25% tax-free pension cash is re-invested when drawdown begins.
- **The first year is a part year.** The table starts today, so year one holds only the months left in it. Do not read it as a bad year.
- **Averages are averages.** Life expectancy is a period average; about half of people live longer, which is why plan-to sits five years beyond it and both can be edited downwards or upwards.
- **The plan is audited.** Create, save and reset each write an audit entry with the before-and-after payload, so a figure that moves unexpectedly can be traced.
- **Expect revisions.** This page of the guide will be revised as the feature develops; the sections above describe the app as it stood in October 2026.

### Related pages

- [[The payday projection and Horizon|The-payday-projection-and-Horizon]] — penny-exact liquidity to 400 days, the boundary this page deliberately does not cross
- [[Schedules and expected income|Schedules-and-income]] — the commitments and receipts a draft is seeded from
- [[Borrowing]] — expected support from family, flagged *expected — never received* in Horizon rather than here
- [[Pots and checkpoints]] — the day-to-day money this forecast does not read
- [[Start here|Home]] — the four questions and the vocabulary behind the app
