---
name: finpit-dunning-list
description: Lists the customer invoices in finpit that are open or overdue, checks whether money already arrived, sorts them by customer, amount and age, and drafts reminder texts in the chat and, on the user's yes, creates the reminder as a draft in finpit — and sends nothing. Use when the user asks who still owes money (offene Posten, überfällige Rechnungen, Mahnliste, Zahlungserinnerung, Mahnung vorbereiten, "wer hat noch nicht bezahlt?") or wants reminder texts prepared.
---

# Dunning list for finpit

finpit is an Austrian bookkeeping product. This skill lists what customers still owe, checks it against the bank, and prepares reminder texts the user can send. It sends nothing and issues nothing. In finpit it creates a reminder only as a draft, and only after the user says yes to that customer's reminder. Verschickt wird nur auf dein Wort, und auch dann von dir.

Answer in the user's language; in German, use "du". Tool names below are those of the finpit connector; your client may show them with a prefix.

## What you need

- The **finpit connector** (MCP server `https://api.finpit.at/functions/v1/mcp`), with permission to read outgoing documents and customers. To create a reminder draft it also needs `outgoing_documents.manage:org` and the right to read invoices (`invoices.read:org`); without them `create_reminder_draft` answers `forbidden_scope` or `not_found`, and you only draft texts. Reading bank lines lets you check for payments that arrived but are not yet matched; reading the journal shows the customer accounts. If a call answers `forbidden_scope`, tell the user which part could not be checked. They set permissions when they connect finpit again, or on the API token under Profile → API & MCP.

## Rules

- **List and draft only.** Never call `send_outgoing_document`, never email or message a customer, and never issue or change a document. The one thing you may create is a reminder **draft** with `create_reminder_draft`, never without the user's yes, and a draft is not sent: the user checks and issues it in finpit under Dunning (Mahnwesen), or sends their own mail.
- **No interest, fees or legal steps of your own.** Add default interest or a fee to a chat text only if the user gives the amount or the agreed terms; do not compute it from memory. A reminder draft that finpit creates may carry its own lines (see step 4). Do not threaten collection or court.
- **Check before you call it unpaid.** A payment may have arrived and not be matched yet. Say so rather than drafting a reminder for it.
- **Ask about disputes.** If a customer may be disputing an invoice, ask before drafting.
- **Never ask for, repeat or store a token.**
- Amounts are strings; dates you show in German are day-first.

## Steps

### 1. What is open

- `list_outgoing_documents` with `document_type=invoice` and `overdue=true`: past their due date. Each row carries `payment_state`, `due_date`, `issued_number`, `counterparty_id` and the totals. Page with `limit` and `offset`.
- If the user wants everything still owed, also `payment_state=unpaid` (open, not yet due) and `payment_state=partly_paid`.
- `payment_state=cancelled` means a Storno cancels the invoice: never remind it.
- `list_outgoing_documents` with `document_type=reminder` shows reminders already issued, so you can tell the first reminder from the second.

### 2. Did money arrive?

- `list_bank_transactions` with `direction=in`, `unassigned=true` and a date window from the invoice date to today: look for the customer's name, the invoice number or the amount (`search` takes any of them). A likely payment goes on the list as "probably paid — match it in finpit", not as a reminder.
- `list_debitors` gives each customer's open balance on the receivables accounts; `get_debitor` its lines. If a customer's balance is zero or negative while an invoice looks open, say so: a credit or an unmatched payment may explain it.

### 3. The list

Group by customer (`get_counterparty` for name and contact email). Per invoice: number, invoice date, due date, days overdue (from today's date in Vienna), amount open, earlier reminders. Sort by days overdue and amount, or as the user wants. Show the totals per customer and overall.

### 4. Reminder texts

Ask the tone (friendly first reminder, firmer second) and the language. Per customer, one text in the chat, naming every open invoice with number, date and amount, and the account the payment goes to (`get_organization`, `issuer_bank`). No fees or interest unless the user gave them.

The user copies and sends it, or creates the reminder in finpit under Dunning (Mahnwesen).

Then offer: "Soll ich die Mahnung als Entwurf in finpit anlegen?" On a clear yes for an invoice, call `create_reminder_draft` with `invoice_id` and `level` (1 for the first reminder; the next level after one already issued, as step 1 showed). finpit enforces the grace period and the order of levels: if it refuses (not yet overdue, wrong level, nothing open, already cancelled), pass its reason on and create nothing else. Asking again for the same open draft returns that draft. The draft is not numbered, issued or sent; say that the user issues and sends it in finpit. Never create drafts in bulk without asking per customer.

**Read the draft back.** The draft finpit creates is not just your text: depending on the organisation's dunning-level settings it can add default interest (Verzugszinsen), a reminder fee (Mahngebühr) and the § 458 UGB €40 collection-cost line. These come from those settings, not from you or from the text the user approved. Right after creating it, call `get_outgoing_document` with the returned `draft_id` and tell the user exactly what it charges: every line with description and amount, the open invoice amount, the totals, and the due date. Say which lines are interest or fees and that they come from the organisation's dunning-level settings. If they differ from the text the user approved, say so plainly. The user checks this in finpit before issuing anything; you issue and send nothing.

### 5. Report

- **Open and overdue**: the list, with totals.
- **Probably paid**: lines to match in finpit under Transactions (Umsätze).
- **Drafted**: the reminder texts in the chat, and the reminder drafts created in finpit on the user's yes (invoice, level, draft id).
- **Not done**: nothing was issued or sent; finpit changed only by the drafts the user approved.
