# Git and Issue Workflow

Apply during development and queue work, not merely because the user asks a question or requests a review. Follow [AGENTS.md](../AGENTS.md).

## Authorization

The owner directs [lifecycle transitions](phases.md). Updating `main`, tagging or publishing a release, and deploying to production require explicit release authority for that action. Obtain authorization for invitation-only beta and separately for public opening. Reuse approval within its recorded scope. Issue completion, passing checks, phase changes, maintenance and draft approvals grant no release authority. Clarify ambiguous requests before acting. Follow [launch.md](launch.md) for candidate checks and delivery.

**Production hotfixes.** Any developer working on the project can authorize and deliver a focused fix for an urgent defect in the deployed application, using the project's existing release access. Record this standing delegation once in the project facts and reuse it for each qualifying fix. Honor narrower local authority. Initial beta, public launch and unrelated changes follow the usual release rules.

Claim the issue and start the fix in an owned checkout from the verified deployed commit. Carry the fix into `develop` through normal integration. For production, select only the fix against the deployed baseline, run the [production candidate checks](launch.md) on that exact candidate, and deliver through the project's normal release mechanism. If production advances, reconcile and recheck the candidate. Verify the affected behavior in production and record the deployed revision and the corresponding fix on `develop` before closing.

## Status and labels

Verify repository, Issues, and Project access before development; create/link the Project if missing. During bootstrap, create/claim the setup issue, then establish needed label/status definitions before assigning them; preserve existing mappings. Use a board grouped by Status, with these four statuses in order and exactly one matching uppercase workflow label:

| Status / label | Color | Meaning |
| --- | --- | --- |
| `BACKLOG` | Dark gray | Future/unapproved work; do not implement. |
| `TO DO` | Blue | Approved work expected to be done. |
| `IN PROGRESS` | Yellow | Implementation underway, being verified, stuck, or ready to resume. |
| `COMPLETED` | Green | Closed as completed, verified and delivered. |

Match Project status colors to the nearest available palette color.

Project authorization is separate from repository authorization; inspect token scopes and account/organization permissions before attributing a failure to the plan. Synchronize through available tools during active work; background synchronization is optional. Report genuine missing access with exact setup steps, not a plan-upgrade request.

An `IN PROGRESS` issue carries at most one stage label:

| Stage label | Color | Meaning |
| --- | --- | --- |
| `testing` | Light blue | Built; verification, integration and delivery checks are underway. |
| `stuck` | Bright red | The agent cannot continue; the latest issue note says what it needs. |

Use `IN PROGRESS` without a stage label while building. Add `testing` when implementation is finished and verification, integration and delivery checks begin. Required fixes remove `testing`, then repeat verification. Verification means agent checks and automated checks; it adds no mandatory PR or human approval. Ordinary work targets development, with staging only if authorized and active; follow [project.md](project.md) for environments. Documentation-only work needs verified remote integration, not runtime deployment.

Pending checks keep `testing`; record the candidate, run links, and remaining checks in the issue. Recheck results during active work and queue refreshes; pending, skipped, or unavailable required checks are not passes. If progress requires a user answer, setup, or provider/dependency change, use the stuck flow below, even when discovered during testing.

Use `bug`, `feature`, and `enhancement` while useful. Optional backlog items use `BACKLOG` plus exactly one descriptive label:

| Label | Meaning |
| --- | --- |
| `idea` | Early thought worth exploring. |
| `suggestion` | Recommended improvement with a brief reason. |
| `proposal` | Developed recommendation with scope, benefits, effort, and a decision needed. |

Choose the best fit; replace rather than stack these labels as the item develops. None authorizes implementation. At completion remove every label except `COMPLETED`. Never mark canceled or unfinished issues completed.

## Stuck work

When work cannot continue, keep the issue open in the `IN PROGRESS` column with exactly `IN PROGRESS` and `stuck`; remove `testing` and type labels. Begin the issue note with who must act: the owner's decision or missing information, an owner-only setup action such as account verification, or a provider, service or dependency change that needs no owner action unless stated.

