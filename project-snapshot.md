# 项目快照

## 2026-08-26：G9L T+15 已收口，下一步转向活动媒体覆盖

G9L T+15 真实观测已由 Codex 接受：21 条同池内容、37 条晚发现补充，微博目标共 58 条。
后置回归与 authority 动态回归也已收口，最终实现提交为
`b97e18918782beef91f6b6296b2934f2a0cc19e0`；Codex 独立聚焦回归 47/47、隔离完整回归
601/601，133 文件 seal 一致，生产 rejection 审计日志在验收期间未变化。

当前 G9L 活动页仍处于覆盖建设阶段。21 条同池微博用于 T+7→T+15 可比分析，不代表活动
完整媒体覆盖。下一线程只定义 G9L 覆盖扩展任务合同：盘点当前内容池与共享媒体库种子，明确
微博扩大媒体库搜索、B站搜索、抖音已确认媒体账号撞库的发现、身份、去重、失败队列、人工复核
和版本化验收；创建时不启动采集、实现或部署。专题入口为
`docs/handoffs/g9l-media-coverage-expansion.md`。

## 2026-08-25：项目全景图与归档同步已固定

项目现以 `docs/project-map.json` 维护结构化全景图，并确定性生成 HTML 与 Markdown。全景图
采用收敛层级、分级字号、颜色和状态标识，集中呈现项目目标、研究骨架、已建成能力、当前
状态、下一步与口径边界。

本项目归档结算已固定同步门禁：非 `noop` 归档刷新全景图并使 `archive_sync` 与新的
`.thread-lifecycle-latest` 完全一致；`noop` 只做严格同步检查。项目根 `AGENTS.md` 是本项目
范围内最高项目级规则权威。专题入口为
`docs/handoffs/project-panorama-map-and-archive-sync.md`。

## 2026-08-25：完整回归与 catalog 有效样本合同已收束

V800 derived-view chain 合同 A 已由 Codex 接受，实现提交为
`4e7ee15c0d31b12903411ed27737e1b627c8e6f6`。N90/G9 动态数据基线合同 B 经过一轮最小纠正后
由 Codex 接受，最终提交为 `7e3cf27846b849b87d7a1a1b1ad0eee98d2c05fd`。Codex 在包含当前
工作树、ignored run evidence 与独立 `.git` 的全新镜像完成终验，生产 271 个数据与权威文件校验
不变。随后九家媒体有效样本合同由提交 `cfe4e694f7851ba8c048d4ab0f28d91dca7c3210` 收束：以
《社媒平台数据统计》底表身份锚点及 current included 内容、T+15 task、T+15 observation 三元关系
动态复算，Codex 独立终验聚焦 4/4、完整回归 585/585、0 failures、0 errors。

当前有效样本数为吴佩频道 5、踢车帮 4、30秒懂车/白宁的爱车时光/车扯各 3、
cici不飙车/小志说车/王诗奇Mr兔/莉卡电车姐姐各 2。九家均有明确身份与活动证据，无待人工裁决
case。G9L T+15 继续等待 2026-08-26 10:00（Asia/Shanghai）到期后的 live audit。终审见
`docs/reports/catalog-nine-media-valid-sample-closure-codex-audit-20260825.md`；归档连续性入口为
`docs/handoffs/catalog-nine-media-valid-sample-closure-20260825.md`。

## 2026-08-24：话题活动真实观测已终审接受，转入近七天回收复盘

`topic-activity-live-observation-20260814` 已由 Codex 在 v7 独立审计后写为
`accepted`，最终实现提交为 `e24ca89886e31b04596413b0f0a30793fafb2134`。结案时 G9L
保留 58 条 physical membership，其中 T+7 same-pool 为 21、late supplement 为 37；
T+15 目标为 baseline 21 + late 37，在 2026-08-20 审计时仍为 `not_run`。绑定原任务的
`openclaw` heartbeat automation 已删除。

