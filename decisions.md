# 项目决策

## 2026-08-25：项目全景图随归档结算同步

- 项目全景图以 `docs/project-map.json` 为唯一内容源，HTML 与 Markdown 由
  `scripts/render_project_map.mjs` 生成；内容采用收敛层级、分级字号、颜色和状态标识，
  整图最多 32 个节点。
- 非 `noop` 归档必须把全景图纳入同一写入计划，并让 `archive_sync` 与新的
  `.thread-lifecycle-latest` 六字段完全一致；`noop` 不改写全景图，只运行严格同步检查。
- 本项目内的项目级规则冲突以项目根 `AGENTS.md` 为准。Thread Lifecycle Skill 提供通用
  生命周期机制，项目规则可增加更严格、更具体的全景图同步门禁。
- Codex 完成归档结算后保持任务可见，由用户检查并手动归档；直接操作应用归档按钮不会自行
  运行项目文件同步。

一致性门禁：

| 影响面 | 状态 | 结论 |
|---|---|---|
| Thread Lifecycle Skill 与全局入口 | 已修改 | 归档模型约束语义已同步，确定性测试 35/35 |
| 项目 `AGENTS.md` | 已修改 | 固定项目级权威与全景图同步高频门禁 |
| 项目详细 SOP | 已修改 | `docs/sops/project-operations.md` 持有完整同步流程 |
| 全景图源文件与生成物 | 已修改 | JSON 为唯一内容源，HTML/Markdown 确定性生成 |
| 项目测试 | 已修改 | 归档同步行为测试 3/3，严格同步检查为 current |
| 采集、schema 与产品指标 | 已验证无需修改 | 本决策只处理项目连续性与归档同步 |

## 2026-08-14：Codex Desktop 默认回收改为 5 分钟 heartbeat pull-loop

- 2026-08-12 历史任务与 2026-08-14 真实复现共同证明：本项目可用的自动往返是 Codex App 在原任务内定时拉取 OpenClaw 完成态并独立验收；OpenClaw 通过 wrapper/CLI 主动推送到 Codex Desktop 尚未形成稳定公共入口。
- 本决策取代本文中“CLI handoff 是正常完成路径”“heartbeat 默认暂停且只作 30 分钟故障兜底”“Desktop 默认 user_started_review_required”的旧默认；历史事故和当时证据保留，不改写。
- 当前唯一项目 SOP 为 `AGENTS.md` §9.2、§9.4–§9.6：默认 `heartbeat_pull_loop`，同一 source/target thread、同一 OpenClaw session、5 分钟周期；确认已接收并开始模型工作，或把唯一一次空白快照记为 `confirmation_pending` 后启用，完成门禁满足后先暂停再独立审计，失败只恢复同一 session。
- delivered 只认 automation 以 `<heartbeat>` 自动进入原 Codex thread 并启动独立审计；queued、手动转述、普通轮询和 CLI 进程启动均不算。
- Hub one-way SOP 继续作为任务显式声明且已单独验证的 `cli_resume_verified` 例外，不再覆盖本项目 Codex Desktop 默认路径。全局 `~/.codex/AGENTS.md` 超出本次项目授权范围；项目 AGENTS 已记录明确覆盖与实证理由。

一致性门禁：

| 影响面 | 状态 | 结论 |
|---|---|---|
| 项目唯一执行规则 | 已修改 | `AGENTS.md` 已替换旧默认并写完整状态分支 |
| 项目 live 运行 SOP/current-state | 已验证无需修改 | `project-operations.md` 明确委派规则以项目 AGENTS 为准；current-state 无互通默认 |
| 项目 transport schema/test | 已验证无需修改 | `heartbeat_pull_loop`、source=target、严格整数 5 已有 45 项测试覆盖 |
| Hub one-way SOP/worker | 已验证无需修改 | 仅保留显式 `cli_resume_verified` 例外 |
| 全局 AGENTS | 超出授权范围 | 项目层已显式覆盖，不静默修改全局规则 |
| 产品 schema/采集/UI | 已验证无需修改 | 纯协作调度规则，不改变产品实现或研究口径 |

## 2026-08-11：OpenClaw 负责采集迭代，Codex 只做一次最终审计

- 本地 OpenClaw 可以按真实活动结果自主调整三平台采集脚本、分批、重试和断点续跑，但最终运行时必须是本地确定性代码，不得依赖任何大模型。
- Codex 不常驻轮询或在实施中途修改工作区；任务只有进入 `awaiting_codex_review` 后才启动一次集中终审。OpenClaw 的阶段性自测、`CONTINUE_REQUIRED` 或“代码完成”均不构成验收通过。
- 最终审计必须覆盖六活动逐平台真实证据、append-only、单条微博/微博话题两个入口、initial/T+7/T+15、失败重试和服务重启恢复。2026-08-11 的当前时点补扫不得回填或冒充历史节点。

## 2026-08-10：站点产品化任务按设计判断强度重新分工

- Task 01 继续由本地 OpenClaw 完成索引、分页、缓存和确定性测试，Codex 验收；该任务已经开始，不改变其合同。
- Task 02—05 涉及共享界面、Dashboard、移动端/无障碍和分析可视化，改由 Codex 直接设计并实现，不再默认交给本地 OpenClaw。
- Task 06 由本地 OpenClaw 执行机械构建与回归，Codex 做最终视觉、研究口径、Git 和发布裁决；本地候选通过仍不等于获得线上部署授权。

## 2026-08-10：Codex 维护设计与规则，本地 OpenClaw 受约束实施

- Codex 主要维护 `AGENTS.md`、设计系统、任务合同、Git 基线与最终验收；本地 OpenClaw 不直接修改这些权威文件，只按 `docs/tasks/` 中的单项合同实施并提交证据。
- 站点产品化按“轻量接口 → 统一外壳 → Dashboard 观察优先 → 移动无障碍 → 分析可视化 → 本地发布候选”执行；任务未获 Codex 验收时不得进入下一发布依赖。
- 设计系统 `2.0.0` 将产品定义为研究型数据观测台，废止旧文件误选的夸张极简和 Newsletter/运营落地页模式。平台原始指标继续分开解释，设计变更不授权修改采集、schema 或研究口径。
- 本地验收、发布候选与线上部署分离；线上部署始终需要用户明确授权。

## 2026-08-05：主页发现改用跨平台标题指纹匹配（提升召回）

- 泛化验证（40 家媒体）暴露：旧逻辑按完整车型名（如“小米澎程 N90”compact 后整串）匹配主页卡片，卡片标题含 N70/N90/SkyNomad/澎程等变体时全部漏检，召回率仅 49%（23/47 底表内容）。
- 用户洞察：媒体不会为平台定制文案，微博与抖音文案大概率一致。据此将匹配改为指纹集合：显式 discovery_aliases（N90 项目加 `["小米澎程", "澎程"]`）+ 从项目微博 included 标题自动提取的强 token（含数字的 `[A-Za-z0-9]{3,}` 与 skynomad）。卡片与详情核验都用同一指纹集。
- 详情核验仍严格：作者主页精确匹配 + 发布时间窗口 + 指纹车型证据，指纹放宽只影响召回，不降低判定精度。
- 泛化验证批次：v2（旧逻辑 23/47）、v4（单层指纹过宽已弃）、v5（两级指纹：coarse 卡片粗筛含频率≥2 模型 token，strict 详情核验含 aliases+衍生；召回 47/47=100%，included 56 条全真相关含 10 条新候选）。

## 2026-08-05：抖音采集切换到标准 Playwright 模式并 revalidate

## 2026-08-05：抖音采集切换到标准 Playwright 模式并 revalidate

- 放弃 MediaCrawler CDP 现有浏览器方案（`CDP_CONNECT_EXISTING`）。原方案连 9222 共享 Chrome，受连接确认对话框/并发竞争影响不稳定（v8/v10/v11 失败、v4/v7/v9 成功），且 `skipping process cleanup` 语义不适合无人值守。
- 切换到标准 Playwright 模式：`ENABLE_CDP_MODE=False`、`HEADLESS=False`、登录态存 `browser_data/dy_user_data_dir`（用户扫码登录一次）。每次运行自启动浏览器、跑完自动关闭，0 残留进程；`collect_douyin_core_metrics.py` 增加最多 3 次自动重试与优雅退出（不强杀进程组）。
- 根因澄清：原自启动失败（v5/v6 account blocked）是 cdp_dy_user_data_dir 登录态过期（实测打开抖音为验证码中间页），不是无头指纹或生命周期问题。
- 验证：v12/v13 连续两次 20/20、单次尝试、0 残留 Chrome；含历史成功共 5 个 20/20 批次。`config/social-collection-paths.json` 抖音 MediaCrawler 路径已标 `revalidated_2026-08-05_standard_playwright_20_of_20_x2`（version 保持 2026.08.05.5，不动 Codex SOP）。GitHub A/B 路径仍 invalidated。
- 新登录助手：`scripts/login_douyin_media_profile.js`（Playwright 起 dy_user_data_dir → 二维码推飞书 → sessionid 轮询）。

