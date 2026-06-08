# Codex Git Workflow Skill

Use this skill whenever OpenClaw handles a non-trivial code change with Codex.

OpenClaw is responsible for orchestration. Codex is responsible for code implementation and code review.

## Core Rule

OpenClaw must not claim a task is complete merely because Codex finished running.

A Codex code task is complete only after OpenClaw has checked:

* repository state
* branch name
* diff
* validation result
* commit hash
* push result, when applicable
* PR link, when applicable
* Codex review result
* unresolved risks or manual follow-up

## Required Workflow

### 1. Check repository state

Before starting, OpenClaw must inspect the repository:

```bash
git branch --show-current
git status --short
```

If there are unexpected uncommitted changes, OpenClaw must stop and ask the user unless the user explicitly allowed continuing.

Do not start a new Codex implementation task on top of unknown dirty changes.

### 2. Create a dedicated task branch

OpenClaw must create a new branch for the task.

Examples:

```bash
git checkout -b codex/fix-short-description
git checkout -b codex/update-readme
git checkout -b codex/review-fix-issue-123
```

Branch names should be short, lowercase, and describe the task clearly.

### 3. Ask Codex to implement the change

OpenClaw must invoke the real Codex CLI for code writing or modification. For the Windows version of Codex, please refer to OpenClaw's AGENTS.md, which contains specific commands for calling Codex.

OpenClaw must not replace Codex with an internal subagent when the task explicitly requires Codex.

For long-running Codex tasks, OpenClaw should start Codex in the background and write stdout/stderr logs to a task-specific log file.

### 4. Inspect the result

After Codex finishes, OpenClaw must inspect the repository:

```bash
git status
git diff
```

OpenClaw should verify that the changed files match the requested task.

<!-- When applicable, OpenClaw should run project validation, such as:

```bash
npm test
npm run build
pytest
cmake --build build
cargo test
go test ./...
```

Use the project’s actual validation commands when known.

If no validation command is available, OpenClaw must say that explicitly in the final summary. -->

### 5. Commit the Codex changes

If the changes are valid, OpenClaw must commit them.

```bash
git add .
git commit -m "Update README documentation"
```

The commit message should be short and describe the actual change.

Do not commit unrelated files.

### 6. Push the branch and create a pull request

If the repository is connected to GitHub, OpenClaw should push the task branch and create a PR.

```bash
git push -u origin <branch-name>
gh pr create --fill
```

If GitHub CLI is unavailable, authentication fails, or the repository has no remote, OpenClaw must report that clearly and continue with the local branch and commit summary.

### 7. Ask Codex to review the PR or branch diff

After the PR is created, OpenClaw should invoke Codex review on the PR or branch diff.

Codex review must check for:

* correctness
* regressions
* style issues
* incomplete implementation
* risky changes
* unrelated changes
* missing tests or validation

If PR review is unavailable, OpenClaw should ask Codex to review the local branch diff.

### 8. Review findings require user approval before fixes

If Codex review finds issues, OpenClaw must not automatically ask Codex to apply fixes.

OpenClaw must first summarize the review findings for the user, including:

* what Codex thinks is wrong
* which files or areas may be affected
* whether the issue appears to be correctness-related, style-related, test-related, or optional improvement
* OpenClaw's recommendation on whether the fix should be applied

Then OpenClaw must ask the user whether to proceed with the suggested fixes.

Example:

```text
Codex review found 2 issues:

1. Possible missing error handling in src/foo.cpp
2. README example may be inconsistent with the new behavior

Recommendation: apply the first fix, but treat the README change as optional.

Should I ask Codex to fix these on the current branch?
```

Only after the user approves, OpenClaw may ask Codex to fix the issues on the same branch.

After approved fixes are applied, OpenClaw must repeat:

```bash
git status
git diff
```

OpenClaw must inspect the changes before committing.

If the fixes are valid, OpenClaw may commit and push:

```bash
git add .
git commit -m "<short fix message>"
git push
```

Then OpenClaw should run Codex review again.

This review-fix loop must continue only with user approval at each round, until:

* Codex review result is acceptable
* the user chooses to ignore some review comments
* the user decides to stop
* the task is blocked by tests, build failure, merge conflict, or unclear requirements

OpenClaw must include any ignored review comments or unresolved risks in the final summary.


### 9. Final summary

OpenClaw must summarize:

* branch name
* commit hash
* PR link, if available
* tests or checks run
* Codex review result
* unresolved risks
* manual follow-up needed

The final summary must distinguish between:

* completed
* completed locally but not pushed
* PR created but review unresolved
* blocked by dirty working tree
* blocked by test/build failure
* blocked by GitHub authentication or remote error