Try available APIs/tools and authorized autonomous actions first. Before removing labels, record whether testing was underway and the type labels in the issue comment; preserve the worktree. Continue independent work; otherwise leave a handoff and take other approved work. Avoid repeated unchanged retries or nudges. For multiple blockers, lead with the next dependency and briefly list the others; update the note as work advances.

After an answer or completed setup resolves all blockers, remove `stuck` and keep the issue open with only `IN PROGRESS` and matching Project status: ready to resume. Preserve removed labels in comments. Verify external dependencies; keep `stuck` while blocked. At task boundaries, read new comments and resume eligible owned work before new `TO DO` unless reprioritized. On resumption restore useful types, and `testing` where verification was underway; honor later user changes and ownership. Recheck external waits at task boundaries or through configured monitoring; label changes do not wake idle agents.

## Brief notes and proposals

For a requested guided review, use `issue-interview` at its recorded location: one question at a time with a recommendation and defer/answer-in-issue choices. Immediately comment each answer, apply the stuck/ready rules above, and verify labels/Project status before the next question. Never batch updates or start implementation queue work during the interview.

Keep notes to the problem, what was tried/submitted, and the smallest next action. Use verified direct setup/settings/request links; otherwise give the official entry page and exact navigation. Never put secrets or token-bearing URLs in notes.

For decisions or optional proposals, ask one brief question: **A — Recommended** with a short reason, then useful **B/C** alternatives and tradeoffs. Allow the user's own answer; during interviews always include the D/E choices in the interview skill. For setup, provide short numbered steps, exact controls, expected result, and what to report back. For submitted requests, give the reference/status and say when no user action is needed. Do not promise monitoring without an actual runner.

Proactively record worthwhile optional items as separate `BACKLOG` issues with the appropriate descriptive label above. Check for duplicates and link the originating issue and evidence; keep notes proportionate to the label and continue approved work. Do not disguise necessary safety/correctness blockers as optional items. On explicit approval or a user move to `TO DO`, synchronize status and remove all `idea`, `suggestion`, and `proposal` labels; discussion alone is not approval.

## Issue-first and live queue

Every development change needs an issue with outcome and acceptance criteria. Read its current body, all comments including edits, dependencies, and ownership when claiming/resuming, changing stages, and before integration. Keep one primary active task per agent; record ownership and set `IN PROGRESS` before editing. Put corrections on the current issue; capture separate user requests as `TO DO` and finish the current task unless reprioritized. Unapproved discoveries belong in `BACKLOG`.

During authorized implementation/queue work:

1. Fetch current Issues and Project statuses at session start/resumption, after each completed or stuck issue, and before selecting work. Read all result pages; a remembered starting list is not the queue.
2. Follow user priority, then eligible owned work (including pending `testing` checks and ready resumptions), then available `TO DO`. Recheck ownership/status before claiming. Reconcile clear status/label drift from the latest user action; do not guess approval from ambiguous mismatches.
3. Complete the task or mark it stuck, then fetch again. Include new tasks added during the session; do not ask to continue already approved work.
4. Before stopping for lack of work, fetch again and confirm no actionable `TO DO` or eligible owned work remains. Pending `testing` work needs a run/status handoff and an active session or verified runner for follow-up; never abandon it as done. Distinguish pending/stuck/other-agent work from an empty queue. Failed reads do not prove emptiness.

Honor an explicit stop, review-only scope, or execution limit. Preserve a handoff if unable to continue. Later work requires an active session or separately configured wakeup; these instructions do not install automation.

## Isolation, branches, and delivery

Use `issue branch → develop → main` in every lifecycle phase. `develop` integrates finished work; `main` holds the preserved baseline, then authorized private-beta and public production releases. Keep branches short-lived and never implement directly on shared branches. Beta releases and public opening follow [launch.md](launch.md).

