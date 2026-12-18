---
description: "Generate a reviewer checklist that maps each spec requirement to its implementing files"
---

# PR Review Checklist

Generate a checklist for pull request reviewers. It maps each spec requirement to the files that implement it and to any recorded evidence that it works.

## User Input

```text
$ARGUMENTS
```

You **MUST** consider the user input before proceeding (if not empty). The user may specify a feature name, branch, extra evidence files, or a specific format (e.g., "compact", "grouped-by-file").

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

1. **Gather evidence**: Read the sources and git changes described above. From the spec, also note acceptance criteria, edge cases, success criteria and assumptions.

2. **Assess each requirement**: Give it an implementation status and a verification status. Note line ranges and related test files.

3. **Generate the checklist**: Use this structure. Omit any section that has no source.

   ```markdown
   # Review Checklist: {Feature Name}

   ## Spec Requirements

   - [ ] **FR-001**: {requirement}
     - **Implementation**: found → `src/auth/login.ts` (L12-L45; task T004 names this file)
     - **Verification**: passed (`results.md` line 12)
     - **Tests**: `src/auth/login.test.ts`
     - **Review**: {What the reviewer should check}

   - [ ] **FR-002**: {requirement}
     - **Implementation**: no matching change
     - **Verification**: no evidence found
     - **Tests**: none found
     - **Review**: {What the reviewer should check}

   ## Decisions

   - [ ] {Decision to validate, with its source}

   ## Success Criteria

   - [ ] {Criterion from spec.md, with its verification status and source}

   ## Known Gaps and Follow-ups

   - {Failed, waived and not-run checks; requirements that are partial, uncertain or have no matching change; requirements with no evidence found; requirements with no test file; follow-ups named in a source}
   ```

4. **Output**: Give any notes for the user first, then the checklist, ready to paste into a PR comment.

## Rules

- **Read-only** — never create or modify files, and never open a PR
- **No ticked boxes** — leave every box empty. The reviewer ticks it after checking
- **Requirement-driven** — every item must trace to a spec requirement, decision or success criterion
- **File-specific** — give exact file paths, and line ranges where the implementation lives
- **Reviewer-friendly** — say what to look for
- **No opinions** — report what the sources say and what the code does, without quality judgments
