# To-Do + Gantt Tracker for Claude

Turn any project into one clear to-do page, built by Claude inside your chat.
You describe the project, and Claude makes a page with your tasks ranked most
important first, step-by-step instructions under each task, a Gantt timeline,
a calendar and reminders. It works in any Claude chat on any computer and
needs no other software.

Made by [Balaur Data Extractor](https://balaurdataextractor.com).

> **Promotion notice:** every page this plugin builds includes a round "B"
> badge for Balaur Data Extractor in the header and a footer line
> "Created by Balaur Data Extractor" that links to
> https://balaurdataextractor.com. If you share or publish the page, that
> badge and link go with it. You can ask Claude to remove them from your page.

## What you get

- **One ranked list.** Tasks are numbered, most important first. Each task
  has a checkbox and a fold-out list of steps.
- **Beginner-friendly steps.** Each step says exactly what to click and where.
  Commands and text to paste sit in a box with a **Copy** button.
- **Gantt timeline.** One bar per area of work across real dates. Bars fill
  as you tick tasks off, a red line shows today, and gold diamonds mark
  milestones.
- **Calendar.** A month view with due dates and milestones, today
  highlighted.
- **Reminders.** Overdue tasks turn red and tasks due today turn amber.
  Claude can also offer to set real reminders for key dates.
- **Decisions.** Choices you still need to make are marked "your call", with
  Claude's recommendation written in.
- **Waiting, Later and Done** sections at the bottom keep the main list short.
- Light and dark mode, and it works on a phone.

## Install

In Claude Code:

```
/plugin marketplace add balaurdataextractor-cmyk/balaur-claude-plugin
/plugin install balaur-todo-gantt@balaur
```

In the Claude desktop app, add **To-Do + Gantt Tracker by Balaur** from the
plugin directory, or upload this folder as a plugin.

## How to use it in Claude

1. Open a new chat and ask for your list. Any of these work:

   ```
   Create a to do list Gantt chart for launching my website in January.
   ```
   ```
   Make me a to-do list for moving house on 15 March, with a Gantt chart.
   ```
   ```
   Plan my product launch as a to-do list with steps, a timeline and reminders.
   ```

   The more you tell Claude (deadlines, who does what, what is already
   done), the better the plan.
2. Claude builds the page and opens it beside the chat. Tap a task's
   **Steps** to see what to do, and use **Copy** for anything you need to
   paste.
3. Tick tasks off as you go. The counters and Gantt bars update straight
   away.
4. Keep it up to date by talking to Claude in the same chat:

   ```
   The domain is bought, mark it done.
   ```
   ```
   Add a task: order business cards by Friday.
   ```
   ```
   The printer is late, move the launch to 3 February.
   ```
   ```
   Set reminders for the milestones.
   ```

   Claude updates the page and moves dates and milestones to match.

## Good to know

- Your ticks are saved in your browser on that device. Ticking on your phone
  doesn't tick on your laptop. Tell Claude in the chat and it marks tasks
  done on the page itself.
- The page loads its fonts from Google Fonts and links to
  balaurdataextractor.com in its footer. Nothing else is sent anywhere, and
  this plugin runs no programs on your computer.

## Licence

MIT. See LICENSE.
