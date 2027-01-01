# Beta and Launch Checklist

Use this checklist for private beta and public release under [phases.md](phases.md). Routine development and private beta do not require a customer changelog or public documentation site. Follow [git-workflow.md](git-workflow.md) and [documentation.md](documentation.md). Verify the candidate against the review requirements in [security.md](security.md#security-review) before admitting beta testers or releasing publicly.

For an already-live product, use this checklist for subsequent releases under [git-workflow.md](git-workflow.md). Preserve release history; adoption uses the `adopt-existing` skill and does not repeat first-launch setup.

Before every production promotion, apply the full [checks by phase](security.md#checks-by-phase) and [security review](security.md#security-review) to the exact release candidate, using the verified production baseline for [delegated review](git-workflow.md#delegated-code-review).

Before admitting beta testers or opening public access, monitor the deployed service's availability and application errors using existing authorized tooling. Send a harmless test alert through each configured path and confirm delivery to the responsible person or monitored destination. Record coverage, response ownership and verification evidence privately. Repeat the delivery test when routing or monitoring changes.

## Private beta

Run a private beta during `LAUNCH: prepare` only when the project wants invited-user feedback before opening; otherwise continue with launch preparation.

- Test critical journeys outside production first. Under [authorization](git-workflow.md#authorization), promote the tested candidate to `main` and the normal production address, enforcing invitation-only access server-side. Display beta status; verify access controls, [complete project recovery](security.md#local-development-secrets), and applicable notices before admitting testers. Staging remains optional under [project.md](project.md).
- Record invited scope, known limits, charges if any, and whether accounts/data persist or reset. Treat beta data as real; keep destructive, stress, and disposable-data tests outside production. Provide the instructions/support testers need without requiring a full public docs site.
- Turn feedback into issues: fix and retest launch blockers; put optional ideas in the backlog. Continue implementation on issue branches into `develop`, delivering beta fixes. Verify the final candidate before recommending launch.

## Prepare the first public launch

- **Release scope:** Record the launch issue, intended version, included features, known limitations, and verification results. Confirm authorization for production delivery and public opening; reuse existing explicit approvals.
- **Release testing:** Test the recorded candidate on `develop.<domain>` or an isolated candidate preview under [project.md](project.md), including critical journeys across [desktop, tablet, and mobile](../design/README.md#desktop-tablet-and-mobile), keeping it stable during final checks. Staging is optional; use `staging.<domain>` only if explicitly requested and active. Do not provision staging as a launch prerequisite. Verify that the authorized production deployment uses the tested candidate.
- **Security validation:** Link private evidence and apply the [security review requirements](security.md#security-review), including rechecks after beta fixes and offering changes.
- **Customer documentation:** Prepare the initial `docs/public/` set from reviewed technical docs: getting started, core tasks, and where to get help. Include installation or configuration instructions when relevant. Check that it describes the version being launched and contains no internal-only content.
- **Marketing and commercial consistency:** Under [offering.md](offering.md), verify landing pages, pricing pages, checkout, billing configuration, customer docs, and approved policies agree with the release. Confirm commercial decisions and test the advertised journey before activation. Repeat for each release affecting the offer.
- **Search visibility:** For public-facing sites, verify representative pages and applicable structured data under [search visibility](offering.md#search-visibility); record checks that require the published site for authorized post-release verification.
- **Customer terms and privacy:** Follow [legal.md](legal.md). Verify applicable policies in `docs/public/legal/` match the release, have authorized terms and effective dates, and are linked where needed. Test applicable notices, consent/acceptance, and privacy controls; exclude unfinished drafts. Required disclosures must be ready before the corresponding collection or transactions, including any pre-launch waitlist/beta.
- **Administrator documentation, when needed:** Prepare `docs/admin/` for the released administration tasks. Build its documentation separately from that folder, verify its links and intended access, and keep restricted pages/assets out of public output. Skip this set when the product needs no separate administrator guide.
- **Customer changelog:** Prepare `CHANGELOG.md` under [changelog rules](documentation.md#changelog) and publish its released entries at launch. Verify the version, release date, customer-readable summary, links and explicit publishing input; keep drafts and internal issue notes private.
- **Release record:** Prepare the initial versioned release and its notes. Once the approved, tested changes reach `main`, tag the exact release commit and publish the release record. Keep its version and summary consistent with the changelog.
- **Customer links:** Provide stable links to documentation, the changelog, and the release details from the website or app where appropriate. A single changelog page may also serve as the release-notes page. If GitHub releases are private, publish the customer-safe notes on the website or docs instead of sending customers to an inaccessible link.
- **Operational readiness:** Verify production configuration, the critical user journeys, and the deployment/rollback procedure. Verify the [complete recovery inventory and isolated restore evidence](security.md#local-development-secrets), including configuration, credentials, data, assets and external access; unresolved required recovery dependencies block readiness. Self-hosted applications complete the [edge protection checklist](edge-protection.md#per-app-checklist). Record project-specific checks in private `docs/internal/`.

## Go live and verify

Record the active and previous known-good release identifiers and verify rollback assets before [deployment cleanup](updates.md#storage-and-cleanup). Clean up staging files on failed attempts while preserving recovery material. Retire superseded artifacts only after verifying the deployed application's health and rollback path.

Deploy or verify the authorized candidate on `main`, open the approved customer access, and remove beta status. Publish matching customer docs and applicable policies from `docs/public/`, administrator docs from `docs/admin/` when applicable, and changelog. For a public site, confirm the live sitemap under [search visibility](offering.md#search-visibility). Verify critical live journeys and documentation links, including denial of unauthorized admin access. Keep internal docs private. Record the deployed version, documentation destinations, checks, and blockers in the launch issue before closing it. Lifecycle progression follows [phases.md](phases.md).

## After launch

Maintain the changelog and applicable customer/administrator documentation as specified in [documentation.md](documentation.md). Publish only released entries; keep `Unreleased` drafts out of customer-facing output. Each later release should have a version, date, relevant customer notes, and working links. Keep this checklist short and add project-specific steps only when needed.

## WordPress distribution

When delivering a theme or plugin ZIP, inspect the exact archive. Include the installable component, runtime dependencies, license and required distribution files. Exclude credentials (including encrypted environment files), private docs, working materials and development-only resources. Use the project's packaging process. [WP-CLI dist-archive](https://developer.wordpress.org/cli/commands/dist-archive/) supports a project-specific exclusion file. Install and activate that ZIP on a disposable WordPress site and exercise its primary behavior before distribution. Verify [license and directory requirements](legal.md#repository-license) for the intended channel.
