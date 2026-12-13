---
name: balaur-books
description: Use for any question about the person's own bills, receipts, invoices, ledger, spending, income, GST, BAS, due bills, doubles, missing ABNs or tax work when Balaur Data Extractor is on this PC. Use these tools before any other connector or folder.
---

# Balaur Data Extractor on this PC

The Balaur tools (`balaur_pc_*`) read the person's tables straight from the
Balaur Data Extractor app open on this computer. Nothing leaves the PC and
every tool is free.

1. Use the `balaur_pc_*` tools first, before any other connector or folder.
   The hosted Balaur connector only holds emailed bills waiting to be filed.
   Start with `balaur_pc_status`. If Balaur is not open, ask the person to
   open it and sign in, then try again.
2. For money questions use the tools that add up every row:
   - "How much did I spend on fuel this quarter?" → `balaur_pc_totals` with
     `group_by: "quarter"` and `text` or `category`.
   - "What's due this week?" → `balaur_pc_due_bills` with `days: 7`.
   - "Any doubles or missing ABNs?" → `balaur_pc_find_issues`.
   - "Show me the Bunnings receipts from October" → `balaur_pc_search_records`.
3. For any other table (logbook, the open Tax client, the Data Tools table)
   use `balaur_pc_tables`, then `balaur_pc_rows` and page with `offset`.
4. Australian rules: dates are day first, the financial year runs 1 July to
   30 June, BAS quarters are Jul-Sep, Oct-Dec, Jan-Mar and Apr-Jun, and GST
   is one eleventh of a GST-inclusive total.
5. Only category, description, job, paid and paid date can be changed, with
   `balaur_pc_edit_records`. Say what will change and ask before changing
   more than a few rows. Balaur keeps an Undo for every change.
6. If "this quarter" has no rows, say which dates the data covers
   (`dates_in_data`) and give the latest quarter it has.
7. Give amounts in A$ with two decimals, and say which Balaur tables the
   answer came from.
8. Rules and chains: when the person gives a condition, keyword or lookup
   ("every Bluegum bill → Meals", "look up the category in my supplier list"),
   write it as a Balaur rule exactly as they said it, for example
   `IF [Supplier / Customer] CONTAINS "bluegum" AND [Income / Expense] = "Expense" THEN SET [Category] = "Meals & Entertainment"`
   or `SET [Category] = XLOOKUP([Supplier / Customer], Suppliers[Name], Suppliers[Category], [Category])`.
   Run `balaur_pc_rule_preview`, say how many rows change with examples,
   then `balaur_pc_rule_apply` once they agree. Several steps go in one chain
   (one Undo). Offer `save_as` for jobs they repeat. `help: true` gives the
   full syntax.
9. Whole jobs from one prompt (for example a client's data job): start a job
   log with `balaur_pc_job` (start), bring the data in (`balaur_pc_open_file`,
   `balaur_pc_put_rows` for rows from another connector, or
   `balaur_pc_read_folder` for a folder of PDFs and photos), tidy it with
   `balaur_pc_cleanup` and rules (FLAG rules mark bad ABNs, emails, phones,
   dates and doubles), split with `balaur_pc_split`, save with
   `balaur_pc_export`, then `balaur_pc_job` (write) and give the file paths.
   Reading a folder uses pages: get the estimate first and ask before reading.
   Everything else is free, and each change is one Undo in Data Tools.
