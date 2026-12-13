# Balaur Data Extractor for Claude

Ask Claude about the bills, receipts, invoices, logbook trips and tax work you
keep in [Balaur Data Extractor](https://balaurdataextractor.com) on your
Windows PC. Claude reads your Balaur tables straight from the app, adds up
every row, and can tidy, split and export your data. Everything stays on your
computer.

This repository holds two separate plugins:

| Plugin | What it is | Needs Balaur? |
|---|---|---|
| **Balaur Data Extractor** (this folder) | Claude works with the tables in Balaur on your PC | Yes, Windows |
| **[To-Do + Gantt Tracker](plugins/todo-gantt-tracker)** | A to-do list with a Gantt chart, built inside Claude for any project | No |

## Install

1. Install Balaur Data Extractor on your Windows PC, open it and sign in.
2. Install this plugin in Claude on the same PC.

   In Claude Code:

   ```
   /plugin marketplace add balaurdataextractor-cmyk/balaur-claude-plugin
   /plugin install balaur-data-extractor@balaur
   ```

   In the Claude desktop app, add the plugin from the plugin directory, or
   upload this folder as a plugin.
3. Keep Balaur open while you ask. Start your question with
   "Using Balaur on this PC" so Claude knows where to look.

## What Claude can do inside Balaur

Claude sees the tables in Balaur: the Data Tools table, the Results Hub tabs
(Bill Catcher, AI Page Extract, Receipts, Inbox, Document, Webpage,
Positional and Input modes), the logbook and the open Tax client.

### Check what's open

- "Using Balaur on this PC, what tables do I have and how many rows?"
- "Show me the first 50 rows of the Data Tools table."

### Totals, GST and BAS

Claude adds up every matching row and splits sales (BAS 1A) from purchases
(BAS 1B).

- "What's my GST for each BAS quarter of FY2025-26?"
- "How much did I spend on fuel last BAS quarter, and how much GST?"
- "Total spending by supplier this financial year."
- "Income and expenses by month for 2026."
- "How much did the Office job cost?"

### Due bills

- "Which bills are due in the next 7 days?"
- "What's overdue and unpaid?"

### Find problems

- "Find doubles and possible doubles."
- "Which receipts over $82.50 have no ABN?"
- "Show bills where the GST is more than one eleventh, or the amounts don't add up."
- "Which rows are missing a date or an invoice number?"

### Search records

- "Show me the Bunnings receipts from October."
- "Find every invoice from Telstra over $100."

### Change records

Claude can change only the **category, description, job, paid mark and paid
date**. It tells you what will change and asks before changing more than a
few rows. Every change can be undone in Balaur with Ctrl+Z.

- "Mark the Telstra bill as paid today and put it on the Office job."
- "Change the category of the Bluegum Cafe bill to Meals & Entertainment."

### Rules (like Excel IF and XLOOKUP)

Say the rule in your own words. Claude writes it as a Balaur rule, shows how
many rows it would change with examples, and applies it only when you agree.

- "Every Bluegum bill is Meals & Entertainment."
- "Look up the category for each supplier in my Suppliers list."
- "Flag bad ABNs, emails and phone numbers."

Rules can be saved and run again later.

### Whole jobs from one prompt

Claude can open a file, read a folder of PDFs and photos, clean the data,
split it into files and export them, with a job log at the end. The whole job
is one Undo in Data Tools.

- "Start a job called Bluegum invoices. Open Downloads\bluegum.xlsx, trim and
  title-case the names, flag bad ABNs and emails, split by Category into
  files, export, and write the job log."
- "Read the folder Documents\Receipts March into Data Tools." (Reading files
  uses Balaur pages from your plan, so Claude tells you the estimate and
  asks first.)

## What runs on your PC

The plugin starts `BalaurClaudeLink.exe`, which Balaur Data Extractor places
in `%LOCALAPPDATA%\BalaurDataExtractor` when it opens. Nothing else needs
installing. The link talks only to the Balaur app on the same computer
(127.0.0.1) using a one-time key that Balaur writes to your own app-data
folder while it is open. It sends nothing to Balaur's servers, stores nothing
and downloads nothing. What you ask and Claude's answers go to Claude like any
other conversation.

If Balaur is closed, the tools say so and Claude asks you to open it. On a
computer without Balaur, the plugin's tools do not start.

## Claude Desktop chat

In Claude Desktop chats, press the **Claude** button in Balaur's Data Tools
(or **Tools > Claude on this PC**), then **Connect to Claude Desktop**. The
light turns green once Claude can see Balaur.

## Privacy and support

- Privacy policy: https://balaurdataextractor.com/privacy.html
- Support: https://balaurdataextractor.com/claude

## Licence

MIT. See LICENSE.
