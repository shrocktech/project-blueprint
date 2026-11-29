# Blueprint Repository Instructions

This repository maintains reusable project instructions. Read [README.md](README.md) for its layout and owner workflow. This root file governs blueprint maintenance; `template/AGENTS.md` is application payload. Edit its placeholders and guides as content rather than executing application setup here, except for rules explicitly adopted below.

Start sessions at the repository root and verify active instruction sources. Correct the session scope if a tool loads payload as maintenance guidance. This convention does not override nested-file discovery or precedence.

## Commands and verification

- No application installation, build, or runtime tests apply here.
- Review the diff and run `git diff --check` (or `git diff --cached --check`).
- Verify all relative Markdown links in both this repository and a copied `template/` directory.
- Update affected README graphics in the same issue as workflow changes.
- For skill edits, validate frontmatter and relevant references, and scan changed skills with SkillSpector under `template/standards/security.md`; verify that target-project filenames are not incorrectly resolved relative to the installed skill.
- For label-helper edits, preview with `pwsh -File scripts/setup-labels.ps1 -Repo OWNER/REPO -WhatIf` or `bash scripts/setup-labels.sh OWNER/REPO --dry-run` (requires jq). Resolve the target repository from the checkout, validate the helper, and verify authorized GitHub changes.

## Working rules

Use [template/standards/git-workflow.md](template/standards/git-workflow.md) for issues, tracking, live queues, and completion. This documentation repository uses only `main`: work in an owned isolated checkout or detached worktree based on `origin/main`, synchronize and verify, then push commits to `main` without force. Never create `develop` or publish additional branches here. Application branch and deployment rules belong to adopting projects. Questions and reviews do not start queue work.

At issue completion, flag the verified `main` commit for release review when it changes adoption, application layout, workflow, required tooling or skills. Choose the version by its impact on adopting projects. Use a major release when adoption requires a layout or workflow migration, a minor release for compatible guidance or skills, and a patch for corrections that require no migration. Batch related changes for release review. Publish a stable release from the reviewed commit only when the owner authorizes publication.

Use the 90% judgment guideline and autonomous-work boundaries in [template/AGENTS.md](template/AGENTS.md); it is not a measured probability. Follow [template/standards/security.md](template/standards/security.md) for credentials and data. Read other templates only when changing their subject matter.

Keep distributed files generic: no adopting-project personal, company, account, repository, or application identities. Use placeholders for project configuration, authority, and jurisdictions. Relevant third-party sources, packages, and skills may be named; citations do not authorize installation. Keep maintenance notes outside `template/`. Maintain consistent instructions, labels, and authorized autonomy. Verify integration into `main`, then close with only `COMPLETED`.

All blueprint requirements must support GitHub Free for public and private repositories. Never require a plan upgrade, billed usage, or public visibility; document verified free alternatives.

Write files and agent output as current instructions for a first-time reader. Keep files, issue results, commit subjects and summaries free of Blueprint revision narratives, compatibility notes and changelogs.

Prefer tightening existing text and removing duplication over adding sections. Keep each rule in one place with task-specific pointers. Add a guide only for a distinct purpose an existing guide cannot serve clearly; record that reason in the issue. Preserve required behavior when trimming.
