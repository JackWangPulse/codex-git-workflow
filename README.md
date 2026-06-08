# codex-git-workflow

这是一个给 OpenClaw 使用的 **skill**，让它能稳定调度 Windows 上的 Codex，把一句需求推进成一条完整研发链路：

**从写代码、跑检查、提交 commit，到推送分支、创建 PR、继续 review，一路打通。**

这不是一个只教你“怎么调用一次 Codex”的仓库，而是一套面向真实项目、真实仓库、真实交付流程的工作流方案。

如果你想要的是：

* 让 OpenClaw 通过节点使用 Windows 上的 Codex
* 让非技术人员也能把需求交给系统自动推进
* 让任务不仅“生成代码”，还要能继续走到提交、PR、review

那这个仓库就是为这个场景准备的。

## 项目愿景

我们希望把“提需求”到“产出可提交代码”之间的距离大幅缩短。

对很多团队来说，真正麻烦的不是模型能不能写出几行代码，而是：

* 调用链路是否稳定
* 跨系统执行是否容易出错
* 中文 prompt 会不会乱码
* 长任务会不会卡死或误报超时
* 最终能不能真正形成 commit、PR、review 的闭环

`codex-git-workflow` 的目标，就是把这些工程问题封装起来，让 OpenClaw 更像一个真正可交付任务的“开发代理”。

## 它解决什么问题

如果你尝试过让 OpenClaw 从 Linux 或其他环境，通过节点去调用 Windows 上的 `codex`，很容易遇到这些问题：

* 中文 prompt 在远程执行链路中乱码
* PowerShell here-string 在远程 `exec` 中解析不稳定
* `codex exec` 是长任务，但前面先被阻塞执行，最后只看到超时报错
* Windows 上 `cmd`、PowerShell、远程执行器各自对命令字符串的解析不一致
* 任务虽然跑完了，但没有形成统一的“检查 diff、验证、提交、PR、review”闭环

这个 skill 的目标，就是把这些坑收敛成一套可重复、可自动化、可开源复用的工作流，让用户更关注“我要实现什么”，而不是“命令到底该怎么拼”。

## 工作流总览

整体链路如下：

```text
OpenClaw
  -> 节点
  -> Windows 机器
  -> Codex CLI
  -> 修改代码
  -> 运行验证
  -> 提交 commit
  -> 推送分支
  -> 创建 PR
  -> Codex review
```

在这套流程里：

* OpenClaw 负责编排流程，不代替 Codex 写代码
* Codex 负责实现、修复和 review
* Windows 节点采用稳定的 prompt 传输与后台执行策略
* 任务完成以 diff、验证、提交、PR、review 状态为准，而不是单纯以进程退出为准

你可以把它理解成：

**OpenClaw 是项目调度者，Codex 是执行者，这个仓库则提供两者之间可靠的工程连接层。**

## 核心能力

这个仓库当前提供两部分内容：

* [SKILL.md](./SKILL.md)
  OpenClaw 使用的主 skill 规则，定义什么时候触发、如何调用、Windows 节点如何稳定执行、何时算任务完成。
* [windows-node-templates.md](./windows-node-templates.md)
  Windows 节点相关的完整模板，包括 prompt 文件写入、前台执行、后台 `codex exec`、后台 `codex review`。

## 设计原则

这套 workflow 目前采用以下稳定策略：

### 1. 写 prompt 用 PowerShell

在 Windows 节点上，prompt 文件使用：

* Base64 UTF-8 载荷
* `[System.IO.File]::WriteAllBytes(...)`

这样可以尽量避免中文、多行文本、Markdown、代码块在跨 shell 传输时被破坏。

### 2. 喂给 Codex 用 cmd 重定向

正式执行时，不依赖 PowerShell 管道把 prompt 喂给 `codex exec`，而是使用：

```cmd
cd /d E:\repo && codex exec -C E:\repo - < .clawdbot\prompts\task.txt 2>&1
```

这条路径在目前测试中，比 `PowerShell -Command ... | codex exec ...` 更稳定。

### 3. 长任务默认后台运行

`codex exec`、`codex review`、仓库级分析、大型修复和重构，都应默认后台运行。

也就是说：

