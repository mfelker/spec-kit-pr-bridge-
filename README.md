# spec-kit-pr-bridge

A [Spec Kit](https://github.com/github/spec-kit) extension that auto-generates pull request descriptions, reviewer checklists, and change summaries from spec artifacts — the missing final step in the SDD workflow.

## Problem

Spec Kit's workflow ends at implementation. After `/speckit.implement`, developers manually write PR descriptions from scratch — even though all the information already exists in spec.md, plan.md, and tasks.md:

- PR titles and descriptions are written from memory instead of spec artifacts
- Reviewers have no structured way to verify code against spec requirements
- Requirement traceability is lost between spec documents and the pull request
- Each PR takes 15-30 minutes of manual description writing
- No way to confirm whether the implementation matches the original spec intent

## Solution

The PR Bridge extension adds three commands that close the SDD loop:

| Command | Purpose | Modifies Files? |
|---------|---------|-----------------|
| `/speckit.pr-bridge.generate` | Generate a complete PR description with title, summary, and requirement status from spec artifacts | No — read-only |
| `/speckit.pr-bridge.checklist` | Generate a reviewer checklist that maps each spec requirement to its implementing files | No — read-only |
| `/speckit.pr-bridge.summary` | Generate a concise change summary comparing spec intent with actual implementation | No — read-only |

## Installation

> **Fork note:** This is a fork of [Quratulain-bilal/spec-kit-pr-bridge-](https://github.com/Quratulain-bilal/spec-kit-pr-bridge-).
> The upstream `v1.0.0` release can't be installed on current Spec Kit versions: it fails with
> `Validation Error: Command 'speckit.pr.generate' must use extension namespace 'pr-bridge'`
> (upstream issue #1). This fork merges upstream PR #2, which renames the commands to
> `speckit.pr-bridge.*`. Install this fork's `v1.1.0` release until upstream ships a fixed one.

From the root of a Spec Kit project (a directory containing `.specify/`):

```bash
specify extension add pr-bridge --from https://github.com/mfelker/spec-kit-pr-bridge-/archive/refs/tags/v1.1.0.zip
```

`specify` will warn that you're installing from a URL outside your trusted catalogs and ask you to confirm. Answer `y`.

The extension name (`pr-bridge`) is required before `--from` on older `specify` versions (upstream issue #3).

Or install from a local clone:

```bash
git clone https://github.com/mfelker/spec-kit-pr-bridge-.git
specify extension add --dev ./spec-kit-pr-bridge-
```

Verify:

```bash
specify extension list
```

### Command names by agent

The commands are registered as `speckit.pr-bridge.<command>`. Each agent integration renders
that name in its own format. Claude Code, for example, installs them as skills:

| Manifest name | Claude Code |
|---------------|-------------|
| `speckit.pr-bridge.generate` | `/speckit-pr-bridge-generate` |
| `speckit.pr-bridge.checklist` | `/speckit-pr-bridge-checklist` |
| `speckit.pr-bridge.summary` | `/speckit-pr-bridge-summary` |

> **Upgrading from upstream v1.0.0?** The commands were renamed from `speckit.pr.*` to `speckit.pr-bridge.*`.
> Update any scripts or habits that call the old names.

## How It Works

### The Missing Step

```
/speckit.specify    → spec.md      What to build
/speckit.plan       → plan.md      How to build it
/speckit.tasks      → tasks.md     Step-by-step tasks
/speckit.implement  → code         Build it
                    → ???          Tell reviewers what you built

/speckit.pr-bridge.generate → PR description   ← PR Bridge fills this gap
```

### What Gets Generated

**`/speckit.pr-bridge.generate`** reads all spec artifacts and git changes to produce:

```markdown
## Summary

JWT-based authentication with login, signup, and token refresh
endpoints — per spec 003-user-auth.

## What Changed

| Category | Files | Changes |
|----------|-------|---------|
| Source   | 5     | +320 / -12 |
| Tests    | 3     | +180 / -0  |
| Config   | 1     | +8 / -0    |

## Spec Requirements

- **FR-001**: Users can sign up with email and password
  - Implementation: found → `src/auth/signup.ts` (task T004 names this file)
  - Verification: passed (`results.md` line 8)
- **FR-002**: Login responds within 200 ms
  - Implementation: found → `src/auth/login.ts` (task T006 names this file)
  - Verification: waived (`decisions.md` line 5: no load-test environment yet)
- **FR-003**: Login attempts are rate limited
  - Implementation: no matching change
  - Verification: no evidence found

## Known Gaps and Follow-ups

- FR-002: waived; measure once a load-test environment exists
- FR-003: no matching change

## Task Completion

- Phase 1: 6 of 6 tasks ticked
- Phase 2: 7 of 8 tasks ticked
```

**`/speckit.pr-bridge.checklist`** gives reviewers a requirement-traced review path:

```markdown
## Review Checklist

### Spec Requirements
- [ ] **FR-001**: Users can sign up with email and password
  - Implementation: found → `src/auth/signup.ts` (L12-L28; task T004 names this file)
  - Verification: passed (`results.md` line 8)
  - Tests: `src/auth/signup.test.ts`
  - Review: Check that invalid email addresses are rejected

### Decisions
- [ ] JWT uses RS256 signing (`plan.md` line 20)
```

**`/speckit.pr-bridge.summary`** compares intent vs reality:

```markdown
## Alignment

| Requirement | Implementation | Verification | Notes |
|-------------|----------------|--------------|-------|
| FR-001: User signup | found | passed | `results.md` line 8 |
| FR-002: Login speed | found | waived | `decisions.md` line 5 |
| FR-003: Rate limiting | no matching change | no evidence found | — |
```

### Implementation and Verification

All three commands report two separate statuses for each requirement, in spec order and using the spec's own IDs when it has them.

| Implementation | Meaning |
|----------------|---------|
| found | Changed files match the requirement. This does not mean it works. |
| partial | Changed files match only part of it |
| uncertain | The link is a guess, or nothing addresses the requirement directly |
| no matching change | Nothing on the branch matches |

| Verification | Meaning |
|--------------|---------|
| passed | A recorded result says the check passed |
| failed | A recorded result says it failed |
| waived | A recorded decision accepts going without the check |
| not run | A source says the check was not run or is still to do |
| no evidence found | None of the above |

Each status cites its source. A test file or a ticked task does not count as a pass.

### Evidence Files

Only `spec.md` is required. The commands also use these when they exist:

- In the feature directory: `plan.md`, `tasks.md`, `research.md`, `results.md`, `decisions.md`, `quickstart.md`, `contracts/`, `bugs/*.md`
- Architecture decision records (ADRs) added or changed on the branch
- Files you name, such as `/speckit.pr-bridge.generate use docs/test-report.md`

To have a check reported as passed, record its outcome, for example in `results.md`: `FR-001: passed, 2026-01-15, 12 of 12 signup tests`.

### Private Details Check

Before the PR text, `generate` lists likely secrets and private details found in the branch's added lines and in the generated text, with values masked. You decide which are false positives. All three commands write `[redacted]` in place of such values in their output.

This is a best-effort check by an AI model, not a replacement for a secret scanner. It does not cover values that were committed and later removed but are still in the branch history.

## Workflow

```
/speckit.specify                     ← Define the feature
       │
       ▼
/speckit.plan                        ← Plan the implementation
       │
       ▼
/speckit.tasks                       ← Generate task list
       │
       ▼
/speckit.implement                   ← Build it
       │
       ▼
/speckit.pr-bridge.generate                 ← Generate PR description
/speckit.pr-bridge.checklist                ← Generate reviewer checklist
/speckit.pr-bridge.summary                  ← Generate change summary
       │
       ▼
Create PR with ready-to-paste content
```

## Commands

### `/speckit.pr-bridge.generate`

Produces a complete PR body from spec artifacts and git diff:

- **Private details check**: Findings to review, shown before the PR text and outside it
- **Title**: Conventional format with the feature number, such as `feat(003): add JWT authentication`
- **Summary**: Extracted from spec.md purpose and scenarios
- **What Changed**: File categories with addition/deletion counts
- **Spec Requirements**: Implementation and verification status of each requirement, with reasons and sources
- **Verification Results**: Recorded checks, including failed, waived and not-run ones
- **Decisions**: From the plan, decision files and ADRs
- **Known Gaps and Follow-ups**: What is missing, failed, waived or has no evidence
- **Task Completion**: Progress from tasks.md by phase
- **Tests Changed**: Test files added or changed, without implying that they were run
- **Spec Artifacts**: Paths of the source documents

Sections with no source are left out. The suggested `gh pr create` command uses `--body-file`, so the shell cannot run anything in the PR text. You save that file yourself, outside the repository.

### `/speckit.pr-bridge.checklist`

Produces a reviewer-focused checklist:

- Maps every spec requirement to its implementing files and line ranges
- Reports implementation and verification separately
- Lists decisions to validate, with their sources
- Flags requirements with no matching tests
- Flags requirements with no matching code changes
- Includes the spec's success criteria
- Leaves every box empty for the reviewer

### `/speckit.pr-bridge.summary`

Produces a stakeholder-friendly change summary:

- Compares spec intent with actual implementation and recorded verification
- Reports alignment, deviations, and gaps
- Includes scope metrics (requirement statuses, tasks, files)
- Lists known gaps and follow-ups
- Supports audience targeting (product manager, tech lead, etc.)

## Hooks

The extension registers an optional hook:

- **after_implement**: Offers to generate a PR description after implementation is complete

## Design Decisions

- **All commands are read-only** — never creates or pushes PRs directly, only generates text
- **Artifact-driven** — every PR section traces to a specific spec artifact or git data
- **Graceful degradation** — works with just spec.md if the other files are missing
- **Evidence before claims** — a requirement is passed only if a recorded result says so
- **Gap detection** — flags requirements with no matching change or no evidence
- **Template-aware** — adapts to `.github/PULL_REQUEST_TEMPLATE.md` if one exists
- **No opinions** — reports facts from artifacts and code, never adds subjective judgments

## Requirements

- Spec Kit >= 0.4.0
- Git >= 2.0.0

## License

MIT
