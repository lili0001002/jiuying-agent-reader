# Jiuying Research Terminal

> Public read-only snapshot. Administrative endpoints and write operations are not public.

- Data date: 2026-09-04
- Snapshot generated: 2026-09-07T10:52:46+08:00
- Pages: 1

## 底座健康

- Page ID: `foundation`
- Group: 后台
- Data as of: 2026-09-07T10:52:48+08:00
- Analysis status: ready

### 本页未列底座红组件，5 项调度失败仍需核对影响。

这页是「今天哪些页不能信」的索引。结论很清楚：红组件为 0，因此本批没有任何页面要按红灯规则降为仅供参考；总体黄灯是三类互不相同的情况凑出来的，合起来读会得出错误印象。基本面层的 tushare 缓存与 iFinD 两项常年为黄，是已知状态而非新故障；技术面层的因子快照、日 K、逐笔最新日期标到 9 月 4 日，而 9 月 5 日、6 日是周末，9 月 4 日正是最近一个已收盘交易日，属于跟上了；真正落后于同层其它源的是事件层的研报源，它停在 9 月 5 日，而开盘啦、夸克、知识星球都已推进到 9 月 7 日。本页唯一的健康项是 P2：调度层有 5 个单元失败，按判据它不阻断本页可用，含义是「别的页明天为什么可能没数据」，要逐个追，不能反过来断定今天的行情已经缺采。还有一条必须先说清楚的边界：卡里只有各组件的自报日期与自报计数，没有逐代码、逐字段的完整性核对，所以「日期到了、数量对上」不等于内容完整。

### Findings

- **黄灯由三种互不相同的原因混成，分开看才有意义:** 6 个黄组件里，基本面层两项是本页 skill 已经写明的常年状态（tushare 缓存需手动刷新、iFinD 由 .2 无 mysql 客户端所以另测），技术面层三项是最新日期停在最近收盘日 9 月 4 日，只有事件层的研报源是真的比同层其它三个源落后。把这 6 项合并成一句「底座变黄」会掩盖唯一需要问的问题：研报事件源为什么停在 9 月 5 日。
  - Evidence: decision_inputs.overall=amber；red=[]（红组件 0 个）；green_count=3；amber 列出 6 项。
  - Evidence: decision_inputs.latest_by_component：事件层/kpl=2026-09-07、事件层/kuake=2026-09-07、事件层/zsxq=2026-09-07，而事件层/report=2026-09-05。
  - Evidence: facts.layers 基本面层：tushare缓存(.1) latest=「见.1」detail=「冻结需手动刷新」；iFinD/牛尚势 latest=「另测」detail=「.2无mysql客户端」，两项均为 amber。
- **技术面三项标到 9 月 4 日是正常的；计数只是组件自报，三个分母还不一样:** 体检发生在 9 月 7 日（周一）10:52，最近一个已收盘交易日就是 9 月 4 日（周五），因此因子快照、日 K、逐笔的最新日期停在 9 月 4 日属于正常，不是停摆。覆盖面只能说到这一步：日线与因子快照的标记已更新到最近收盘日，组件自报 5526 个代码，与同批冰川温度卡记录的当日股票数 5526 相同；逐笔自报 5528，比日 K 多 2 个代码。数量相同不等于集合相同，卡内没有逐代码全集对照、字段完整率或重复缺失检查，所以不能由此判断当日行情是全量还是抽样。另一头，同批选股信号卡对同一个 9 月 4 日只给 5148 行打分，与 5526 差 378，卡内没有说明这 378 个是被筛掉还是没覆盖，两个数字之间不能互相当作对方的覆盖证明。
  - Evidence: facts.layers 技术面层：因子快照 latest=2026-09-04 detail=「5526 股」；日K latest=2026-09-04 detail=「5526 股」；逐笔 latest=2026-09-04 detail=「5528 股」。
  - Evidence: 关联卡 bingchuan facts.latest：trade_date=2026-09-04，stock_cnt=5526。
  - Evidence: 关联卡 quant facts.dash.prod：date=2026-09-04，rows=5148，score_valid=5148，factor_asof_date=2026-09-04。
  - Evidence: facts.checked_at=2026-09-07 10:52:48，target_date=2026-09-04；卡内无逐代码清单、无字段完整率、无重复/缺失统计字段。
- **5 个失败调度单元只能定位追查方向，下游有没有缺口要另外查:** 失败的 5 个单元是 bingchuan-etfshares、fusion-freshness、jiuying-pit-reference-preopen、jiuying-subject-detail、vps-alerts-pull。本页只给出「失败」这一个状态，没有最近一次成功产出时间，也没有日志，所以只能说明去哪里查，不能断言每一项都已造成断供。可以核对到的是并存关系：bingchuan-etfshares 对应的下游字段在同批冰川卡里仍是 status=ok、快照日 2026-09-04、gap_days=1、17 个代码——也就是 9 月 7 日请求时仍能读到一份 9 月 4 日、17 个代码的份额快照。这只说明「服务标为失败」与「仍能读到旧快照」同时成立，不能倒推该服务失败没有造成缺口：本卡既没有该快照应有的代码范围，也没有失败之后应产出而未产出的清单。服务失败与数据缺失必须分开记，两个方向都不能互推。
  - Evidence: health[0]：level=P2、code=H-RANGE、msg=「调度层 failed_count=5：bingchuan-etfshares.service、fusion-freshness.service、jiuying-pit-reference-preopen.service」。
  - Evidence: facts.scheduling.failed_units 共 5 项，另含 jiuying-subject-detail.service、vps-alerts-pull.service；failed_count=5。
  - Evidence: 关联卡 bingchuan facts.etf_shares：status=ok、snapshot_date=2026-09-04、gap_days=1、codes=17、net_shares=1792700000.0；该卡未给应有代码总数。
  - Evidence: 本页健康判据原文：scheduling.failed_count>0 → P2，本页数据仍可用、不阻断 usable。