下一任务只读复盘此前 OpenClaw 分包、Codex 额度不可用期间的实施与裁决材料，并核查
2026-08-17 至 2026-08-24 本应自动执行的 T+7/T+15 回收及实际效果。专题入口为
`docs/handoffs/topic-activity-live-observation-final.md`；不得在复盘中补采、重跑、push、
部署或清理 dirty 文件。

## 2026-08-14：OpenClaw → Codex 5 分钟 Heartbeat Pull 已真实通过

Codex 已还原 2026-08-12 成功链路并完成新一轮真实复现：恢复同一 OpenClaw session，
确认已接收并开始模型工作，或将唯一一次空白快照记为 `confirmation_pending` 后，启用绑定原 Codex thread 的 5 分钟 heartbeat；OpenClaw 以实际
`deepseek-v4-flash · medium` 完成提交 `688c11d` 并停止，automation 随后以
`<heartbeat>` 自动进入原任务。Codex 独立复跑 45/45、py_compile 和真实任务 CLI
全部通过，任务已写为 `accepted`。

本项目 Codex Desktop 默认闭环现为 `heartbeat_pull_loop`：source/target thread 相同、
复用唯一 OpenClaw session、完成门禁满足后先暂停 automation 再独立审计；queued、手动
转述、普通轮询和 CLI 启动都不算 delivered。稳定规则已写入 `AGENTS.md` §9.2、
§9.4–§9.6，决策已写入 `docs/decisions.md`。automation 当前保持 `PAUSED`；唯一未决
风险是 heartbeat 自身运行时公共暂停入口的可重入问题，专题入口为
`docs/handoffs/openclaw-codex-heartbeat-pull-loop.md`。

## 2026-08-14：内容治理 v8 已实施，待 fresh Codex 独审；handoff 再次未呈现

Codex 对 v7 的独立审计确认 byte-identical duplicate legacy old row 仍可通过 production
verifier，因此拒绝 v7 并派发 v8 最小修复。OpenClaw 已在唯一既有 session 中生成 v8
提交 `a29fc6d`，它是 `d5806e8` 的直接子提交；任务现为 `awaiting_codex_review`。v8 报告
自报唯一性修复、完整回归、45/11/9、34/17、真实 18765 与 UI 通过，但均尚未由 Codex
独立复验，不得视为接受。

报告称一次性 `openclaw-codex-handoff` 已调用，但用户没有在原 Codex 任务看到交接；成果
提交未丢失，transport 的精确故障层仍未知。用户已要求归档并在新任务继续：新任务先运行
import gate，只读其 `importFiles`，再独立验收 `d5806e8..a29fc6d`，并以只读证据定位
wrapper/worker/官方 Codex CLI 回传故障，随后按规则变更一致性门禁优化 canonical SOP、
脚本与测试。未 push、未部署，不扩大采集、不处理 N90 6 个重复 key，也不新建 OpenClaw
session。专题入口见 `docs/handoffs/new-car-media-evaluation-governance-audit.md`。

## 2026-08-14：内容治理 v7 完成，待 fresh Codex 独立验收

内容治理返修已推进到 v7：基线 `4e4f795`，实现提交 `d5806e8`，任务 `content-governance-remediation-20260813` 仍为 `awaiting_codex_review`。OpenClaw 实际执行档位为 `deepseek-v4-flash · high`；实施报告自报 legacy attestation、430/430 Python、20/20 Node、34/17、真实 18765 和 UI 通过，但均尚未由 Codex 独立复验，不得视为接受。

10:38 未自动衔接不是提交丢失：v7 合同因现有 wrapper 只能恢复来源 thread，而明确禁止调用并记录 `handoff_blocked_fresh_task_transport_unavailable`。用户已授权归档并创建 fresh Codex 任务。新任务先运行 import gate，只读其 `importFiles`，入口为 `docs/handoffs/new-car-media-evaluation-governance-audit.md`；独立审计 `4e4f795..d5806e8`、完整治理证据链、全回归、真实服务和浏览器 UI，并在回收后评估 Flash · High 的实际效果。未 push、未部署，不扩大采集范围或新建 OpenClaw session。

## 2026-08-12：浏览器批注修复实施完成，待 Codex 独立验收

