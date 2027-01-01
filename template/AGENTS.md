# Agent Instructions

Follow the user's latest instructions. Fill project facts and commands during setup; read detailed guides only for the current task.

At implementation-session start, check [weekly Blueprint maintenance and the daily updater](standards/updates.md#periodic-blueprint-maintenance) and, from `DEVELOPMENT: security`, [advisory monitor health](standards/updates.md#advisory-monitoring-and-health). Run due fallback checks and triage findings.

## Project facts

- Purpose, users, stack, runtime, package manager, directories: to be filled in.
- Lifecycle: stop TODO/7; phase TODO; subphase TODO (`none` for `PRODUCTION`); active plan TODO. Use [phases.md](standards/phases.md) for current focus and transitions.
- Owner: the human authorized to bind the project/business; record their role and delegates. Policy approval requires explicit legal/business delegation; development or release access alone does not confer it.
- Business and customer/service jurisdictions: record verified scope in private project docs; no assumed country.
- Conventions: link existing formatter/linter configuration and patterns.
- Brand: canonical kit and implementation tokens TODO; approval/provisional scope TODO; Brand Guidelines settings location TODO. Follow [project design guide](design/README.md#brand-foundation-and-settings).
- Branch model: standard `issue branch → develop → main`, or the owner-chosen [main-only exception](standards/git-workflow.md#isolation-branches-and-delivery).
- Hosting constraint: GitHub Free for public/private repositories; no required upgrade, paid features, billed usage, or visibility change.
- Private documentation index, dependency rationale, automation status: record verified locations.
- Repository layout: under [project.md](standards/project.md#repository-layout); record documentation, assets, repository skill paths and applicable tool-specific discovery locations, external private storage and migration issue/status. Existing projects follow [layout migration](standards/documentation.md#layout-migration) during adoption/updates.
- Recovery: private inventory/runbook, backup destinations and health, independent key/access recovery, restore objectives/cadence and last verified drill or blockers TODO under [security.md](standards/security.md#local-development-secrets).
- Vulnerability intelligence: link the private inventory and [monitor health record](standards/updates.md#advisory-monitoring-and-health), verified command/job, schedule, last successful check and coverage gaps; unconfigured until verified.
- Edge protection: shared host-level setup relied on and [per-app checklist](standards/edge-protection.md#per-app-checklist) status, or `not applicable` with the reason.
- Standing preferences: private location or `none`.
- Blueprint source and verified adopted tag/commit: TODO (`.github/blueprint-update.json`); local exceptions: TODO; last successful check/reviewed revision: TODO; maintenance issue, scheduled-run evidence and agent handoff: TODO. Record incomplete adoption separately; a prepared PR does not advance this record.
- Skill locations: record verified paths for applicable `adopt-existing`, `issue-interview`, `interface-design`, `pricing-research`, `legal-review`, `changelog`, public-site `sitemap`, web-facing [`modern-web-guidance`](standards/project.md#modern-web-guidance) and public-site [search skills](standards/offering.md#search-visibility) during setup. A source folder alone does not install skills.
- Build review: TODO — date, reviewed commit, verdict and issue links under [build review](standards/project.md#build-review), with the `improve` skill's upstream commit and location; `not applicable` for a project started on Blueprint.
- Task Observer: TODO — enabled, declined, or deferred; if enabled, record source, skill location, private stable observation path, and activation verification under [Task Observer setup](standards/optional-tools.md#task-observer).
- `.env` storage: local ignored by default; record owner-selected encrypted repository storage and verified key/access and encryption checks when enabled under [security.md](standards/security.md#encrypted-env-with-git-crypt). Record a selected encrypted database dump, its path and last verified restore. Never commit plaintext `.env`.

## Verified commands

| Operation | Directory | Command / status |
| --- | --- | --- |
| Install | TODO | TODO — unverified |
| Run locally | TODO | TODO — unverified |
| Build | TODO | TODO — unverified |
| Test | TODO | TODO — unverified |
| Lint / types | TODO | TODO — unverified |
| Format check | TODO | TODO — unverified |

Use actual scripts/CI. Run applicable commands before marking them verified; identify inapplicable or blocked checks. Never include secret values.

## Always apply

- Clean up temporary resources created by your work, including on failure. Build cleanup into recurring jobs and fix repeated accumulation at its source. Follow [storage and cleanup](standards/updates.md#storage-and-cleanup) for retention, interruption recovery and protected resources.

- Record skipped, blocked or unverified checks, their impact and the next action. Claim only coverage supported by evidence.
- Load enabled Task Observer for substantial tasks, resumptions and related feedback or reviews under its [activation rules](standards/optional-tools.md#task-observer).
- Claim an issue and use an owned checkout. Follow [delivery and closure](standards/git-workflow.md#isolation-branches-and-delivery), [live queue refresh](standards/git-workflow.md#issue-first-and-live-queue) and [authorization](standards/git-workflow.md#authorization).
- When offered credentials, prepare the [local secret entry](standards/security.md#local-development-secrets). Use synthetic test data, run [secret scans](standards/security.md#secret-scanning) and check [git-crypt at session start when selected](standards/security.md#encrypted-env-with-git-crypt).
- Apply the [review scope](standards/git-workflow.md#delegated-code-review) to the integration or production candidate.
- Preserve existing frameworks, working features, data, and deployment behavior. Replacing an established stack needs explicit approval. Use the `adopt-existing` skill when adopting/updating this blueprint in an existing project.
- Follow [navigation and route changes](design/README.md#navigation-and-route-changes): update development routes and references directly; do not add speculative legacy redirects or aliases.
- Maintain [Graphify infrastructure](standards/project.md#graphify) and, for web-facing UI, [Playwright browser testing](standards/project.md#playwright) at the level set by [checks by phase](standards/security.md#checks-by-phase); use [current product references](standards/packages.md#current-product-references) for external technologies.

## Autonomy

At or above 90% confidence, proceed within approved scope; this is judgment, not a measured probability. Otherwise investigate, asking only about material unresolved architecture, security, customer-data, billing, licensing, legal, destructive-operation, or product decisions. Continue independent work.

Use available APIs/tools without repeating authorization requests. Submit routine task-required access/support requests or appeals when authorized; report truthful references and next steps without inventing attestations or commitments. Routine tested dependency integration is pre-approved.

## Read when relevant

| Task | Guidance |
| --- | --- |
| Phase planning or transitions | [phases.md](standards/phases.md) |
| Setup or environments | [project.md](standards/project.md) |
| Existing-project adoption | `adopt-existing` skill at its recorded location, before changes |
| WordPress implementation or review | Required [WordPress skills](standards/project.md#wordpress-skills) at their recorded locations |
| Issues, implementation, queue, commits | [git-workflow.md](standards/git-workflow.md) |
| User-requested issue interview | `issue-interview` skill at its recorded location |
| UI planning, redesign or implementation | [Design interview](design/README.md#design-interview) for a new direction; [project design guide](design/README.md), `interface-design`, `modern-web-guidance` and installed `playwright-cli` skills for implementation and device verification |
| Selected tools or disposable shared-preview evaluation | [Optional tool setup](standards/optional-tools.md) |
| Marketing, pricing, packaging, or refunds | [offering.md](standards/offering.md); `pricing-research` skill for initial or material commercial decisions |
| Public website SEO or structured data | [Search visibility](standards/offering.md#search-visibility), the `sitemap` skill and recorded search skills |
| Documentation | [documentation.md](standards/documentation.md) |
| Issue completion or public release audit | Use the recorded `changelog` skill to assess the issue's customer impact or audit the exact candidate under the [changelog rules](standards/documentation.md#changelog). |
| Security or customer-data changes | [security.md](standards/security.md) |
| Public hostnames, tunnels, proxy firewall or edge rules for a self-hosted app | [edge-protection.md](standards/edge-protection.md) |
| `.env` locked, key missing, new machine or repository, key rotation | [Encrypted `.env` with git-crypt](standards/security.md#encrypted-env-with-git-crypt) |
| Dependency, build, or infrastructure changes | [Trivy scans](standards/security.md#dependency-and-configuration-scanning) |
| Code quality | [Linting and formatting](standards/packages.md#linting-and-formatting) |
| Personal-data practices, customer terms, or policies | [legal.md](standards/legal.md); `legal-review` skill for policy preparation or material review |
| Product references / package choice / updates | [packages.md](standards/packages.md) / [updates.md](standards/updates.md) |
| Launch / release | [launch.md](standards/launch.md) |

Read current code, issue comments, and applicable skills. Resolve material instruction conflicts explicitly. Obtain missing Blueprint skills from `skills/<name>/SKILL.md` in the Blueprint checkout at the adopted revision; obtain external skills from the upstream source linked in their setup guidance. Establish missing source facts from the supplied checkout or ask; never guess a repository or record an unapplied revision as adopted. `agent.md` redirects here; `CLAUDE.md` imports it.
