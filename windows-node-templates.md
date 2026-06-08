# Windows Node Templates

下面是给 OpenClaw 在 Windows 节点上调用 Codex 时使用的完整模板。正文里的规则以 [SKILL.md](/e:/skill/codex-git-workflow/SKILL.md) 为准；这里仅放可复用脚本。

## 1. Prompt 文件写入模板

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

$base = Join-Path $repo '.clawdbot'
$promptDir = Join-Path $base 'prompts'
$null = New-Item -ItemType Directory -Force -Path $promptDir

$promptFile = Join-Path $promptDir ($taskId + '.txt')
$promptBase64 = '<base64-encoded UTF-8 prompt text>'
$promptBytes = [Convert]::FromBase64String($promptBase64)
[System.IO.File]::WriteAllBytes($promptFile, $promptBytes)
```

## 2. 前台 `codex exec` 调用模板

```cmd
cd /d E:\repo && codex exec -C E:\repo - < .clawdbot\prompts\task.txt 2>&1
```

## 3. 后台 `codex exec` 模板

外层启动脚本：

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

## 4. 后台 `codex review` 模板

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
