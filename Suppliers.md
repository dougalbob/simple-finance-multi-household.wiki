# Suppliers

**A supplier starts life as a name you type at the till and grows into a reference card: the phone number, policy references, a log of every conversation, documents and the recent payments — all in one place.** The page calls itself the *reference desk* because that is its job: when something goes wrong, the number and the history of the conversation are here, not dug out of a drawer. Both people in the household see everything on this page, and every entry records who wrote it.

## Where suppliers come from

You never fill in an "add supplier" form first. A supplier is created automatically the first time a name is saved on a money record:

- at the **till**, the supplier field is optional — leave it blank for an unknown shop and the purchase saves anyway;
- as you type, matching names appear, with the most recently used first; tapping one reuses that supplier;
- a genuinely new name simply creates the card when the purchase is saved;
- the same happens on a **fuel fill** and when adding a **recurring payment**, where *Add a new supplier…* sits at the bottom of the picker.

Matching ignores capital letters and extra spaces, so `tesco`, `TESCO` and ` Tesco ` all land on the same card. There is no fuzzy guessing, though — a name that differs by even one word is treated as new, which is why choosing a suggestion is safer than retyping.

Suppliers are **never deleted**, because old purchases point at them. A card you no longer use simply stops appearing in the recent suggestions while keeping its full history.

## The Suppliers page

Open **Suppliers** from the top navigation and every supplier is a card, two to a row on a laptop and stacked on a phone. Cards start collapsed — just the name, a chevron, and a task badge when something is outstanding:

![The Suppliers page: the Promised follow-ups banner, the filter box with expand-all controls, and collapsed supplier cards including BroadbandCo with a "1 open task" badge](images/suppliers-overview.png)

- **Filter suppliers…** narrows the list as you type — useful once the directory has grown past a screenful; clearing it brings everyone back.
- **Expand all / Collapse all** open or shut every card at once.
- The amber **Promised follow-ups** banner gathers every open task about a supplier, overdue first, with a link through to the full [[Tasks list|Tasks-and-the-bell]].

## The contact card

Expanding a card shows its contact details first. Every field is optional — an empty one simply shows a dash:

![A Corner Foods card showing phone, email, website, address, the schedule row, a note, and the Edit contact card control above the rest of the card's sections](images/supplier-contact-card.png)

- **Phone** and **email** are real links: on a phone, tapping the number starts the call and tapping the email opens a new message.
- **Website** and **postal address** are plain text, alongside any free-form **notes**.
- The **Schedule** row names any recurring payment linked to this supplier, with a jump link to it; when none exists it says so plainly.
- **Edit contact card** opens a small form. Saving a change writes an audit entry with who changed it and when — blanking a field clears the value, and the before-and-after stays in the history.

## Reference pairs

Under the contact details sit **references**: short label→value pairs for the numbers a phone call will ask for — policy numbers, account numbers, customer references.

![The References section on the InsurerCo card, showing a saved "Policy Number — Vehicle A: ABC123" pair above the form that adds another](images/supplier-reference.png)

Type a label such as *Policy Number — Vehicle A*, a value such as *ABC123*, and choose **Add reference**. Add as many as you need; the labels are yours, so one supplier can hold a policy per person or per vehicle.

## The interaction log and follow-up tasks

Below references is the **interaction log** — the household's shared memory of conversations with this supplier.

![The Interaction log on BroadbandCo: the entry form with channel, summary, outcome and follow-up fields, and a saved phone-call entry whose lines are labelled Interaction, Outcome, Logged by and Follow up by](images/supplier-interaction-log.png)

Choose a channel — phone call, email, letter, in person or other — then write what happened and, optionally, the outcome. Every saved line is labelled rather than left as a bare date, so the log reads *Interaction: Sat 24 Oct · Phone call*, then the summary, *Outcome:…*, *Logged by: Alex*, and any follow-up.

If the conversation ends in a promise, fill in **Follow up by** (and optionally reword the task). Saving the log entry creates a **task about the supplier in the same step** — either both are saved or neither is:

- the task appears in the card's **Tasks** section and in the follow-ups banner, overdue ones first;
- it stays listed, even after its date has passed, until someone ticks it;
- this is entirely in-app. **Nothing is sent to anyone** — no emails, no phone notifications;
- you can also add a standalone task from *Add a task for…* without logging a call.

## Documents

Each card holds its own **Documents** section for letters, policy documents and terms — PDF, JPEG or PNG, up to 10 MB each. These belong to the *supplier*, which distinguishes them from the **receipts** attached to individual purchases: a renewal letter filed here makes sense years after the specific payment it relates to. The same encryption and per-household backup described on [[Receipts, attachments and backups|Receipts-attachments-and-backups]] applies to these files.

## Recent purchases

The bottom of the card lists the five most recent purchases from that supplier, each with its receipt button:

![The Recent purchases section on Corner Foods: a dated payment with its amount, the child category and target in words, a "+1 more" split marker, and the Attach receipt button](images/supplier-recent-purchases.png)

The wording matters. A row reads `date · amount · category (target)` — *Weekly Shop (household)*, *Insurance (household)*, *Mobile Phones (Matthew)* — in words, because one supplier can legitimately hold a separate contract per person, and a list of amounts alone would force you to tell them apart by price. The child category is shown without its parent; the supplier already implies it. A purchase split across several targets names the first line and counts the rest, e.g. *+1 more*, and voided purchases stay in the list struck through rather than disappearing.

## How suppliers connect to the rest of the app

- **Supplier memory.** After the first few purchases, a supplier's most-used category is remembered and arrives preselected as a visible chip at the till — always changeable in one tap. See [[The till and quick entry]] for the full flow.
- **Links point back to the card.** A supplier's name on the Purchases list, a *Supplier card* link on a recurring payment and *Supplier details* on a contract all open this page with the right card filtered, expanded and scrolled into view.
- **One supplier, many categories.** A corner shop can supply both groceries and fuel. The supplier answers *who was paid*; the [[Categories]] tree answers *what it was for*, and the two are kept deliberately independent.

## Good to know

- Suppliers cannot currently be renamed, merged or deleted from the interface, so pick a suggested name rather than typing a variant — two near-identical cards will keep separate histories.
- Names can be up to 120 characters; contact fields up to 254 and notes up to 2,000.
- Phone numbers, emails, policy references and interaction summaries are real personal data. They live only in the household's private installation — the demo data and every screenshot in this guide use invented suppliers and numbers.
- A purchase saved with no supplier never creates a card; adding the supplier later on a corrected purchase will.

### Related pages

- [[Start here|Home]] — the four questions and the app's vocabulary
- [[The till and quick entry]] — where supplier names and remembered categories are used
- [[Categories]] — what money was for, as distinct from who was paid
- [[Receipts, attachments and backups|Receipts-attachments-and-backups]] — how documents and receipts are stored and backed up
- [[Tasks and the bell|Tasks-and-the-bell]] — where promised follow-ups stay until they are done