## 2026-08-05：用户授权的 inferred 活动时间与身份复用

- 当用户明确授权，且用户提供的种子内容已满足同车型、同活动标签的可审计条件但没有官方解禁时间时，系统可用最早合格种子的带时区发布时间创建 `inferred` 活动。必须保存推导规则、源内容和可覆盖说明；不得称其为官方确认时间。
- 所有新活动在创建时必须复用媒体库稳定 `media_id` 与已验证的平台主页；名称差异只能作为别名，不得生成孤立的新媒体主体。无法确定映射时应显式保留冲突或待复核。

## 2026-08-05：微博发布时间的时区校准

- 当 MediaCrawler 微博详情记录同时给出 `create_date_time` 与数值 `create_time` 时，前者为带显式时区的发布时间权威来源；不得把数值字段再次按 UTC 转换为北京时间。数值字段无独立时区语义时，只可作为辅助排序或在与 `create_date_time` 一致性验证后使用。
- 吉利银河战舰700全球首秀的用户确认解禁时间为 2026-07-24 20:30（Asia/Shanghai）。已据此建立第二场正式活动 `geely-galaxy-battleship-700-static-20260724`；不把该活动的早期快照表述为 T+15 或四平台完整采集。

## 2026-08-04：多活动共享索引与站点导航

- 多活动底座采用“显式项目注册表 + 运行时聚合”：每个解禁项目仍保存独立原始事实和快照，活动库、媒体库和 Dashboard 从这些事实生成共享索引，不复制另一套可漂移的汇总数据。
- 跨项目媒体关联以稳定 `media_id` 为主键；名称不一致时保留别名并标记身份冲突，不靠名称相似度静默合并。
- Dashboard 的“高权力比重观察”在当前只按最近活动内 `media_heat_v2` 参考值排列，并强制显示活动样本量。未满足多活动样本时，不发布跨活动稳定性分或长期媒体权力总分。
- 关键页面使用可深链接的稳定 URL：Dashboard `/`、活动库 `/activities`、媒体库 `/media`、活动详情 `/activities/{project_id}`、媒体履历 `/media/{media_id}`。
- 本轮只建立多活动数据关系与信息架构，不实施定期抓取、活动候选识别或全媒体库扩采。

## 2026-08-04：本地面板以登录项守护，并避开受保护运行目录

- 本地 MVP 由 macOS 用户级登录项 `com.zyclaw.media-content-evaluation.mvp` 启动，监听仍严格限制为 `127.0.0.1:18765`；该服务在用户登录后启动，并在意外退出后自动重启。
- 运行中的项目目录固定在 `~/Library/Application Support/MediaContentEvaluation/project`。原“文稿”路径保留为同名软链接，避免改变日常入口，同时避开后台服务读取受保护“文稿”目录时的隐私权限拒绝。
- 不再把手工终端进程作为本地面板的常规启动方式；手动 `python3 scripts/mvp_server.py` 仅用于诊断。项目研究口径、采集边界、数据 schema 与线上只读发布边界均未改变。

## 2026-08-04：媒体主视图的性能与可访问性边界

- 公开展示采用“媒体索引先行、内容详情按需”方式：初始状态只保留筛选和排序所需字段，当前可见媒体最多 20 家时才请求其白名单内容详情。
- 平台原始指标排序只在用户明确选择一个平台后启用；默认热度参考不变，但不构成跨平台排序或长期影响力结论。
- 页面交互目标最小 44px，并持续提供键盘焦点、加载/错误重试、减少动态效果和系统深色主题支持。

## 2026-08-04：保留粗略媒体热度观察层（用户确认）

- 当前项目仍需比较不同媒体的热度，用于观察“媒体权力地图”；不因跨平台数据尚不可换算而取消这一观察层。
- 该观察层必须明确是当前解禁项目的粗略比较，不是跨平台播放价值换算、跨项目稳定性评分或长期媒体影响力结论。
- 现有 `media_heat_v1` 的单一总分、名次和奖杯容易将单平台高表现误读为跨平台领先；下一线程应重新设计展示与保护机制，区分热度、平台覆盖和数据完整度。
- 本条覆盖“等待补齐抖音和视频号数据后再评估是否修改排名”的暂缓决定；本线程尚未修改公式、数据或页面。

## 2026-08-04：媒体权力地图采用三维并列观察（已实施）

- 将当前项目的 `media_heat_v1` 升级为 `media_heat_v2`：保留总播放 60% + 总互动 40%、`log1p` 与当前项目内归一化的粗略热度参考值，但不再显示单一名次或奖杯。
- 每个媒体必须同时展示三个互不加权的维度：粗略热度参考、发布/已测平台覆盖、原始指标字段的数据完整度。覆盖与完整度不扣减、不放大热度参考值。
- 仅有一个已测平台时，必须标为“单平台爆发”；有两个或以上已测平台时标为“多平台观察”；没有可测平台时明确标为“暂无可测平台”。这些是数据范围提示，不是媒体评价标签。
- 页面仍可按热度参考值排列，方便观察当前项目的媒体权力地图；排列不是总体名次，也不得表述为整体媒体领先、跨平台价值换算、跨项目稳定性评分或长期影响力结论。
- 数据完整度定义为已确认内容中，适用的播放与平台互动原始字段里 `observed` 的比例；`missing` 保持缺失、不作为零值。人工补录、平台原始指标和线上只读边界保持不变。

## 2026-08-03：人工补录后自动重算（用户更新）

- 用户补充已有抖音/视频号候选链接的可靠指标后，该条记录自动视为用户确认，纳入当前项目 `media_heat_v1` 重算并更新项目内名次；不修改公式版本、不做跨平台统一总分换算。
- 抖音人工窗口仅允许编辑播放量；点赞、评论、转发、收藏使用已有抓取值并由服务端锁定。大数指标使用紧凑显示，悬停保留精确值。
- 媒体名称下方账号入口只允许指向媒体主页；无法确认主页时保持不可点击，不使用具体内容链接作为替代。具体内容统一由平台卡片按钮打开；已有人工补录入口显示为“修改数据”。
- 平台卡片右上角头像同样优先指向作者主页；B 站使用本地解析证据中的 `up_id`，抖音使用本地解析分享 URL 中明确的 `activity_info.social_author_id`，或通过 Chrome CDP 只读读取内容页中明确出现的作者主页链接。证据缺失或冲突时保持待登记，不根据视频 ID 推测主页。

## 2026-08-03：站点审计修复实现

- 本地面板与线上展示采用分离状态：本地保留人工复核、账号发现和已有链接数据补录；线上只发布 `read_only: true` 的展示白名单状态。
- 本地 POST 写入统一要求 loopback Host、同源 Origin、`application/json` 和会话级 CSRF token；复核与人工补录均核对项目候选白名单，复核按业务键幂等，人工补录通过 `Idempotency-Key` 幂等且保留同链接 revision 语义。
- 发布构建必须读取 `/api/state?view=public`，并在发布 HTML 中移除本地写控件、表单和 POST 代码；Worker 对写 API 统一返回 405，并设置安全响应头。
- 本轮不改变 `media_heat_v1`、名次、奖杯、采集数据、真实 T+15 或飞书状态。
- 发布使用既有 Sites 项目并保持仅所有者访问；版本 14 部署成功后，线上地址不变。

## 2026-08-03：站点审计后的修复范围

- 跨平台统一热度排名与第一阶段“不发布跨平台总分”的口径冲突已记录；暂不修改 `media_heat_v1`、名次或奖杯，待用户手动补充抖音和视频号数据后再评估。
- 下一轮只处理本地盲写防护、线上状态最小化、线上写控件移除和对应测试；排名明确排除在该轮范围外。
- 下一实施线程使用 `gpt-5.6-luna`、推理档位 `high`。

## 2026-08-03：项目默认模型档位

