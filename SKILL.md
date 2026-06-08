---
name: codex-git-workflow
description: Use when OpenClaw must invoke Codex for non-trivial code changes, reviews, or repository modifications, especially on Windows nodes with prompt-file, background-run, and cross-shell execution constraints.
---

# Codex Task Workflow Skill

Use this skill whenever OpenClaw handles a non-trivial code change with Codex.

This skill combines:

* Git branch workflow
* Codex implementation workflow
* Windows Node Codex execution rules
* background logging and polling
* validation and commit workflow
* PR creation
* Codex review
* human approval before review fixes

OpenClaw is the orchestrator.

Codex CLI is the implementation and review agent.

OpenClaw must invoke the real `codex` CLI binary when the user explicitly asks to use Codex.

OpenClaw must not replace Codex with an internal subagent or perform the coding task itself.

---

## 1. Trigger conditions

Use this skill for non-trivial code changes, including:

* source code changes
* test changes
* build or CI configuration changes
* multi-file documentation changes
* bug fixes
* feature implementation
* refactoring
* repository-level analysis followed by modification
* any task where the user explicitly asks Codex to implement, modify, fix, or review code

For trivial read-only questions, this skill is not required.

---

## 2. Role split

OpenClaw is responsible for:

* deciding the workflow
* checking repository status
* preparing prompts
* starting Codex CLI
* reading Codex logs
* polling task completion
* inspecting repository changes
* checking validation results
* committing changes
* pushing branches
* creating PRs
* summarizing final status

Codex CLI is responsible for:

* code writing
* code review
* bug fixing
* repository-level analysis
* test-driven implementation when applicable

OpenClaw must not claim a task is complete merely because Codex finished running.

A task is complete only after branch state, diff, validation result, commit, PR, and review status have been checked and summarized.

---

## 3. Repository path rule

Do not hardcode project paths such as:

```powershell
E:\leecode
```

OpenClaw must determine the repository root dynamically.

Preferred order:

1. Use `$env:OPENCLAW_REPO` if it is set.
2. Otherwise use `git rev-parse --show-toplevel`.
3. Otherwise use the current working directory.

PowerShell pattern:

```powershell
$repo = $env:OPENCLAW_REPO

if ([string]::IsNullOrWhiteSpace($repo)) {
  $repo = git rev-parse --show-toplevel 2>$null
}

if ([string]::IsNullOrWhiteSpace($repo)) {
  $repo = (Get-Location).Path
}

$repo = (Resolve-Path -LiteralPath $repo).Path
Set-Location -LiteralPath $repo
```

---

## 4. Check repository state before starting

Before starting a Codex implementation task, OpenClaw must inspect the repository:

```bash
git branch --show-current
git status --short
```

If there are unexpected uncommitted changes, OpenClaw must stop and ask the user unless the user explicitly allowed continuing.

Do not start a new Codex implementation task on top of unknown dirty changes.

Ignored temporary files must not be treated as project changes.

---

## 5. Create a dedicated task branch

For non-trivial code changes, OpenClaw must create a dedicated branch.

Example branch names:

```bash
git checkout -b codex/fix-short-description
git checkout -b codex/update-readme
git checkout -b codex/review-fix-issue-123
```

Branch names should be:

* short
* lowercase
* task-specific
* prefixed with `codex/`

Do not modify the main branch directly for non-trivial Codex tasks.

---

## 6. Windows Node PowerShell rules

When running on a Windows Node, OpenClaw must use PowerShell as the command shell for Codex-related tasks.

Use:

```powershell
powershell.exe -NoProfile -ExecutionPolicy Bypass -Command "<script body>"
```

OpenClaw must follow these hard rules:

* use `Set-Location -LiteralPath $repo`, not `cd /d`
* create prompt files directly inside the Windows repository
* use an explicit UTF-8 write method for prompt files
* do not use `cmd.exe` for prompt creation or prompt copying
* do not use `type`, `more`, or other `cmd.exe` text commands to preview prompt files
* do not use PowerShell pipelines in Windows Node remote exec command strings unless unavoidable
* do not mix WSL prompt files with Windows repository paths unless the user explicitly requests it

Do not rely on console encoding settings such as:

```powershell
[Console]::OutputEncoding = [System.Text.Encoding]::UTF8
```

This may fail in Constrained Language Mode and does not guarantee prompt file correctness.

If console code page setup is needed, prefer:

