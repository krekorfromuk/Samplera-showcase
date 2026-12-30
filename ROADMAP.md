# KreVelor development roadmap

[Back to the product tour](README.md) · **Current release** v0.9.6-alpha · **Next milestone** v0.9.7-alpha

KreVelor should help a team answer three questions quickly. What needs attention today? Who owns it? What is blocking progress?

Checked items are available in the alpha. Open items describe planned work. Versions after v0.9.9 are provisional. No release dates have been set.

## Available today

- [x] **Overview** — Personal task counts, configurable panels, project progress, recent activity and weekly analysis.
- [x] **Projects** — Card and table views, direct project links, access checks and progress based on completed tasks.
- [x] **Tasks** — Owners, deadlines, labels, checklists, Kanban, a timeline and conflict handling for concurrent edits.
- [x] **Scheduling** — Monthly calendar, dependency checks and recurring tasks with a defined end.
- [x] **Interface** — English and Hungarian, light and dark themes, responsive layouts and shared Vue 3 components.
- [x] **Latest visual update** — Revised wordmark and one loading animation for startup and account changes, with a static reduced-motion option.

## Next milestone · v0.9.7

Local checks already cover startup, permissions, scheduling and browser workflows. The next step is to run them consistently for each proposed change.

- [ ] Run GitHub Actions on pull requests and pushes to the main branch with read-only repository access.
- [ ] Build from locked dependencies on Node 24. Check TypeScript, unit tests and generated files for unexpected differences.
- [ ] Run PHP 8.4 syntax and permission checks and create a fresh PostgreSQL database for integration tests.
- [ ] Check the logo in both themes, sign-in and project creation at desktop and mobile widths. Include slow startup, retry and reduced motion.
- [ ] Verify that a deliberately broken change fails and that its correction passes. Keep deployment credentials and production data out of the workflow.

**Completion test** — A reviewer can identify a failing check from the pull request and verify the fix before merging. Passing checks do not deploy the application.

## Before the next feature release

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
