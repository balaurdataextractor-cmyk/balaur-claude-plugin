---
name: todo-gantt-tracker
description: Use when the user asks for a to-do list, task list, task tracker, project plan, checklist with dates, or a Gantt (or "GANNT") chart for any project, for example "create a to do list Gantt chart". Builds one to-do page with ranked tasks, beginner sub-steps, a Gantt timeline, a calendar and reminders. Also use to update that page when the user says a task is done or adds tasks.
---

# To-do list + Gantt tracker

Trigger: "create a to do list Gantt chart" (or "GANNT"), "make me a to-do list for ...", "plan this project with a Gantt chart", "track my tasks", or similar for any project. Also: "mark X done", "add a task", "move the date of ..." on a page built with this skill.

Build one self-contained web page and show it to the user as a page they can keep and reopen (an artifact where the app offers one). Write all of the page yourself; this skill ships no template.

## What the page holds, top to bottom

1. **Title strip.** A full-width strip in cobalt blue (hex 1240e0) with white text: the project name as a large heading and a one-line subtitle that says how to use the page ("Tap a heading to see its steps. Items marked your call need your answer. Ticks are saved on this device."). No logo, badge, brand name or promotional link of anyone, unless the user asks for their own branding.
2. **Gantt timeline.** A short note under the heading: bars are planned dates, the dark fill shows how many steps are done, the red line is today. Then a date scale (a few day labels across the top) and one row per area of work. Each row has the area name on the left and a pale bar across its real start and end dates. Inside the bar, a darker cobalt fill grows with the share of that area's tasks that are ticked, and the percentage shows at the right end. A thin red vertical line marks today on every row. Milestones get their own rows with a gold diamond on their date; add "(est.)" to estimated dates.
3. **Calendar.** A month grid with the current month, today highlighted, and small markers on days with due dates or milestones. Previous and next month buttons.
4. **To do, most important first.** One numbered list, ranked by importance. Each task has: a checkbox, a small coloured area label (for example Website, Phone, Admin), the task title, an optional due date, and a fold-out "Steps (n)" section under it, open for tasks still to do and closed for done ones. Overdue tasks show red and tasks due today show amber. Decisions the user still has to make are tasks tagged "your call" with your recommendation written in. A counter in the section heading shows how many are left.
5. **Folds at the bottom:** Waiting on others (with what each item waits for), Later, and Done (ticked tasks move here with their steps folded).
6. **Footer.** One small line with the date and time the page was last updated.

## Steps under each task

Write sub-steps for a beginner: exact clicks, menu names, full folder paths and what they should see when a step worked. Put every command, chat prompt or text to paste in its own box with a Copy button; the button changes to "Copied" for a moment after a click.

## How the page behaves

- Ticking a box strikes the task through, moves it to Done, updates the counter and the Gantt fills straight away.
- Ticks are saved in the browser on that device, so they survive a reload. Wrap the saving in a safety check so the page still works where the browser blocks storage.
- Keep all tasks in one list inside the page's script, each with its area, title, status (to do, done or decide), optional due date and its steps, and build every section from that list.
- Works in light and dark mode, on a phone, with tap targets at least 44 pixels tall, and never scrolls sideways.

## Style

Headings in Space Grotesk, body text in Inter. Cobalt blue title strip, pale blue-grey panels (hex eef2ff in light mode, a dark navy in dark mode) with rounded corners, plenty of spacing, and calm colours apart from red for overdue and amber for due today.

## Keeping it current

- Every step, command or decision that comes up in the conversation is added to the page as a task with sub-steps.
- When the user says something is done, tick it on the page itself and publish the update. Move dates and milestones when real news lands, and update the "last updated" line.
- Keep the user's own wording for task titles where you can.
