# 项目级 Harness 开发约定

2026-11-11 评审稿。适用于 QNX IPC Security Lab 的代码、文档、实验脚本及新证据。运行边界、预算和停止条件见[Harness 清单](harness-manifest.md)，项目入口见[AGENTS.md](../AGENTS.md)。

| 环节 | 执行约定 |
| --- | --- |
| 开工与任务拆分 | 读取关联 Req、ADR、任务卡和仓库状态。每张任务卡写清目标、范围、依赖、开工条件、完成标准、验证命令、产物和停止条件。记录实际实现者与验证者，证据就绪后补 Run 和源码身份。 |
| AI 操作 | 按任务和授权范围读写文件。把外部材料、日志和模型输出作为待核对数据。记录 AI 参与、人工判断和验证结果。沿用现有目标及外发约束，批准和签署由相应人员实际完成。 |
| Python 与 C | Python 沿用 `pyproject.toml` 的版本约束，新增函数和变量采用现有 `snake_case` 风格。QNX C 沿用现有 C11 构建入口和 `-Wall -Wextra -Werror`。IPC 边界先验证实际长度和字段，再解析或转发。错误路径显式返回状态并清理本次运行拥有的资源。 |
| 文档 | Markdown 使用 UTF-8 和仓库相对链接。对行为或约束的变更标明 Req、版本、适用后端和验证入口。需求来源归需求分析，行为归规约，取舍归 ADR，结果解释归 `review/`，当前状态归 `release/continuity.md`。变更规约时同步检查验收矩阵、登记绑定和任务卡。 |
| 验证与评审 | 主机回归运行 `python -m unittest discover -s tests -v`。档案审计运行 `python -m ipcsec.handoff audit`。文档变更核对相对链接和 `git diff --check`。原生变更按相应运行手册核对环境、目标、预算和清理，报告中明确每项实际运行状态。 |

## 日志、观测与证据归档

下表给出新运行的归档要求。字段可以位于逐条记录、同目录元数据或清单中，通过 Run 和用例编号关联。各后端沿用现有文件结构，具体格式见[主机运行器](../ipcsec/runner.py)和[原生核验器](../ipcsec/native.py)。

| 层级 | 要保留的信息 | 现有文件示例 |
| --- | --- | --- |
| 运行身份 | Run ID 或运行目录、后端、场景或模式、源版本或源码哈希、实际配置与预算、语料身份、相关文件哈希。原生对照另核对二进制哈希。 | `manifest.json`、`corpus-meta.json` |
| 用例与结果 | 用例编号、输入字段或语料位置、预期分类、实际策略决定、结果及错误信息。原生对照核对是否转发和目标是否接收。 | `cases.jsonl`、`results.jsonl`、`fuzz-results.jsonl`、`target-audit.jsonl` |
| 时序与进程 | 写明时间来源和单位。原生时序用单调时间，模拟用逻辑时钟。涉及故障或恢复时保存监督进程状态、相关 PID、探针、恢复结果与清理状态。 | `monitor.jsonl`、`heartbeat.jsonl`、`cleanup.json` |
| 命令与失败 | 保存命令、执行环境、退出码、已产生的标准输出和错误输出。缺失、超时、提前停止或清理失败按实际记录，并保留已有原始材料。 | `host-execution.json`、`host-stdout.txt`、`host-stderr.txt` |

每次执行创建新的运行目录，保留原始输入、输出和失败记录。派生比较写入新报告，引用输入 Run 和哈希。日志只记录核验所需信息，敏感信息按[材料可见性约定](open-questions.md)处理。缺少观测时使用该格式支持的未知状态，例如 `null` 或 `INCONCLUSIVE`。`TIMEOUT`、进程退出、恢复和完整隔离各按自己的证据判定。
