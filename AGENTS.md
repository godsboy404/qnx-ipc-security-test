# 项目工程规则

## 开工与状态

- 首轮按此顺序读入口：本文件、[项目意图](docs/intent.md)、[规格](docs/specification.md)、[验收矩阵](docs/acceptance-matrix.md)、[Harness](docs/harness-manifest.md)、[连续性](release/continuity.md)、[新聊天接续](release/new-chat-handoff.md)。首轮提交入口是[release/first-round-submission.md](release/first-round-submission.md)。
- 开工前运行 `git status --short --branch` 和 `git diff --stat`；核对实际工作树，不把历史HEAD、快照或旧报告当作当前状态。学生修改和未提交产物不得擅自提交、推送、reset、清理或覆盖。
- 任务先定位关联Req、ADR、任务卡和已有实现；任务卡位于 [docs/tasks](docs/tasks/)，架构取舍位于 [docs/adr](docs/adr/)。冲突登记Finding，不删除检查、不降低规格、不为求通过修改旧证据。
- 项目约束和证据格式详见[开发约定](docs/development-conventions.md)、[仓库地图](docs/repository-map.md)；历史解释以[release/continuity.md](release/continuity.md)为当前状态入口。

## 实施边界

- 模块：`ipcsec/` 主机模拟、归档核验及评价器；`native/qnx/` 原生服务、客户端及监督；`configs/` 范围与登记；`docs/` 契约与ADR；`evidence/` 原始事实；`review/` 解释与签署；`release/` 交接与运行手册。
- Python使用标准库和现有 `snake_case` 风格；QNX C沿用C11及`-Wall -Wextra -Werror`。IPC边界先核对实际长度和字段，再解析或转发；错误路径显式清理本次运行拥有的资源。
- 新行为或约束必须标明关联Req、契约版本、适用后端和验证入口；规约变更同步检查验收矩阵、契约登记和任务卡。
- 只操作明确授权的本机自建目标。既有范围限 `/dev/ipcsec-lab`、有界变异、私有逐请求授权及本轮子进程受控退出/暂停恢复；禁止系统服务、第三方目标、漏洞崩溃注入或范围外网络操作。
- 暂停进程清理先`SIGCONT`，且只操作本轮子进程。原生操作前核对授权、目标、预算、恢复条件和运行手册。

## 证据与结论

- 主机模拟与原生证据分开归档；新运行使用新目录，保留manifest、配置、语料、结果、命令、失败及源码身份。派生报告引用输入Run和哈希，不改写旧证据。
- 旧`evidence/`、历史`review/`及模型档案不得改写或补历史资格。契约改变先快照并登记显式新ID，再进行核验；策略见[docs/contracts/README.md](docs/contracts/README.md)。
- 默认窗口为每会话在`(now - 1000ms, now]`最多10次有效放行；拒绝不计数。CH-01的上限5只代表候选模拟，不是当前采纳策略。
- 不用`TIMEOUT`推断crash；缺独立观测时隔离结论为`INCONCLUSIVE`。网关可绕过，会话标签不是认证，`ALLOW`不保证真实应答。
- 不打印密钥，不擅自扩展模型外发。评价器v2真实材料门未过，仅作草稿；本轮不调用付费模型API，也不运行原生实验，除非用户明确授予并提供相应手册要求的环境。
- 连续三次相同关键失败保存证据并停止相关动作；预算、授权或恢复边界不明确时停止，不尝试替代方案绕过限制。
- 教师选题同意、规格确认、正式事件和最终验收是独立事项；AI不得代填批准、贡献或签署。

## 验证

- 常规主机回归：`python -m unittest discover -s tests -v`
- 模拟演示与校准：`python -m ipcsec demo`、`python -m ipcsec calibrate`
- 档案审计：`python -m ipcsec.handoff audit`
- 作者统一自检：`python -m ipcsec.local_check run`
- 文档变更另运行 `git diff --check`，核对仓库内相对链接、实际Diff和新证据身份。

上述主机回归、档案审计和作者自检不等于原生新运行、独立伙伴复现、正式验收或完整系统隔离。原生操作先读取对应runbook并确认可用性，不假定旧VM、密钥或目标仍有效。
