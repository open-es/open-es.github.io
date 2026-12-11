---
layout: guide
lang: en
ref: assistant
title: Building with an assistant
description: "Connect Claude Code or Codex to Application Studio and build an application by stating the task in plain words."
section: start
order: 5
permalink: /guide/assistant/
---

Application Studio carries an MCP server. An assistant connected to it (Claude Code, Codex or any MCP client)
reads and edits the application, updates the database, starts the application and reads its reports back. The
assistant writes the code; your part is the task, stated precisely. Knowing the built-in language helps you read
what it wrote, but you do not need it to start.

## 1. A base to work in

1. [Install a build](../installation/) and start `launcher`.
2. Press **Add**, choose **File (local database)**, pick an empty folder and press **Save connection**.
3. Select the base and press **Studio (GUI)**.

Give the assistant a base of its own: it changes whatever base the studio has open.

## 2. Open the studio to the assistant

1. **Tools → Options… → Assistant access (MCP)**.
2. Tick **Let an assistant reach this session** and press **Start now**.
3. Under **Give this to your assistant**: the address (`http://127.0.0.1:7374/`) and the key, as a configuration
   block for any MCP client (**Copy the configuration**) and as a command for Claude Code (**Copy the command**).

The port opens on your own machine and listens nowhere else. The key is made once and kept, so a connected
assistant stays connected. Whoever holds the key can do in this studio what you can: give it to your own
assistant and to no one else.

## 3. Install an assistant and connect it

Either one will do. Each needs an account with its maker; the plans are on its page.

**Claude Code** ([installation](https://code.claude.com/docs/en/setup)):

```
# Windows, in PowerShell
irm https://claude.ai/install.ps1 | iex

# macOS, Linux
curl -fsSL https://claude.ai/install.sh | bash
```

Make a working folder and open a terminal in it. Paste the line from **Copy the command** and run it, then start
`claude` in the same folder: the command adds the server for that folder. `/mcp` lists `oes` as connected.

**Codex** ([installation](https://developers.openai.com/codex)) keeps its servers in `~/.codex/config.toml`
(on Windows `%USERPROFILE%\.codex\config.toml`; create the file if there is none). Add the address and the key
from the studio:

```toml
[mcp_servers.oes]
url = "http://127.0.0.1:7374/"
http_headers = { "Authorization" = "Bearer <the key>" }
```

Any other MCP client takes the block from **Copy the configuration**.

## 4. The first request

The assistant's first call introduces it in the studio: who it is, what it sees and what it means to do. Until
it has done that, the studio refuses it everything else. The conversation is in
**Administration → Assistant window**.

Say what the business keeps and what it wants to see, in plain words:

> Build an application for a small service company: clients, services with a price, an order that lists
> services, and sales by client and service. Apply it, post three orders, and show sales by month.

The assistant creates the objects, writes the posting code, updates the database, starts the application and
reads the report back. The studio shows each change as it is made.

## 5. Your own task

Start from a task you know from practice. Say it as you would to a new colleague: what is kept, what is entered,
what each document changes, what must be refused, and which report shows that it worked.

| Too vague | Precise |
|---|---|
| Make stock accounting. | Products and warehouses as catalogs. A Receipt (date, warehouse, lines of product, quantity and price) adds the quantity and the amount to a stock balance by warehouse and product. A Transfer moves a quantity between warehouses and refuses to take more than the balance. A report shows the balance by warehouse and product on a date. Apply it, post two receipts and a transfer, and show the report. |

The more precise the request, the less there is to correct afterwards.

## 6. Check and correct

- Open the application yourself and enter a document with the mouse.
- Ask the assistant what it made and why it put it there.
- When something is wrong, say what you expected and what you see. Or correct it with the mouse: it is an
  ordinary application.
- Grow it a step at a time: one document, its posting and its report, then the next.

## 7. Hand it over

**Application → Save application** writes the whole application to one file. To offer your work to the project,
send the file with a few lines on the task it solves, in the [Telegram channel](https://t.me/open_es_channel) or
in [Issues](https://github.com/open-enterprise-solutions/enterprise/issues).

## Where it stops

- The assistant works in the base the studio has open, and in nothing else.
- Each port has one studio answering on it: with two studios on the same port, the first one answers.
- A change that restructures stored data is applied while the base is held exclusively.
- A running application keeps the code it started with. After a change to a module, restart it; the assistant
  can do that too.
