<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./krevelor-dark.svg">
  <img alt="KreVelor" src="./krevelor.svg" width="270">
</picture>

# KreVelor · Project management

KreVelor brings projects, tasks and deadlines into one workspace. Start with what needs attention today, then open a project to see who owns the next step.

**Current release · v0.9.7-alpha** &nbsp; / &nbsp; **Next · v0.9.8-alpha** &nbsp; / &nbsp; [Full development roadmap](ROADMAP.md)

Every push to the main branch and every pull request targeting it now runs automated checks. The next priority is to measure large project workflows and make everyday actions easier to complete by keyboard and on phones. Visual refinements will follow the functional work.

[Overview](#overview) · [Project workspace](#projects) · [Task planning](#tasks) · [Calendar](#calendar) · [Mobile](#mobile) · [Sign in](#sign-in) · [Roadmap](#roadmap)

This view-only gallery uses fictional project records. The sign-in screen shows the public entry point. The authenticated views come from an isolated test database. Source code and live workspace data remain private.

Screenshots show the v0.9.6-alpha interface. The latest release focuses on reliability and keeps the same layout.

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

## Mobile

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
| Available · v0.9.7-alpha | Build, permissions and browser checks run automatically. The column picker stays open when filtering active samples. |
| Next · v0.9.8 | Measure switching between views with 500 tasks and test keyboard and narrow-screen workflows. |
| Planned · v0.9.9 | Rehearse upgrades, rollback and recovery with attachments and permissions intact. |
| Proposed · v0.10–0.12 | Search across projects, save views, manage notifications, install the app and improve account and backup controls. |
| Stable · v1.0 | Release after access, recovery, performance and user acceptance checks pass. |

[See the release checklist, open work and longer-term ideas →](ROADMAP.md)

## About

Built by [Krisztián Gregor](https://krekor.hu/) · [GitHub profile](https://github.com/krekorfromuk)

KreVelor uses Vue 3, TypeScript, JavaScript, PHP and PostgreSQL.
