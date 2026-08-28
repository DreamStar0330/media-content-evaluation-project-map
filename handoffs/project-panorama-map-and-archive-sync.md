---
topic: project-panorama-map-and-archive-sync
status: active
updated_at: 2026-08-25
source_thread: 01a036c0-998c-7960-ae2a-a32578a5d0a5
archive: docs/thread-archive-20260825-project-panorama-map-and-archive-sync.md
---

# 项目全景图与归档同步交接

## 当前结果

- `docs/project-map.json` 是全景图唯一内容源；HTML 与 Markdown 由 `scripts/render_project_map.mjs` 生成。
- 全景图使用收敛层级、分级字号、颜色和状态标识，节点上限为 32。
- 非 `noop` 归档同步更新全景图及 `archive_sync`；`noop` 只执行严格同步检查。
- 本项目内的项目级规则冲突以项目根 `AGENTS.md` 为准；完整优先级边界见该文件。

## 需要读取的文件

1. `AGENTS.md`
2. `docs/sops/project-operations.md` 的“线程归档与项目全景图同步 SOP”
3. `docs/project-map.json`
4. `scripts/render_project_map.mjs`
5. `tests/test_project_map_archive_sync.mjs`

## 验证入口

```bash
node scripts/render_project_map.mjs --check --require-archive-sync
node tests/test_project_map_archive_sync.mjs
node /Users/zyclaw/.codex/skills/thread-archive/scripts/rule_sync.test.mjs
```

## 后续边界

本主题没有待实施事项。调整全景图内容时只改 JSON 源文件并重新生成；执行归档时先完成 Codex 结算，任务保持可见，用户检查后再手动归档。