- 本项目默认工作档位固定为 `5.6 Luna High`，机器字段为模型 `gpt-5.6-luna`、推理 `high`，适用于后续 Codex 工作。
- 只有判断确有必要时才升级模型档位。
- 机器可读配置为 `config/project-defaults.json`；该决策不修改应用运行时模型选择或 OpenClaw 配置。

## 2026-08-03：T+7 改为本地站点调度（已于 2026-08-05 废止）

- 历史决策已被“仅 T+15 本地调度”取代；保留本节只用于解释旧批次，当前不再调用或保留 T+7 runner。

## 2026-08-05：回采收束为本地 T+15 自动触发（已于同日废止）

- 此为历史方案；已被下方“活动建立后的 T+7/T+15 全量观测与长尾对比”取代。

## 2026-08-05：Codex 独立权威与 T+15 本地调度（历史实现状态）

- Codex 跨项目 SOP 是唯一权威；受限兼容性验证无法完整、安全消费三平台摘要，因此与 OpenClaw 解耦，不再引用其脚本或将其作为运行时依赖。
- T+1/T+3/T+7 保留历史登记但均为 `paused`；本地面板只轮询 `scripts/run_t15_public_collection.py`。它只处理已纳入内容，成功且无失败才冻结；视频号无已验证路径会明确阻止冻结。
- 仅完成 dry-run 和确定性验证，未访问任何平台或执行真实采集。
- 已纳入的 `content-memberships.jsonl` 是 T+15 的权威目标范围；`candidate-metrics.jsonl` 仅为 N90 等全量导入项目的预计算便利视图。银河战舰700当前由归属记录生成 13 条目标（微博 9、抖音 4）。
- Codex 的跨项目社交数据 SOP 是唯一权威；本地 OpenClaw 仅做兼容性验证，失败即解耦。

## 2026-08-05：活动建立后的 T+7/T+15 全量观测与长尾对比

- 用户确认默认观察流程为：活动建立后先开展四平台内容发现；再于 T+7、T+15 各进行一次全量回采。内容发现自动化尚未实现，不得虚构已具备该能力。
- 两次回采均排除抖音播放量与视频号全部指标；抖音可保留其他可得公开互动字段，视频号保留内容与缺失/未采集状态。
- T+7 是可比基线，T+15 与同一内容池逐条、分平台比较，单独展示两期数值、绝对增量、增幅、可比覆盖率与缺失/晚发现内容；不做跨平台合并或换算。
- T+7 后新增确认的内容只能作为 T+15 补充观察，不能进入同池长尾结论。长尾结论先陈述事实与覆盖率；阈值未版本化前不自动添加“显著增长”等定性标签。
- 已在本地运行态实施：每个已登记活动均创建 T+7、T+15 两项独立任务，由本地服务逐活动轮询通用 `scripts/run_checkpoint_collection.py`；T+1/T+3 维持暂停。每次完成后追加保存批次、原始结果、标准化快照、失败队列和 manifest，不覆盖既有观察。
- 活动详情已增加“长尾观察”区，可按活动总盘（平台分别呈现）、单一平台或单一媒体筛选；仅展示同一平台、同一内容、同一原始指标的 T+7/T+15 值、增量、增幅与可比/晚发现/未采集范围。未改动发布构建或线上站点。
- 这次实施只完成回采编排与展示；自动发现并登记四平台内容仍未实现，且不因此宣称已能自动抓取。

## 2026-08-02：第一阶段研究边界

- 观察单位是新车静态品鉴、动态试驾等统一解禁事件。
- 第一优先级是上市后评价媒体与达人效果；第二优先级是比较车型热度、媒体选择差异与媒体权力更迭。
- 平台暂限微博、抖音、B站、视频号；同一媒体在不同平台的账号分别评价。
- 终版效果暂按 T+15 冻结。该窗口是研究口径，不是四个平台公开统一的算法规则；样本积累后用 T+1、T+3、T+7、T+15 增长曲线校准。
- 第一阶段不做评论情感、认知口碑、讨论扩散、销售线索、营销归因、发布时间策略、媒介预算评价或跨平台播放价值换算。
- 标题未出现车型名但时间与实际内容符合时可以纳入；不确定内容进入人工复核，由用户最终裁定。
- 媒体影响力以跨项目稳定性为第一原则。样本不足时只描述数据表现，不下“车马费媒体”等结论。
- 原始指标按平台分别保存；缺失值不得记为 0 或估算，派生指标必须保留公式版本并可复算。

## 2026-08-02：采集验收依据

- 飞书真实项目表中的四平台字段由本地 OpenClaw 已有链路产出。
- 后续验收应优先审计本地 OpenClaw 的已确认脚本、字段映射、运行入口和产物证据，不再用通用浏览器探针重复判定能力。
- 四个平台仍需分别记录：脚本存在、成功运行、字段可得、样本通过、T+15 回采、失败重试与已知限制。

## 2026-08-02：采集审计结论与下一阶段

- 微博、抖音、B站均只判定为“部分通过”；平台采集成功不能替代统一适配、快照、失败治理和去重验收。
- 视频号判定为“无样本/未通过”，单独做可行性验证；未实测前不填 0、不参与横向评价。
- 下一阶段先修复统一适配层，再以三平台各 5 条已知内容做真实回归；暂不推进评分或看板。
- 回归通过飞书机器人身份只读选样，只写本地批次目录，不写回飞书。
- 内容唯一键为 `platform + content_id`；表格行号仅保留为来源定位。缺失、平台不适用与真实 0 分开存储。

## 2026-08-02：统一适配层与小样本回归

- 统一 schema 版本为 `1.0.0`；原始层采用公开内容指标隐私白名单，不复制账号个人标识或登录态。
- 指标必须使用 `observed`、`missing`、`not_applicable` 三态；真实 0 只允许出现在 `observed`。
- 内容去重主键固定为 `platform + content_id`；同一内容不同采集时间的快照不得相互覆盖。
- 最新观察值与终版报告值分开：前者取最新采集，后者优先已冻结 T+15；没有真实解禁时间时保持 `ad_hoc/open`。
- 项目本地 runner 可以适配现行 MediaCrawler CLI，但本轮不修改 OpenClaw 既有脚本、配置或登录态。
- 三平台各 5 条小样本通过后，只能进入“稳定采集候选”；视频号未通过前，四平台整体仍不得判定通过。

## 2026-08-02：真实解禁项目工作流程

- 真实项目必须由用户确认解禁时间；发现窗口若未明确给出，先按前后各 24 小时记为临时默认，并不从内容发布时间推测解禁时间。
- 只有无歧义匹配可自动纳入；不确定内容进入人工复核队列，纳入/排除决定保留原因、时间和决策角色。
- 历史方案曾只调度 T+7；该方案已于 2026-08-05 被“仅 T+15 本地自动触发”取代。只有真实 T+15 成功回采后才允许冻结。
- 汇总公式版本为 `platform_summary_v1`，仅按平台分开统计已纳入内容、快照数、待复核数和原始指标三态，不生成跨平台总分。

## 2026-08-02：首个真实解禁项目参数

- 项目为小米澎程 N90 静态品鉴，统一解禁时间为 2026-07-30 21:00（北京时间）。
- 内容发现窗口暂按解禁前后各 24 小时；该窗口只用于候选发现，不等同于 T+15 终版统计。
- 以飞书底表作为候选来源；同一行含两个以上 URL 的记录优先处理，但每个 URL 仍需独立归属、规范化和去重。
- 底表 51 行精确命中中，微博 17、抖音 21、B站 11 进入第一阶段候选，小红书 2 行排除。

## 2026-08-02：N90 本地候选证据回放

- 使用飞书 `全平台数据` 只读导出生成 `data/projects/xiaomi-pengcheng-n90/`；revision 1622 前后不变，不写回飞书。
- 每个 URL 独立规范化、去重和归属；来源行多 URL 优先。短链无法唯一解析、发布时间缺失或其他不确定内容保持 `pending`，不自动纳入。
- 51 条候选按已确认合同落地为微博 17、抖音 21、B 站 11；小红书 2 条仅保留在排除证据，不进入第一阶段 schema 或平台汇总。
- 当前平台汇总只使用已纳入内容和 `ad_hoc/open` 来源基线；不执行真实 T+15，不把早期快照描述为终版。

## 2026-08-02：先做本地面板 MVP

