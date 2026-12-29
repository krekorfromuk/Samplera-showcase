<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./samplera-dark.svg">
  <img alt="Samplera" src="./samplera.svg" width="270">
</picture>

# Samplera · Project management

Samplera helps a team answer three questions at the start of the day. What needs attention? Who owns it? When is it due?

**Product tour · Alpha** &nbsp; [Overview](#overview) · [Projects](#projects) · [Tasks](#tasks) · [Calendar](#calendar) · [Roadmap](#roadmap)

This is a view-only gallery. All screenshots come from an isolated workspace with fictional records. The application, its database and its source code are private.

## Overview

The dashboard separates open work from items due today and overdue items. Select a count to open the corresponding task list. The completion ring summarizes the signed-in user's tasks.

![Overview with a pending launch review and personal progress indicator](overview.png)

## Projects

Follow **Northstar rollout**, a fictional project identified by **PM-42**, through the next two screens. The projects table shows its planning status and one open task. The team can add an owner and a deadline when those decisions are made.

![Northstar rollout in the searchable project list](projects.png)

A project number connects work across views. Someone looking up PM-42 can find the project without remembering its full title. Where production records are linked, the current project progress calculation can include those records too.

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

Move between months, jump back to today or export a spreadsheet. The example below shows December 2026. The review above is scheduled for January 2030, so it falls outside this month.

![Monthly calendar with today highlighted and an Excel export control](calendar.png)

## Working across devices

The interface includes Hungarian and English language options, light and dark themes, and compact lists for smaller screens. Team members can search for colleagues in the Team view. Access to actions depends on the signed-in user's permissions.

## Roadmap

The next milestone is a dedicated project page combining the owner, deadlines, task list, board and filtered calendar. Project-specific access rules and a consistent task-based progress measure are planned alongside it.

## About

Built by [Krisztián Gregor](https://krekor.hu/) · [GitHub profile](https://github.com/krekorfromuk)

Samplera uses JavaScript, PHP and PostgreSQL. Browser tests exercise project creation, task assignment, filtering and mobile layouts against an isolated database. This gallery is a snapshot of the alpha product and contains no live sign-in or editable workspace.