```powershell
chcp 65001 > $null
```

Prompt correctness must come from explicit UTF-8 file I/O, not from terminal settings.

Windows Node remote exec may parse shell metacharacters before PowerShell receives the command body.

Treat these as high-risk inside remote exec command strings:

* `|`
* `>`
* `<`
* `&`

Prefer simple statements and direct assignments over shell-style composition.

For Windows Node, the most stable split is:

* use PowerShell for Base64 prompt-file creation
* use `cmd.exe` redirection for feeding the prompt file into `codex exec`

Codex temporary files must live inside the Windows repository:

```text
<repo>\.clawdbot\prompts\
<repo>\.clawdbot\logs\
```


## 7. Codex prompt creation and passing rule

On Windows Node, OpenClaw must use one allowed prompt path only:

1. create the prompt file inside `<repo>\.clawdbot\prompts\`
2. write it with explicit UTF-8 bytes
3. invoke `codex exec` by redirecting the prompt file with `cmd.exe`
4. keep prompt transport byte-stable end to end

For Windows Node production use, OpenClaw should treat this as the default path:

* Base64 UTF-8 payload
* `[System.IO.File]::WriteAllBytes(...)`
* `cmd /d` plus `< prompt.txt` redirection into `codex exec`

If the Windows exec layer returns an error such as:

```text
Command denied by exec policy: Shell wrapper payload was empty
```

OpenClaw must treat that as a wrapper-construction failure, not as a Codex failure and not as a prompt-encoding verdict.

In that case OpenClaw must:

1. stop the current attempt
2. rebuild the PowerShell wrapper payload so the script body is non-empty
3. verify the final wrapper command string before invoking the Windows node again
4. retry with the same PowerShell-based flow

OpenClaw must not fall back to `type` or raw command-line prompt arguments after this error.

OpenClaw must also avoid PowerShell pipeline-based helper patterns in remote exec payloads when a direct statement can do the same job.

Do not pass natural language prompts directly as command-line arguments to `codex exec`.

Do not use:

```powershell
codex exec "Read easywrong.py and analyze the bug."
```

Do not use:

```powershell
codex exec Read easywrong.py and analyze the bug.
```

These forms may be broken by the Windows command layer and often fail with:

```text
unexpected argument 'easywrong.py' found
unrecognized subcommand 'the'
input is not valid UTF-8
```

Recommended production pattern:

```powershell
$promptFile = Join-Path $promptDir ($taskId + '.txt')
$promptBase64 = '<base64-encoded UTF-8 prompt text>'
$promptBytes = [Convert]::FromBase64String($promptBase64)
[System.IO.File]::WriteAllBytes($promptFile, $promptBytes)
```

Then invoke Codex with `cmd.exe` redirection:

```cmd
cd /d E:\repo && codex exec -C E:\repo - < .clawdbot\prompts\task.txt 2>&1
```

This avoids the unstable `PowerShell -Command ... | codex exec ...` path in Windows remote exec.

PowerShell here-string plus `Set-Content -Encoding utf8` may be used only for simple local tests with short ASCII or short single-language text.

Do not use here-string prompt creation as the default Windows Node production path.

Simple test-only pattern:

```powershell
$promptFile = Join-Path $promptDir ($taskId + '.txt')

Set-Content -LiteralPath $promptFile -Encoding utf8 -Value @'
<put the full Codex prompt here>
'@