用户集中批注的 V800 活动重复、Dashboard 数据截止、G9 抖音/B站补发现、候选自动裁决、活动页性能和 UI 排版已形成任务 `browser-comment-remediation-20260812`。OpenClaw 唯一会话已停止并生成单一实现提交 `0a8fd8a`，当前仅为 `awaiting_codex_review`；实施报告中的 293/293 回归、数据迁移、性能、真实 LaunchAgent/API 和多视口结果尚未由 Codex 独立复验，不得视为通过。heartbeat automation `openclaw` 已暂停，未 push、未部署。

继续工作只读 `docs/handoffs/browser-comment-remediation-audit.md`、任务合同、Prompt 与实施报告，从提交边界、V800 数量/哈希、G9 证据来源、候选裁决阈值、完整回归、真实服务性能和浏览器 UI 逐项审计。通过后才由 Codex 写 `accepted`；失败则退回同一任务与同一 OpenClaw session 最小返修。`AGENTS.md`、`docs/decisions.md` 另有 Codex-owned 流式进度规则 diff，必须与实现提交隔离结算。

## 2026-08-12：采集自动驾驶第四轮 v2 最终验收通过

`codex/collection-autopilot` 分支的采集自动驾驶与抖音定向任务已完成连续审计修复。最终实现提交 `45d69c3`，Codex 独立验收提交 `a3b912f`；A（全活动三平台采集自动驾驶）与 B（微博/B站先行、按命中媒体定向扫描抖音）均通过，总裁决通过，任务为 `accepted`。独立回归为 249/249 Python、20/20 Node，六场景 Python/Node authority parity、8 活动/16 平台 coverage 证据、LaunchAgent PID 82944 与 18765 API 均验证通过。未 push、未部署，唯一 OpenClaw 会话已停止，automation `openclaw` 已暂停。

本主题没有必须续办项。查询现状只读 `docs/handoffs/new-car-media-evaluation-collection-autopilot.md`、`docs/tasks/collection-autopilot.md` 和最终审计；不得再执行旧 round2–round4 Prompt。90 条 N90 历史 excluded membership 的 schema 外 `duration_seconds`、B站 MID 覆盖、owner 未映射与任何 push/部署/真实补采都属于新范围，须另行授权。

## 2026-08-10：站点产品化进入 Task 05

站点产品化 Task 01–04 已完成并由 Codex 验收：索引与轻量端点、共享页面外壳、分析优先 Dashboard、移动端与无障碍收束均已落地。Task 04 实现提交为 `ad111bd`，验收报告提交为 `bb7d6cb`；全量自动测试 110/110 通过，375/768/812×375/1024/1440 多视口、键盘和公开只读路径均已核验。线上版本未在本轮重新部署。

下一步仅执行 Task 05 分析可视化，由 Codex 直接设计、实现和验收：先审计版本化派生字段，再完成 Dashboard 平台分面横条图、活动 T+7→T+15 对比和媒体履历事件级点图/表。Task 05 通过后，本地 OpenClaw按 Task 06 执行机械构建、安全扫描和发布候选回归，Codex 负责最终复验；部署仍需用户单独授权。专题交接见 `docs/handoffs/new-car-media-evaluation-ui-productization.md`。

项目正在建设一套本地的新车统一解禁内容效果评估系统。第一阶段覆盖微博、抖音、B站、视频号，按平台账号分别评价；活动建立后在 T+7、T+15 做两次独立观察，以跨项目稳定性为媒体影响力的首要标准；不做评论口碑、销售归因或跨平台换算。

项目默认工作档位为 `5.6 Luna High`（模型 `gpt-5.6-luna`，推理 `high`），仅在确有必要时升级；机器可读配置见 `config/project-defaults.json`。该口径不修改应用运行时模型选择或 OpenClaw 配置。

