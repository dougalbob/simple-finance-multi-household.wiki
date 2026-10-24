# Contracts and renewals

**This page is the register for provider terms and the dates worth acting on — insurance cover-end dates, broadband review points, the earliest day you can leave a deal without an exit fee.** The money side of the same relationships lives elsewhere: amounts, cadence and payment history stay on [[Schedules and expected income|Schedules-and-income]]. The two records can be linked, but the link is descriptive only. In the page's own words, a reminder is an in-app prompt only — it never renews, cancels or changes a service or a bank instruction.

## What the page holds

![The top of Contracts & Renewals: the in-app-promise summary, count chips for two insurance policies, one service contract and three reminders, and the start of the grouped agreement register](images/contracts-page-top.png)

The header chips count what you are tracking: insurance policies, service contracts and how many in-app reminders are currently set. Underneath, **Your agreements** groups everything in three sections:

- **Insurance policies** — every policy, including ones the provider will *not* auto-renew. Insurance is classified explicitly when you add it; the app never guesses from a category name.
- **Service contracts** — phone, broadband, energy and other services with terms worth reviewing.
- **Other renewal reminders** — older or unclassified reminders, kept until you sort them into one of the groups above.

Agreements are sorted with the next action date first, so the thing that needs attention soonest is nearest the top.

![The full agreement register: both vehicle insurance policies in the insurance group and the BroadbandCo service contract beneath, each with its kind badge, status pill and date boxes](images/contracts-register.png)

### What one agreement contains

Each card names the agreement and its provider (if linked), who or what it is for — the household, a person or a vehicle — and carries free-text notes for policy numbers, notice periods or anything useful at review time. Every edit is versioned and audited, so nothing changes without a trace. An insurance card also carries an explicit **Auto-renews: yes / no / unknown** badge, because the app will not infer that either.

![An insurance policy card for Vehicle A: the insurance and auto-renews badges, a review-date pill, the cover-end date box with its 21-day reminder, an empty switch-date box and review notes](images/contracts-policy-card.png)

## Two dates, and they can be different

Every agreement can carry two independent dates:

- **Renewal / cover-end date** (called *renewal or review date* on a service contract) — when to check the price, arrange replacement cover or review the terms.
- **Fee-free switch date** — the earliest date you can switch or cancel without paying an exit fee. The service and its payments may continue long after this date; it is an opportunity, not a stop.

Each date has its own optional **in-app reminder**, which defaults to 21 days before when you switch it on and can be set anywhere from 0 to 365 days. The control says exactly what it is: *Only shown inside the app when you open it.* There are no emails, texts or push notifications.

![A service contract card for BroadbandCo fibre: the switch-date pill, an empty review-date box, the fee-free switch date with its reminder, and the linked recurring payment with an Edit payment schedule link](images/contracts-service-card.png)

### Auto-renewal is the provider's setting, not the app's

Insurance forms separate two ideas that are easy to muddle:

- **Does the provider auto-renew this policy?** — yes, no, or not sure. This is a fact about the company.
- **The policy date repeats annually** — a fact about how you want the app to treat the date.

The app only rolls an annual date forward by itself when provider auto-renew is explicitly set to **Yes**. When that happens, the old date remains visible on the card and in the audit history, and a 29 February date clamps to 28 February in a non-leap year. A policy marked **No** or **Not sure** is never assumed to have renewed: once its date passes it stays as a review prompt until a household member confirms the cover and updates it. The app would rather nag than invent a renewal.

## Adding one

![The add-an-agreement form set to insurance policy: name, type, provider and target fields, the auto-renew question, cover-end date with its reminder and annual-repeat tick, the fee-free switch section, schedule link and notes](images/contracts-add-form.png)

**Add a contract or policy** opens a form covering everything above. The provider, both dates, the schedule link and the notes are all optional — you can record a policy whose payment is not a recurring direct debit and link it later. A tracked agreement can exist with no schedule at all.

### Linking the payment

A schedule can be linked to at most one active direct-debit or standing-order agreement. The schedule keeps ownership of everything financial — amount, day, pot, category and the converted payment history — and both pages link to each other:

- the agreement card shows *Payment: {name} · {amount} · {frequency}* with an **Edit payment schedule** link that lands on the schedule's edit section;
- the schedule's row on Recurring payments carries an **Agreement:** link back to this card.

Nothing about the link moves money or stops it. Even the optional *expects payments through* date on a schedule is only a planning boundary for the projection; it does not cancel anything.

## How the app draws attention to a date

Each agreement card carries a status pill worked out from its nearest upcoming date: *review date in 17 days*, *switch date in 12 days*, *Switch today*, and so on. Anything inside 30 days takes the warning tone. When a date has passed, the wording changes rather than disappearing:

- a passed **fee-free switch date** reads **Fee-free switch available now** — an opportunity, in a positive tone;
- a passed **policy or review date** reads **Review date passed** and stays as a warning until someone updates it.

### Key dates on Overview

The same dates surface on **Overview** in the **Key dates** section, but only while they are inside their reminder window, sorted by date and each linking straight through to its agreement.

![The Overview Key dates section listing the fee-free broadband switch and the Vehicle A insurance renewal, each phrased as a plain sentence](images/contracts-key-dates-overview.png)

A date already shown through a linked schedule is never emitted a second time, so one renewal cannot appear twice. The bell's "app has noticed" list ([[Tasks and the bell|Tasks and the bell]]) draws on the same engine — which is why you will sometimes see the wording differ between a switch and a renewal: *can be switched without an exit fee in 12 days — time to shop around* versus *renews in 17 days*.

## The other two sections on the page

**Credit-card payment reviews.** Each credit-card pot gets a monthly prompt built from its own due day and warning settings — the payment date, the statement minimum where one is set, and any 0% promotional end date. The section is explicit about its limit: *check the provider's statement; the app cannot verify a payment.* A date that has passed is marked **date passed — check provider**, and a promotional end date inside the warning window says how many days remain.

**Follow-ups you promised.** Every open supplier task — including call-backs promised during a phone call — is gathered here, overdue first, each one naming and linking its supplier card. Tick them off on the supplier card or on the [[Tasks and the bell|Tasks page]]; the list repeats the standing rule that no notification is sent.

![The Follow-ups you promised section with one BroadbandCo call-back due in six days, linking through to the supplier](images/contracts-followups.png)

## Good to know

- Reminders are **in-app only** for this version. An optional email channel is on the recorded roadmap, deliberately not built yet; do not rely on being contacted away from the app.
- Letters, policy documents and terms belonging to a provider live in the **Documents** section of the supplier card — see [[Suppliers]] — not on the agreement itself.
- Older reminders and schedule end-dates from before this register existed were migrated in without deleting their source rows, which is why some records have both an agreement and a legacy id behind them.
- An agreement without a schedule is normal and complete. The register tracks terms and dates; whether the money happens to move by direct debit, standing order, annual card payment or not at all is a separate question.

### Related pages

- [[Schedules and expected income|Schedules-and-income]] — the payment side: how linked schedules convert on their due dates and why history is never rewritten
- [[Suppliers]] — provider cards, contact details, interaction logs, tasks and document storage
- [[The payday projection and Horizon|The-payday-projection-and-Horizon]] — where schedule end-dates and commitments shape the forecast, separately from these reminders
- [[Tasks and the bell|Tasks-and-the-bell]] — where promised follow-ups live, stay overdue and get ticked off
- [[Start here|Home]] — the four questions and the vocabulary behind the app