**Main-only exception.** For an occasional very small project, the owner may choose `issue branch → main`. When the owner asks for it, apply it without further confirmation and record it in the project facts. `main` then takes the place of `develop` throughout these guides: issue branches start from `origin/main` and there is no `develop.<domain>`, so test locally or in a preview. Before launch, pushes to `main` follow the current phase's checks. Once the project is live, each verified push to `main` is a production release with its [candidate checks](launch.md), and the choice is standing release authority for tested issue work and routine maintenance updates. Beta and public opening still need their own authorization. Returning to the standard model is a recorded owner decision.

Default to verified direct integration from the owned issue worktree, without a pull request (PR) or separate reviewer. Use a PR only when the owner requests one or existing repository rules require it. Do not introduce mandatory PRs or human review gates during setup; preserve existing protections. Dependabot update PRs follow [updates.md](updates.md).

Inspect status and worktrees, fetch, and create an issue branch/worktree from `origin/develop` for routine work (use the deployed baseline for a [production hotfix](#authorization)):

```sh
git fetch origin
git worktree add ../worktrees/issue-<number> -b issue-<number> origin/develop
```

On Windows, prefer a linked worktree in a unique directory under the user’s temporary folder when an appropriate local repository exists. Substitute its absolute path in the example above. Record the owning repository, resolved path, parent and starting commit in private task notes for [checkout cleanup](#temporary-git-checkouts-on-windows). Keep generated test files outside the checkout when practical.

An existing isolated checkout/sandbox dedicated to this issue on its own branch satisfies the requirement; do not create redundant worktrees. Record the branch and location, verify ownership, and do all edits/tests/commits there. Never overwrite, stash, reset, or delete another agent's work. Dependabot's isolated PR branches are covered by [updates.md](updates.md); agent repairs still require owned isolation.

Before parallel work, record task boundaries, dependencies, and ownership in the issues. Coordinate overlapping changes; give shared schemas/migrations, interfaces, dependency manifests, and lockfiles one owner at a time. Other agents continue independent work; record handoffs before another agent edits the shared area.

Record and verify each active worktree's ports and test-resource identifiers. Isolate conflicting databases, storage, and services. With Docker, use a unique Compose project name and verify that explicit names, external volumes, bind mounts, and external services do not reconnect agents to shared mutable resources. If isolation is unavailable, serialize conflicting operations. Keep any setup scripts specific to the owning project.

Commit focused checkpoints with their tests, docs and issue reference. Keep inseparable changes together and checkpoints in the owned checkout until the candidate passes delivery checks.

Before completing:

1. Refresh the body and every comment, including edits. Reconcile each request, correction, and question with the latest user decisions. Implement/verify required work and answer questions; deferring required work needs explicit user instruction and a linked follow-up. Never silently omit or split required work merely to close the issue.
2. Verify acceptance criteria and changed behavior with relevant tests, build/lint/type checks; report skipped or failed checks honestly. If a required suite already fails on the base, record those failures in a tracking issue; until it is fixed, the gate is no new failures and every touched test passing, reported in those terms. Fix the suite before adding further check layers. Update affected docs under [documentation.md](documentation.md), or explain why none are needed.
3. Review staged scope/secrets and follow [secret scanning](security.md#secret-scanning) before commits and integration. Commit remaining changes with the issue reference, fetch current `develop`, and combine it with the issue branch in the owned checkout. Resolve conflicts, apply [delegated review scope](#delegated-code-review), and verify required checks on that exact candidate; record any documentation/comment-only exclusion.
4. Push the tested candidate directly to `develop` with a normal fast-forward push, or use the requested/required PR path. If `develop` advances or the push is rejected, refresh and revalidate before retrying. Never force-push shared history, bypass protections, or integrate an untested replacement. Confirm remote integration, required delivery checks, and current documentation. For application changes available for owner review, refresh and verify the local preview under [environment defaults](project.md#environment-defaults); report a blocker instead of presenting a stale preview as ready.
5. Post a brief result comment **on the issue**, covering changes, request/question outcomes, verification, docs, delivery, and commit links (PR links when used). Group related outcomes and link relevant comments; chat updates alone do not count. Read back the saved comment; a failed or unverified write blocks closure.
6. Refresh the body and all comments after posting the result. Resolve unaddressed new/edited input, repeat affected checks, update the result, and refresh again. Then set Project status and the only label to `COMPLETED`, and close as completed. Immediately verify state/labels/Project and reread body/comments; missed unresolved input requires reopening as `IN PROGRESS`, with `testing` or `stuck` where they apply, and continuing work. Automatic closing keywords/actions must not bypass these checks.

After verified integration and closure, remove your clean, completed worktree and its local and remote issue branches. Verify branch tips and merged PRs or equivalent integrated commits, including squash merges, before deletion; preserve unmerged changes, active or shared worktrees, default/integration branches, and any branch with a recorded continuing purpose. Inspect other stale branches and worktrees at task boundaries; remove only those verified integrated and safe to clean up, coordinating ownership before touching another agent's workspace. Prune stale references. Record justified exceptions and revisit them when their purpose ends.

See [experimental multi-agent mode](optional-tools.md#experimental-multi-agent-mode) for disposable evaluation of a shared preview and broker-managed branches.

### Temporary Git checkouts on Windows

After verified integration and closure, clean up only temporary checkouts created for this task. Preserve blocked work for handoff. Apply the branch checks above separately.

1. **Verify ownership and contents.** From outside the checkout, match its resolved absolute path, parent and repository to the recorded locations. Stop on unexpected links or junctions. Use `git -C <absolute-worktree-path>` with `worktree list --porcelain`, `status --porcelain --untracked-files=all --ignored`, `stash list` and `branch -avv`. Account for detached commits, unpublished work, active users and dependent worktrees. If a check fails or ownership is uncertain, preserve the checkout and report the path and reason.
2. **Linked worktree.** Run `git -C <owning-repository> worktree remove <absolute-worktree-path>` without force. Verify both that the directory is gone and that `git -C <owning-repository> worktree list --porcelain` no longer lists it. If removal fails, inspect the cause and preserve unresolved work.
3. **Standalone clone.** A hidden Git directory and read-only objects can interrupt recursive deletion. For a verified disposable clone, send only that exact folder to the Windows Recycle Bin. Verify that the original path is gone and that the bin contains a recoverable entry with the matching original location. If recycling is unavailable, leave the clone in place and report it. Never empty the bin, force deletion or weaken safety settings to finish cleanup.

## Delegated code review

From `DEVELOPMENT: security` onward, require full Open Code Review delegation before integration for application code, configuration, dependency, or build/deploy changes; during `planning` and `build` the agent reviews its own candidate under [checks by phase](security.md#checks-by-phase). Documentation-only and comment-only candidates use standard diff, link, secret, and applicable checks without OCR delegation; record that exclusion. Classify by effect, not file extension: executable changes embedded in documentation or directives are not comment-only work. Every production promotion, including private beta and later releases, still requires full release-candidate review. Use [verified tooling](project.md#open-code-review); no PR or extra human approval gate is required.

1. Fetch and record explicit baseline and candidate commit IDs: the integration target for issue delivery, or the verified production baseline for promotion (the preserved baseline for a first release). Run `ocr delegate preview --from <baseline> --to <candidate>`. Bare preview examines workspace changes and can miss committed release work. Check returned refs/merge base, reviewable files, and exclusions against the intended delivery; investigate unexpected omissions or divergent history.
2. Obtain matching rules with `ocr delegate rule <paths...>`, then review every selected file's diff and relevant surrounding code using those rules and project requirements. Follow the returned comparison metadata. Preview only selects scope; the host agent must perform the review. An empty or failed preview is not proof of a clean review; explain legitimate exclusions.
3. Validate findings against actual behavior. Fix confirmed correctness/security blockers and data-loss risks; document evidence for false positives and the disposition of other findings. Apply [security.md](security.md#security-review) for security risk acceptance and private reporting. Keep style-only suggestions non-blocking.
4. Record scope/commit IDs, coverage, findings, fixes, and review outcome in the issue, linking private evidence where needed. Re-review affected code and repeat relevant checks after fixes or candidate/baseline changes; unfinished or unavailable review is not a pass.