- 在完成 N90 候选和证据登记后，先搭建只读本地面板，帮助用户可视化调整范围与复核顺序。
- 面板直接读取项目 JSON/JSONL 产物，展示项目口径、平台分开数量、人工复核队列和四个 T+ 节点；不引入评分、跨平台换算或远程写入。
- 本地面板监听本机 `127.0.0.1:18765`；常规启动入口由用户级登录项管理，手动 `python3 scripts/mvp_server.py` 仅用于诊断。

## 2026-08-02：N90 面板改为媒体维度

- 项目首页主视图按媒体展示，不按平台展示；每个媒体横向展开微博、B站、抖音和视频号列，平台汇总降为辅助视图。
- 主视图只展示已确认或由用户提供链接的自媒体：韩路、野生11、极速拍档-小乔、潼妮爱开车。该顺序是 MVP 展示顺序，不是跨平台影响力排名。
- 后续映射明确排除三垂（汽车之家、懂车帝、易车及旗下账号）、门户汽车频道（新浪汽车、搜狐汽车等）和垂类汽车媒体（太平洋汽车网、新出行等）。历史候选证据保留用于审计，不自动进入媒体主视图。
- 媒体身份以 B 站公开作者证据或用户提供的链接为依据；跨平台链接按标题族暂映射，必须保留人工复核入口，不把暂映射当成确定归属。
- 媒体主视图对同一底表行内、同平台同标题的 URL 别名做展示层合并；候选底表、候选指标和人工复核队列仍逐 URL 保留，不改变审计证据。

## 2026-08-02：用户纠正指标后收紧主面板

- 用户确认当前面板中的播放、点赞、评论、转发等快照与实际不符；不得用猜测值替换，也不得继续把旧快照当作展示事实。
- 新增 `metric-display-policy.json`，在重新核对前将媒体卡片和平台汇总的指标设为 `withheld`；原始观察文件继续保留，作为待核对审计证据。
- 人工复核改为媒体卡片内的直接“人工复核并确认”动作，只向项目本地追加 `review-decisions.jsonl`，不写回飞书；独立复核队列从主面板移除。
- 新增媒体录入流程不在本轮实现，先与用户确定字段、归属确认和展示排序方式。

## 2026-08-02：N90 回采与 B 站公开 API

- B 站优先采用本地 OpenClaw 已验证的公开接口 `api.bilibili.com/x/web-interface/view?bvid=...`，按 2 秒/请求节奏，本地写入原始记录和快照；不打开 B 站浏览器页面，不使用 Chrome 登录态，不写回飞书。
- B 站字段映射固定为 `view`→播放、`like`→点赞、`reply`→评论、`favorite`→收藏、`share`→转发、`danmaku`→弹幕、`coin`→投币；同一短链解析到同一 BVID 时保留每个来源 URL，同时只保留一个唯一内容快照。
- 本轮回采后，主面板策略由 `withheld` 调整为 `partial`：只展示最新成功快照；失败、源未返回或抖音播放源为 0 且无法证明真实为 0 的字段显示缺失，绝不沿用旧错误值。

## 2026-08-02：N90 面板交互口径（已实现）

- 后续不统计曝光口径，统一使用“总播放”；卡片排序为总互动在前，微博/B站追加总播放，抖音追加收藏；B站收藏既作为单独指标展示，也并入 B 站总互动，抖音收藏仍并入抖音总互动。
- B 站总互动包含点赞、评论、转发、收藏、投币和弹幕；平台内仍保留原始字段，不做跨平台换算。
- 媒体主视图将展示微博、B站、抖音账号入口，并增加账号发现候选流程；账号发现结果必须经用户人工确认后才进入项目。
- 当前项目热度公式固定为 `media_heat_v1`：总播放 60% + 总互动 40%，两项分别做 `log1p` 并除以当前项目最大值，输出 0–100 分。原始缺失不补 0；该计分分量贡献为 0、权重不重分配，同时报告 `coverage_weight`。排名只是 N90 当前项目展示，不是跨项目影响力或跨平台价值换算。
- 视频号先提供最简人工提交链接与数据入口，字段为拇指赞、转发、爱心赞、评论和播放量；写入本地并记录来源、采集时间和修改历史，不宣称自动采集通过。
- 账号发现的请求、候选和纳入决策均追加本地记录。B站仅使用公开 API；微博/抖音无安全公开路径时显式记为人工跟进，不使用或改动浏览器登录态。

规则变更一致性核对：

| 影响面 | 状态 | 结果 |
| --- | --- | --- |
| 唯一权威来源 | 已修改 | 项目 `AGENTS.md` 已固定“新数据只统计播放、曝光不代替” |
| 全局入口 / 调用方 | 已修改 | `dashboard/index.html` 和 `scripts/mvp_server.py` 已使用播放口径；HTTP 公开入口已回归 |
| 项目覆盖层 | 已修改 | 当前状态、决策、MVP 说明、证据、快照与交接已同步 |
| 引用 / schema | 已修改 | 旧字段 `play_or_exposure` 为兼容保留，schema 已明示新值仅可为播放 |
| 确定性脚本与测试 | 已修改 | 测试覆盖旧文案残留、平台互动键、热度公式和人工提交 |
| 生成物 / 索引 | 已修改 | 新增热度策略、账号发现记录与对应本地证据入口 |
| OpenClaw 旧批处理入口 | 超出授权范围 | 未修改；项目层通过适配和展示语义保证新口径 |

## 2026-08-05：允许候选实验，但不采纳当前 GitHub 路径

- 永久允许符合全局“隔离候选路径实验”门禁的新实现做真实 A/B；授权对象是受控实验流程，不是对任意 Cookie 导出、签名复用、验证码绕过或生产写入的永久豁免。
- 不采纳 `Douyin_TikTok_Download_API@42784ffc` 为生产路径：本次候选请求返回空 HTTP 200，且第三方默认日志会泄露临时签名 URL。安全日志问题已在本地 wrapper 层阻断，但请求有效性仍失败。
- 原 MediaCrawler 核心详情路径也因本次 0/20 浏览器目标关闭而暂时失效；修复浏览器生命周期并重新通过小样本前，不再把上午的 20/20 描述为当前稳定能力。

## 2026-08-05：N90 媒体库合并「汽车志/小志说车」为同一媒体主体

- 用户确认：底表中「汽车志」与「小志说车」为同一家媒体（个人号/工作室号/矩阵号形态，跨平台昵称不同），需要合并。
- 合并方向：保留已跨项目引用的稳定主键 `media-unknown-9edfe110`（小志说车），将 `media-unknown-329ab825`（汽车志）的全部平台账号与内容并入；`汽车志` 保留为别名。
- 数据改动：`media-identity-map.json` 与 `media-view.json` 的 profiles 301→300；同平台同 content_id 内容做展示层去重（如微博 5326484843530048 的 row 193/195 短链与长链）；`account-homepage-evidence.jsonl` 1 条、`candidate-metrics.jsonl` 4 条、`full-link-import-manifest.json` 4 条 media_id 重定向到 9edfe110，原名保留于 `media_id_history`/`merged_media_identities` 审计字段。
- 改前快照：`data/projects/xiaomi-pengcheng-n90/historical/identity-merge-20260805/`；审计记录：`data-corrections.jsonl`。
- 规则沉淀（AGENTS.md §2）：媒体主体可有个人号/工作室号/矩阵号，不同平台昵称不一致是常态；同一主体判定以人工确认或强证据为准，不得靠昵称相似度静默合并；合并必须保留别名与证据。

## 2026-08-06：活动媒体视图只含有发布内容的媒体（搜索池与视图解耦）

- 问题：通过首页「新活动解析入口」建活动时，`_inherit_media_library` 把共享媒体库（300 家）全部灌入活动 media-view，导致活动详情页显示大量未发布任何相关内容的媒体；同时搜索入库只写 memberships 不同步 media-view，导致有内容媒体反而看不见。
- 决策：
  1. 活动 media-view 只包含「确认发布了活动相关内容」的媒体；搜索池改从共享媒体库（`SHARED_MEDIA_LIBRARY` = N90 media-view）读取，`search_weibo_profile.mjs` 新增 `--media-library` 参数，创建流程不再调用 `_inherit_media_library`。
  2. 搜索入库 `_sync_search_media_view`：按 memberships 把有内容媒体（身份从共享库复制）挂进活动 media-view，幂等按 (media_id, content_id)。
  3. 候选复核池：弱证据候选（manual-review-queue）提供批量确认/排除界面；included 写 review-decision + memberships + media-view，excluded 写 excluded-out-of-scope；两者都从队列移除。新增 `POST /api/review-batch`。
