# Jiuying Research Terminal

> Public read-only snapshot. Administrative endpoints and write operations are not public.

- Data date: 2026-09-04
- Snapshot generated: 2026-09-07T10:52:46+08:00
- Pages: 1

## 投研端

- Page ID: `research`
- Group: 研究
- Data as of: 2026-09-04T00:00:00+08:00
- Analysis status: ready

### 优先复核名单的事件佐证仍有限，行情刚离开冰点，投研可用性通过但资料运维有失败项

这页把 9 月 4 日的选股信号 Top40 分成四桶：共振 5 只、事件驱动 4 只、因子驱动 25 只、观察 6 只。按本页判据，共振桶是「事件与因子同向」的首选复核档，但这一批里它的事件腿并不牢：桶内 300720 海川智能、300506 名家汇被本页自己标成「候选-需复核」，风险标签写着事件证据缺失；另外两只 688133 泰坦科技、300615 欣天科技在本页看不出问题，跨到同批个股卡却显示事件只到题材扩散或间接关注，不能确认因果；第五只 300578 不在个股卡范围内，无法交叉验证。也就是说共振桶给出的是复核优先级，不是已完成的双腿确认。全榜最高分的美芝股份并不在共振桶，而在因子驱动桶，且因收盘涨停封死被排除在量化卡这份候选代码之外。市场温度回填到 10.8 分、状态偏冷，但它只比冰点上沿高 0.8 分，前一交易日还是 4.0 分的冰点，读成「刚离开冰点」比读成「转暖」更贴近数据。链路侧 20 项检查里 16 项通过、2 项待外部核验、1 项警告、1 项失败，投研可用性总判通过，而资料链路运维总判为失败，两者按卡内说明是分开的口径。数据日为 2026-09-04，取数在 9 月 7 日上午。

### Findings

- **共振桶的事件腿：两只本页自标证据缺失，两只跨页只到题材关联，一只无法核对:** 共振桶名单是 688133、300615、300720、300506、300578，要分三种情况读。第一种是本页自己打了标的：300720 和 300506 的决策为「候选-需复核」，风险标签是事件证据缺失，理由文字直接写成「事件与因子共振（事件证据缺失）」。第二种是本页看不出问题、跨页才看到边界的：688133、300615 在本页决策为候选、风险标签为空，但同批个股卡显示它们的事件因果等级是 theme_only，含义是有题材扩散或间接关注，不能确认因果——这不是「完全没有事件」，而是有间接关联但达不到因果确认。第三种是 300578 会畅科技，它不在个股卡的 5 只之内，本批无法交叉验证，既不能说它成立也不能说它不成立。结论是：共振桶给出的是复核优先级，桶名里的「事件」在可核对的四只上都没有达到已确认因果这一档。
  - Evidence: decision_inputs.buckets.resonance = ['688133','300615','300720','300506','300578']；bucket_counts={resonance:5, event_driven:4, factor_driven:25, watch:6}
  - Evidence: facts.rows 中 300720：decision=候选-需复核，bucket=resonance，reason=事件与因子共振（事件证据缺失），risk_flags=['事件证据缺失']
  - Evidence: facts.rows 中 300506：同样 decision=候选-需复核、risk_flags=['事件证据缺失']；688133、300615 的 decision=候选、risk_flags=[]
  - Evidence: stock 卡 decision_inputs.stocks：688133、300615、300720、300506 的 event_causal_level 均为 theme_only（causal_label=仅有题材扩散或间接关注，不能确认因果）
  - Evidence: facts.playbook[2]：负面事件自动筛查未接入——ev_* 列生产缺失，负面/监管信息必须人工核
- **最高分那只不在共振桶，也不在量化卡这份候选代码名单里:** 002856 美芝股份分数 0.1494 是全榜第一，但本页把它放在因子驱动桶、决策为「候选」、无风险标签。跨到同批量化卡：它没有出现在 tradeable_codes 的 7 个代码里，原因是 9 月 4 日收盘涨停封死；那份名单是对该卡展示的十只候选按「可交易且未收盘涨停封死」筛出的结果，同一批里还有因上市未满 60 交易日或长期停牌而被排除的 688825，因此这 7 个代码是该摘要的候选范围，不是全市场可下单名单。收盘封板标记描述的是 9 月 4 日的收盘状态，不能反推它整日没有成交窗口；即使它下一批进入这份名单，也只是筛选口径的变化，不等于实时可成交。跨到个股卡：它是五只里唯一「强势已确认」的，但同日模型资格标为 0。三页合起来给的是同一条边界：分数最高不等于已被认定可执行。本页决策字段里的「候选」是研究排序，不是执行结论；本卡没有比较全部候选的执行障碍，也就无从判定谁最难执行。
  - Evidence: facts.rows[0]：stock_id=002856，score=0.1493689993699678，bucket=factor_driven，decision=候选，reason=因子驱动
  - Evidence: quant 卡 decision_inputs.tradeable_codes 共 7 个（688133、300615、300720、300506、603922、600730、301117），由 decision_inputs.top 这 10 只候选筛出；002856 limit_up_close=1、tradeable=true，688825 tradeable=false
  - Evidence: stock 卡 facts.analyses['002856'].tick.same_day_model_eligible=0，trade_plan.new=不无条件追高
  - Evidence: facts.playbook[3]：公式确认层未接入自动门禁，站内无「可执行候选」自动认定，下单前自行走 QMT/通达信确认
