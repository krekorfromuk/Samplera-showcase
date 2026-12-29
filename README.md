<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./samplera-dark.svg">
  <img alt="Samplera" src="./samplera.svg" width="270">
</picture>

# Samplera · Project management

Samplera helps a team answer three questions at the start of the day. What needs attention? Who owns it? When is it due?

**Product tour · v0.6.0-alpha** &nbsp; [Sign in](#sign-in) · [Overview](#overview) · [Projects](#projects) · [Tasks](#tasks) · [Calendar](#calendar) · [Mobile](#mobile) · [Roadmap](#roadmap)

This is a view-only gallery. All screenshots come from an isolated workspace with fictional records. The application, its database and its source code are private.

## Sign in

The background moves behind the sign-in form. The pause button remembers your preference, and the page respects reduced motion settings. This still shows the English form with the Hungarian roadmap shortcut.

![Sign-in panel over blue and violet waves with a pause control in the lower right](login.png)

## Overview

It’s December 30 in our example workspace. One task is due today. Follow **Review launch checklist** from the dashboard to the project, the task list and the calendar.

The dashboard separates open work from items due today and overdue items. Select a count to open the corresponding task list. The completion ring summarizes the signed-in user's tasks.

![Overview with a pending launch review and personal progress indicator](overview.png)

## Projects

The review belongs to **Northstar rollout** (**PM-42**). Its card shows one task and none completed. The project is still in planning, so the owner and project deadline are open. Individual tasks can already have deadlines.

![Northstar rollout card showing zero of one tasks completed](projects.png)

Choose **My tasks** on a card to see your work for that project. Switch to **Table** to compare projects by owner, status or deadline. Samplera remembers the layout you chose. Progress is the share of project tasks completed.

## Tasks

The task **Review launch checklist** belongs to PM-42. The row captures the owner, due date, priority and status. History provides a way to review changes.

![Task table showing the relationship between the launch review and PM-42](tasks.png)

| View | When to use it |
| --- | --- |
| Table | Compare priorities and deadlines across assignments. |
| Kanban | Group tasks by status and move work through the process. |
| Gantt | Review scheduled work and dependencies along a timeline. |

A task can be created directly against a project. No manufacturing record is required.

## Calendar

Selecting December 30 reveals the review, its project number and its owner below the grid. **New task** starts a task with the selected date already filled in.

![December 30 selected with Review launch checklist in the daily agenda](calendar.png)

## Mobile

The same project filter stays visible above the compact task card. Its identifier, owner, due date, priority and status fit on one screen.

<img src="./mobile.png" width="300" alt="Mobile task card filtered to Northstar rollout">

## Roadmap

**Next up · v0.7.0-alpha** — A dashboard with rearrangeable panels for today’s tasks, project progress, weekly trends and recent activity. Navigation work will focus on keyboard access, loading feedback and consistent light and dark themes.

These are proposed milestones. Scope may change as the team tests each workflow.

| Milestone | Planned work |
| --- | --- |
| v0.8.0 | Dedicated project pages, project access rules and a side panel for editing tasks |
| v0.9.0 | Board, timeline and calendar improvements, including recurring tasks |
| v0.10.0 | Global search, saved views, notifications and personal preferences |
| v0.11.0 | Mobile workflows and an installable web app |
| v0.12.0 | Two-factor authentication, automated backups, recovery drills and load testing |
| v1.0.0 | Stable release after access, recovery and user acceptance checks |

## About

Built by [Krisztián Gregor](https://krekor.hu/) · [GitHub profile](https://github.com/krekorfromuk)

Samplera uses JavaScript, PHP and PostgreSQL. Browser tests exercise project creation, task assignment, filtering and mobile layouts against an isolated database. This gallery is a snapshot of the alpha product and contains no live sign-in or editable workspace.
