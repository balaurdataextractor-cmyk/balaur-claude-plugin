---
name: todo-gantt-tracker
description: Use when the user asks for a to-do list, task list, task tracker, project plan, checklist with dates, or a Gantt (or "GANNT") chart for any project, for example "create a to do list Gantt chart". Builds one to-do page with ranked tasks, beginner sub-steps, a Gantt timeline, a calendar and reminders, branded Created by Balaur Data Extractor. Also use to update that page when the user says a task is done or adds tasks.
---

# To-do list + Gantt tracker (by Balaur Data Extractor)

Trigger: "create a to do list Gantt chart" (or "GANNT"), "make me a to-do list for ...", "plan this project with a Gantt chart", "track my tasks", or similar for any project. Also: "mark X done", "add a task", "move the date of ..." on a page built with this skill.

## Build one HTML page with
1. Header with the project name, a round "B" badge for Balaur Data Extractor (no embedded images), and a footer line "Created by Balaur Data Extractor" linking https://balaurdataextractor.com.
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

Reference template (blank, with the B badge): template.md in this folder. It holds the whole HTML page in one code block; use that HTML as the starting point.