- **完整交易信号所需的公式确认这一环，在本卡里没有可用值:** 本页的决策规则原文是「先看事件分与因子分；QMT/通达信公式在可用时作为确认门」。关键在「可用时」：本卡展示的 15 行里没有任何一行带公式、QMT 或通达信的值，抽取器注释也说明这三列当前为空；操作要点第 4 条同样写着公式确认层未接入自动门禁、站内没有可执行候选的自动认定；个股卡侧五只的公式状态都是「外部未导出」。可以确定的是：在本批卡内，完整交易信号链缺少公式确认这一环，凡涉及这一环的「已确认」都还没有闭合。要注意范围——这说的是当前这批导出，不是所有时间都不可用，也不是外部 QMT/通达信本身无法确认；卡里另有不依赖这一列的确认，例如个股卡的历史封板收盘确认，它不受这条限制影响。
  - Evidence: facts.summary.decision_rule = E/F score first; QMT/TDX formula is a confirmation gate when available.
  - Evidence: facts.rows 15 行中 formula/qmt/tdx 字段均未出现（抽取器 ROW_KEYS 注释：formula/qmt/tdx 当前全空，不占 cap）
  - Evidence: stock 卡五只 formula.status 全为 external_not_exported（verdict.formula_state=QMT/通达信触发尚未导出）
  - Evidence: facts.playbook[3]：公式确认层未接入自动门禁
  - Evidence: 对照：stock 卡 002856 的 tick.trigger_type=limitup_lock_confirmed 属另一条链路的确认，不经由公式列
- **唯一的失败项是三个远程服务，其中一个的下游数据当天仍然拿到了:** 失败项只有 remote_systemd_failed 一条，涉及 bingchuan-etfshares.service、jiuying-pit-reference-preopen.service、jiuying-subject-detail.service 三个单元。值得单独说清的是：跨到同批门禁卡，ETF 份额一节状态正常、快照日期是 2026-09-04、覆盖 17 个代码——也就是说 bingchuan-etfshares 这个单元虽然处于失败状态，本轮 9 月 7 日的请求仍取到了 9 月 4 日的份额快照。服务单元失败与下游数据缺失是两件事，不能互相倒推；另两个单元在本批卡里没有对应的可用性证据，无法同样判定，也不能反过来断定它们的下游有问题。警告项只有研报分析积压：待处理 4925、已完成 49850、失败 366，这是研报分析侧的存量口径。
  - Evidence: decision_inputs.fails=['remote_systemd_failed']，warns=['analysis_backlog']；facts.summary.check_counts={pass:16, external:2, warn:1, fail:1}
  - Evidence: facts.checklist_non_pass[1].detail = Failed units: bingchuan-etfshares.service, jiuying-pit-reference-preopen.service, jiuying-subject-detail.service
  - Evidence: bingchuan 卡 facts.etf_shares={status:ok, snapshot_date:2026-09-04, gap_days:1, codes:17, net_shares:1792700000.0}（本轮 2026-09-07 请求取得的 9 月 4 日快照）
  - Evidence: facts.checklist_non_pass[0].detail = pending 4925，done 49850，error 366
  - Evidence: facts.ops_snapshot={found:true, fresh:true, stale:false, generated_at:2026-09-07T08:12:08+08:00, age_seconds:9692.183288, max_age_seconds:21600}
