# finpit for AI assistants

Your CFO on steroids. Connects your AI assistant to
[finpit](https://finpit.at), the Austrian bookkeeping service: it can upload
receipts, write and send quotes and invoices, track time and manage customers
and vendors, by chat.

It also adds one skill, `finpit-missing-receipts`. The assistant lists the bank payments that have no receipt yet, fetches the
original invoices from vendor portals in your signed-in browser and uploads
them to finpit.

You need a finpit account. You sign in to finpit and to every portal yourself,
and the assistant shows you its plan before it starts.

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
`https://api.finpit.at/functions/v1/mcp`. If it supports skills, add the folder
`skills/finpit-missing-receipts` too.

If an assistant cannot sign in to finpit, create an API token in finpit under
Profile → API & MCP and send it as the header `Authorization: Bearer <token>`.
Keep the token out of files you share.

## Permissions

finpit asks what the assistant may do. The skill needs four permissions: read
bank lines, read invoices, read documents and upload documents.

The skill also needs an assistant that can use your browser. Without one it
still lists what is missing.

## Privacy and support

No key and no customer data is stored in this plugin. Privacy policy:
https://finpit.at/datenschutz/. Questions: plugin@finpit.at.
