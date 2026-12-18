# Changelog

## 1.1.0 (2026-12-18) (mfelker fork)

### Added

- Separate implementation and verification statuses in all three commands. A requirement is `passed` only if a recorded result says so, and the source is cited
- Optional evidence sources: `research.md`, `results.md`, `decisions.md`, `quickstart.md`, `contracts/`, ADRs changed on the branch, and files named by the user
- Verification results, decisions, and known gaps and follow-ups in the generated PR description
- Best-effort check for secrets and private details in `generate`, with masked findings shown outside the PR text. All three commands redact such values in their output

### Changed

- Requirements keep their spec IDs and order, and each match gives its reason or is marked `uncertain`
- `generate` no longer ticks any boxes; requirements are listed with their statuses instead
- PR titles use `feat(003): ...` instead of `feat: ... (#003)`, and other generated text avoids accidental `#` links and `@` mentions
- `checklist` lists the spec's success criteria instead of fixed quality checks that did not come from the spec
- Spec artifacts are listed as paths instead of relative links

### Fixed

- The suggested `gh pr create` command uses `--body-file` and single quotes, so the shell cannot run text from the PR description
- `git log` no longer includes commits that are only on the base branch
- `summary` compares the branch with its base instead of showing only uncommitted changes
- A branch named by the user is now compared, instead of always using `HEAD`

## 1.0.1 (2026-12-17) (mfelker fork)

### Fixed

- Renamed commands from `speckit.pr.*` to `speckit.pr-bridge.*` to satisfy Spec Kit's extension namespace validation (upstream PR #2, fixes upstream issue #1)
- `extension.yml` `repository` now points at this fork
- README install instructions now include the required extension name and the correct repository URL (upstream issue #3)

## 1.0.0 (2026-04-10)

- Initial release
- Add `/speckit.pr.generate` command for auto-generating PR descriptions from spec artifacts
- Add `/speckit.pr.checklist` command for reviewer checklists mapped to spec requirements
- Add `/speckit.pr.summary` command for spec-vs-implementation change summaries
- Optional `after_implement` hook for auto-generating PR description after implementation
- Closes the SDD workflow loop: specify → plan → tasks → implement → PR
