# Balaur Data Extractor for Claude

Ask Claude about the bills, receipts, invoices, logbook trips and tax work you
keep in [Balaur Data Extractor](https://balaurdataextractor.com) on your
Windows PC.

## Use it

1. Install Balaur Data Extractor on your Windows PC, open it and sign in.
2. Install this plugin in Claude (Cowork or Claude Code on the same PC). In
   Claude Code:

   ```
   /plugin marketplace add balaurdataextractor-cmyk/balaur-claude-plugin
   /plugin install balaur-data-extractor@balaur
   ```
3. Ask things like:
   - "How much did I spend on fuel last BAS quarter, and how much GST?"
   - "What GST do I owe for each BAS quarter this financial year?"
   - "Which bills are due in the next 7 days?"
   - "Find doubles and receipts over $82.50 with no ABN."
   - "Mark the Telstra bill as paid today and put it on the Office job."

Claude can change only the category, description, job, paid mark and paid
date. Balaur shows every change and can undo it.

## To-do list with a Gantt chart

Ask Claude "create a to do list Gantt chart" for any project. Claude builds one
page with your tasks ranked most important first, step-by-step instructions
under each task, a Gantt timeline, a calendar and reminders. Ticks are saved
in your browser. This part works on any computer and does not need Balaur.

## What runs on your PC

The plugin starts `BalaurClaudeLink.exe`, which Balaur Data Extractor places
in `%LOCALAPPDATA%\BalaurDataExtractor` when it opens. Nothing else needs
installing. The link talks only to the Balaur app on the same computer
(127.0.0.1) using a one-time key that Balaur writes to your own app-data
folder while it is open. It sends nothing to Balaur's servers, stores nothing
and downloads nothing. What you ask and Claude's answers go to Claude like any
other conversation.

If Balaur is closed, the tools say so and Claude asks you to open it.

## Claude Desktop chat

In Claude Desktop chats, press the **Claude** button in Balaur's Data Tools
(or **Tools > Claude on this PC**), then **Connect to Claude Desktop**. The
light turns green once Claude can see Balaur.

## Privacy and support

- Privacy policy: https://balaurdataextractor.com/privacy.html
- Support: https://balaurdataextractor.com/claude

## Licence

MIT. See LICENSE.
