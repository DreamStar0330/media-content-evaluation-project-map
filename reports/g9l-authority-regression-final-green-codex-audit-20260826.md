# G9L authority 动态回归全绿收口 — Codex 独立审计

- task_id: `g9l-authority-regression-final-green-20260826`
- decision: `accepted`
- reviewed_commit: `b97e18918782beef91f6b6296b2934f2a0cc19e0`
- baseline_parent: `223688cbf8dac2358f2918e0557533a60c68988d`
- review_time: 2026-08-26 13:10 (+08:00)

## 裁决

实现提交满足任务合同。三处测试已改为随权威状态演进的持久语义，fixture authority 扫描已隔离到临时根目录；聚焦与隔离完整回归均全绿，生产活动数据及 rejection 审计日志在验收期间保持不变。

## 独立证据

1. 提交范围：相对 baseline 仅有任务允许的 5 个文件；提交父节点精确等于 baseline；索引干净，`git diff --check` 通过。
2. 聚焦回归：`tests.test_g9l_authority` 与 `tests.test_checkpoint_contract_closure_20260824` 共 47 项，0 FAIL / 0 ERROR。
3. fixture 隔离：聚焦回归前后生产 `data/jobs/run-authority-rejections.jsonl` SHA-256 均为 `40de56fcb411f4ce481070ff87cb72a2073831f876017e8a75add7b99d7462ea`。
4. 数据 seal：Round-1 before/after seal 文件字节一致；按 before 清单重新计算当前工作区 133 个文件，全部匹配。
5. 完整回归：在 `/tmp/codex-g9l-authority-audit.RNq53P` 临时镜像中补齐独立 `.git` 后执行 601 项测试，0 FAIL / 0 ERROR；生产 rejection 日志 SHA-256 保持不变。
6. 语义审阅：B站 selector 验证双字段 authority 与更新候选；terminal job 验证自身历史 manifest 引用自洽；真实 G9L long-tail 从 T+15 权威状态推导；fixture rejection 明确写入临时根目录。

## 说明

第一次不含 `.git` 的临时镜像仅导致 4 项依赖历史 Git 基线的测试无法完成；补齐独立 `.git` 后同一镜像完整回归全绿。该镜像设置问题未触及生产数据，也不影响最终验收结果。

实际 OpenClaw 档位为 `deepseek/deepseek-v4-flash · high`，无 provider fallback。Codex 独立完成事实复算、测试与最终裁决。
