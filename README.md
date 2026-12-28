# Balaur Data Extractor for Claude

Ask Claude about the bills, receipts, invoices, logbook trips and tax work you
keep in [Balaur Data Extractor](https://balaurdataextractor.com) on your
Windows PC. Claude reads your Balaur tables straight from the app, adds up
every row, and can tidy, split, merge and export your data. Your records stay
on your computer.

This repository holds documentation, recipes and Claude plugins. The Balaur program itself is not in it.

Plugins here:

| Plugin | What it is | Needs Balaur? |
|---|---|---|
| **Balaur Data Extractor** (this folder) | Claude works with the tables in Balaur on your PC | Yes, Windows |
| **[Bookkeeping with Balaur](plugins/balaur-guide)** | Instructions only, no programs | Yes, for its jobs |
| **[To-Do + Gantt Tracker](plugins/todo-gantt-tracker)** | A to-do list with a Gantt chart, built inside Claude for any project | No |

## Plans

Balaur Agents (Claude working with Balaur on your PC, through this plugin or
the Claude Desktop extension) need the **Business plan or higher**. The free
trial includes every tool, with 20 agent actions in total. The hosted Balaur
connector, for filing emailed or sent bills, is available on every plan.

## Ask in one sentence

- "Ask me where my bills are, then read them, check them and make my accountant pack."
- "Where did the money go this quarter, and what is due?"
- "Match orders.csv, dockets.csv and invoices.csv in my Documents folder and make my operations pack."
- "Open sales.xlsx in my Documents folder and make my CEO pack."

Claude reads your files through Balaur first, gives a page estimate before
anything is read, and Balaur asks Yes or No on screen before deleting.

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

## Claude Desktop chat

In Balaur, open Data Tools, press the **Claude** button, then **Connect to
Claude Desktop**. The first time, Balaur puts the extension file in your
Downloads folder and shows the steps: in Claude Desktop open Settings, then
Extensions, drag the file in and press Install. After updating Balaur, remove
the old extension there and add the newer file the same way.

## What Claude can do

See [TOOLS.md](TOOLS.md) for the jobs and example asks, and
[recipes](recipes) for step-by-step jobs.

## What runs on your PC

The plugin starts `BalaurClaudeLink.exe`, which Balaur Data Extractor places
in `%LOCALAPPDATA%\BalaurDataExtractor` when it opens. The link talks only to
the Balaur app on the same computer. What Balaur returns for your request goes
to Claude like any other conversation. Requests that read pages use Balaur's
licence service and pages from your plan, as the privacy policy explains.

## Privacy and support

- Privacy policy: https://balaurdataextractor.com/privacy.html
- Support: https://balaurdataextractor.com/claude

## Licence

MIT for the documentation, recipes and plugin files. "Balaur" and "Balaur Data
Extractor" are names of the product by Balaur Data.
