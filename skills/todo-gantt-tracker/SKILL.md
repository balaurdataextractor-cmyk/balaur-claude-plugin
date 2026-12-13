---
name: todo-gantt-tracker
description: Use when the user says "create a to do list GANNT chart" (or Gantt): build a pinned to-do page with ranked tasks, beginner sub-steps, Gantt timeline, calendar and reminders, branded Created by Balaur Data Extractor.
---

# To-do list + Gantt tracker (by Balaur Data Extractor)

Trigger: "create a to do list GANNT chart" or similar for any project.

## Build one HTML page with
1. Header with the project name, the Balaur Data Extractor logo, and a footer line "Created by Balaur Data Extractor" linking https://balaurdataextractor.com.
2. Gantt timeline at the top: one bar per area of work across real dates, bar fill = % of that area's tasks ticked, red line for today, gold diamonds for milestones (mark estimates "(est.)").
3. Calendar (month grid) showing due dates and milestones, today highlighted.
4. Reminders: tasks can carry a due date; overdue red, due today amber. Offer to set real reminders for key dates.
5. One ranked list, most important first, numbered. Each task has an area badge, a checkbox, and a collapsible indented "Steps" fold (like code folding).
6. Sub-steps written for a beginner: exact clicks, full folder paths, every command or chat prompt in a box with a Copy button.
7. Decisions are tasks tagged "your call" with the recommendation written in.
8. Folds at the bottom: Waiting on others, Later, Done.
9. Ticks saved in localStorage (per device); counters and Gantt update live.

## Keeping it current
- Every step, command or decision given in the project is added to the page as a task with sub-steps.
- When the user says something is done, mark it done and republish; move dates and milestones when real news lands.
- Data in one array: [area, title, 0 todo | 1 done | 2 decide, steps[]]; steps starting with '$' render as copyable commands.

## Style
Space Grotesk headings + Inter, cobalt #1240e0 title strip, pale #eef2ff zones, light and dark, 44px tap targets, phone friendly.

Reference template (blank, with logo): template_index.html in this folder.