- 数据修复：v800 media-view 300→33（267 家无内容媒体剪除，备份 `historical/media-view-prune-v800-20260629-20260806-100411/`，audit media_count 同步 33，`data-corrections.jsonl` 有记录）。银河 9 家中仅吴佩频道/踢车帮在 v800 有真实内容（此前 7 家系继承虚假计入）。
- 测试同步：`test_catalog_navigation.py` 参与媒体断言改为新语义（v800 只计入真实发布媒体；participation≥2 的媒体 300→45）。

## 2026-08-06：微博图文内容采集降级（无播放量字段不阻塞赞评转）

- 问题：`collect_weibo_exact_playback.js` 把「无视频播放量字段（online_users_number）」的图文微博误判为 source_not_returned 整条丢弃，赞/评/转也跟着丢。v800 T+7 首采 10/47 因此失败（实测微博存在、ok=1、赞评转可取）。
- 决策：微博存在（有 id/mid）但无播放量字段时返回 `observed_partial`，play_or_exposure=missing(no_play_field)，like/comment/share 正常采集；`collect_current_public_metrics.py` 消费端接受 observed/observed_partial，quality_status 标 partial。
- 效果：v800 T+7/T+15 补跑 47/47 全成功；播放总量 7,327,718、点赞 20,948、评论 6,560、转发 5,253。

## 2026-08-06：媒体库是独立维度（主数据与活动解耦，根源修复）

- 用户澄清构想：媒体库（/media 二级页）是单独的媒体维度，一切活动的媒体都从媒体库维度抓取，活动之间互不引用。
- 根源修复 `build_site_catalog`：媒体主体主数据（名称/账号/身份）改为从共享媒体库 `SHARED_MEDIA_LIBRARY`（N90 media-view）读取，不再从活动 profiles 聚合；活动只挂接参与记录（heat/activities）。活动增删不影响媒体库主体存在；活动发现的库外媒体作为增量主数据加入（媒体库持续增长）。
- 账号合并键从（平台+账号名+profile_url）改为（平台+账号名）：同账号跨活动补充主页 URL 而非新增重复行（cici 的微博 URL 此前导致重复账号条目）。
- 删除废弃的 `_inherit_media_library`（「活动继承媒体库」概念彻底移除，已无调用）。
- 效果：媒体库恒为 300 家（与活动无关）；v800 活动 33 家、银河 9 家中仅 2 家真实参与 v800（吴佩频道/踢车帮）；v800 T+15 完成后这 2 家 valid_sample_count=1。81/81 测试通过。

## 2026-08-06：多平台泛化发现接入（B站泛化脚本 + 抖音/B站入库）

- **B站泛化发现脚本** `scripts/discover_bilibili_activity_candidates.py`：纯公开 API（WBI 签名取自匿名 nav，无需登录/代理），按车型+别名关键词搜索（`order=click` 播放量排序，pubdate 翻不到 40 天前内容已实测），过滤媒体库 B站账号名（183 家，无 mid 只能按作者名）+ 时间窗口 + 两级指纹（coarse 品牌词粗筛 / strict 型号 token + 品牌词核验）。B站软限流表现为 code=0 + 空 result，脚本带 30/60/90s 退避重试。
- **抖音发现脚本** `discover_douyin_activity_candidates.mjs` 新增 `--media-library` 参数（发现池从共享媒体库取，不再依赖活动视图）。
- **入库泛化**：`_ingest_weibo_search_candidates` 平台通用（weibo/bilibili 走 candidates.jsonl；视频门禁仅 weibo）；新增 `_ingest_douyin_discovery_candidates`（读 included-candidates.jsonl）；`_sync_search_media_view` 平台通用（metrics 模板按平台，身份从共享库复制）；新增 `POST /api/discovery-ingest {project_id, batch_id, platform}`。
- **候选索引全量扫描**：batch-id 不按 `{project}-` 前缀命名导致 glob 漏匹配（v800-bili-discovery-v1 对不上 v800-20260629-*），改为全量扫 data/runs（content_id 跨平台全局唯一）。
- **v800 实跑结果**：B站 9 候选（8 high 自动入库 + 1 low 复核），8 家媒体全部已存在于微博 30 家 → 双平台媒体；页面 included 45（微博 37 + B站 8）。

## 2026-08-06：B站主页内搜索正解（页面导航取代全局搜索撞库）+ 发现即快照

- **用户纠正**：B站不该像初版那样「全局搜索 + 媒体账号名撞库」（大海捞针、低效）；应像微博 `search_weibo_profile.mjs`（媒体主页内 `searchProfile?uid=&q=`）一样，在每家媒体自己的 UP 空间内搜索。
- **接口验证**：B站 UP 空间搜索 API `x/space/arc/search?mid=&keyword=&order=click`（播放量排序）存在且可用，但**匿名调用配额极低**（几次后 -799/-352/412），且 WBI 签名版与老版都会被限；全局 `search/type` 的 author/mid 参数被忽略无法限定 UP。登录态（扫码）下配额仍受 IP 级限流影响。
- **正解路径**：`space.bilibili.com/{mid}/search?keyword=xxx` 页面导航 → 页面自身发起带签名的 arc/search（完整浏览器指纹 + 登录 cookie，不受 -799 限流）→ 点击「最多播放」排序 tab（order=click 播放量降序）→ 提取 `.bili-video-card` DOM（BV/标题/播放量 stats/日期）。播放量「18.2万」格式解析为整数（万 → ×10000）。
- **搜索词拆分**：中英混合词（尊界V800）触发 -352/412，拆为纯中文段（尊界）+ 独立 ASCII token（V800）分别搜。
- **mid 解析**：媒体库 183 家 B站账号无 mid，靠 b23.tv 短链重定向 → BV → view API 拿 mid（4 家 identity_evidence 已有）；纯名字账号用 bili_user 搜索取最大粉丝号。
- **新脚本** `scripts/search_bilibili_profile.py`（CDP 9223 登录浏览器页面导航模式）+ `scripts/probe_bili_space_search.js`（探测工具）；初版 `discover_bilibili_activity_candidates.py`（全局搜索撞库）弃用。
- **发现即快照（用户确认）**：抓取/发现平台内容时，若候选已带详情指标（B站 detail API view/like/reply/share/favorite/coin/danmaku；抖音详情 SSR statistics；微博视频探测 statuses/show），high 置信入库时同步写 `checkpoint=initial` 快照到 source-observations.jsonl（幂等去重），T+7/T+15 增长从首次观察即可对比。微博分类器 `weibo_video_classifier.py` 增加 probe_with_metrics 顺手采集指标。

## 2026-08-06：页面快照显示架构修复（initial 快照可见）+ 话题页建活动

- **问题**：享界 G9 活动页显示「有 199.8 万播放、采集 26 条」但页面无数据。根因：`display_observations` 只选 completed 的 T+7/T+15 快照用于页面覆盖（priority 2/3），initial/ad_hoc 快照 priority=0 永不显示。新活动只有 initial 快照 → 页面空白。
- **修复**：`display_observations` 给 initial/ad_hoc 快照最低优先级 1（新活动建完立即显示发现即快照数据），completed T+7/T+15 仍覆盖（priority 3/2）。泛化影响所有活动：新活动（g9）立即可见，老活动（v800/L03）T+7/T+15 不受影响。
- **g9 数据修复**：2 条 ad_hoc 种子快照（花叔/类星频道）无采集数据——首轮 2 页抓取有、3 页全量时被挤出话题页排序，补采后升级为 initial。g9 最终 28/28 快照全带数据（播放 254 万、点赞 3286、评论 1590、转发 783）。
- **话题页建活动流程**（`scrape_weibo_topic_videos.mjs`）：s.weibo.com/video 话题页 → 3 页全量抓取视频帖子（mid/uid/nickname/时间/文本）→ 匹配共享媒体库（uid）→ 建活动种子 + 补录全部话题页帖子 → CDP statuses/show 直接采播放/转评赞写 initial 快照 → 再跑媒体库主页搜索补全。纯规则无 LLM。
- **跨活动身份冲突修复**：补录 profile 用 `weibo-{uid}` 临时 ID 会撞媒体库稳定 ID（秋晨同学/科技九洲君/吴佩频道），需用 `resolve_stable_identity` 对齐到媒体库 media_id；否则 catalog 的 `validate_shared_media_identities` 崩溃。
- **测试断言同步**（数据推进）：activity_count 4→5、media_count 300→311、included 1035→1063、participation≥2 媒体 42→46、吴佩 participation 3→4（新增 g9）、catalog 首个活动改为按 project_id 查找（embargo 排序最新在前）。

