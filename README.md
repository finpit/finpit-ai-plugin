# finpit for AI assistants

Your CFO on steroids. Connects your AI assistant to
[finpit](https://finpit.at), the Austrian bookkeeping service: it can upload
receipts, write and send quotes and invoices, track time and manage customers
and vendors, by chat.

It also adds skills, ready-made workflows for Austrian bookkeeping:

| Skill | What the assistant does |
| --- | --- |
| `finpit-month-end` | Prepares the month or quarter: what is missing, unchecked, unpaid or overdue, and questions for your tax advisor. |
| `finpit-prepare-invoices` | Checks incoming invoices against the document and fills in category, account, service period and VAT breakdown before you review them. |
| `finpit-eu-purchases` | Explains reverse charge and EU purchases without VAT and sets the treatment. |
| `finpit-missing-receipts` | Lists bank payments without a receipt, fetches the invoices from vendor portals, your mailbox or a folder, and uploads them. |
| `finpit-drafts` | Writes quotes and invoices as drafts. |
| `finpit-invoice-check` | Checks an invoice for the contents § 11 UStG requires. |
| `finpit-bank-matching` | Suggests which invoice each bank line belongs to. |
| `finpit-dunning-list` | Lists overdue customer invoices, drafts reminder texts and, if you say yes, creates the reminder as a draft in finpit. |

The assistant prepares, checks and drafts; you decide. It never marks an
invoice reviewed, posts, pays, approves or files a return, and it does not
issue or send a document to a customer unless you tell it to, for that one
document. Every change it makes to an invoice shows in finpit as the
assistant's.

You need a finpit account. You sign in to finpit and to every portal yourself,
and the assistant shows you its plan before it changes anything.

Anleitung auf Deutsch: https://finpit.at/docs/fehlende-belege-mit-claude/

## Install

**Claude (chat, desktop app, Cowork):** Customize → Plugins → Add → Add
marketplace, enter `finpit/finpit-ai-plugin`, install finpit, then connect it under the
plugin's Connectors.

**Claude Code**

```
/plugin marketplace add finpit/finpit-ai-plugin
/plugin install finpit@finpit
```

Updates: in `/plugin`, open Marketplaces, select finpit and turn on
auto-update. Without it, run `/plugin marketplace update finpit`.

**Codex and the ChatGPT desktop app**

```sh
codex plugin marketplace add finpit/finpit-ai-plugin
codex plugin add finpit@finpit
codex mcp login finpit
```

**Gemini CLI**

```sh
gemini extensions install https://github.com/finpit/finpit-ai-plugin
```

Then run `/mcp auth finpit` in Gemini CLI.

**GitHub Copilot CLI**

```sh
copilot plugin install finpit/finpit-ai-plugin
```

**VS Code:** run "Chat: Install Plugin from Source" and enter
`https://github.com/finpit/finpit-ai-plugin`.

**Any other assistant that takes a remote MCP server:** add
`https://api.finpit.at/functions/v1/mcp`. If it supports skills, add the folders
under `skills/` too.

If an assistant cannot sign in to finpit, create an API token in finpit under
Profile → API & MCP and send it as the header `Authorization: Bearer <token>`.
Keep the token out of files you share.

## Permissions

finpit asks what the assistant may do. Each skill says which permissions it
uses and tells you when one is missing; with fewer, it does less. Reading
alone is enough for the month-end list, the invoice check and the dunning
list. Changing invoices, drafting quotes and invoices, and linking payments
each need their own permission.

`finpit-missing-receipts` also needs an assistant that can use your browser,
your mailbox or your files. Without one it still lists what is missing.

## Privacy and support

No key and no customer data is stored in this plugin. Privacy policy:
https://finpit.at/datenschutz/. Questions: plugin@finpit.at.
