# Changelog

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