$promptText = Get-Content -Raw -Encoding UTF8 -LiteralPath $promptFile
$promptText
```

This restriction is especially important when the prompt contains Chinese, Markdown, code blocks, shell commands, quotes, backticks, or multiline text.

In the `cmd.exe` execution form, the final `-` is still required. It tells `codex exec` to read the prompt from stdin.

For long-running tasks, this redirected-stdin pattern must be used inside the background runner script, not directly in a blocking node exec call.

OpenClaw may verify the prompt file before starting Codex when encoding problems are suspected:

```powershell
Get-Content -Raw -Encoding UTF8 -LiteralPath $promptFile | Select-Object -First 1
```

Do not use:

```cmd
cd /d E:\repo && type .clawdbot\prompts\task.txt
```

`type` is a `cmd.exe` text display command and may use a different code path than the intended UTF-8 prompt transport path.

Do not use:

```powershell
New-Item -ItemType Directory -Force -Path $promptDir | Out-Null
```

In Windows Node remote exec, the outer execution layer may parse `|` before PowerShell handles it, causing `Out-Null` to be treated as a separate command.

Use one of these instead:

```powershell
$null = New-Item -ItemType Directory -Force -Path $promptDir
```

```powershell
[void](New-Item -ItemType Directory -Force -Path $promptDir)
```

If the prompt preview is garbled, or if the Windows exec layer shows unstable parsing around PowerShell here-string content, OpenClaw must stop and recreate the prompt file using the default Base64 UTF-8 pattern.

If Codex can correctly consume the prompt file through `cmd.exe` redirection, OpenClaw should trust that path over any garbled preview in the remote exec UI.


## 8. Long-running Codex task rule

Do not run long Codex commands synchronously through node exec.

The following commands may take several minutes and must be started in the background when likely to exceed 120 seconds:

* `codex exec`
* `codex review`
* repository-level analysis
* bug fixing
* feature implementation
* large refactors

On Windows Node, `codex exec` and `codex review` should be treated as background-first commands by default.

OpenClaw must not:

* first run `codex exec` synchronously
* wait for node invoke timeout
* show that timeout as the primary result
* only then switch to the background pattern

OpenClaw must:

1. Start Codex in the background.
2. Write stdout and stderr to `.clawdbot/logs/<task_id>.log`.
3. Create `.clawdbot/logs/<task_id>.done` after Codex exits.
4. Return immediately with PID, REPO, LOG, and DONE.
5. Poll the LOG and DONE paths.
6. Never treat node invoke timeout alone as Codex failure.

If a blocking node invoke returns an error such as:

```text
TIMEOUT: node invoke timed out
```

OpenClaw must treat that as workflow misuse for a long-running Codex task, not as a task failure.

In that case OpenClaw must:

1. stop reporting the blocking timeout as the final outcome
2. restart the task using the background pattern immediately
3. return PID, REPO, LOG, and DONE to the user-facing workflow
4. continue by polling LOG and DONE

OpenClaw should summarize the task as "running in background" rather than "failed" when the only problem was the blocking invoke timeout.

---

## 9. Background Codex exec template

Use this pattern for Codex code-writing, bug-fixing, code-analysis, or repository-level execution tasks.

OpenClaw should run the following script body with:

```powershell
powershell.exe -NoProfile -ExecutionPolicy Bypass -Command "<script body>"
```

Script body:

```powershell
$taskId = '<task_id>'

$repo = $env:OPENCLAW_REPO

if ([string]::IsNullOrWhiteSpace($repo)) {
  $repo = git rev-parse --show-toplevel 2>$null
}

if ([string]::IsNullOrWhiteSpace($repo)) {
  $repo = (Get-Location).Path
}

$repo = (Resolve-Path -LiteralPath $repo).Path
Set-Location -LiteralPath $repo

$base = Join-Path $repo '.clawdbot'
$logDir = Join-Path $base 'logs'
$promptDir = Join-Path $base 'prompts'

$null = New-Item -ItemType Directory -Force -Path $logDir
$null = New-Item -ItemType Directory -Force -Path $promptDir

$log = Join-Path $logDir ($taskId + '.log')
$done = Join-Path $logDir ($taskId + '.done')
$promptFile = Join-Path $promptDir ($taskId + '.txt')
$runner = Join-Path $logDir ($taskId + '.ps1')

Remove-Item $done -ErrorAction SilentlyContinue

$promptBase64 = '<base64-encoded UTF-8 prompt text>'
$promptBytes = [Convert]::FromBase64String($promptBase64)
[System.IO.File]::WriteAllBytes($promptFile, $promptBytes)

$runnerContent = @'
param(
  [Parameter(Mandatory=$true)]
  [string]$Repo,

  [Parameter(Mandatory=$true)]
  [string]$PromptFile,

  [Parameter(Mandatory=$true)]
  [string]$Log,

  [Parameter(Mandatory=$true)]
  [string]$Done
)

Set-Location -LiteralPath $Repo

if (-not [string]::IsNullOrWhiteSpace($env:OPENCLAW_HTTP_PROXY)) {
  $env:HTTP_PROXY = $env:OPENCLAW_HTTP_PROXY
}

if (-not [string]::IsNullOrWhiteSpace($env:OPENCLAW_HTTPS_PROXY)) {
  $env:HTTPS_PROXY = $env:OPENCLAW_HTTPS_PROXY
}

