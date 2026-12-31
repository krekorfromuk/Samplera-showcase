<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./krevelor-dark.svg">
  <img alt="KreVelor" src="./krevelor.svg" width="270">
</picture>

# KreVelor · Project management

KreVelor brings projects, tasks and deadlines into one workspace. Start with what needs attention today, then open a project to see who owns the next step.

**Current release · v0.13.0-alpha** &nbsp; / &nbsp; **Next · v0.14.0-alpha** &nbsp; / &nbsp; [Full development roadmap](ROADMAP.md)

Press **Ctrl+K** or **⌘K** in the app to find a task, add it to My Day and start a focus session. On supported devices you can install KreVelor from the account menu and open it in a standalone window.

[My Day](#my-day) · [Overview](#overview) · [Project workspace](#projects) · [Task planning](#tasks) · [Calendar](#calendar) · [Account protection](#account-protection) · [Mobile](#mobile) · [Sign in](#sign-in) · [Roadmap](#roadmap)

The v0.13 overview adds three project shortcuts with progress bars and deadlines, a blue welcome banner and bottom navigation on phones. Screenshots below show the earlier layout.

This view-only gallery uses fictional project records. The sign-in screen shows the public entry point. The authenticated views come from an isolated test database. Source code and live workspace data remain private.

## My Day

![Three fictional launch tasks with planned start times, favorites, focus controls and comments](my-day.png)

Search for a label such as **Launch**, then choose the tasks you want to tackle today. Set a start time for each one. Focus opens a single task with a 25-minute timer and a private note. The progress counter updates when you reopen the list after completing work.

The creator and current assignee can discuss the task. An @mention sends a notification to the other participant. The bell also collects new assignments. Saved views and templates stay in the current browser profile. Drafts and focus notes last for the current tab session.

This My Day screenshot shows v0.10.7-alpha. The remaining gallery shows v0.9.6-alpha.

## Overview

The dashboard separates open work, tasks due today and overdue items. In this example, **Pilot review** is due today. The weekly chart shows how deadlines are distributed.

Reorder or hide dashboard panels to bring project progress and recent activity closer to the top. The activity and weekly analysis panels can switch between recorded events and sample data.

![Personal task counts and weekly deadlines](overview.png)

## Projects

Find **Pilot revision** (PM-42) in the table. Compare its progress and hours with the other projects or switch to cards.

Open a project to see its tasks as a list, a board or a calendar. A direct link returns a teammate to that project if they have access. New tasks created there inherit the project.

![Project portfolio with filters, progress and planned hours](projects.png)

## Tasks

The Completed filter shows **Second milestone** for PM-42. Labels and checklist progress stay visible in the table. Switch to Kanban to organize work by status or Gantt to inspect timing.

Use the side panel to assign an owner, set a deadline and add checklist items. If two people edit the same revision, the second editor can review the latest values without losing their local changes.

![Completed task with labels and a checklist](tasks.png)

## Calendar

See recurring milestones across the end of December and the start of January. Choose a day to inspect its tasks.

![Monthly calendar showing recurring milestones](calendar.png)

## Account protection

Open **Profile and appearance → Signed-in devices** to review browser sessions, their start times, recent activity and expiration. Background requests count as activity. You can sign out one other session or all other sessions without leaving your current browser.

Changing your password ends other sessions. If you forget it, an administrator can issue a temporary password that expires in 30 minutes. This ends existing sessions and requires you to set a new password before returning to the workspace.

## Mobile

To install KreVelor, open the account menu and choose **Install app**. When the browser does not offer a direct installation prompt, KreVelor shows manual steps. On iPhone and iPad, use Safari’s Share menu and choose Add to Home Screen.

An internet connection is required for workspace data. After an online visit, opening the app without a connection shows a retry screen. Signing out clears drafts, timers and focus notes for the current account in that tab. Saved views and templates remain in the browser.

The overview stacks panels on narrow screens. The dark theme keeps the same task counts and priorities visible.

<p align="center"><img src="mobile.png" width="320" alt="Mobile overview in dark mode with personal task counts"></p>

## Sign in

Choose English or Hungarian before signing in. The animated background can be paused and respects reduced motion preferences.

![KreVelor sign-in with a language switch and motion control](login.png)

### Startup

<p align="center"><img src="loading.png" width="480" alt="White K and mint dot on a midnight blue background"></p>

The still above shows the loading screen. In the app, the diagonal stroke moves toward the mint dot. With reduced motion enabled, the mark stays still. A failed connection brings up a retry button.

## Roadmap

| Stage | What changes for the team |
| --- | --- |
| Available · v0.12.0-alpha | Review and revoke sessions, change passwords and recover access with administrator assistance. |
| Available · v0.13.0-alpha | Open featured projects, check deadlines and create a task from the mobile navigation bar. |
| Next · v0.14.0 | Refine mobile forms, empty states and keyboard navigation. |
| Proposed | Multi-factor authentication and automated production backups. |
| Stable · v1.0 | Release after access, recovery, performance and user acceptance checks pass. |

[See the release checklist, open work and longer-term ideas →](ROADMAP.md)

## About

Built by [Krisztián Gregor](https://krekor.hu/) · [GitHub profile](https://github.com/krekorfromuk)

KreVelor uses Vue 3, TypeScript, JavaScript, PHP and PostgreSQL.
