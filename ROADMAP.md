# KreVelor development roadmap

[Back to the product tour](README.md) · **Current release** v0.14.0-alpha · **Next milestone** v0.15.0-alpha

KreVelor should help a team answer three questions quickly. What needs attention today? Who owns it? What is blocking progress?

Checked items are available in the alpha. Open items describe planned work. Versions after v0.14.0 are provisional. No release dates have been set.

## Available today

- [x] **Overview** — Personal task counts, configurable panels, project progress, recent activity and weekly analysis.
- [x] **Projects** — Card and table views, direct project links, access checks and progress based on completed tasks.
- [x] **Tasks** — Owners, deadlines, labels, checklists, Kanban, a timeline and conflict handling for concurrent edits.
- [x] **Scheduling** — Monthly calendar, dependency checks and recurring tasks with a defined end.
- [x] **Interface** — English and Hungarian, light and dark themes, responsive layouts and shared Vue 3 components.
- [x] **Brand and loading** — Revised wordmark and one loading animation for startup and account changes, with a static reduced-motion option.

## Shipped · v0.14.0

- [x] Add floating mobile navigation and a rounded task sheet with visible save controls.
- [x] Offer task creation or filter reset from empty task lists.
- [x] Support Left, Right, Home and End on task view buttons.

## Shipped · v0.13.0

- [x] Apply shared typography, color and icon styles to the workspace and sign-in controls.
- [x] Show progress for up to three accessible projects on Overview and link to them from the sidebar.
- [x] Add mobile navigation and a task creation shortcut for users with permission to create tasks.

## Shipped · v0.12.0

- [x] List personal sessions and close one or all other sessions.
- [x] End other sessions on password changes and all previous sessions on an administrator reset.
- [x] Require a password change within 30 minutes of a newly issued temporary password.
- [x] Check session ownership, expiry and recovery using isolated test accounts.

## Shipped · v0.11.0

- [x] Add an install menu, app icons and shortcuts to projects, tasks and the calendar on supported platforms.
- [x] Test sign-in, My Day and sign-out using touch emulation at 320, 390 and 430 pixels.
- [x] Provide a retry screen when launching offline without caching workspace data in the service worker.

## Shipped together · v0.10.0–v0.10.7

- [x] **0.10.0** Search permitted projects, tasks and teammates from the keyboard or the top bar.
- [x] **0.10.1** Save filters in the current browser and star frequent results.
- [x] **0.10.2** Filter unread notifications and mark them as read.
- [x] **0.10.3** Restore drafts within a tab session and undo template application.
- [x] **0.10.4** Reuse project and task templates with relative due dates.
- [x] **0.10.5** Change priority for up to 50 personal tasks together and undo the last batch before closing search.
- [x] **0.10.6** Plan start times, track daily progress and focus on one task.
- [x] **0.10.7** Discuss tasks with the creator or current assignee and notify them with an @mention.

## Shipped · v0.9.9

- [x] Stop an upgrade if the stored schema version is malformed or newer than the application supports.
- [x] Force a migration failure, verify rollback and retry the upgrade on an isolated copy.
- [x] Restore a PostgreSQL snapshot and compare all application table contents and 12 synthetic file versions.
- [x] Detect a missing file and a same-size content change. Verify project access and document downloads with separate test accounts.

The rehearsal uses a temporary test environment. Production backup scheduling, off-site storage and timed disaster recovery remain separate work.

## Shipped · v0.9.8

- [x] Render the timeline once per view change.
- [x] Navigate project dates by arrow keys, Home and End. Retain focus after changing months.
- [x] Verify that the saved title and deadline survive editing and reloading in a 320 px browser viewport.

### Project view benchmark

In headless Edge 159 on Windows, the same 500 tasks were displayed at both widths. Each figure is the median of ten switches after one warm-up cycle. The test measures from click through layout, excluding paint and the initial data request.

| Timeline | Before | After |
| --- | --- | --- |
| 1440 × 900 | 145.9 ms | 114.2 ms |
| 320 × 900 | 147.0 ms | 116.6 ms |

The slowest measured switch across list, board, calendar and timeline was 143 ms after the change. The initial local project request took 270 ms before and 336 ms after in two individual observations. More samples are needed to assess that request. Physical phone and screen reader checks remain open.

## Shipped · v0.9.7

- [x] Run read-only GitHub Actions checks on pushes and pull requests targeting the main branch.
- [x] Verify the locked Node 24 build, TypeScript, unit tests and generated bundles.
- [x] Run PHP 8.4 syntax, permission and scheduling tests with a temporary PostgreSQL cluster for integration checks.
- [x] Check startup, retry, reduced motion, keyboard navigation and project creation at desktop and mobile widths.
- [x] Confirm that a deliberately failing test is reported on an isolated branch.
- [x] Prevent active sample filtering from replacing the table and closing the column picker.

The checks use temporary data and cannot deploy the application.

## Next milestone · v0.15.0

Refine transitions and feedback for common actions. Check each interaction with reduced motion enabled.

### Quality targets

The initial performance targets are a usable first screen in under 1.5 seconds, view changes in under 200 ms and search in under 300 ms. These are targets to measure under documented conditions. The accessibility target is WCAG 2.2 AA.

## Proposed feature releases

### Daily work · Follow-ups

- [ ] Sync saved views between devices and add direct task links.
- [ ] Extend batch actions to deadlines and status changes with dependency checks.
- [ ] Add deadline reminders, personal notification preferences and a longer inbox history.

### Mobile follow-ups

- [ ] Verify installation and standalone launch on physical iOS and Android devices. Review tablet navigation.
- [ ] Explore offline reading and local drafts. Show conflicts before syncing changes and clear cached workspace data on sign-out.

### Accounts and recovery · Follow-ups

- [ ] Explore two-factor authentication and self-service account recovery.
- [ ] Automate encrypted backups and rehearse restoring the database and documents together.
- [ ] Test larger teams and projects under load. Evaluate server-side filtering and pagination as task counts grow.

Critical fixes and data protection take priority throughout development.

## Stable release · v1.0

- [ ] Verify project access through lists, direct links and API requests for owners, members and users outside the project.
- [ ] Demonstrate a successful upgrade, rollback and recovery with attachments intact.
- [ ] Publish measured performance results, known limitations and user guidance.
- [ ] Have representative users create a project, assign work, change a deadline and confirm completion without assistance.

## Ideas under consideration

These ideas have no assigned release. The team can evaluate them against the time they save in everyday project work.

- **Less repetitive setup** — Project templates, bulk edits, drafts and undo.
- **Collaboration** — Task discussions, guest access, live updates and a browsable project history.
- **Reporting** — Weekly summaries and explanations for projects at risk, with optional suggestions that require human approval.
- **Portability** — Calendar connections, import previews and project archives that can be restored.

## Later visual work

Once the main workflows are reliable, review icon coverage, empty states and optional custom project covers, motion and consistency across dialogs and side panels. Fixes that remove access barriers or prevent lost work take priority throughout.
