# 操作说明

第一次接触 Git/worktree，请先看 [小白使用手册](beginner-guide.md)，其中包含逐步命令、故障恢复分流和归档清理流程。本页保留精确协议条件。

scripts/parallel_tasks.py 使用 Git 和 Python 标准库；launch 启动调用者指定的程序，verify 运行冻结配置中的验证命令。所有工具调用同一版本。Windows 使用 pwsh.exe（PowerShell 7）。Python 最低兼容 3.9，推荐使用仍受官方维护的 3.13 或更新稳定版本；当前行为验证使用 3.13，其他版本仍需实际验证。prepare 会在登记候选前实测 Git 是否支持 merge-tree --write-tree -z --merge-base=<tree>，不支持时明确报错。

截至 2026-11-15，Python 3.9、3.10 已结束官方维护，最低兼容要求不代表推荐继续使用已停止维护的解释器。[Python 官方维护状态](https://devguide.python.org/versions/)

## 持久登记与目录

- 首个 enter 的 --repo 使用目标原项目；之后可从任意关联 worktree 查同一登记。
- 登记在 <git-common-dir>/parallel-code-tasks/project.json。不同克隆/不同主机不会自动共享，即使 remote URL 相同也不算同一登记。
- 每个任务目录为 <项目名>.parallel/<任务ID-随机ID>/work，独立分支；每次 prepare 新建 publish-<随机ID> 候选。目录均在原项目之外。
- task ID 在仓库内唯一，agent 是任意产品标签。token 用于防止误接管，存在本机登记中，不是密码或强身份认证。status 不显示 token；丢失时在确认所有者后查看本机登记，不猜测或重新领取同 ID。
- enter --worktree 可接入原生工具创建的 worktree，要求干净、同仓库、独立未分配分支、HEAD 等于登记的 source.head。原生归档由原生工具处理。
- 成功输出 JSON，协议错误在 stderr 输出 JSON 并返回非零码。verify 的子命令失败返回非零码，同时在 stdout 输出含失败记录的 JSON；业务输出在独立日志。第一次 status 的 source 是 null，不创建项目内容。
- V1 state.json 保留；有活动批次时拒绝混用。先用保存的 V1 版本处理完成或人工归档，不能直接删旧登记绕过。V2 不再使用 init/add/coordinator/handoff/close。
- 当前协议增强版本为 4，沿用 version=2 的登记结构，保留既有任务路径/凭据/基线；旧任务缺少 verification 时按人工验证处理。升级前停止旧版协议命令并统一脚本，旧脚本不能提供验证约束，禁止混用。
- 全局 mutex.lock 保护共享登记、worktree 注册和回填；task-locks/<ID>.lock 保护本任务变更。任务快照、候选应用和 CLI 等待在全局锁外，最终 publish 仍检查共享基线。
- events.jsonl 记录操作、状态、候选和失败类型；不记录环境值、接续码及完整启动参数。登记成功但日志写入失败会明确报告，不能假定操作未发生。

## 安装、升级及规则入口

~~~powershell
$parallelScript = 'C:/tools/parallel-code-tasks/.agents/skills/parallel-code-tasks/scripts/parallel_tasks.py'
$projectPath = 'C:/code/project'
python $parallelScript --repo $projectPath install
# 多个实际 Markdown 入口可以一起安装，保留文件已有内容：
python $parallelScript --repo $projectPath install --rules-file AGENTS.md --rules-file CLAUDE.md
# 已有安装需升级时，只允许覆盖上次安装后未被用户改动的 Skill：
python $parallelScript --repo $projectPath install --update
~~~

首次安装创建默认空配置和完整 Skill，规则使用唯一 begin/end 标记。重复安装不追加重复块；保留既有规则 BOM/换行和标记之外内容。非 Markdown 产品规则入口手动接入；不修改全局产品配置。更新所有目标前先预检，权限或磁盘故障仍可能造成部分写入，检查返回错误及实际文件后处理。

安装会产生可审查的未提交文件，请按自己的项目流程授权纳入 Git 基线，再开始并行任务。脚本不自动提交；未纳入基线的规则要在接续包中通过原目录绝对路径读取，未知安装改动会阻止 prepare/publish。

## 从任意工具加入

以下在 PowerShell 7 中执行；脚本路径固定指向同一份协议：

~~~powershell
$parallelScript = 'C:/path/to/parallel-code-tasks/scripts/parallel_tasks.py'
$projectPath = 'C:/code/project'
python $parallelScript --repo $projectPath status
$entry = python $parallelScript --repo $projectPath enter --agent codex --task login-fix --goal '修复登录过期提示，保持接口不变' --scope src/login --resource port:auto
if ($LASTEXITCODE -ne 0) { throw '登记失败，请查看错误' }
$task = ($entry | ConvertFrom-Json).task
$task | Select-Object id, path, branch, baseline_head, baseline_tree, token
~~~

其他工具分别用新 task ID、自己的 agent 标签和资源执行 enter，无须先指定协调者。身份可以是 zcode、opencode、cc、antigravity 或任意标签，同一产品的多个任务也分别登记。

**接下来在产品里打开 task.path，并给新/接续会话带入任务信息。** Set-Location 只切换当前终端，不能保证产品编辑器也切换：

~~~powershell
Set-Location -LiteralPath $task.path
python $parallelScript --repo . guard --task $task.id --token $task.token
~~~

guard 要求真正命令 cwd 在该 worktree 内，且任务处于 working。重启同任务先 status，按实际状态接续；已暂停任务先 resume --workers-stopped，再重新获取 bundle。产品不能读取 skill 时使用 agent-prompts.md 的通用任务提示词。

## 用开发工具打开已登记目录

`enter` 已经返回 `$task.path` 时，直接使用这个目录。以下按 2026-12-01 查阅的官方资料整理；产品功能与本地协议是否接通，要在实际会话里核对。

| 工具 | 如何接续已登记任务 |
|---|---|
| [Codex](https://developers.openai.com/codex/environments/git-worktrees) | 将 `$task.path` 作为本地项目打开，选择 Local。Handoff 会同时移动聊天和代码；交付已登记任务时走 `prepare` / `publish`。若已由 Codex 创建 worktree，见下一节。 |
| [Claude Code](https://code.claude.com/docs/en/worktrees) | 在 `$task.path` 启动 `claude`。`--worktree` 用于创建或打开 Claude 管理的 worktree，接续协议目录时不加。恢复旧会话后重新核对目录。 |
| [OpenCode V2](https://opencode.ai/docs/cli) | CLI 可用 `opencode "$($task.path)"` 打开指定目录；当前会话若提供 `session.move`，也可移到该绝对路径，待切换生效再执行 `guard`。 |
| [智谱 ZCode](https://zcode.z.ai/cn/docs/task-management) | 创建项目时选择实际设备，仅将 `$task.path` 添加为源文件夹，再在该项目新建任务。ZCode 支持多文件夹项目；避免同时加入原目录。 |
| [Google Antigravity](https://antigravity.google/docs/getting-started/) | 桌面端 **Add Folder** 选择 `$task.path`；出现模式选择时选 **Local**。**New worktree** 会另建目录。CLI 则在 `$task.path` 启动 `agy`。 |

打开后粘贴 `bundle --format text`，先按状态接续。`working` 时在该会话运行 `guard`，并核对编辑器显示的根目录。文本包会列出已登记的环境文件路径；开发服务使用任务环境，验证候选使用该候选自己的环境。不要把文件内容粘贴到聊天里。

## 接入 Codex 原生 worktree

Codex 原生 worktree 默认使用 detached HEAD，也可能带入原项目未提交的修改。本协议接入外部目录时要求：同一 Git 仓库、无其他写入者、目录干净、有独立且未分配的分支、HEAD 等于登记的 source.head。先核对该原生目录的 status、branch 和 HEAD；已登记时核对协议 status 中的 source.head，首次登记尚无 source 时核对原项目 HEAD。首次登记使用原项目作为 --repo。[Codex worktree 官方说明](https://learn.chatgpt.com/docs/environments/git-worktrees)

确认目录属于本任务、无待保留改动、HEAD 符合基线且仅缺少分支后，可以在该原生目录创建独立分支，再接入。以下变量需替换为真实路径；不要在原项目切换分支：

~~~powershell
$nativeWorktree = 'C:/code/native-worktree'
git -C $nativeWorktree switch -c codex/login-fix-1
if ($LASTEXITCODE -ne 0) { throw '原生 worktree 分支创建失败，保留现场检查' }
$entry = python $parallelScript --repo $projectPath enter --agent codex --task login-fix-1 --goal '修复登录过期提示' --scope src/login --worktree $nativeWorktree
if ($LASTEXITCODE -ne 0) { throw '接入失败，保留目录及分支，查看实际错误' }
~~~

已有合适独立分支时不必另建。目录不干净或 HEAD 不符合时，保留其内容，由协议另建目录，或按原工具流程处理后再接入；不要用 reset、自动提交或删文件绕过条件。成功后使用返回的 task.path 和 bundle 开发，原生创建方式不会免除 guard、审查和候选验证。

Codex 管理的目录可能由应用归档或自动清理；本协议的资源登记不会同步为 Codex 聊天状态，也不能阻止应用移除目录。需要继续接续时，先按客户端支持的方式保留关联聊天并核对自动清理设置，未完成前避免归档关联聊天。目录若已归档或移动，先由原工具恢复，再用 doctor 核对路径、分支和 HEAD；原生恢复快照不等于协议可以直接 resume。release 只释放本协议占用，目录归档须在成果保存、相关进程停止后另行处理。

## 接续包和 CLI 启动

~~~powershell
python $parallelScript --repo $projectPath bundle --task $task.id --token $task.token --format text
# 将上面的自包含提示词粘贴到实际 worktree 的产品会话。
# CLI 以真实可执行程序和参数数组启动；请替换为本机产品入口：
$toolExecutable = 'C:/tools/your-agent/agent.exe'
python $parallelScript --repo $projectPath launch --task $task.id --token $task.token -- $toolExecutable
~~~

bundle 带入目标、路径、分支、基线、scope、认领、资源、原项目规则和统一脚本，并显示生成时的状态与下一步。JSON 增加 status、next_action、task_tree、candidate；cwd 仍是任务开发目录，candidate.path 是处理冲突及验证的候选目录，candidate.tree 才是 verify/publish 使用的候选 SHA。task_tree 仅在冻结交付阶段提供，其他状态为 null；没有当前候选时 candidate 为 null，候选尚未准备完成时 candidate.tree 为 null。

只有 working 状态提示 guard 后开发；ready/conflict/prepared 按交付阶段继续，过渡状态先恢复，parked 先 resume 并重新获取 bundle，published/released 按释放或新任务指引处理。候选验证记录仍为 running/interrupted 时先核查进程；正常运行时等待完成，确认中断后停止残留进程并 recover，结束或恢复后重新获取接续包。包内状态是快照，执行前以最新 status 为准。接续码属于任务上下文，别贴到其他任务。必要的验收细节由任务执行者补齐。

launch 设置真实 cwd、校验并注入任务环境、记录程序名/PID/创建时间/退出码。不通过 shell 拼接，也不自动猜测 CLI 提示参数或发送消息；当前工具如何接收任务提示以其本机入口为准。CLI 输出直接传递，结束后再输出包装结果 JSON，所以整段 stdout 不保证是单个 JSON。程序退出不自动释放资源，也不证明其所有子进程/服务已停止。

等待 CLI 时释放任务锁，子进程可在自己的目录调用 guard/ready；同任务前次启动仍运行或无法确认时拒绝重复 launch。配置与白名单见 [configuration.md](configuration.md)。

## 范围、资源和基线

scope 可重复，使用具体仓库相对文件或目录，不支持 glob、..、Git 元数据。目录覆盖后代，改名检查旧新两端。确实负责整个项目才用 "."。同文件可在独立 worktree 开发，最终仍可能冲突；公共契约和紧密依赖先安排次序。

resource 可重复：port:18081、port:auto、db:主机/库/schema、redis:主机/库/前缀、docker:上下文/项目名、path:C:/temp/task。使用同一命名规则；path 拒绝相同和嵌套路径。数据库名称相同但别名不同不会自动识别，须明确实际连接身份。显式端口和自动端口在登记时均探测本机可绑定状态，探测结束即关闭套接字。关键文件用 --exclusive 或配置 exclusive_paths 认领；普通 scope 可以重叠。

enter 创建的基线是 source.head 的已提交内容加已知成功回填树，后者可仍在原目录暂存区。baseline_tree 记录实际起点，ready 差异以它为准，避免重复交付继承代码。源码未提交变化通过快照补丁进入新 worktree 暂存区；不自动生成提交。

原目录的工作树与暂存树一致、没有额外未跟踪文件，且内容等于当前 HEAD 树或上次回填树时，协议接受该基线。即使 `git status` 因 `assume-unchanged` 隐藏了本地修改，协议也会比较实际快照。原目录有未知修改时，新任务从最后已知基线开发，prepare/publish 会拒绝回填并保留现场。接入已有 worktree 时也会核对实际文件与 HEAD。

原目录切换分支、目录丢失、未解决 Git 操作、sparse checkout、submodule 均需先明确处理；脚本拒绝支持不充分的情况。Git 过滤器及 worktree hooks 仍按实际仓库配置执行。

## 单个任务交付

~~~powershell
# 在自己的 worktree 开发，执行项目需要的验证。
$readyJson = python $parallelScript --repo . ready --task $task.id --token $task.token
if ($LASTEXITCODE -ne 0) { throw '冻结失败' }
$ready = $readyJson | ConvertFrom-Json
# 检查实际差异和验证证据；不是仅复制 SHA。
git diff $task.baseline_tree $ready.tree --
$prepareJson = python $parallelScript --repo . prepare --task $task.id --token $task.token --reviewed-tree $ready.tree
if ($LASTEXITCODE -ne 0) { throw '候选准备失败；status 查看保留的现场' }
$candidate = ($prepareJson | ConvertFrom-Json).candidate
# 在 candidate.path 执行整体验证并检查最终差异。
git -C $candidate.path diff $candidate.source_tree $candidate.tree --
# 配置了 verification.commands 时，实际停止开发服务后执行；未配置则人工验证：
# python $parallelScript --repo . verify --task $task.id --token $task.token --reviewed-tree $candidate.tree --workers-stopped
# if ($LASTEXITCODE -ne 0) { throw '候选验证失败，查看返回的日志路径' }
# 审查通过才回填；其他任务仍可继续开发。
python $parallelScript --repo . publish --task $task.id --token $task.token --reviewed-tree $candidate.tree
# 实际停止所有相关执行者和服务后：
python $parallelScript --repo . release --task $task.id --token $task.token --workers-stopped
~~~

每次命令都检查退出码再执行下一步。脚本不代替业务审查或构建，--reviewed-tree 是执行者确认具体成果已审查。prepare 的 task SHA 与 publish 的 candidate SHA 用途不同。

ready 使用临时索引，包含非忽略新文件及显式暂存的文件（含 force 添加的忽略文件），不修改任务真实索引；未跟踪的忽略文件、运行状态/数据库不包含。prepare 使用 merge-tree 对 baseline_tree、source_tree、task.tree 原生三方合并，支持重命名识别，再在新候选检出内容并恢复冲突索引。publish 先检查再应用到原目录索引，保持结果暂存；不保留任务 commit 历史。内部补丁固定无颜色及 a/、b/ 前缀。

快照树用 refs/parallel-code-tasks/ 保留避免 GC 回收，不创建 commit；不会替代业务分支的提交历史。不要手动删除这些共享引用。脚本不修改全局配置、不推送、不强制清理、不删除 worktree/分支。

## 验证候选

配置格式见 [configuration.md](configuration.md)。配置在 enter 时冻结；已有任务按创建时配置运行。prepare 自动复制任务白名单忽略文件并生成候选环境。旧候选缺少环境元数据时，首次显式 verify 会补齐。

~~~powershell
# 已解决冲突并 resolve；实际停止开发服务、旧验证进程之后：
python $parallelScript --repo $projectPath verify --task $task.id --token $task.token --reviewed-tree $candidate.tree --workers-stopped
if ($LASTEXITCODE -ne 0) { throw '验证失败或中断，查看记录与日志，不能 publish' }
~~~

verify 仅接受 prepared 候选，要求 reviewed-tree 与当前候选一致，并检查任务冻结内容、独占认领及共享基线。命令在候选目录顺序运行，注入候选环境；日志位于源码外。验证前记录 running，失败、超时或验证过程中修改代码/受管环境都不会生成成功凭据。

配置了命令时，publish 要求当前候选有与代码、环境和白名单文件内容匹配的 passed 记录。候选过期先重新 prepare；白名单内容修改后重验；环境 JSON 修改需重新 prepare；未配置命令时仍需人工验证和审查，verify 会提示未配置。验证不能代替业务审查，也不管理外部数据库数据。

## 冲突、过期、暂停、中断

- conflict：status 找到该任务的当前 candidate/path。inspect 的 candidate.merge_messages 保留冲突类型和路径；目录重命名冲突可能没有未合并索引，不代表合并成功。只在该候选解决冲突，git add 相关文件，inspect 得到 actual_tree；审查后 resolve --reviewed-tree <actual_tree>。配置了命令时再 verify，验证与审查通过后 publish。
- prepared 已过期：其他任务先回填或用户产生新提交，publish 拒绝。再次 prepare --reviewed-tree <同一任务tree> 创建新候选，保留旧目录；验证、重新审查新候选再 publish。不要把旧候选修复直接覆盖原目录。若新候选仍冲突，按语义重新解决。
- ready 后修改：先 reopen --workers-stopped，使旧候选失效；修订后重新 ready。不能用旧快照 SHA。
- 暂停：确认全部写入者、服务停止后 release --workers-stopped；状态 parked，资源释放但目录/成果保留。之后 resume --workers-stopped 重新占用资源并恢复暂停前状态，基线不自动变化。已交付任务 released 后新需求新建 ID。
- publishing/pending：执行 recover。已完整应用则完成登记，未应用则恢复 prepared；HEAD/树/索引有额外改动则拒绝，保留现场人工核查。不要盲目再 apply。
- preparing：停止任务/候选写入后 recover --workers-stopped --reviewed-tree <任务tree>。发现真实未解决冲突，或已完整物化的树合并冲突时登记 conflict；其余场景保留旧候选，创建新候选重新验证及审查，不把未知部分应用宣称为成功。candidate.failure_kind 区分 merge-conflict 和 prepare-error，后者需先按 error 核查执行原因。
- creating：停止写入后 recover --workers-stopped。仅恢复缺失的受管 worktree 或内容精确等于已提交/完整基线的目录，再复制白名单和配置环境；HEAD、索引或文件存在未知内容时拒绝，保留现场。不强制移除 worktree 注册，不直接重新 enter 同 ID。
- 创建无法继续（包括旧版冻结了无效配置）：确认该任务全部进程已停止后，执行 `release --task <ID> --token <接续码> --park-creation --workers-stopped`。任务转为 `parked`，保留登记、目录和分支，释放资源与独占路径。修正项目配置后用**新任务 ID** 读取新配置；若原冻结配置仍可使用，可 `resume` 回到 `creating` 后再 `recover`。
- 启动记录 starting/running/interrupted：先 doctor 核对 launch.id，实际停止全部相关进程。登记进程必须已退出，才能 recover --workers-stopped --expected-launch <launch.id>；未记录 PID 的启动窗口依赖执行者确认，不能证明程序自动发现或停止子进程。只结束登记，不释放资源。
- 验证记录 running/interrupted：先确认验证程序、后代进程及开发服务已停止，再 recover --workers-stopped。登记 PID 仍存活或无法确认时拒绝；恢复只将验证标记为失败，随后重新 verify，不自动放行回填。verify 超时/Ctrl+C 仅停止直接子进程，后代进程由执行者核查。
- 内核锁：进程退出自动释放，锁文件永久保留。残留 owner 只是诊断记录，下一次合法获取锁可替换它；不要删除锁文件制造第二个锁。
- 旧目录 lock：doctor 返回 owner 主机/PID、进程状态及 fingerprint。确认为同主机失效 owner 并停止旧版脚本后 recover-lock --workers-stopped --expected-owner <fingerprint>。仅删除对应 owner 和空目录；活进程、其他主机、未知内容或指纹变化均拒绝。

共同锁只保护遵守脚本的登记/回填。Git 操作之外的文件编辑没有全局强制锁，main 原目录上的外部写入可能造成竞争，所有参与者必须遵守原目录只用于接收成果的规则。

## 状态、日志及只读诊断

~~~powershell
python $parallelScript --repo $projectPath status --format table
python $parallelScript --repo $projectPath doctor
python $parallelScript --repo $projectPath events --limit 20
~~~

status 默认 JSON，隐藏任务接续码和配置环境值。table 直接显示状态、路径、是否保留资源/认领及下一步。doctor 不创建登记、修改文件或自动修复，只探测已有锁并读取实际 Git 状态；原目录脏可能是已知暂存成果，由 prepare/publish 进一步核对。

--lock-wait 位于子命令之前，范围 0..30 秒，默认 5。等待超时明确失败，不按超时抢占；外部长进程或慢磁盘使短暂竞争失败时，核实 doctor 后再执行，不无限重试。events 的损坏行会显式列出，保留日志供检查。
