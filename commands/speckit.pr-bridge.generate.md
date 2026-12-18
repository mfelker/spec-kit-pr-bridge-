---
description: "Generate a complete PR description with title, summary, and requirement status from spec artifacts"
---

# Generate PR Description

Generate a ready-to-paste pull request title and description from the feature's spec artifacts, recorded evidence and git changes.

## User Input

```text
$ARGUMENTS
```

You **MUST** consider the user input before proceeding (if not empty). The user may specify a feature branch (e.g., "003-user-auth"), a base branch (e.g., "main"), extra evidence files (e.g., "docs/test-report.md"), or formatting preferences (e.g., "compact", "detailed").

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

1. **Gather evidence**: Read the sources and git changes described above. Use `git diff --numstat` for line counts, and sort changed files into source, test, config and docs.

2. **Assess each requirement**: Give it an implementation status and a verification status.

3. **Write the PR title**: `{type}({feature-number}): {short description}`
   - Types: `feat`, `fix`, `refactor`, `docs`, `chore`
   - Example: `feat(003): add JWT authentication with login and signup`
   - If the feature has no number, leave out the parentheses

4. **Write the PR description**: Use this structure. Omit any section that has no source.

   ```markdown
   ## Summary

   {2-3 sentences from the purpose and user scenarios in spec.md}

   ## What Changed

   | Category | Files | Changes |
   |----------|-------|---------|
   | Source | {N} | +{additions} / -{deletions} |
   | Tests | {N} | +{additions} / -{deletions} |

   ## Spec Requirements

   - **FR-001**: {requirement}
     - Implementation: found → `src/auth/login.ts` (task T004 names this file)
     - Verification: passed (`results.md` line 12)
   - **FR-002**: {requirement}
     - Implementation: no matching change
     - Verification: no evidence found

   ## Implementation Approach

   {Brief technical summary from plan.md}

   ## Verification Results

   {Each recorded check with its status and source, including failed, waived and not-run checks}

   ## Decisions

   {Decisions from plan.md, research.md, decisions.md and ADRs, with reason, status if given, and source}

   ## Known Gaps and Follow-ups

   {Failed, waived and not-run checks; requirements that are partial, uncertain or have no matching change; requirements with no evidence found; follow-ups named in a source}

   ## Task Completion

   {Ticked tasks from tasks.md by phase, such as "Phase 1: 4 of 6 tasks ticked"}

   ## Tests Changed

   {Test files added or changed, and what they cover. Do not imply that they were run.}

   ## Spec Artifacts

   {Paths of the artifacts used, such as `specs/{feature}/spec.md`}
   ```

5. **Check for private details**: Check the added lines of `git diff {base}...{branch}` and your generated title and description for likely secrets and private details, as listed under Safe text.
   - Report the file, line number in the new version of the file, type and masked value. For generated text, give the section instead of file and line.
   - Never show a secret in full. Show at most its first 3 characters followed by `***`, and only `***` for a password.
   - Include possible false positives, such as `sha256` image digests, labelled as such. The user decides.

6. **Output**: Use this order, so that findings stay outside the text to be pasted. Put the description in a code block whose fence is longer than any fence inside it.

   `````markdown
   # Check Before You Post

   | Where | Type | Masked value | Note |
   |-------|------|--------------|------|
   | `config/app.yml` line 8 | Private IP address | `172***` | |

   {Or "Nothing found." Add any notes, such as uncommitted changes.}

   This is a best-effort check of the final diff. It does not replace a secret scanner, and it does not cover values that were committed and later removed but are still in the branch history.

   # PR Ready

   **Title**: {title}

   **Description**:

   ````markdown
   {description from step 4}
   ````

   ## How to Use

   1. Resolve the findings above.
   2. Save the description to a file outside the repository, such as `~/pr-body.md`.
   3. Create the PR on GitHub, or run this from the feature branch:

      ```bash
      gh pr create --base '{base}' --title '{title}' --body-file ~/pr-body.md
      ```
   `````

   In the command, keep the single quotes, write any `'` inside a value as `'\''`, and give the base without a remote prefix (`main`, not `origin/main`). Never suggest `--body` with the text inline: the shell would run any backticks or `$()` in it.

## Rules

- **Read-only** — never create or modify files, and never open a PR. Do not save the description or run the `gh` command; the user does both
- **Artifact-driven** — every section must trace to an artifact, a file the user named, or git data
- **No fabrication** — never invent requirements, changes, results or decisions
- **No ticked boxes** — never tick a checkbox, including one from a PR template. Leave that to the author
- **Respect conventions** — if the project has a PR template (`.github/PULL_REQUEST_TEMPLATE.md`), adapt the description to it, but keep the two statuses and the known gaps