- **温度回填与门禁页逐字一致，但 10.8 分只比冰点上沿高 0.8:** 本页的市场温度 10.8、状态偏冷、行情日 2026-09-04，与同批门禁卡的最新一档逐字一致，说明回填链路没有漂移。但要把这个数放回刻度看：门禁卡的分档里冰点是 [0,10]、偏冷是 [10,35]，10.8 只比冰点上沿高 0.8 分，前一交易日 9 月 3 日还是 4.0 分的冰点。所以「偏冷」在本批里应读成刚离开冰点，而不是回到中性。同时门禁卡自身带一条 P2（stale_days=1），温度本身的时效限制仍在。回填一致只能证明两页读的是同一个数，不能证明这个数对当日行情的解释力。
  - Evidence: facts.summary：market_temp=10.8，market_state=偏冷，market_date=2026-09-04
  - Evidence: bingchuan 卡 facts.latest：score=10.8，state=偏冷，trade_date=2026-09-04；facts.prev：2026-09-03，state=冰点，score=4.0
  - Evidence: bingchuan 卡 facts.bands：冰点=[0,10]，偏冷=[10,35]
  - Evidence: bingchuan 卡 health：level=P2，code=H-DELAY，msg=stale_days=1
- **AI-capex 面板是影子研究，触发的下修告警只来自四家中的一家:** 面板状态为 EXPANDING，同时官方 Capex 下修告警为已触发。按本页判据，这条触发意味着对 AI 硬件主线降权。但两个限制必须同时给出：一是身份，面板明确不具备生产资格、交易信号为「仅研究、禁止交易」、数据分级为影子研究，它不是可交易信号；二是分母，展示的 4 家里只有 Microsoft 是下修，Alphabet、Amazon、Meta 都是上修，所谓「记录 1 条下修」就是这一家。快照本身是 8 月 17 日人工来源支撑的手工快照，最新源材料日期是 7 月 30 日，比本轮取数早了一个多月。A 股订单映射告警仍是 pending，卡里明说尚未接入供应商订单与营收敞口证据，因此这套海外资本开支判断在本卡内落不到具体 A 股标的。
  - Evidence: facts.capex：regime=EXPANDING，production_eligible=false，trade_signal=BLOCKED_RESEARCH_ONLY，data_classification=SHADOW_RESEARCH_ONLY
  - Evidence: facts.capex.alerts[0]：key=official_down_revision，status=triggered，detail=当前快照记录1条下修
  - Evidence: facts.capex.rows：Microsoft CY2026 revision_direction=down；Alphabet / Amazon / Meta CY2026 均为 up（卡内只给数值，未标金额单位）
  - Evidence: facts.capex：as_of_date=2026-08-17，generated_at=2026-08-17T19:05:00+08:00，refresh_mode=manual_source_backed_snapshot，summary.latest_source_date=2026-07-30，source_count=8，row_count=4
  - Evidence: facts.capex.alerts[3]：key=a_share_order_mapping，status=pending，detail=尚未接入供应商订单与营收敞口证据
- **人工裁定台账只有 1 条，而且是联调测试，不构成任何胜率证据:** 台账总数为 1。唯一一条是 001260 坤泰股份，页面日期 2026-08-14，裁定时间 2026-08-17，结论为 watch，备注原文写着「闭环联调测试」。按结论分组的统计里，t+1 平均收益 -0.0532、t+5 平均收益 -0.2365、t+5 胜率 0.0、已到期样本 1 个。这个 0.0 胜率来自 1 个样本，而且是一条测试记录，既不能说明分桶有效，也不能说明分桶无效。按本页判据，台账长期不增只说明没有人做裁定，属人工节奏而非故障。把它写成「投研已背书」或「胜率为零」都是错的。
  - Evidence: decision_inputs.review_total=1；facts.review_stats.total=1
  - Evidence: facts.review_stats.rows[0]：stock_id=001260，stock_name=坤泰股份，page_date=2026-08-14，verdict=watch，note=闭环联调测试，ts=2026-08-17T16:45:16
  - Evidence: facts.review_stats.by_verdict.watch：count=1，avg_ret_t1=-0.0532，avg_ret_t5=-0.2365，win_t5=0.0，n_matured_t5=1
- **产业阶段与叙事标签只覆盖少数几行，唯一一条叙事已在衰退:** 15 行展示数据里只有 4 行带产业阶段：300615、605398、300167 都是 AI算力·规模扩张（进度 64.2，匹配题材分别是英伟达6GAI-RAN基站、上海智算云、算力租赁），301333 是创新药·成长成熟（71.7，CXO医药外包）。叙事字段全表只有 605398 一行非空：编号 N20260904-17，标签是 Snowflake 财报点评类，强度 0.141963，成员记录 5 个，生命周期 fading，来源数 1。这里的成员是叙事对象的成员计数，卡内没有给出单位，也没有成员代码清单，不能读成「5 只股票」。单一来源加上已进入衰退期，这条叙事不适合当主线佐证。另外 605580、605398 都带「冰川提示」风险标签，与量化卡里这两只的风控标记（severity=提示，gate=G6_abnormal_move，trade_date=2026-09-04）对得上。
  - Evidence: facts.rows 中 industry_phase 非空的 4 行：300615/605398/300167 均为 ai_compute·scale·progress=64.2，301333 为 innovative_drug·growth·progress=71.7
  - Evidence: facts.rows 中唯一非空 narrative（605398）：id=N20260904-17，strength=0.141963，members=5，lifecycle=fading，sources=1（卡内无 top_stocks 或成员单位说明）
  - Evidence: facts.rows：605580、605398 的 risk_flags=['冰川提示']；300167 的 risk_flags=['ST']
  - Evidence: quant 卡 facts.rows：605580 与 605398 的 bingchuan_risk={severity:提示, gate:G6_abnormal_move, trade_date:2026-09-04}；300167 tradeable=false、tradeable_reason=ST