- **缺口是登记台账，其中 L2 那条是仍在持续的开放缺口，覆盖目标日:** 缺口表共 8 条，其中 5 条标记为不可恢复、3 条可恢复（tick 2026-06-09、report_analysis 2026-06-08~06-17、daily_k 2026-04-26~05-29）。要单独拎出来的是 L2：区间写成 2026-07-14~2099-12-31，终点是开放式登记写法，意味着这条缺口自 7 月 14 日起一直持续，目标日 9 月 4 日落在区间之内。所以不能说「所有缺口都早于目标日」——凡是当天需要 L2 的判断，都要按缺失处理。反过来也不能扩大：这条缺口只涉及 L2 这一路数据流，不能据此推断日 K、逐笔或事件层在 9 月 4 日也不可用，影响范围要按流分别认定。其余 7 条区间都结束在 6 月 17 日之前，属于历史事实。
  - Evidence: decision_inputs.gaps_unrecoverable：l2 2026-07-14~2099-12-31、kuake_subject 2026-06-09~2026-06-09、signal 2026-06-09~2026-06-09、tick 2026-05-19~2026-05-30、signal 2026-05-07~2026-06-03。
  - Evidence: facts.scheduling.gaps 共 8 条；recoverable=false 的 5 条、true 的 3 条；除 l2 外各条终点均不晚于 2026-06-17。
  - Evidence: facts.layers 技术面层的逐笔（tick）latest=2026-09-04，与 l2 是不同的数据流，两者状态不能互推。
  - Evidence: 本页 skill 判据原文：gaps_unrecoverable 是历史事实，不当今日新故障。

### Risks and boundaries

- amber 把「常年冻结」「日期停在最近收盘日」「事件源落后到 9 月 5 日」三种情况混成一个颜色，只看灯色会得出「今天都不能用」的错误结论。
- 本页新鲜度规则是请求时现算、只看响应是否成功（本次 /api/foundation/health 返回 200、1777 字节、耗时 0.47 秒），不校验内容完整性；5526 / 5528 是组件自报计数，不构成逐股票的数据正确性证据。
- 接口有 5 分钟缓存且探针不传 force，checked_at=10:52:48 反映的是这一次请求取到的结果，不保证是当下那一秒的现算值。
- 事件层研报源最新到 9 月 5 日，与本次体检的 9 月 7 日相差两个日历日；本卡没有给出该源应有的更新节奏，因此无法判断这是故障还是它本来的周内节奏。
- L2 的开放缺口覆盖目标日，任何依赖 L2 的页面在 9 月 4 日都要按缺失处理；但这条只约束 L2 这一路，不能扩到其它数据流。
- 本页是 L0 索引，说明「哪些页今天不能信」，它自身无红灯不等于任何一页的业务结论成立；各页仍要看自己的健康项。

### Watchpoints

- 逐个查 5 个失败单元最近一次成功产出的时间和日志，重点是 fusion-freshness 与 jiuying-pit-reference-preopen 这两个直接服务于新鲜度与盘前时点参考的单元；确认它们各自影响哪一页，再决定是否降级。
- 9 月 7 日收盘后确认技术面三项是否推进到 9 月 7 日。若 9 月 8 日仍停在 9 月 4 日，说明已超出预期更新窗口，应触发产出复核——迟延、过滤口径变化、导出缓存与生产失败都可能造成这个表现，届时要查明是哪一种，不能直接判定链路停摆。
- 事件层研报源是否从 9 月 5 日追到当日；落后天数继续扩大会直接影响依赖研报证据的页面。
- L2 那条开放缺口是否给出终止日期或补采计划；在给出之前，涉及 L2 的判断一律按缺失处理。
- 选股信号侧确认 5148 与底座 5526 的 378 只差额是筛选口径还是覆盖缺口；在确认之前，两个数字不能互相当作对方的覆盖证明。

### Data quality

- Status: caution
- Notes: 源摘要卡取数于 2026-09-07 10:52:46 这一批，体检时点 10:52:48，目标交易日 2026-09-04；本次没有重新抓取任何上游数据。接口返回 200、freshness=fresh，没有 P1、没有红组件，可以作为排查索引使用；但存在 1 条 P2（调度 failed_count=5），黄灯混合了常年状态与真实落后，且卡内只有组件自报的日期与计数、没有逐代码完整性校验，因此结论必须逐组件说，不能整体判定为正常，也不能整体判定为不可用。
