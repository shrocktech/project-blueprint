---
name: adopt-existing
description: Adopt or update the project blueprint in an existing application while preserving its stack, data, unfinished work, and deployments. Use for instruction/workflow migration, not routine feature implementation.
---

# Adopt an Existing Project

Confirm the target repository and blueprint revision. Plain filenames below refer to the target's instructions; before they are installed, consult the blueprint's `template/` equivalents. Never resolve them relative to this installed skill.

Adoption changes instructions and workflow, not application architecture, packages, data, or production behavior. Preserve existing functionality and project-specific requirements. Replacement of an established stack or architecture needs explicit permission.

Use the adoption/update issue and `standards/git-workflow.md` bootstrap. Review published stable Blueprint releases under the target’s `standards/updates.md`. Record the release tag and commit before edits. Establish an owned isolated checkout; preserve other agents' worktrees. Record adoption only after verifying applicable guidance with local requirements intact; track partial application and pending decisions under `standards/updates.md`.

For a routine refresh, inspect changed guidance and affected project configuration, apply only the relevant steps below, and skip established branch/environment/tracking bootstrap. Do not repeat settled interviews, reset lifecycle position, or migrate branches merely because this skill includes initial-adoption procedures.

Follow the target's `standards/updates.md` weekly Blueprint checks and configure the daily updater during adoption. Configure and validate source examples before installing the caller; preserve local workflow files and weekly checking. Record observed manual/scheduled runs and agent handoff, keeping all other maintenance. Only verified integration advances adoption and its README version line.

## Inspect and preserve

- Inventory instructions, branches, PRs, active worktrees, uncommitted work, architecture, dependencies, components, integrations, data, environments, deployment triggers, and available checks. Record what exists before changing it.
- Run the build review in the target's `standards/project.md` on first adoption, and on a refresh when the project records none. Post its verdict in the adoption issue before layout migration. It reports and files proposals; it does not change application code.
- Conduct the initial setup interview in the target's `standards/project.md`; routine refreshes ask only about unresolved choices or proposed changes before configuration. Reuse established decisions, preserve existing setup, and record answers without repeating routine approvals.
- Establish the current lifecycle position under `standards/phases.md` from existing decisions and evidence; ask only if unclear. When the recorded position is not one of its stops, record the stop that matches the project's actual state. Do not reset an existing project to planning or treat a production deployment as proof of the final `PRODUCTION` phase. Record its active plan in `AGENTS.md`.
- Keep established CSS/component/icon frameworks and functioning custom code. Generic defaults fill gaps; they do not justify introducing a different framework or rebuilding features.
- Inventory and preserve schemas/migrations, configuration, secret storage, URLs, content, release history, published policies/terms, effective versions/dates, acceptance records, and live behavior. Do not discard another agent's work, reset shared history, migrate databases, replace live policies, or activate production workflows as an adoption side effect.
- Merge unique local requirements into target instructions/private docs. Consolidate obsolete workflow rules while preserving useful knowledge. Use an owned isolated issue checkout under `standards/git-workflow.md`.

## Establish develop from current work

Skip this section when the project records the main-only exception in `standards/git-workflow.md`; `main` stays its working branch.

1. Fetch and compare actual branches and identify the current development state; the default branch may be stale. Record the source commit and where unfinished work will remain. For a live product, also identify the deployed version and production triggers; do not assume the branch tip equals the running version.
2. Follow the integration/release policy in `standards/git-workflow.md`. If `develop` is missing, establish it from the verified appropriate state with its tracked files and history. If it exists, reconcile through reviewed/tested integration; never reset it to force alignment. Preserve unfinished work on owned branches and coordinate retargeting of existing PRs rather than merging every branch.
3. Direct issue work and maintenance integration to `develop`; update obsolete instructions and development automation references. Inspect repository and hosting triggers before pushing. Creating a branch does not switch a deployment.
4. Follow `standards/project.md` for authorized development/test routing and optional staging. Verify the replacement preview and deployed commit before retiring an old preview. Preserve production routing and existing operational update settings. Branch transitions never relocate databases, uploads, hosted customer applications, or other runtime resources.
5. Record the final branches, routes/triggers, checks, and pending transition work in `docs/internal/`. Preserve `main`, its history, and any distinct deployed/unreleased states.

Before launch, preserve existing `main` history and deployed behavior. Continue implementation/testing through `develop`; changes to `main` require an authorized beta or public release under `standards/launch.md`. Existing landing pages and private betas retain their access settings until an authorized change.

For already-live products, preserve the current service and release baseline. If a transition cannot be isolated from production, pause that step with a brief recommendation while continuing independent work. Preserve tags, release notes, public docs, and changelog history. If a changelog is missing, draft from verified facts and future Unreleased entries; never invent history or treat adoption as a first launch. Subsequent release preparation follows `standards/launch.md`.

## WordPress, when applicable

- Complete required WordPress skills setup under the target's `standards/project.md`; use routing/triage and relevant specialist skills at their verified installed locations.
- Preserve core behavior, parent/child theme, plugins/custom plugins, hooks, shortcodes, blocks, page-builder content, and established Bootstrap/Tabler UI.
- Keep customizations in their supported locations; do not edit core/vendor/parent-theme files as a shortcut. Document existing modifications there and propose a separate migration.
- Enqueue scripts/styles through WordPress on relevant pages; avoid duplicate frameworks and CSS leaking between frontend, admin, and editor.
- Preserve the database, uploads/media, roles, settings, credentials, and paid-plugin licenses. Do not import development data into production or activate/deactivate plugins during adoption.
- Record PHP/WordPress checks and critical user journeys. Core/theme/plugin/dependency upgrades follow `standards/updates.md` as separate maintenance work.

## Migrate instructions, tracking, and docs

1. Inventory labels and Project statuses across all issues, including closed ones. Record the old-to-new mapping in the adoption issue, preserving comments, ownership, dependencies, and meaningful priority/type information.
2. Apply canonical labels and statuses under `standards/git-workflow.md`. Remove obsolete definitions only when replacement is authorized, after remapping issues and updating filters/automation. Helpers only create/update label definitions; they do not migrate issues.
3. Keep truly completed issues closed with only `COMPLETED`; never mark canceled work completed. Use `IN PROGRESS` without a stage label for building or with `testing` for verification and delivery, based on evidence. Started work that cannot continue keeps `IN PROGRESS` plus `stuck`; preserve types and whether testing was underway in comments.
4. Organize the entire target repository under the repository layout in `standards/project.md`. Follow Layout migration in `standards/documentation.md` for consolidation, required path exceptions and verification of the delivered tree. Include external wiki content and publishing jobs in the inventory. Preserve useful content and application release history before retiring sources.
5. Install applicable skills through the target agent's supported mechanism or retain a readable blueprint checkout. Verify discovery or explicit file access and record the locations in target `AGENTS.md`.
6. Complete compatible parts of `standards/project.md`; document deferred maintenance or deployment changes honestly. Verify links, tracking, and unchanged application behavior in a safe development/test environment. Report changes and remaining user actions briefly with direct links.
