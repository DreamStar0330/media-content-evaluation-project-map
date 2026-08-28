---
topic: g9l-media-coverage-expansion
status: active
updated_at: 2026-08-26
source_thread: 01a03bc6-4a01-7d73-8a0a-fd126a2229a9
archive: docs/thread-archive-20260826-g9l-media-coverage-expansion.md
---

# G9L 活动媒体覆盖扩展：下一线程目标

## 已完成基线

- G9L T+15 已接受：21 条同池、37 条晚发现补充、微博目标 58 条。
- 后置回归与 authority 动态回归已接受；最终实现提交 `b97e18918782beef91f6b6296b2934f2a0cc19e0`。
- Codex 独立聚焦回归 47/47、隔离完整回归 601/601，133 文件 seal 一致。
- 21 条同池微博只表示可比分析基线，不表示活动媒体覆盖完成。

## 下一步唯一目标

形成 G9L 单活动媒体覆盖扩展的任务合同与验收矩阵：盘点当前内容池和共享媒体库种子，明确微博扩大媒体库搜索、B站搜索、抖音已确认媒体账号撞库的发现范围、强身份、去重、入库、失败队列、人工复核和版本化证据要求，并据此定义活动页面何时可进入成熟度验收。

## 起步读取

1. `docs/project-snapshot.md`
2. `docs/current-state.md`
3. `docs/tasks/g9l-t15-live-monitor-diagnosis-20260826.md`
4. `docs/reports/g9l-t15-live-monitor-diagnosis-codex-audit-20260826.md`
5. `docs/tasks/g9l-authority-regression-final-green-20260826.md`
6. `docs/reports/g9l-authority-regression-final-green-codex-audit-20260826.md`

## 固定边界

- 新线程创建后先停在目标定义，不启动采集、实现、OpenClaw 派发、refresh、checkpoint 或部署。
- 微博、B站、抖音分别保留平台口径；缺失保持缺失，不估算、不跨平台换算。
- 只以稳定账号 ID、已确认内容归属或人工确认建立媒体身份。
- 晚发现内容不得混入 T+7→T+15 同池增长。
- 任何真实采集与部署在合同完成后另行取得用户授权。
