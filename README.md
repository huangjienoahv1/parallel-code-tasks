# 多工具共用项目 · parallel-code-tasks

让 Codex、智谱 ZCode、OpenCode、Claude Code、Antigravity 或其他编程工具，同时或先后开发**同一个本地 Git 仓库**。同一工具的多个任务也适用。

采用 **短项目规则 + Skill 工作流程 + Python/Git 脚本**：每个任务一个 worktree 和分支，共享持久登记，独立审查，逐个回填。不要求统一协调 AI，不等待所有任务结束，不自动提交代码。

**第一次使用请阅读 [小白使用手册](.agents/skills/parallel-code-tasks/references/beginner-guide.md)**：从 Git/worktree 概念、环境准备和安装开始，提供 AI 提示词与手动操作两种路线，详细说明交付、暂停接续、出错恢复、成果备份和 worktree 清理。`release` 不删除目录；清理前必须确认成果保存，当前没有自动删除协议历史的命令。

新手建议先看手册第 0 节操作路线，再按第 4～5 节完成安装和第一个任务；验证失败看第 9.9 节，清理前看第 11 节判断表。手册已按协议版本 4 说明候选验证、失败日志和恢复步骤。

## 工作方式

~~~text
C:/code/project/                        原目录：查看成果、接收已审查回填
C:/code/project.parallel/
  login-<随机ID>/work/                  工具A的登录任务
  report-<随机ID>/work/                 工具B的报表任务
  fix-<随机ID>/work/                    任意工具的独立任务
  <任务ID-随机ID>/publish-<随机ID>/     每次交付的独立候选
~~~