if (-not [string]::IsNullOrWhiteSpace($env:OPENCLAW_ALL_PROXY)) {
  $env:ALL_PROXY = $env:OPENCLAW_ALL_PROXY
}

$codexExitCode = 0

try {
  cmd.exe /d /c "cd /d $Repo && codex exec -C $Repo - < $PromptFile 2>&1" > $Log
  $codexExitCode = $LASTEXITCODE
} catch {
  $_ | Out-File -FilePath $Log -Append -Encoding utf8
  $codexExitCode = 1
}

Set-Content -LiteralPath $Done -Encoding ascii -Value ("exit=" + $codexExitCode)

exit $codexExitCode
'@

Set-Content -LiteralPath $runner -Encoding utf8 -Value $runnerContent

$p = Start-Process powershell.exe -ArgumentList @(
  '-NoProfile',
  '-ExecutionPolicy', 'Bypass',
  '-File', $runner,
  '-Repo', $repo,
  '-PromptFile', $promptFile,
  '-Log', $log,
  '-Done', $done
) -PassThru

Write-Output 'Codex exec started in background.'
Write-Output ('PID=' + $p.Id)
Write-Output ('REPO=' + $repo)
Write-Output ('LOG=' + $log)
Write-Output ('DONE=' + $done)
```

After starting the background task, OpenClaw must poll the returned LOG and DONE paths.

OpenClaw must not treat node exec timeout as Codex failure.

---

## 10. Background Codex review template

Use this pattern for Codex review tasks.

OpenClaw should run the following script body with:

```powershell
powershell.exe -NoProfile -ExecutionPolicy Bypass -Command "<script body>"
```

Script body:

```powershell
$taskId = '<task_id>'

$repo = $env:OPENCLAW_REPO

if ([string]::IsNullOrWhiteSpace($repo)) {
  $repo = git rev-parse --show-toplevel 2>$null
}

if ([string]::IsNullOrWhiteSpace($repo)) {
  $repo = (Get-Location).Path
}

$repo = (Resolve-Path -LiteralPath $repo).Path
Set-Location -LiteralPath $repo

$base = Join-Path $repo '.clawdbot'
$logDir = Join-Path $base 'logs'

$null = New-Item -ItemType Directory -Force -Path $logDir

$log = Join-Path $logDir ($taskId + '.review.log')
$done = Join-Path $logDir ($taskId + '.review.done')
$runner = Join-Path $logDir ($taskId + '.review.ps1')

Remove-Item $done -ErrorAction SilentlyContinue

$runnerContent = @'
param(
  [Parameter(Mandatory=$true)]
  [string]$Repo,

  [Parameter(Mandatory=$true)]
  [string]$Log,

  [Parameter(Mandatory=$true)]
  [string]$Done
)

Set-Location -LiteralPath $Repo

if (-not [string]::IsNullOrWhiteSpace($env:OPENCLAW_HTTP_PROXY)) {
  $env:HTTP_PROXY = $env:OPENCLAW_HTTP_PROXY
}

if (-not [string]::IsNullOrWhiteSpace($env:OPENCLAW_HTTPS_PROXY)) {
  $env:HTTPS_PROXY = $env:OPENCLAW_HTTPS_PROXY
}

if (-not [string]::IsNullOrWhiteSpace($env:OPENCLAW_ALL_PROXY)) {
  $env:ALL_PROXY = $env:OPENCLAW_ALL_PROXY
}

$codexExitCode = 0

try {
  & codex review *> $Log
  $codexExitCode = $LASTEXITCODE
} catch {
  $_ | Out-File -FilePath $Log -Append -Encoding utf8
  $codexExitCode = 1
}

Set-Content -LiteralPath $Done -Encoding ascii -Value ("exit=" + $codexExitCode)

exit $codexExitCode
'@

Set-Content -LiteralPath $runner -Encoding utf8 -Value $runnerContent

$p = Start-Process powershell.exe -ArgumentList @(
  '-NoProfile',
  '-ExecutionPolicy', 'Bypass',
  '-File', $runner,
  '-Repo', $repo,
  '-Log', $log,
  '-Done', $done
) -PassThru

