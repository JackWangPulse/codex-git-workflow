---
name: codex-git-workflow
description: Use when OpenClaw must invoke Codex for non-trivial code changes, reviews, or repository modifications, especially on Windows nodes with prompt-file creation, background execution, and cross-shell command constraints.
---

# Codex Task Workflow Skill

适用于 OpenClaw 需要调用真实 `codex` CLI 处理非简单代码任务的场景。

核心原则：

* OpenClaw 负责编排，不代替 Codex 写代码
* Codex 负责实现与 review
* Windows 节点默认采用“PowerShell 写文件，cmd 重定向执行，后台运行”路径
* 任务完成不以 Codex 退出为准，而以 diff、验证、提交、review 状态为准

## 1. 何时使用

用于以下非简单任务：

* 源码修改
* 测试修改
* 构建或 CI 配置修改
* 多文件文档修改
* Bug 修复
* 功能开发
* 重构
* 仓库级分析后再修改
* 用户明确要求“用 Codex 实现 / 修改 / review”

纯只读问答可不使用此 skill。

## 2. 角色分工

OpenClaw 负责：

* 检查仓库状态
* 创建分支
* 生成 prompt
* 启动 Codex
* 轮询日志
* 检查 diff 和验证结果
* 提交、推送、建 PR
* 汇总最终状态

Codex 负责：

* 写代码
* 做代码 review
* 修 bug
* 运行必要检查

OpenClaw 不得在用户明确要求使用 Codex 时，用内部 agent 代替 `codex` CLI。

## 3. 核心流程

1. 检查仓库状态：`git branch --show-current`、`git status --short`
2. 若有未知脏改动，先停下并问用户
3. 创建任务分支
4. 生成 Codex prompt
5. 启动 Codex
6. 轮询日志与完成标记
7. 检查 `git status`、`git diff`、验证结果
8. 提交、推送、PR、review、最终汇总

## 4. 分支与仓库规则

仓库根目录优先级：

1. `$env:OPENCLAW_REPO`
2. `git rev-parse --show-toplevel`
3. 当前目录

分支规则：

* 非简单任务必须新建分支
* 分支名短、小写、任务导向
* 推荐前缀：`codex/`
* 不要直接在主分支上做非简单修改

## 5. Windows 节点执行模型

Windows 节点上，默认采用下面这条稳定路径：

1. 用 PowerShell 构造目录和 prompt 文件
2. prompt 内容用 Base64 UTF-8 传输
3. 用 `[System.IO.File]::WriteAllBytes(...)` 落盘
4. 用 `cmd.exe` 的 `< prompt.txt` 把文件重定向给 `codex exec`
5. 长任务默认后台运行

一句话记忆：

* 写文件用 PowerShell
* 喂给 Codex 用 `cmd`

## 6. Windows 节点硬规则

必须：

* 用 `Set-Location -LiteralPath $repo`
* prompt 文件写到 `<repo>\.clawdbot\prompts\`
* 日志写到 `<repo>\.clawdbot\logs\`
* prompt 使用 Base64 UTF-8 + `WriteAllBytes`
* `codex exec` 用 `cmd /d` 加输入重定向
* `codex exec`、`codex review` 默认首发后台运行

不要：

* 不要把自然语言 prompt 直接作为 `codex exec` 命令行参数
* 不要把 prompt 放在 WSL 再拷到 Windows 仓库
* 不要用 `type`、`more` 预览 prompt
* 不要在 Windows 远程 exec 里依赖 PowerShell 管道给 `codex exec` 喂 stdin
* 不要先同步跑 `codex exec`，等超时后再改后台
* 不要把 `TIMEOUT: node invoke timed out` 当成任务失败

高风险 shell 元字符：

* `|`
* `>`
* `<`
* `&`

远程 exec 可能在 PowerShell 接手前就先解析它们，因此应尽量减少复杂 shell 组合。

## 7. Prompt 规则

Windows 节点正式路径：

* Base64 文本载荷
* PowerShell 写入 `.clawdbot\prompts\<task>.txt`
* `cmd /d` 执行：

```cmd
cd /d E:\repo && codex exec -C E:\repo - < .clawdbot\prompts\task.txt 2>&1
```

如果需要快速本地验证文件内容，可用 PowerShell 读取：

```powershell
Get-Content -Raw -Encoding UTF8 -LiteralPath $promptFile
```

但如果远程 exec UI 显示中文乱码，而 `cmd` 重定向后 Codex 能正确收到内容，应以 Codex 的实际消费结果为准。

## 8. 后台运行规则

以下任务默认后台运行：

* `codex exec`
* `codex review`
* 仓库级分析
* Bug 修复
* 功能实现
* 大型重构

后台运行最小要求：

1. 启动后台进程
2. stdout/stderr 写入 `.clawdbot/logs/<task>.log`
3. 结束后写 `.clawdbot/logs/<task>.done`
4. 立即返回 `PID`、`REPO`、`LOG`、`DONE`
5. 之后轮询 `LOG` 与 `DONE`

若出现：

```text
TIMEOUT: node invoke timed out
```

含义是“工作流用错了，不该阻塞运行”，不是“Codex 执行失败”。

正确处理：

* 立即切后台
* 返回 `PID / REPO / LOG / DONE`
* 向用户报告“正在后台运行”

## 9. Review 与修复

如果 Codex review 发现问题，OpenClaw 必须先向用户汇总：

* 问题是什么
* 影响哪些文件或区域
* 属于正确性、样式、测试还是可选改进
* 是否建议修复

只有用户明确同意后，才能让 Codex 在当前分支继续修复。

## 10. 完成标准

任务完成前，OpenClaw 必须检查：

* `git status`
* `git diff`
* 变更是否只覆盖目标任务
* 是否运行了验证命令
* 是否还有未解决风险

若要结束任务，还要汇总：

* branch name
* commit hash
* PR 链接（若有）
* tests / checks
* 验证由 Codex、OpenClaw 还是双方执行
* Codex review 结果
* 已修复问题
* 用户选择忽略的问题
* 未解决风险
* 手动后续事项

## 11. 常见失败模式

| 问题 | 正确理解 |
|------|----------|
| `Shell wrapper payload was empty` | Windows exec 包装层构造失败，不是 Codex 失败 |
| 远程 exec UI 中文乱码 | 可能只是显示层乱码，不等于 prompt 文件损坏 |
| `type` 看起来乱码 | `type` 不是有效验证路径 |
| `TIMEOUT: node invoke timed out` | 长任务被错误地阻塞执行，不是任务失败 |
| `unexpected argument` / `input is not valid UTF-8` | 说明 prompt 被当成命令行参数或在 shell 层被破坏 |

## 12. 模板位置

完整模板已外移，避免正文过长：

* [windows-node-templates.md](windows-node-templates.md)

正文只保留规则；真正需要复制脚本时，去模板文件取用。