这些目录共享 Git 历史，各自拥有源码、HEAD 和索引；共享登记存放在 Git common directory。一个任务写文件不会改变另一任务工作目录。同文件并行修改在交付时三方合并，业务兼容仍需检查。[Git worktree 官方说明](https://git-scm.com/docs/git-worktree)

~~~mermaid
flowchart LR
  A[任意工具 enter] --> B[独立 worktree 开发]
  B --> C[验证 ready 审查]
  C --> D[独立候选 prepare]
  D --> E[处理冲突 验证 审查]
  E --> F[串行 publish]
  F --> G[原目录暂存成果]
  G --> A
~~~

工具必须**实际打开自己的 worktree**。如果全部工具坚持直接写同一物理目录，Skill 无法防止覆盖。只在终端 cd 不代表编辑器切换了项目；强制限制需要产品沙箱、目录权限或容器。

## 安装到你的项目

需要 Git 和 Python，只使用标准库，无第三方包。脚本最低兼容 Python 3.9，推荐使用仍受官方维护的 Python 3.13 或更新稳定版本。Git 须支持 `merge-tree --write-tree -z --merge-base=<tree>`，prepare 会在创建候选前实测能力；本机已验证 Git 2.45.1.windows.1。Windows 命令使用 PowerShell 7 的 `pwsh.exe`。当前行为验证使用 Windows / Python 3.13，其他 Python 版本与系统仍需实际验证。

截至 2026-11-15，Python 3.9、3.10 均已结束官方维护；最低兼容版本不等于推荐安装版本。[Python 官方维护状态](https://devguide.python.org/versions/)

先克隆本仓库到工具目录，再安装到**已有 Git 项目**。在 PowerShell 7 中：

~~~powershell
git clone https://github.com/huangjienoahv1/parallel-code-tasks.git C:/tools/parallel-code-tasks
$parallelScript = 'C:/tools/parallel-code-tasks/.agents/skills/parallel-code-tasks/scripts/parallel_tasks.py'
$projectPath = 'C:/code/你的项目'
python $parallelScript --repo $projectPath install
~~~

安装完整 Skill 到目标 `.agents/skills/parallel-code-tasks`，保留原 AGENTS.md 内容并追加短入口规则，创建默认 `.parallel-code-tasks.json`。已有配置不覆盖；重复安装不重复规则。需要多个实际 Markdown 规则入口时：

~~~powershell
python $parallelScript --repo $projectPath install --rules-file AGENTS.md --rules-file CLAUDE.md
~~~

不支持 Markdown 规则文件的产品，使用 [通用提示词](.agents/skills/parallel-code-tasks/references/agent-prompts.md)。安装不修改任何工具全局配置，不自动创建聊天，也不代表产品已读取规则。

**先审查安装文件，按项目流程授权纳入 Git 基线，再开始并行任务。** 未提交规则在新 worktree 中可能缺失，通过原目录绝对路径读取；未知安装改动会阻止交付回填。脚本不替你自动 commit。

升级先让所有参与者停止旧协议命令，使用新版来源执行 `install --update`；仅覆盖上次安装后未被用户修改的 Skill 文件，用户改动保留并明确报错。当前协议版本为 4，沿用 version=2 的登记；所有参与者需统一脚本，旧版本不能提供新的验证约束。

## 日常使用

你可以分别向任意工具发送：

~~~text
阅读 C:/code/你的项目/.agents/skills/parallel-code-tasks/SKILL.md，按通用协作协议开发。
原项目 C:/code/你的项目；工具标签 codex；新任务 login-fix-1。
需求：修复登录过期提示，保持已有接口；范围 src/login。
先登记，在返回的真实 worktree 开发和验证，逐个审查回填，不自动提交。
~~~

其他工具换自己的标签、唯一任务 ID、需求和范围即可，例如 zcode/report-1、opencode/import-1、cc/payment-1。任意产品名仅是标签；每个新任务使用新 ID，每个任务只能有一个实际写入者。

如果由你执行登记，使用：

~~~powershell
python $parallelScript --repo $projectPath status --format table
$entry = python $parallelScript --repo $projectPath enter --agent codex --task login-fix-1 --goal '修复登录过期提示，保持接口不变' --scope src/login --resource port:auto
if ($LASTEXITCODE -ne 0) { throw '登记失败，请查看错误' }
$task = ($entry | ConvertFrom-Json).task
$task | Select-Object id, path, branch, baseline_head, baseline_tree, token
python $parallelScript --repo $projectPath bundle --task $task.id --token $task.token --format text
~~~

在图形产品里打开 `$task.path`，将 bundle 生成的自包含提示词粘贴给开发会话。各工具的入口见[用开发工具打开已登记目录](.agents/skills/parallel-code-tasks/references/worktree.md#用开发工具打开已登记目录)。提示词包含目标、基线、范围、认领、资源、生成时的状态和下一步；有环境文件登记时，还会分别列出任务和当前候选的环境文件路径。图形工具需按实际启动方式加载对应文件。接续前先用 status 核对；暂停任务 resume 后重新获取 bundle。

对于 CLI，包装命令会设置真实 cwd、注入任务环境、记录进程及退出码。替换为本机实际可执行入口，产品的提示参数由你或 AI 按本机使用方式添加：

~~~powershell
$toolExecutable = 'C:/tools/your-agent/agent.exe'
python $parallelScript --repo $projectPath launch --task $task.id --token $task.token -- $toolExecutable
~~~

launch 不自动发送任务提示，也不验证该产品所有编辑工具的目录沙箱。不能在独立目录运行的产品，需要停止其他写入者并轮流开发。

在实际任务目录执行 guard，然后开发与交付：

~~~powershell
Set-Location -LiteralPath $task.path
python $parallelScript --repo . guard --task $task.id --token $task.token
~~~

完整交付命令见 [操作说明](.agents/skills/parallel-code-tasks/references/worktree.md)：

~~~text
guard → 开发与验证 → ready → 审查任务树
→ prepare → 解决冲突（如有）→ 验证与审查候选 → publish
→ 真正停止本任务全部写入者及服务 → release --workers-stopped
~~~

publish 只把成果回填原目录暂存区，不生成 commit。资源继续保留直到 release；暂停任务可 resume 接续原目录，重新检查占用，不自动拉取其他任务成果。

复用 Codex 原生 worktree 时，先核对独立分支、干净目录和登记基线。Codex 默认的 detached HEAD 不能直接接入；原生目录的应用归档和自动清理也独立于协议登记。具体接入步骤与目录保留要求见 [操作说明](.agents/skills/parallel-code-tasks/references/worktree.md#接入-codex-原生-worktree)。

### 候选合并与验证

prepare 使用 Git 原生树合并识别重命名，将内容和冲突索引保留在独立候选中。生成补丁时固定颜色和路径前缀。继承基线和回填候选时保留原文中的空白，包括 Markdown 硬换行所需的行尾空格，即使仓库配置了 `apply.whitespace=fix`。候选从任务目录复制白名单忽略文件，并生成指向候选目录的独立环境。

在项目配置中声明 `verification.commands` 后，先停止开发服务，再验证候选：

~~~powershell
python $parallelScript --repo $projectPath verify --task $task.id --token $task.token --reviewed-tree $candidate.tree --workers-stopped
if ($LASTEXITCODE -ne 0) { throw '候选验证失败，查看返回记录中的日志路径' }
~~~

`$candidate` 来自 prepare 的结果；冲突须先 resolve。verify 顺序执行配置命令，记录真实退出码和日志。每步成功后复查候选代码与受管输入，异常时停止后续命令。全部通过后再核对共享基线，成功结果绑定候选 tree、受管环境和白名单文件内容。配置了命令时 publish 要求有效的成功记录；未配置的项目继续人工验证。配置在 enter 时冻结，新增配置仅作用于新任务。详情见 [项目配置](.agents/skills/parallel-code-tasks/references/configuration.md) 与 [操作说明](.agents/skills/parallel-code-tasks/references/worktree.md)。

## 六项增强

| 能力 | 用法及效果 |
|---|---|
| 规则安装与接续 | install 保留已有规则；bundle 带入真实上下文；launch 绑定 CLI cwd |
| 故障诊断与恢复 | doctor 只读；recover 恢复创建、准备、回填和启动登记；进程退出释放内核锁 |
| 关键路径独占 | --exclusive 或配置 exclusive_paths，检查文件与目录重叠；普通文件可并行 |
| 项目环境 | 配置模板、port:auto、白名单忽略文件复制、环境注入及哈希校验 |
| 缩小共享锁 | 本任务快照与候选应用不持全局锁；最终回填串行并拒绝过期基线 |
| 可读状态与审计 | status --format table 显示下一步；events 记录状态和失败类型 |

配置示例与真实资源边界见 [configuration.md](.agents/skills/parallel-code-tasks/references/configuration.md)。例如将公共接口、迁移、package-lock.json 加入独占路径，端口、数据库/schema、Redis 前缀、Docker 项目名按任务分配；业务代码必须真实使用这些值。

## 常见情况

- 同时修改同一文件：各写各的目录，交付时三方合并，冲突保留在当前任务候选中。
- A 已完成，B 仍在开发：A 可以单独 publish；B 以后按最新成果准备候选。
- C 几天后加入：继承最新提交及协议已回填的未提交成果，无需整批完成。
- 原目录有未知修改：原样保留，新任务可从已知基线开发；prepare/publish 拒绝覆盖。
- 两个候选同时准备：可并行；最终回填一次一个，后到的过期候选重新 prepare 和审查。
- 进程崩溃：内核锁自动释放，锁文件保留。旧目录锁要 doctor 核实 owner，再 recover-lock，不按超时抢占。
- 任务创建或集成中断：登记与成果保留，recover 按真实内容恢复；额外编辑时拒绝强制修复。
- 工具关闭后继续：使用原任务 ID/token；working 状态在自己的任务 worktree 执行 guard，暂停过的任务先 resume，其他状态按对应交付步骤接续。

~~~powershell
python $parallelScript --repo $projectPath status --format table
python $parallelScript --repo $projectPath doctor
python $parallelScript --repo $projectPath events --limit 20
~~~

## 使用边界

这是参与者共同遵守的本地协议，不是安全认证或操作系统隔离。忽略规则的程序仍能访问其他目录；接续码只防止误接管。`--workers-stopped` 是执行者确认，不代表脚本已停止全部进程。

只协调同一 Git common directory；不同克隆或机器不会自动共享。资源登记不创建数据库、不持续绑定端口，也不控制未登记进程。未声明的外部连接和全局工具配置仍可能互相影响。

不支持 sparse checkout/submodule。Git 过滤器和 hooks 按真实仓库执行。合并无文本冲突也不能证明业务正确，必须验证实际接口、数据和行为。

运行登记、环境文件、快照引用及历史目录需按项目维护；脚本不会自动清理。V1 有活动批次时拒绝混用；既有 V2 任务保留路径、凭据和基线，读取时补增强字段。

## GitHub 参考

2026-10-02 调研下列项目的 README/Skill，未安装或运行第三方工具；本实现采用标准库和 Git，复用其公开思路，没有引入产品调度依赖。

| 项目 | 参考点 |
|---|---|
| [obra/superpowers](https://github.com/obra/superpowers) | worktree 隔离、任务边界和审查 |
| [SpillwaveSolutions/parallel-worktrees](https://github.com/SpillwaveSolutions/parallel-worktrees) | 独立工作目录、会话状态和资源提醒 |
| [nekocode/agent-worktree](https://github.com/nekocode/agent-worktree) | worktree 生命周期和多工具接入 |
| [TheAhmadOsman/parallel-agent-worktree-skill](https://github.com/TheAhmadOsman/parallel-agent-worktree-skill) | AI CLI 的工作目录隔离 |

## 验证记录

2026-11-15 接续包更新验证：在 Windows / Python 3.13.14 / Git 2.45.1.windows.1 的临时 Git 仓库中，验证了七种实际任务阶段的接续、ready/prepared 暂停恢复、运行中验证的指引、真实冲突解决及交付，以及 detached worktree 创建独立分支后的接入。另以函数输入检查全部十一种任务状态和 interrupted 验证记录，未模拟真实进程崩溃。Skill 格式、Python 3.9 语法兼容、23 个本地文档链接和 64 段 PowerShell 示例的静态语法检查通过；未新增仓库测试文件，示例未逐条执行，真实客户端自动归档与清理仍需验收。

协议版本 4 补充验证：在 Windows / Python 3.13 / Git 2.45.1.windows.1 的独立临时克隆中，19 组场景通过，包括重命名与并行修改、文本/删除/二进制冲突、目录重命名、候选环境、验证失败和超时、受管输入变化失效、过期候选拒绝、父终端协议变量隔离及任务锁并发。无索引冲突、验证中断记录和回填中断恢复包含受控故障注入，不代表已验证所有真实进程崩溃场景。Python 3.9 语法兼容、UTF-8/LF、本地文档链接及新手失败处理示例检查通过；未向仓库新增测试文件。

2026-10-03 使用独立临时 Git 仓库、真实 Git 操作和自制 CLI 辅助进程验证；未向发布仓库新增测试文件，未启动真实 AI 产品。

已完成 98 项场景检查：独立任务、真实 cwd、凭据与范围、同文件三方合并、冲突解决及独立交付、未提交成果继承、过期候选拒绝、真实索引保护、独占认领、资源释放/重占、安装幂等及用户文件保护、忽略文件白名单、CLI 环境注入与退出码、只读诊断、内核锁崩溃释放、旧锁指纹、五进程资源竞争、缩小全局锁、创建/准备/回填中断恢复、启动记录核对、V2 接续兼容、中文空格、二进制、删除及显式暂存忽略文件。

Python 语法、Skill 格式、UTF-8/LF 和本地文档链接检查通过；fixture-demo 原有 6 个 unittest 通过，Git 状态和 HEAD 保持。Windows 上公共 Skill 校验器需 `python -X utf8` 运行，避免系统默认 GBK 解码 UTF-8 中文。

这里的故障是受控异常和辅助进程退出，验证脚本恢复路径；没有宣称真实产品发生故障或已完成产品目录沙箱、业务集成及外部数据库隔离验收。Skill 格式与静态检查不能替代行为验证。

原有本地 fixture-demo 独立仓库保留，不作为子模块或运行登记上传。
