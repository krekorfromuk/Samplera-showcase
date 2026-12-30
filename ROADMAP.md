# KreVelor development roadmap

[Back to the product tour](README.md) · **Current release** v0.9.7-alpha · **Next milestone** v0.9.8-alpha

KreVelor should help a team answer three questions quickly. What needs attention today? Who owns it? What is blocking progress?

Checked items are available in the alpha. Open items describe planned work. Versions after v0.9.9 are provisional. No release dates have been set.

## Available today

- [x] **Overview** — Personal task counts, configurable panels, project progress, recent activity and weekly analysis.
- [x] **Projects** — Card and table views, direct project links, access checks and progress based on completed tasks.
- [x] **Tasks** — Owners, deadlines, labels, checklists, Kanban, a timeline and conflict handling for concurrent edits.
- [x] **Scheduling** — Monthly calendar, dependency checks and recurring tasks with a defined end.
- [x] **Interface** — English and Hungarian, light and dark themes, responsive layouts and shared Vue 3 components.
- [x] **Latest visual update** — Revised wordmark and one loading animation for startup and account changes, with a static reduced-motion option.

## Shipped · v0.9.7

- [x] Run read-only GitHub Actions checks on pushes and pull requests targeting the main branch.
- [x] Verify the locked Node 24 build, TypeScript, unit tests and generated bundles.
- [x] Run PHP 8.4 syntax, permission and scheduling tests with a temporary PostgreSQL cluster for integration checks.
- [x] Check startup, retry, reduced motion, keyboard navigation and project creation at desktop and mobile widths.
- [x] Confirm that a deliberately failing test is reported on an isolated branch.
- [x] Prevent active sample filtering from replacing the table and closing the column picker.

The checks use temporary data and cannot deploy the application.

## Next milestone · v0.9.8

The priority is to complete the core workflow reliably. Measure list, board and calendar transitions using the same 500 tasks. Separate network time from rendering. Create, assign, edit and reopen a task using only the keyboard, then repeat at 320 pixels wide. Record the device, dataset and results before deciding what to optimize.

| Milestone | Work remaining | How to verify it |
| --- | --- | --- |
| v0.9.8 · Accessibility and performance | Review keyboard navigation, focus, contrast and narrow layouts. Measure large project views. | Complete a project and task workflow by keyboard, repeat on a phone, and record timings against a repeatable dataset. |
| v0.9.9 · Release rehearsal | Test upgrades, data migrations, rollback and recovery in an isolated environment. | Restore a previous release and verify that project records, attachments and permissions still match. |

The initial performance targets are a usable first screen in under 1.5 seconds, view changes in under 200 ms and search in under 300 ms. These are targets to measure under documented conditions. The accessibility target is WCAG 2.2 AA.

## Proposed feature releases

### v0.10 · Daily work

- [ ] Find projects, tasks and teammates from one keyboard shortcut, with results filtered by access rights.
- [ ] Save recurring filters such as “My overdue tasks” and reopen them from the sidebar.
- [ ] Bring assignments, mentions and approaching deadlines into one inbox with personal notification preferences.

### v0.11 · Mobile workflows

- [ ] Make the web app installable and improve navigation and touch controls on phones and tablets.
- [ ] Explore offline reading and local drafts. Show conflicts before syncing changes and clear cached workspace data on sign-out.

### v0.12 · Accounts and recovery

- [ ] Add two-factor authentication and let users review and revoke active sessions.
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

Once the main workflows are reliable, revisit the icon set, empty states, optional project covers, motion and consistency across dialogs and side panels. Fixes that remove access barriers or prevent lost work take priority throughout.
