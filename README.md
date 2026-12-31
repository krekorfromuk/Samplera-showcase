<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./krevelor-dark.svg">
  <img alt="KreVelor" src="./krevelor.svg" width="270">
</picture>

# KreVelor · Project management

KreVelor brings projects, tasks and deadlines into one workspace. Start with what needs attention today, then open a project to see who owns the next step.

**Current release · v0.14.0-alpha** &nbsp; / &nbsp; **Next · v0.15.0-alpha** &nbsp; / &nbsp; [Full development roadmap](ROADMAP.md)

Press **Ctrl+K** or **⌘K** in the app to find a task, add it to My Day and start a focus session. On supported devices you can install KreVelor from the account menu and open it in a standalone window.

[My Day](#my-day) · [Overview](#overview) · [Project workspace](#projects) · [Task planning](#tasks) · [Calendar](#calendar) · [Account protection](#account-protection) · [Mobile](#mobile) · [Sign in](#sign-in) · [Roadmap](#roadmap)

In v0.14 you can create a task from the floating mobile bar, clear a filter directly from an empty list and switch between task views with the arrow keys.

This view-only gallery uses fictional project records. The sign-in screen and workspace views were captured in an isolated test environment. Source code and live workspace data remain private.

## My Day

![Three fictional launch tasks with planned start times, favorites, focus controls and comments](my-day.png)

Search for a label such as **Launch**, then choose the tasks you want to tackle today. Set a start time for each one. Focus opens a single task with a 25-minute timer and a private note. The progress counter updates when you reopen the list after completing work.

The creator and current assignee can discuss the task. An @mention sends a notification to the other participant. The bell also collects new assignments. Saved views and templates stay in the current browser profile. Drafts and focus notes last for the current tab session.

All nine screenshots show v0.14.0-alpha using fictional data.

## Overview

The dashboard separates open work, tasks due today and overdue items. In this example, **Pilot review** is due today. The weekly chart shows how deadlines are distributed.

Reorder or hide dashboard panels to bring project progress and recent activity closer to the top. The activity and weekly analysis panels can switch between recorded events and sample data.

![Project cards, personal task counts and daily agenda](overview.png)

## Projects

Compare **Atlas portal**, **Nova mobile** and **Orbit studio**. Switch from cards to the table for a denser view.

Open a project to see its tasks as a list, a board or a calendar. A direct link returns a teammate to that project if they have access. New tasks created there inherit the project.

![Project cards with status, deadlines and progress](projects.png)

## Tasks

**Pilot review** carries the Launch label. With a view button focused, press Left or Right to switch views. Switch to Kanban to organize work by status or Gantt to inspect timing.

Use the side panel to assign an owner, set a deadline and add checklist items. If two people edit the same revision, the second editor can review the latest values without losing their local changes.

![Task list with project references, labels and due dates](tasks.png)

## Calendar

Review deadlines across the end of December and the start of January. Choose a day to inspect its tasks.

![Monthly calendar with project deadlines](calendar.png)

## Account protection

Open **Profile and appearance → Signed-in devices** to review browser sessions, their start times, recent activity and expiration. Background requests count as activity. You can sign out one other session or all other sessions without leaving your current browser.

Changing your password ends other sessions. If you forget it, an administrator can issue a temporary password that expires in 30 minutes. This ends existing sessions and requires you to set a new password before returning to the workspace.

## Mobile

To install KreVelor, open the account menu and choose **Install app**. When the browser does not offer a direct installation prompt, KreVelor shows manual steps. On iPhone and iPad, use Safari’s Share menu and choose Add to Home Screen.

An internet connection is required for workspace data. After an online visit, opening the app without a connection shows a retry screen. Signing out clears drafts, timers and focus notes for the current account in that tab. Saved views and templates remain in the browser.

The overview stacks panels on narrow screens. The dark theme keeps the same task counts and priorities visible.

Tap **+** to create a task. Save and Cancel stay within reach while you scroll through the fields.

<p align="center"><img src="mobile.png" width="320" alt="Dark mobile overview with a floating navigation bar"> &nbsp; <img src="sheet.png" width="320" alt="New task sheet with rounded corners and a fixed action bar"></p>

## Sign in

Choose English or Hungarian before signing in. The animated background can be paused and respects reduced motion preferences.

![KreVelor sign-in with a language switch](login.png)

### Startup

<p align="center"><img src="loading.png" width="480" alt="KreVelor loading mark"></p>

The still above shows the loading screen. In the app, the diagonal stroke moves toward the mint dot. With reduced motion enabled, the mark stays still. A failed connection brings up a retry button.

## Roadmap

| Stage | What changes for the team |
| --- | --- |
| Available · v0.12.0-alpha | Review and revoke sessions, change passwords and recover access with administrator assistance. |
| Available · v0.13.0-alpha | Open featured projects, check deadlines and create a task from the mobile navigation bar. |
| Available · v0.14.0-alpha | Create tasks on mobile, clear empty searches and navigate views with the keyboard. |
| Next · v0.15.0 | Refine motion and feedback while respecting reduced motion preferences. |
| Proposed | Multi-factor authentication and automated production backups. |
| Stable · v1.0 | Release after access, recovery, performance and user acceptance checks pass. |

[See the release checklist, open work and longer-term ideas →](ROADMAP.md)

## About

Built by [Krisztián Gregor](https://krekor.hu/) · [GitHub profile](https://github.com/krekorfromuk)

KreVelor uses Vue 3, TypeScript, JavaScript, PHP and PostgreSQL.