截至 2026-08-03，上一轮 19 个媒体/68 条链接导入已确认是截断结果：`table-get` 虽标称 `A1:E360`，实际只返回 20 条数据行。随后用 `cells-get` 分段读取 `A1:E218` 与 `A219:E366`，完成完整快照：301 个唯一媒体、995 个非空平台单元格（微博 275、抖音 267、B站 204、视频号 249），987 个 URL、986 个规范化唯一 URL，去重后 994 个内容条目。旧产物已移入项目历史证据目录；真实 T+15 仍未执行。

四平台采集审计和统一适配层实施已完成。微博、抖音、B站各 5 条真实本地回归均通过；统一 schema、批次 manifest、失败队列、内容 ID 去重、多快照选择和 T+15 冻结表达已落地。视频号仍无样本、无明确采集器，保持未通过。详细证据见 `docs/four-platform-collection-acceptance.md` 与 `docs/unified-adapter-sample-regression.md`。

已补齐解禁项目、内容归属/人工复核、T+7/T+15 待办登记和平台内汇总的本地工作流。当前本地运行态登记 3 场活动、301 个稳定媒体主体与 990 条已纳入内容：N90 972、银河战舰700 13、小鹏 MONA L03 5。每项活动的 T+7 与 T+15 任务由本地服务按节点独立执行、追加保存批次与快照；T+1/T+3 暂停。活动详情支持总盘分平台、单平台和单媒体的同池长尾对比；抖音播放量和视频号全部指标均排除。首次 L03 T+7 真实到期批次因登录项缺少 Node 未启动采集器，已保留失败证据且未写入快照；自动发现内容仍未实现。

已有首个真实项目参数与本地证据：小米澎程 N90、静态品鉴、2026-07-30 21:00（北京时间）。当前本地 MVP 按媒体展示微博、B站、抖音和视频号，只统计已确认内容，同时保留完整源表单元格和内容条目。当前公开外显批次覆盖微博 273、抖音 267、B站 200、视频号 246 条 URL；视频号无稳定公开采集器，抖音公开播放 0 不视为真实 0，微博粗粒度播放不混入精确播放统计。`media_heat_v2` 保留当前项目内“总播放 60% + 总互动 40%”的对数归一化粗略热度参考，但不再展示单一名次或奖杯。页面并列展示热度参考、发布/已测平台覆盖和原始字段数据完整度；仅有一个已测平台时标为“单平台爆发”，不表示整体媒体领先。缺失不估算，不做跨平台价值换算。B站总互动包含点赞、评论、转发、收藏、投币和弹幕，收藏同时单独展示。媒体名下采用“媒体 → 平台 → 内容条目”折叠集合，条目保留链接、标题、发布时间、内容 ID、指标状态、确认状态和缺失原因。视频号可人工提交链接与数据，同链接通过 revision 保留修改历史；这不代表自动采集通过。当前数据仍不是 T+15；所有全量导入证据保留在本地。

页面编辑意见不再通过面板侧栏收集，统一在 Codex 对话框和侧边栏直接沟通。当前面板已移除本地备注模块；媒体卡片使用平台顶部简洁内容跳转按钮，抖音展示播放量缺失字段并提供已有链接的数据补录入口，视频号使用用户提供的原始 Logo 资源。后续只维护本地运行态，既有发布快照不再纳入本项目后续修复范围。

用户确认当前项目需要保留粗略媒体热度比较，以观察媒体权力地图；它不是跨平台价值换算或长期影响力结论。现已改为 `media_heat_v2` 三维并列展示，避免把单平台高表现误读为跨平台领先。

2026-08-04 已完成主视图 UI/UX 性能与无障碍修复：公开首屏改为约 0.4 MB 的媒体索引，详情按最多 20 家的可见媒体批次读取；本地面板默认显示 20 家，并支持搜索、筛选和单平台内排序。控件最小 44px，有可见焦点、状态/重试、减少动态和深色主题。线上私有站点尚未重新发布；本地 URL 由 macOS 用户级登录项持续守护，异常退出后自动重启。

继续工作先读：`AGENTS.md`、`docs/current-state.md`、`docs/decisions.md`、`docs/first-real-project-workflow.md`、`docs/four-platform-collection-acceptance.md`、`docs/handoffs/new-car-media-evaluation.md`。
