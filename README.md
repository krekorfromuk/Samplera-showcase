<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./krevelor-dark.svg">
  <img alt="KreVelor" src="./krevelor.svg" width="270">
</picture>

# KreVelor · Project management

KreVelor brings projects, tasks and deadlines into one workspace. Start with what needs attention today, then open a project to see who owns the next step.

**Product tour · v0.9.6-alpha** · [Sign in](#sign-in) · [Overview](#overview) · [Projects](#projects) · [Tasks](#tasks) · [Calendar](#calendar) · [Mobile](#mobile) · [Roadmap](#roadmap)

This view-only gallery uses fictional project records. The sign-in screen shows the public entry point. The authenticated views come from an isolated test database. Source code and live workspace data remain private.

## Sign in

Choose English or Hungarian before signing in. The animated background can be paused and respects reduced motion preferences.

![KreVelor sign-in with a language switch and motion control](login.png)

## Overview

The dashboard separates open work, tasks due today and overdue items. In this example, **Pilot review** is due today. The weekly chart shows how deadlines are distributed.

![Personal task counts and weekly deadlines](overview.png)

## Projects

Find **Pilot revision** (PM-42) in the table. Compare its progress and hours with the other projects or switch to cards.

![Project portfolio with filters, progress and planned hours](projects.png)

## Tasks

The Completed filter shows **Second milestone** for PM-42. Labels and checklist progress stay visible in the table. Switch to Kanban to organize work by status or Gantt to inspect timing.

![Completed task with labels and a checklist](tasks.png)

## Calendar

See recurring milestones across the end of December and the start of January. Choose a day to inspect its tasks.

![Monthly calendar showing recurring milestones](calendar.png)

## Mobile

The overview stacks panels on narrow screens. The dark theme keeps the same task counts and priorities visible.

![Mobile overview in dark mode](mobile.png)

## Roadmap

| Milestone | Planned work |
| --- | --- |
| v0.9.7 | GitHub Actions checks for reproducible builds, access rules and browser workflows using isolated test data |
| v0.9.8–0.9.9 | Accessibility checks and release rehearsal |
| v0.10 | Global search, saved views and notifications |
| v1.0 | Stable release after recovery and user acceptance checks |

## About

Built by [Krisztián Gregor](https://krekor.hu/) · [GitHub profile](https://github.com/krekorfromuk)

KreVelor uses Vue 3, TypeScript, JavaScript, PHP and PostgreSQL.
