# 课程交付清单与当前缺口

状态：本地交接评审稿。首轮需求分析、规格及ADR见[first-round-submission.md](first-round-submission.md)；本轮文档核验不替代正式课程事件。技术证据核验通过不等于课程Release Gate或成绩通过。

| 交付域 | 当前资产 | 当前判断及责任 |
| --- | --- | --- |
| 首轮需求分析 | docs/requirements-analysis.md、release/first-round-submission.md | 首轮可评审稿，教师实际验收待记录 |
| Brief/Intent | docs/intent.md、问题框定、项目适配评估、review/teacher-approval-20261019.md | 教师已同意选题；最终验收未完成 |
| Design/Spec/Plan | 规格、Req/GWT矩阵、任务、ADR、状态图、双层Harness清单 | 已建设，人工确认版本及课程适用范围 |
| 原生实现 | 自建服务、合法客户端、有界Fuzzer、客户端网关、会话限流、监控及恢复 | 限定功能有实测；不等于全系统防护 |
| E1实验 | 原生技术对照、模型推理配置比较及ADR0002 | 新增负结果取舍NEEDS_MORE_EVIDENCE；正式E1、重复Trial、人工成本与伙伴质询待完成 |
| E2 Change | review/CH-01.md、候选配置、三组22例证据 | 候选模拟与回滚通过；Proposed，未批准或正式采用，原生仍为10 |
| E3审查 | release/e3-review-guide.md、内部INT-F-01及21例修复回归、20261223-peer-review-deng.md | 用户选定放行计数，主机修复通过；邓侧归档复核得分80/100并登记DEF-01至DEF-05，实机重跑和正式E3仍待执行 |
| 评价Agent | Schema v2、登记预检、冻结校准及原始响应 | 新格式构造通过，真实材料复测未通过；旧v1通过不外推，独立真值和隔离工作区待做 |
| 证据与版本 | 原始manifest、比较报告、只读核验、当前源码快照、2026-12-23复验记录 | 2026-12-23主机81项中78项通过、3项Registered manifest changed；handoff audit退出码1并报告历史摘要变化；不改写历史PASS或声称当前档案闭环 |
| 交接恢复 | VM/变异/恢复手册、伙伴步骤与记录模板 | 原作者恢复有实测，伙伴干净环境执行及签署待做 |
| 个人能力 | review/roles.md、两轮任务卡、个人解释、复查记录 | 张润泽/陈卫吉两轮实现与交叉验证由用户报告完成并签署，代码复查81项通过；修改身份、日志引用及冻结留存说明待收尾 |
| 演示与提交 | classroom-demo.md、evidence-index.md、本地ZIP | 已准备草稿，发布和最终签署待人工决定 |

## 本轮新课件适用范围（2026-10-31）

第03—04章交付以[本轮入口](chapters03-04-submission.md)为准：检查说明、可重查结果、可比方案与成本、伙伴至少一个关键比较的新输出及范围。邓一帆已提交归档复核与限流复算报告（得分80/100），但原始输出、独立新Run、实机重跑和签署仍待补齐，因此伙伴状态为PARTIAL_REVIEW。陈侧83/100报告的项目归属未核实，不作为本项目Gate依据。第04章不再要求每组建设评价Agent，旧表评价器资格不作为本轮练习必经门；整门课正式E1/E2/E3是否保留按教师总体安排，不删除历史待办或追认完成。第02章同行审查要求仍单独跟踪。

## 交接包构建与复核

```powershell
python -m ipcsec.handoff audit
python -m ipcsec.handoff package
python -m ipcsec.handoff verify-bundle --archive <生成的ZIP路径>
```

输出在build/handoff/唯一目录：ZIP、handoff-audit.json、source-snapshot.json、SHA256SUMS.txt。包内PACKAGE-MANIFEST.json记录每个文件哈希；不含SDK、VM磁盘、编译二进制、SSH私钥、build和.git。包保留历史失败及未完成记录，不作为公开发布操作。
审计选择7项历史证据和3组比较，另外检查历史manifest及事件恢复日志完整性。历史FAIL/INCOMPLETE保留并单列；它们不会因为所选修复版本通过而被改写。课程状态始终PENDING、伙伴复现false，直到有真实人工证据。
交接包不包含所有历史版本源码/二进制，因此不能声称包内当前源码与全部历史实验完全同版。SOURCE-SNAPSHOT是当前材料的冻结身份；历史manifest另指当时版本。

## 人工收尾顺序

1. 选题批准已记录；按现有课程要求准备正式E1/E2/E3及评价Agent交付。后续具体变更或验收以实际记录为准。
2. 成员已登记为张润泽、陈卫吉，互评组邓一帆；请独立伙伴按partner-reproduction.md实际执行并产生新证据。
3. 完成正式Change、Finding/回应与评价器校准；当前提案保持Proposed，未执行项保持未完成。
4. 两轮个人任务和限定签署已由用户报告完成；补修改身份与验证日志引用、如实说明冻结快照留存，最终提交签署另行完成。
5. 冻结最终提交版本后重新打包、核验、排练；由人决定最终提交或发布。