* 不应先同步阻塞执行
* 不应把 `TIMEOUT: node invoke timed out` 当成真正失败
* 正确做法是启动后台进程，返回 `PID / LOG / DONE`，然后轮询

### 4. 任务闭环不是“跑完就算完”

Codex 执行结束后，OpenClaw 还需要继续负责：

* 检查仓库状态
* 检查 `git diff`
* 确认验证结果
* commit / push / PR
* 触发 Codex review
* 把 review 建议反馈给用户，再决定是否修复

## 依赖项

如果你要在 Windows 机器上实际跑这套流程，至少需要下面这些依赖：

### 1. Windows 本地安装 Codex CLI

这套 skill 假设 Windows 节点上已经有可执行的 `codex` 命令，并且节点可以调用它。

### 2. Windows 本地安装 OpenClaw Companion

为了让 OpenClaw 更稳定地连接和使用 Windows 节点，建议在 Windows 本地安装 OpenClaw Companion / Windows Hub。

参考项目：

* `openclaw/openclaw-windows-node`
  https://github.com/openclaw/openclaw-windows-node

根据该仓库首页描述，它提供的是 OpenClaw 的原生 Windows companion suite，包括系统托盘应用、共享库、CLI 工具以及相关 Windows 集成。这个项目是当前 Windows 侧依赖和运行环境的重要参考。来源：GitHub 仓库首页  
https://github.com/openclaw/openclaw-windows-node

## 快速开始

如果你只是想把这个 skill 用起来，建议按下面顺序：

1. 在 Windows 机器上安装并确认 `codex` 可用
2. 在 Windows 机器上安装 OpenClaw Companion / Windows Hub
3. 让 Windows 节点与服务器上的龙虾节点 / OpenClaw 节点成功建立连接，确认远程执行链路可用
4. 把本仓库中的 [SKILL.md](./SKILL.md) 放到你的 OpenClaw / skills 工作流中
5. 让 OpenClaw 在非简单代码任务中触发这个 skill
6. 使用 [windows-node-templates.md](./windows-node-templates.md) 中的模板，验证：
   * prompt 文件写入
   * `cmd` 输入重定向
   * 后台 `codex exec`
   * 后台 `codex review`

完成上面这些步骤后，你就可以开始把真实需求交给 OpenClaw，让它驱动 Windows 上的 Codex 完成项目任务。

## 适合什么场景

这个仓库尤其适合下面这些场景：

* OpenClaw 主控端不在 Windows 上，但需要稳定调用 Windows 上的 Codex
* 代码任务不是单文件小修，而是需要完整实现、验证、提交、PR 的多步任务
* prompt 中包含中文、Markdown、命令片段、多行说明
* 希望把 Codex 接入真实项目工作流，而不是仅仅做一次性命令调用

## 已知限制

当前设计是从实测中收敛出来的，所以也明确承认一些限制：

* Windows 远程 `exec` 对 shell 元字符解析不稳定，尤其是 `|`、`>`、`<`、`&`
* PowerShell here-string 在远程执行链路中不够稳定
* 远程 exec UI 中看到的中文乱码，不一定代表文件本身编码损坏
* 某些情况下，阻塞式执行并不会失败，但会因为超时而给出误导性错误

这也是为什么本项目采用“PowerShell 写文件、cmd 重定向执行、长任务后台运行”的混合方案。

## 仓库结构

```text
.
├─ README.md
├─ SKILL.md
└─ windows-node-templates.md
```

## 后续方向

后续可以继续完善的方向包括：

* 增加更明确的 OpenClaw 集成示例
* 增加节点侧测试命令与诊断命令
* 增加完整的从任务创建到 PR 的演示案例
* 针对不同 Windows 节点环境整理兼容性说明
* 优化更多操作系统下的可用性，不再局限于 Windows

## 适用对象

这个项目主要面向：

* 希望让 OpenClaw 自动推进代码任务的人
* 想通过自然语言快速完成开发需求的非技术人员
* 想把 Codex 接入真实 Git 工作流的团队
* 正在处理跨系统执行、编码、后台运行这些工程问题的人

如果你也在做类似链路，这个仓库可以作为一个可复用的起点，而不是从头再踩一遍坑。

更直接一点说：

**这个项目希望让“不会写代码的人，也能更快把需求交给系统完成”。**