## 2026-08-06：N90 T+7 过期播放量标注（手动 vs 自动时间维度差）

- **背景**：N90 有 12 条抖音内容由用户手动提交播放量（8/3 采集，v.douyin.com 短链如 `_ikQMJg3aa0`）；T+7 今晚 21:00 自动跑（8/6 采集，数字 aweme_id）。两批数据时间维度不一致——自动互动是新值，手动播放量是旧值。
- **方案**：`apply_manual_submissions` 增加 stale-playback 检测：当同一 content 的自动 checkpoint 快照 collected_at 晚于手动提交 collected_at 时，item 打 `stale_playback: true` + `stale_playback_since` + `stale_playback_source`。
- **短链解析**：手动提交用 v.douyin.com 短码、自动快照用数字 aweme_id，`_resolve_content_id` 从全项目 memberships 构建短码→数字 ID 映射（267 条），先解析再匹配。坑：短码==content_id 的提前 return 会跳过映射，需删除。
- **前端**：`renderPlatformCell` 检测 stale 项，显示「⚠️ N 条手动播放量已过期」徽标（含采集时间提示）。
- **调度器**：轮询间隔 30s → 1800s（30 分钟），T+7/T+15 到期窗口内必然触发，纯本地脚本无 AI。
- 测试：81/81（断言同步 included 1063→1104、participation≥2 46→56）。

## 2026-08-06：微博话题页全量翻页 + 首页新媒体活动入口

- **需求**：首页（Dashboard）增加「微博话题页 → 新媒体活动」路径——粘贴 s.weibo.com/video 话题页链接即建活动。
- **翻页真相（实测，推翻 3 页经验）**：s.weibo.com 视频页第 1-3 页每页 10 条（有「下一页」按钮）；**第 4 页起每页约 5 条且「下一页」按钮消失，但 `?page=N` URL 翻页仍返回新内容**（系统推荐填充），直到话题穷尽。G9 话题实测 ~9-11 页、45-54 条。**必须翻到「连续两页无新 mid / 连续两页空页 / 风控 banner」才停，严禁固定页数上限。**
- **实现**：`scrape_weibo_topic_videos.mjs` 支持 `--job-id`（写 candidates.jsonl + manifest，直接对接 `_ingest_weibo_search_candidates` 入库链路）；后端 `POST /api/topic-activity` + `_run_topic_activity`（抓取 → 建活动种子 → 入库 + initial 快照）；前端首页新增「微博话题页 → 新媒体活动」卡片（复用 linkFetch/pollJob 模式）。
- **ingestion 增强**：`_register_candidate_batch` 在 membership 已存在（种子先注册）时仍允许写 initial 快照——候选带指标则补数据，解决「先注册后采集无数据」问题（顺带覆盖历史 ad_hoc 无数据场景）。
- **坑**：① `create_embargo_project` 要求带时区时间戳，window 参数必须含 `+08:00`；② CDP `/navigate` 是 POST（旧脚本残留 GET 冗余）；③ 标题需剥离 DOM 前缀；④ `/api/topic-activity` 写请求需同源 Origin 头。
- 测试：88/88（含 topic 路径兼容）。

## 2026-08-12：Codex 自动闭合派发—回收—纠偏循环

- 用户确认：已授权目标与本地实施后，同范围、可逆、无需新业务选择的常规返修，不需要用户手动发送“继续/修复完成”。Codex 负责自动派发、CLI 回传后的回收独审、版本化纠偏 Prompt 与同会话再派发；各阶段按后文“一来一回”执行，不让 Codex 与 OpenClaw 同时保持模型运行。
- 唯一权威来源为项目 `AGENTS.md` §9.6；压缩前历史快照保持原文与原始 SHA 含义，不承载新规则。
- 闭环始终复用原任务、原 OpenClaw session、原 Codex 回收目标和既有 automation；每次派发仍由 Codex 明确裁决 DeepSeek 模型级别与推理档位。
- 自动返修不扩大用户授权，不包含 push、部署、外部写入、权限变化、破坏性操作或研究口径/schema 变化；不降低独立验收门禁。
- 若旧 Prompt 已耗尽 commit 上限，Codex 可为已复现的最小缺口显式授权一个直接后继纠偏 commit，保留历史且禁止 amend/reset/rebase。

规则变更一致性核对：

| 影响面 | 状态 | 结论 |
|---|---|---|
| 唯一权威来源 | 已修改 | `AGENTS.md` §9.6 新增高频硬门禁 |
| 全局入口/调用方 | 已验证无需修改 | 项目根 `AGENTS.md` 自动注入；不改变全局 OpenClaw/Codex 规则 |
| 项目覆盖层 | 已修改 | 同一节明确授权边界、循环与停止条件 |
| 引用/SOP | 已验证无需修改 | 任务、Prompt 与 automation 按 AGENTS 动态生成；历史展开快照不得改写 |
| schema/确定性脚本/测试 | 已验证无需修改 | 纯协作流程文档，不改变数据 schema 或运行代码 |
| 生成物/索引 | 已验证无需修改 | 既有 `docs/index.md` 已索引展开参考，无新增索引对象 |

## 2026-08-12：OpenClaw 实施过程必须流式可见

- **已由 2026-08-13“一次启动确认后停手”决策取代。** 本节只保留历史纠错背景，不再授权 Codex 在 OpenClaw 实施期间持续 tail、每 60 秒更新或分阶段续派。
- 用户明确纠正：派发一个只能在整轮结束后返回的静默 OpenClaw 命令，再由 Codex 连续空等待，会造成双方看似空转，今后禁止。
- 项目唯一权威为 `AGENTS.md` §9.2、§9.4、§9.6：派发前必须先验证可用的流式通道；优先 PTY/逐行 stdout/trajectory。入口不支持流式时，将同一任务拆成有验收边界的阶段并复用同一 session，不能另开会话。
- 历史做法曾要求最长 60 秒提供一次更新；该做法现已废止。当前只确认一次开始，随后由 OpenClaw 自行留存 trajectory/报告并在完成时主动回传。

规则变更一致性核对：

| 影响面 | 状态 | 结论 |
|---|---|---|
| 唯一权威来源 | 已修改 | 项目根 `AGENTS.md` §9.2/§9.4/§9.6 |
| 全局入口/调用方 | 已验证无需修改 | 本规则限定当前项目；项目根 AGENTS 自动注入 Codex 与 OpenClaw，不修改全局规则 |
| 项目覆盖层 | 已修改 | `docs/decisions.md` 记录新决策并澄清 heartbeat 角色 |
| 当前 automation | 已修改 | `openclaw` heartbeat 改为报告实质进展，仅负责恢复/回收 |
| 引用与历史 SOP | 已验证无需修改 | `docs/sops/project-rules-expanded-reference-20260812.md` 与 thread archive 是历史展开/当时证据，不回写篡改；项目操作 SOP 明确以 AGENTS 为权威 |
| schema/确定性脚本/测试 | 已验证无需修改 | 纯协作与展示流程，不改变产品数据 schema 或运行代码；以残留语义扫描和真实派发入口检查验收 |
| 生成物/索引 | 已验证无需修改 | 未新增需索引的独立 SOP；决策记录已在既有索引范围内 |

## 2026-08-13：OpenClaw 完成后必须主动回传原 Codex 任务（传输实现已被 2026-08-14 决策取代）

- 用户明确纠正：本地 OpenClaw 完成后不能只写 `awaiting_codex_review` 并停住，等待用户手动告诉 Codex；必须主动回传完成信号并唤醒原 Codex 任务进入独立审计。
- “push 过来”在本项目中指任务完成回传，不是 Git 远端 push。未经用户明确授权，既有“不 git push、不部署、不外部写入”边界不变。
- 项目唯一权威为 `AGENTS.md` §9.2、§9.4、§9.5：每次派发必须记录原 thread、任务、session、工作区、automation 和完成回传通道；OpenClaw 完成时原子写齐 commit、报告/证据、测试、运行态与 blocker，再调用 `/Users/zyclaw/AgentMemoryHub/bin/openclaw-codex-handoff`。该入口使用 ChatGPT/Codex 桌面应用自带并已登录的官方 CLI `/opt/homebrew/bin/codex`，按 thread+task+commit 去重、后台恢复原 thread 并保留回执。heartbeat 只作低频故障兜底，禁止每分钟运行模型轮询。