Write-Output 'Codex review started in background.'
Write-Output ('PID=' + $p.Id)
Write-Output ('REPO=' + $repo)
Write-Output ('LOG=' + $log)
Write-Output ('DONE=' + $done)
```

If `codex review` needs a PR URL or diff target in this environment, OpenClaw should adapt the command while preserving the same background, log, done, and polling structure.

---

## 11. Polling rule

After starting a background Codex task, OpenClaw must poll the returned LOG and DONE paths.

Do not hardcode paths such as:

```powershell
E:\leecode\.clawdbot\logs\<task_id>.done
```

Use the actual returned paths.

Progress check:

```powershell
Test-Path $done
Get-Content -LiteralPath $log -Tail 80
```

If the `.done` file exists, OpenClaw must read the log and summarize the final result.

If the `.done` file does not exist but the log is still growing, the task is still running.

If the log contains a final summary or final review comment, OpenClaw should inspect it.

If the log contains errors such as:

* `Reconnecting`
* `tcp connect error`
* `TimedOut`
* `network error`

OpenClaw should check proxy configuration before treating the result as a Codex model failure.

OpenClaw must not treat node invoke timeout alone as Codex failure.

---

## 12. Workspace pollution rule

Codex temporary files should be stored under:

```text
.clawdbot/
```

Recommended `.gitignore` entry:

```gitignore
.clawdbot/
codex_*.txt
codex_*.log
```

OpenClaw must not treat ignored Codex temporary prompt, log, runner, or done files as real project changes.

---

## 13. Ask Codex to implement the change

OpenClaw must prepare a clear Codex prompt.

The prompt should include:

* task objective
* repository context
* constraints
* files or areas to inspect, if known
* expected validation commands, if known
* instruction to avoid unrelated changes
* instruction to report tests or checks run

Codex should run appropriate implementation checks during its work, especially when a TDD or testing skill is available.

Codex may run tests, builds, format checks, lint checks, or project-specific validation commands.

OpenClaw still must inspect the final diff and validation result before committing.

---

## 14. Inspect and validate the result

After Codex finishes, OpenClaw must inspect the repository:

```bash
git status
git diff
```

OpenClaw must verify that:

* changed files match the requested task
* no unrelated files were modified
* temporary Codex files are ignored or excluded
* Codex reported what checks it ran
* Codex did not leave obvious broken state

When applicable, OpenClaw should also independently run or re-run important validation commands, such as:

```bash
npm test
npm run build
pytest
cmake --build build
cargo test
go test ./...
```

Use the project's actual validation commands when known.

If Codex already ran validation successfully and OpenClaw chooses not to repeat it, OpenClaw must say that explicitly in the final summary.

If no validation command is known or available, OpenClaw must say that explicitly in the final summary.

OpenClaw must not treat a Codex task as valid only because Codex finished running.

The diff and validation result must be inspected before committing.

---

## 15. Commit the Codex changes

If the changes are valid, OpenClaw must commit them.

```bash
git add .
git commit -m "Update README documentation"
```

The commit message should be short and describe the actual change.

Do not commit unrelated files.

Do not commit temporary Codex files.

After committing, OpenClaw should record the commit hash:

```bash
git rev-parse --short HEAD
```

---

## 16. Push the branch and create a pull request

If the repository is connected to GitHub, OpenClaw should push the task branch and create a PR.

```bash
git push -u origin <branch-name>
gh pr create --fill
```

If GitHub CLI is unavailable, authentication fails, or the repository has no remote, OpenClaw must report that clearly and continue with the local branch and commit summary.

OpenClaw must not pretend a PR was created if push or `gh pr create` failed.

---

## 17. Ask Codex to review the PR or branch diff

After the PR is created, OpenClaw should invoke Codex review on the PR or branch diff.

Codex review should check for:

* correctness
* regressions
* style issues
* incomplete implementation
* risky changes
* unrelated changes
* missing tests or validation

If PR review is unavailable, OpenClaw should ask Codex to review the local branch diff.

Codex review must also be run through the background log and done-file pattern when it may exceed 120 seconds.

---

## 18. Review findings require user approval before fixes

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

---

## 19. Final summary

OpenClaw must summarize:

* branch name
* commit hash
* PR link, if available
* tests or checks run
* whether validation was run by Codex, OpenClaw, or both
* Codex review result
* review issues fixed
* review issues ignored by user, if any
* unresolved risks
* manual follow-up needed

The final summary must distinguish between:

* completed
* completed locally but not pushed
* PR created but review unresolved
* blocked by dirty working tree
* blocked by test/build failure
* blocked by GitHub authentication or remote error
* stopped because user did not approve review fixes