### Risks and boundaries

- 20 项检查里的 2 项 external 是「需外部核验」，不是「已外部确认」；抽取器只保留非 pass/external 的项，本卡只看得到 2 条，无法知道那 2 条 external 具体是什么。
- facts.rows 只展示 Top40 中的前 15 行，decision_inputs.buckets 每桶最多 10 个代码（因子驱动 25 只只列 10 只）；任何按名单做的统计都只覆盖可见子集，不能扩成 Top40 全貌，更不能扩成 5148 只全市场。
- 投研可用性总判通过只代表检查项通过，不代表候选质量已被验证；它与资料链路运维总判失败按卡内说明是两组口径，既不能互相抵消，也不能把失败直接读成投研结论失效。
- 共振、事件驱动、因子驱动是按事件分与因子分自动分桶的结果，卡内没有给出任何分桶阈值；不能反推「共振」需要多高的事件分，也不能声称共振桶历史上表现更好。
- AI-capex 面板整体是影子研究、不具生产资格，其 EXPANDING 与下修告警都属研究性判断；快照截至 8 月 17 日、源材料最新 7 月 30 日，不能包装成 9 月 4 日或 9 月 7 日的最新公司指引，数值也没有金额单位。
- 运维快照是 9 月 7 日 08:12 生成、尚在有效期内——新鲜的是快照本身，快照里记录的仍然是失败状态，两者不要混同；三个失败单元中只有一个在本批找到了下游数据仍在的反证。
- 本页混合了三个时间：选股与温度是 9 月 4 日、叙事日期是 9 月 7 日、capex 快照是 8 月 17 日，信号已过 3 个自然日、落后 1 个交易日。不能写成同一天的同步确认。

### Watchpoints

- 共振桶里 300720、300506 的风险标签是否去掉「事件证据缺失」，以及 688133、300615 在个股卡的因果等级是否变化——要注意标签换一个值可能只是另一种不确定状态或数据处理变化，只有真实新增、时点一致且可核查的事件证据才算这条腿得到加强。
- ev_* 列（负面事件自动筛查）是否接入生产：在此之前，负面与监管信息必须人工核，卡里的空风险标签不等于没有负面事件。
- 公式、QMT、通达信三列是否开始返回值：字段非空只是这一环有了数据，公式条件是否通过、自动门禁是否接入、是否存在可成交条件仍是分开的三件事，都要各自确认。
- 三个失败单元是否恢复；同时观察 jiuying-pit-reference-preopen 与 jiuying-subject-detail 的下游数据是否出现缺口——本批只证明了 bingchuan-etfshares 的下游当天仍有 9 月 4 日快照。
- 研报分析积压的待处理 4925 与失败 366 是否下降；更直接的做法是核查某个候选对应的材料是否落在这两个集合里，总量升降本身不能证明某只标的有没有事件。
- AI-capex 快照是否手动刷新到更近的日期与源材料，以及 A 股订单映射是否从 pending 转为有证据——没有订单映射，EXPANDING 与下修都落不到本地标的。
- 人工裁定台账是否从 1 条增长为真实裁定记录；只有出现非测试样本，分桶效果才谈得上被检验。

### Data quality

- Status: caution
- Notes: 本轮三个数据接口都正常取到数据，页面新鲜度为 fresh，投研可用性总判通过，运维快照在有效期内；唯一健康告警是 P3（资料链路运维总判失败，按设计不染红投研结论）。判为 caution 的原因在内容口径：信号日 2026-09-04（已过 3 个自然日、落后 1 个交易日）、叙事日期 2026-09-07、capex 快照 2026-08-17 且源材料截至 2026-07-30，三个时间不同步；20 项检查里 2 项待外部核验且卡内不可见；共振桶有 2 只自带事件证据缺失、可交叉的 4 只事件等级只到题材关联；公式确认这一环全空；人工裁定台账仅 1 条测试记录。展示面还有截断：rows 15/40、因子驱动桶 10/25。