规则变更一致性核对：

| 影响面 | 状态 | 结论 |
|---|---|---|
| 唯一权威来源 | 已修改 | 项目根 `AGENTS.md` §9.2/§9.4/§9.5 新增完成主动回传硬门禁 |
| 全局入口/调用方 | 已验证无需修改 | 规则限定当前项目；项目根 AGENTS 自动注入 Codex 与 OpenClaw，不修改全局规则 |
| 项目覆盖层 | 已修改 | 本决策明确“任务回传”与“Git push”的语义边界 |
| 当前 automation | 已修改 | 恢复为 30 分钟低频故障兜底；正常完成由 CLI handoff 触发，不再每分钟轮询 |
| 任务/Prompt 生成 | 已修改 | 后续任务与 Prompt 必须包含 handoff 的 thread/task/report/session 参数；本轮 v2 Prompt 已同步 |
| CLI/确定性脚本/测试 | 已修改 | 官方 CLI 0.147.0-alpha.6.5 已链接到 `/opt/homebrew/bin/codex`，ChatGPT 登录与 doctor/网络通过；handoff 脚本有状态、提交、路径、去重锁和 dry-run 门禁 |
| 历史 SOP/生成物/索引 | 已验证无需修改 | 历史展开与归档不回写；未新增独立 SOP，`docs/decisions.md` 已在现有索引范围 |

## 2026-08-13：Codex ↔ OpenClaw 改为“一来一回”（resume 语义已被 2026-08-14 决策取代）

- 用户确认：Codex 派发后继续保持 turn、持续 tail/轮询 OpenClaw 会同时消耗两侧模型与工具成本，应停止这种并行等待。
- 正常链路固定为：Codex 写合同并恢复唯一 OpenClaw session，确认启动后结束当前 turn；OpenClaw 独立实施；完成时用一次性 Codex CLI handoff 唤醒原 thread；Codex 在新的 turn 做独立验收。
- 正常任务不启用 heartbeat，既有 heartbeat 保持暂停。只有 handoff 明确失败、会话异常停止或用户明确要求监控时，才临时启用至少 30 分钟间隔的故障兜底，恢复后立即暂停。
- “无需用户干预”保留，但通过多个短而互斥的 turn 实现，不再要求 Codex 在 OpenClaw 实施期间持续输出进度。OpenClaw trajectory、测试日志和报告仍须保留，供回收 turn 审计。

规则变更一致性核对：

| 影响面 | 状态 | 结论 |
|---|---|---|
| 唯一权威来源 | 已修改 | `AGENTS.md` §9.2、§9.4、§9.6 改为互斥 turn 的一来一回模式 |
| 当前 OpenClaw 任务 | 已验证无需修改 | 已记录唯一 session、任务、工作区和 CLI handoff；继续运行，不打断 |
| 当前 automation | 已验证无需修改 | `openclaw` heartbeat 已为 `PAUSED`，不参与正常完成 |
| CLI/worker | 已验证无需修改 | writer lock、deferred 与去重机制正用于 Codex turn 结束后的安全恢复 |
| 全局规则 | 超出本项目授权范围 | 本次只修改当前项目铁律，不静默修改全局 `~/.codex/AGENTS.md` |
| 产品 schema/采集/UI | 已验证无需修改 | 纯协作调度规则，不改变产品数据或实现 |

## 2026-08-13：OpenClaw 派发采用“最低充分模型”

- 用户指出此前 `Flash · High` 已能完成同类实现，后续模型档位应按真实复杂度和失败证据准确选择，避免因保守心态持续使用 `Pro · Extra High`。
- 模型和推理档位分开裁决。默认路由：单文件/少量局部、机械实现、明确测试闭环且低数据风险使用 `Flash · Medium`；多文件逻辑、非平凡分支/幂等或常规数据一致性使用 `Flash · High`；需要 Pro 的语义能力但推演路径清楚时可用 `Pro · Medium`；高歧义架构、跨层 append-only/不可逆数据修正、安全边界或 Flash 实证不足时再用 `Pro · High`；`Extra High` 必须记录为什么 `High` 不足。
- 不因任务重要、旧 session 当前模型较高或方便继承而过配；也不为节省成本降低必要的安全与数据验证。Codex 独立验收门禁不随模型档位下降。
- 当前 `content-governance-remediation-20260813` 的既有 OpenClaw session 实际为 `Flash · High`；追加 Prompt 不能把它中途切为 Pro。后续必须按 session 创建边界选择档位，并在回收时核对真实生效值。


## 2026-08-13：OpenClaw → Codex 完成回传改为严格单向（resume 传输已被 2026-08-14 决策取代）

- 最近两次 `ceb2566`、`a2591df` 回传虽然由 wrapper 启动官方 Codex CLI，但 OpenClaw 随后读取 writer lock/receipt/Codex events、终止 ChatGPT app-server 并等待独立审计完成，破坏实施者/验收者隔离并造成双侧并行消耗。
- 唯一权威改为 `/Users/zyclaw/AgentMemoryHub/workflows/codex/openclaw-codex-one-way-handoff-sop.md`：OpenClaw 只调用一次 wrapper，收到不透明 `queued_one_way` 后立即结束；确定性 worker 在后台通过官方 Codex CLI 推送。
- wrapper 不再向发送方泄露 receipt 路径、worker PID、writer-lock 状态或 Codex event；worker 不再生成 `codex-events.jsonl`，不检查/持有 writer lock、不操作 Codex 进程，只在官方 CLI 返回 active-writer 冲突时无模型重试。
- 明确禁止 OpenClaw 直接调用 Codex CLI、读取 `~/.codex`、检查/终止 ChatGPT/Codex/app-server/code-mode-host、轮询审计或等待裁决。旧“kill app-server 释放锁”“等 Codex 审计结束”语义全部废止。

一致性门禁：

| 影响面 | 状态 |
|---|---|
| Hub 唯一 SOP | 已修改 |
| handoff wrapper/worker | 已修改 |
| OpenClaw active AGENTS/TOOLS/memory/learning | 已修改 |
| local-openclaw Workbase | 已修改 |
| 项目 AGENTS（当前 worktree + canonical） | 已修改 |
| 项目 decisions（当前 worktree + canonical） | 已修改 |
| 社交采集/schema/研究口径 | 已验证无需修改 |
+

## 2026-08-13：派发只确认一次开始，随后 Codex 必须停手

- 用户明确要求：只要确定任务已经派发、原 OpenClaw session 已接收并开始实施，Codex 就结束当前 turn，等待对方按 one-way SOP 主动回传；不得监控、轮询或空转。
- “开始实施”的最低证据是同一 session 出现首个实质动作，例如读取任务、核对 HEAD 或启动首项测试；只有本地 PTY/session id 不足。Codex 最多做一次启动确认，不等待阶段结果，不持续读 trajectory/session/进程，也不把任务拆成需要中途续派的阶段。
- 正常下一步只能由 `/Users/zyclaw/AgentMemoryHub/bin/openclaw-codex-handoff` 唤醒新的验收 turn。例外仅限启动明确失败、验证码/新授权或用户明确要求监控。
- 本决策覆盖 2026-08-12“最长 60 秒流式更新”和分阶段续派语义；OpenClaw 自身保留 trajectory 与报告，Codex 回传后再集中读取，既保持证据也避免双侧模型并行消耗。

规则变更一致性核对：

| 影响面 | 状态 | 结论 |
|---|---|---|
| 唯一权威来源 | 已修改 | one-way handoff SOP 新增派发侧启动确认与强制停手门禁 |
| 全局入口/调用方 | 已修改 | `~/.codex/AGENTS.md` 写入跨项目默认的一来一回规则 |
| 项目覆盖层 | 已修改 | 项目 `AGENTS.md` §9.2/§9.4 与本决策同步 |
| OpenClaw 活动规则 | 已验证无需修改 | 完成侧已要求一次 handoff 后立即结束，不需要读取 Codex 状态 |
| wrapper/worker/tests | 已验证无需修改 | 本次只改变派发侧模型生命周期，不改变确定性单向投递协议 |
| schema/产品代码 | 已验证无需修改 | 不涉及数据 schema、采集或产品运行代码 |

## 2026-08-14：CLI handoff 不再恢复来源 Codex thread（已被下述最终决策取代）

