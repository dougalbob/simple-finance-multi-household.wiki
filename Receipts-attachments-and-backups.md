# Receipts, attachments and backups

**This page explains how documents attach to your records, where they live, and exactly what a backup contains — including the receipts themselves.** Nothing here is ever uploaded to an external service: files stay inside your household's own installation, and every download is something you start by hand.

## What can carry a document

The same attachment pipeline serves three kinds of record, and each document belongs to **exactly one** of them:

| Record | The control reads | Typical document |
|---|---|---|
| A purchase | Attach receipt | A till receipt or invoice, photo or PDF |
| An income record (the Income page) | Attach payslip | A one-page payslip, paper photo or employer PDF |
| A supplier card | Attach document | A letter, policy document or terms |

A record can hold several documents. Only three formats are accepted — **PNG, JPEG or PDF**, each up to **10 MB** — and the app checks the file's actual bytes, not just its extension, so a renamed document cannot sneak through.

## How attaching works

There is deliberately one control, not two. The **Attach receipt** label *is* the file picker: tap it, choose or photograph the file, and the upload starts by itself. There is no second "upload" button to forget, and while the transfer runs the control reads **Attaching…**.

On a phone, the control offers the camera directly, so a paper receipt can be photographed in the aisle; on a laptop it opens the normal file picker. A phone photo can equally be attached later from the gallery.

Two design choices keep the till fast:

- **Saving the purchase never waits for the upload.** The attachment has its own life — pending, then stored or failed — and a failed upload can simply be retried. A receipt can be attached days after the purchase.
- The same is true in reverse: removing or failing to attach a document never touches the purchase record itself.

![The Purchases page with a purchase carrying two documents: a PNG receipt and a PDF invoice, each with its size and a Remove link, with the Attach receipt control beneath](images/purchase-attachments-page.png)

## Reading a document in the app

Tapping a document's name opens it in an in-app viewer rather than a new browser tab — useful on a phone where the app may be installed to the home screen.

- **Images** use the browser's normal pinch zoom.
- **PDFs are drawn inside the app**, page by page, so no third-party viewer is required. Only the pages near the screen are rendered, so a long invoice cannot exhaust a phone's memory; a PDF the reader cannot open still offers the download route.
- The footer always offers **Download**. On a phone that supports sharing, an image gets a **Share** button and a PDF gets **Open in PDF app**, handing the exact file to the system sheet.
- Close, the Escape key or tapping the backdrop returns you to exactly where you were, keeping your scroll position.

Documents are served privately and are never cached by the browser; the request carries the same sign-in as everything else, so a document link cannot be opened by someone outside the household.

![The in-app PDF viewer showing a fictional receipt rendered page by page, with the file name and size in the header and Download in the footer](images/attachment-pdf-viewer.png)

## Attach any time, remove with care

Documents can be added long after the event — from the purchase's row on **Purchases**, the in-place correction panel on **All Transactions**, or a supplier card's Documents section. The control is the same one-control picker wherever it appears.

Removal is a deliberate two-click action: **Remove**, then **Confirm**, with a warning shown on screen that this deletes the file from this installation and that **an older backup is the only way back**. Removing a receipt leaves the purchase, its figures and its audit history completely intact; there is no undelete. A removed document simply stops being included in later backups, while any archive made before the removal still contains it.

## Where the files actually live

On the host, every household has its own private directory:

```text
households/<household-id>/
  simple-finance.sqlite     the records, WAL mode
  documents/                this household's attached files
  logging/
```

Files are written with server-generated names rather than names taken from the upload, and the directory is chosen from your signed-in household — never from anything in the browser address bar or a request. The database keeps the useful metadata: the original file name (for display and download naming), type, size, a **sha256 checksum**, who uploaded it and when.

## What a backup contains

A backup is always scoped to **one household** and can never enumerate another household's data. The encrypted archive wraps a tar containing exactly three things:

1. a consistent, WAL-safe snapshot of that household's database — pots, purchases, schedules, settings and everything else;
2. every document in `documents/` that the snapshot actually references — receipts, payslips and supplier papers included;
3. a versioned **manifest** recording the app version, the creation instant, file counts, sizes and a per-file sha256.

Deliberately excluded: other households, the central registry of sign-in assignments, the `.env` secrets file and logs. A file present on disk but referenced nowhere is reported as an orphan rather than silently included or deleted; the reverse — a database reference whose file is missing — fails the backup outright instead of producing a broken archive.

![The Settings Backup & restore panel: encrypted download with a passphrase on the left, the guarded restore card on the right, and a tally of stored attachments underneath](images/settings-backup-panel.png)

## Encryption and the passphrase

The archive is encrypted in the server before it reaches the browser using **AES-256-GCM**, with a key derived from your passphrase through scrypt and a fresh salt and nonce for every archive. Two consequences follow from the design:

- The passphrase is used in memory only — it is never written to disk, stored by the app or logged anywhere.
- **Losing the passphrase makes the archive unreadable, by design.** Nobody, including the app, can recover it.

The downloaded file is named with the app version and a precise timestamp, for example `simple-finance-backup-v1.40.0-2026-10-23-203015.simple-finance-backup`, so archives never overwrite each other. No automatic or scheduled backups run, and the server keeps no copies: the download is user-managed, so keep the file wherever important household documents are kept, and take a fresh one whenever a fresher copy would matter.

## Restoring

Restore is the deliberately heavyweight counterpart, reached from the same Settings panel:

- you choose the archive and re-enter its passphrase, then type **RESTORE** to confirm;
- the archive is decrypted and the manifest, every document's sha256 and the schema are all validated **before** any live data is touched;
- the operation **replaces everything** for this household — records and documents alike — while the previous database and documents are moved aside under a `.pre-restore-…` name rather than deleted, so a problem leaves a recoverable copy;
- an archive made by a newer app version is refused with instructions to update first; an older archive has its migrations applied automatically;
- another household's data can never be overwritten, even on an error path.

Before trusting real data to an installation, the intended workflow is to restore a backup into a clean, isolated installation first and check both the records and the documents — a rehearsal rather than a surprise.

## Good to know

- The Settings panel shows a live tally such as *2 attachments stored and accounted for*, so a missing file is visible before backup day.
- A voided income record keeps its existing documents viewable but accepts no new ones.
- The separate system registry (household roster and sign-in assignments) has its own admin-panel backup and is never bundled into a household archive.
- Everything shown in this guide's screenshots is generated fictional material — real receipts are financial data and belong only in your own installation.

### Related pages

- [[Start here|Home]] — the four questions and the app's vocabulary
- [[The till and quick entry]] — where purchases are recorded, including the note and paid-via fields
- [[Fuel and vehicles]] — attaching a pump receipt to a fill
