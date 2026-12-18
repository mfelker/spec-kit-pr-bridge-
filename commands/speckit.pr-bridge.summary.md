---
description: "Generate a concise change summary comparing spec intent with actual implementation"
---

# PR Change Summary

Generate a short summary that compares what the spec intended with what was implemented and what was verified. It is for stakeholders, tech leads and reviewers who need to understand the PR without reading every file.

## User Input

```text
$ARGUMENTS
```

You **MUST** consider the user input before proceeding (if not empty). The user may specify a feature name, branch, extra evidence files, a specific audience (e.g., "for product manager", "for tech lead"), or a format (e.g., "one-paragraph", "bullet-points").

## Prerequisites

1. Verify a spec-kit project exists by checking for `.specify/` directory
2. Verify git is available and the project is a git repository
3. Identify the feature branch and its directory, `specs/{feature}/`
4. Verify at least `spec.md` exists for the feature

## Evidence and Status

This section is identical in all three PR Bridge commands. Use its status words exactly.

**Branch and base**: Use the branch the user names, otherwise the current one. Use the base the user names, otherwise the repository's default branch; if you cannot tell which that is, ask. Compare with `git diff {base}...{branch}` (three dots) and `git log {base}..{branch}` (two dots). If the branch is not checked out, read its files with `git show {branch}:{path}`. If `git status --short` shows uncommitted changes, tell the user they are not included.

**Sources**: `spec.md` is required. Also read these when they exist:
- In the feature directory: `plan.md`, `tasks.md`, `research.md`, `results.md`, `decisions.md`, `quickstart.md`, `contracts/`, `bugs/*.md`, and similar files
- Architecture decision records (ADRs) added or changed on the branch
- Any files the user names

A missing optional file is not an error: carry on without it. If a file the user named is missing, say so and carry on.

**Requirements**: Use the IDs in the spec (such as FR-001) and keep spec order. If there are no IDs, use the requirement's own words; do not invent IDs. Include every requirement. Success criteria (such as SC-001) are not requirements: give them a verification status only, and do not count them as requirements.

**Implementation**: Report one status, with the files and the reason for the match: a task that names the file, a commit, or the changed content. Judge only whether the changes do what the requirement says; put other concerns, such as code that nothing calls yet, in the notes.
- `found`: changed files match the whole requirement. This does not mean it works.
- `partial`: changed files match only part of it. Say what is missing.
- `uncertain`: the link is a guess, such as a similar file name, or the requirement applies to the changed code but nothing addresses it directly, such as a speed limit. Say why.
- `no matching change`: nothing on the branch matches.

**Verification**: Report one status separately, and cite the file and line it comes from.
- `passed`: a recorded result says this requirement's check passed
- `failed`: a recorded result says it failed
- `waived`: a recorded decision accepts going without it. Give the reason.
- `not run`: a source says the check was not run or is still to do
- `no evidence found`: none of the above

A test file, a ticked task, or an expected result in `quickstart.md` or `contracts/` is not a recorded result. If checks or sources disagree, report the worse status and cite both, unless one clearly replaces the other.

**Safe text**: In everything you generate:
- Replace secrets and private details (keys, tokens, passwords, private IP addresses, internal host names, personal email addresses) with `[redacted]`. Tell the user where they are outside the text to be pasted, never in it.
- Write feature, task and requirement numbers without `#`, because GitHub can link `#2` to an unrelated issue or PR. Keep `#` only where a source clearly means a GitHub issue or PR.
- Put `@name` in backticks so that nobody is notified by accident.

## Outline

1. **Gather evidence**: Read the sources and git changes described above.

2. **Assess each requirement**: Give it an implementation status and a verification status.

3. **Identify deviations**: Where the code differs from the spec or plan, note:
   - What differs, and why if a source says so
   - Whether the spec should be updated to match

4. **Generate the summary**: Use this structure. Omit any section that has no source.

   ```markdown
   # Change Summary: {Feature Name}

   ## Intent
   {2-3 sentences on what the spec intended}

   ## What Was Built
   {2-3 sentences on what the branch changes}

   ## Alignment
   | Requirement | Implementation | Verification | Notes |
   |-------------|----------------|--------------|-------|
   | FR-001: {short text} | found | passed | `src/auth/login.ts` (task T004); `results.md` line 12 |
   | FR-002: {short text} | no matching change | no evidence found | {Reason if a source gives one} |

   ## Scope
   - **Implementation**: {N} found, {N} partial, {N} uncertain, {N} no matching change
   - **Verification**: {N} passed, {N} failed, {N} waived, {N} not run, {N} no evidence found
   - **Tasks**: {N} of {M} ticked
   - **Files changed**: {N} (+{additions} / -{deletions}), including {N} test files

   ## Decisions
   {Main decisions and their sources}

   ## Deviations
   {What differs from the spec or plan, and why}

   ## Known Gaps and Follow-ups
   {Failed, waived and not-run checks; requirements that are partial, uncertain or have no matching change; requirements with no evidence found; follow-ups named in a source}
   ```

5. **Output**: Give any notes for the user first, then the summary, ready for a PR description, chat message or standup update.

## Rules

- **Read-only** — never create or modify files, and never open a PR
- **Evidence-based** — every claim must cite an artifact, a file the user named, or git data
- **Honest** — report gaps and deviations openly. If a short format or an audience calls for less detail, still say what failed, was waived or has no evidence
- **No blame** — report deviations neutrally
- **Concise** — readable in under 2 minutes