- 只读体检确认昨晚“线程被占用、无法打开”不是 rollout 损坏，而是 handoff worker 运行 `codex exec resume` 后持有来源 thread writer；早期成功投递也会在整个验收期间占用原任务。
- 官方 CLI 当前没有 send-only 子命令，`exec resume` 是完整 Agent 回合。因此“只使用 Codex CLI 通信”不能再解释为由后台接管原任务。
- 唯一 SOP 与 worker 改为 `codex exec` 新建独立验收任务；来源 thread 只作 lineage，禁止 resume、写入、导航、归档或占用。OpenClaw queued 后结束，Codex 派发确认后结束，中间没有任一模型轮询。
- 同一实施任务的返修继续复用原 OpenClaw session；每个新 implementation commit 的回传创建新的 Codex 验收任务。项目 task/report/commit 是跨任务事实载体，不依赖来源聊天历史。
- 已运行 OpenClaw session 不能由追加 Prompt 中途换模型。以后任务合同必须记录真实生效档位；若档位不符合要求，只能明确沿用或在获得用户授权后重建 session，不得宣称已切换。

一致性门禁：

| 影响面 | 状态 | 结论 |
|---|---|---|
| Hub 唯一 SOP | 已修改 | 新任务投递，来源 thread 只作 lineage |
| wrapper/worker/tests | 已修改 | 支持 `--source-thread-id`；旧 `--thread-id` 仅为当前在途 v6 的输入别名，语义同为 lineage |
| 全局 Codex 入口 | 已修改 | 一来一回与模型切换边界同步 |
| OpenClaw active AGENTS/TOOLS | 已修改 | 禁止误判中途换模，明确新验收任务 |
| local-openclaw/codex-live Workbase | 已修改 | 由确定性同步脚本刷新 |
| 项目 AGENTS/incident/decisions | 已修改 | 旧 resume/active-writer 方案显式 supersede |
| 产品 schema/采集/UI | 已验证无需修改 | 通信基础设施修复不改变产品行为 |

## 2026-08-14：最终采用原派发 thread 的 delivery-only CLI 回合

- 用户否决“新建 Codex 验收任务”：完成交接必须回到最初派发任务的 thread。
- worker 通过官方 `codex exec resume` 投递，但该 CLI turn 只允许一条简短确认并立即结束；禁止读文件、工具、测试、验收、状态修改、返修派发、等待、push 或部署。
- 完整独立验收由用户随后在同一 thread 发起的新 Codex turn 执行。这样既保持任务连续性，也把 writer 占用限制在极短 transport turn，避免后台长审计导致线程无法打开。
- active-writer 冲突只允许 worker 根据 CLI 错误无模型延迟重试；不得检查/删除 writer lock 或操作 ChatGPT/Codex 进程。OpenClaw queued 后立即结束且不观察。

一致性门禁：Hub SOP、wrapper/worker/test、全局 Codex 入口、OpenClaw active AGENTS/TOOLS/MEMORY、local-openclaw/codex-live Workbase、项目 AGENTS/decisions/incident 均同步；产品 schema/采集/UI 已验证无需修改。

## 2026-08-26：T+15 移除发现刷新步骤（用户指令，待 Codex 裁决，未实施）

- 用户指令（2026-08-26 11:00）：T+15 本身不再需要发现扫描，直接把该步骤移除；**先不执行**，写入本裁决文档，由 Codex 统一回收裁决。
- 触发证据（当日 G9L T+15 实时观测，见 `docs/reports/g9l-t15-live-monitor-diagnosis-20260826.md`）：T+15 前 discovery refresh 中微博子阶段失败（`search_weibo_profile.mjs` AbortError，exit 1）、抖音 `coverage_incomplete`（微博前置缺失连带，added 0）、B站 added 0；refresh 编排器整体退出码 0，调度器视为刷新成功，采集照常完成 58/58。刷新本轮新增为 0，T+15 目标集（21+37=58）完全来自 sealed time-boundary authority，不依赖刷新结果。
- 现状规则：项目 `AGENTS.md` §11「到期按任务合同先刷新发现，再做合法目标同池回采」；`scripts/collection.py` 的 worker 在 `collect` / `retry` / `retry_refresh` 前一律先跑 `discovery_refresh.py`（round 超时约 9.5h），刷新失败链会阻塞/标记任务。
- 提议范围（待 Codex 定夺）：仅 T+15 跳过发现刷新（保留 T+7 既有行为），还是按节点统一调整；用户指令目前只针对 T+15。
- 影响面（实施时需一并处理）：
  - `scripts/collection.py` `_process_project_checkpoint`：按 checkpoint 分支，T+15 不再调用 `_run_refresh`（T+7 不变）；`refresh_blocked_collection` / `refresh_exhausted` / `retry_refresh` 对 T+15 不再适用。
  - `run_checkpoint_collection.py` 权威预检（`checkpoint_preflight`，fail-closed 21+37=58）保留，不属发现刷新，不应移除。
  - 语义权衡：移除后 T+15 节点不再自动发现 T+7 窗口后的新内容；37 条晚发现均来自 T+7 期间刷新。若未来需要"T+15 前晚发现"，需另行安排独立 discovery，而非挂回 T+15 采集前。
  - 文档同步：`AGENTS.md` §11、`docs/sops/project-operations.md`（如 Codex 批准后按项目规则走版本化修订）。
- 验证合同（仅当 Codex 批准并另立实施任务时适用）：① 修改后 T+7 刷新行为回归不变；② G9L T+15 dry-run 预检仍为 same_pool 21 + late_supplement 37 + effective 58 + invalidated 0；③ `check_stale_checkpoints.py` 回归；④ 无历史证据/append-only 数据改写；⑤ 报告与任务状态按既有派发-回收流程执行。

一致性门禁：

| 影响面 | 状态 | 结论 |
|---|---|---|
| 调度器 `scripts/collection.py` | 待裁决 | T+15 分支跳过 discovery refresh；T+7 保持现状 |
| 采集器 `run_checkpoint_collection.py` | 验证无需修改 | 权威预检 fail-closed 保留 |
| 项目 `AGENTS.md` §11 / SOP | 待裁决 | 如批准实施需版本化同步 |
| 历史证据 / append-only 数据 | 已验证无需修改 | 不涉及改写 |
| 本轮 G9L T+15 结果 | 已验证不受影响 | 58/58 已完成，本次不重跑 |

## 2026-08-26：活动页面缺失晚发现内容明细（37 条，待 Codex 裁决）

- 用户反馈（2026-08-26 11:01）：G9L 活动页面看不到 37 条晚发现补充内容。实测确认：页面与 API 只展示晚发现**计数**（"晚发现补充 37 条"），无任何内容级明细（content_id / 链接 / 指标 / 发布时间），`long_tail.media` 仅 21 条同池基线媒体聚合，`/api/activity-state` 与 `/api/long-tail` 均不返回晚发现内容列表。
- 数据层核验（完整，非采集问题）：58 条 effective memberships（含 37 晚发现）全部有 source_url；T+15 `source-observations.jsonl` 58 行全部 `play_or_exposure=observed`；`late-supplement-targets.jsonl` 37 行。
- 消费层缺口定位：`data/projects/g9l-20260814/media-view.json` 仅 21 profiles / 21 platform items，37 条晚发现未同步进活动内容视图；API 无晚发现内容明细端点；页面无对应渲染区块。37 条晚发现存在于 `content-memberships.jsonl`、`source-observations.jsonl`、`late-supplement-targets.jsonl`，属"有数据、无视图"。
- 建议（待 Codex 裁决，未实施）：在消费层补晚发现内容明细——media-view 纳入晚发现内容（保持 cohort 标记，不混入同池），API 增加晚发现内容列表（或扩展 long-tail media 返回），页面按活动详情/补充观察区块渲染；遵循项目规则"晚发现只进补充观察、不混入同池增长"。UI 变更按 `ui-ux-pro-max` Skill 范围执行。
- 与同日另一裁决条目（T+15 移除发现刷新）独立，可分别裁决。

一致性门禁：

| 影响面 | 状态 | 结论 |
|---|---|---|
| 数据层（memberships/snapshots/targets） | 已验证无需修改 | 58 条完整，37 晚发现数据在位 |
| media-view 派生视图 | 待裁决 | 需纳入晚发现内容并保留 cohort 标记 |
| API（activity-state / long-tail / media） | 待裁决 | 需新增晚发现内容明细返回 |
| 页面（dashboard/index.html） | 待裁决 | 需新增晚发现内容渲染区块，按 ui-ux-pro-max 执行 |
| 本轮 G9L T+15 采集结果 | 已验证不受影响 | 58/58 已完成 |
