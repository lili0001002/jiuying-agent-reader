# Jiuying Research Terminal

> Public read-only snapshot. Administrative endpoints and write operations are not public.

- Data date: 2026-09-04
- Snapshot generated: 2026-09-07T10:52:46+08:00
- Pages: 1

## 个股分析

- Page ID: `stock`
- Group: 决策
- Data as of: 2026-09-04T00:00:00+08:00
- Analysis status: ready

### 选股榜前五只有美芝股份当日强势成立，五只都没做到板块、因子、模型同向，结论只解释 9 月 4 日快照

这页是对 9 月 4 日选股信号榜前五名（美芝股份 002856、泰坦科技 688133、欣天科技 300615、海川智能 300720、名家汇 300506）逐票重算的结果，五只全部算成功。业务上真正被确认的只有一只：美芝股份当日开盘封板并获收盘确认，其余四只都停在「未形成极端强势确认」。但强势成立不等于当时可买——卡里同时记着这条封板确认不具备当日模型输入资格，而在同批选股卡展示的十只候选中，它正因收盘涨停封死被排除在候选代码之外。按本页「板块、因子、模型三者同向才算共振」的判据，五只无一达标：模型分位全部在 99.9% 以上，板块却是拖累、未匹配或共振不明确，因子除美芝为中短期偏强外都是中期偏弱。事件侧五只都没有可用于因果的证据，海川智能展示条数最多也只到题材关联。数据口径上，行情与因子统一在 2026-09-04，本轮取数是 9 月 7 日上午那一批；五只严格历史时点资格全部为否，四只另带滚动价格因子降级为画像的警告，因此这些判断只能用来解释 9 月 4 日的快照，不构成 9 月 7 日的操作依据。

### Findings

- **美芝股份的封板确认是事后可读的历史记录，同日模型资格标为 0:** 卡里同时给出两个方向相反的事实：9 月 4 日 09:30:15 出现封板并获收盘确认，这是一条真实存在的历史记录；但同一个 tick 对象里 same_day_model_eligible=0，意思是这条确认不被计为当日模型可用的输入。读法上必须分开：可以说「9 月 4 日这只票封板并被确认」，不能说「模型当天就凭这条确认选中了它」，更不能把事后排名倒推成当时已知、已可成交的选择证据。这与本页给它的新仓动作「不无条件追高」方向一致。
  - Evidence: facts.analyses['002856'].tick.trigger_type = limitup_lock_confirmed
  - Evidence: facts.analyses['002856'].tick.first_seen_at = 2026-09-04T09:30:15+08:00
  - Evidence: facts.analyses['002856'].tick.same_day_model_eligible = 0
  - Evidence: facts.analyses['002856'].tick.available = true，tick.asof_date = 2026-09-04
  - Evidence: facts.analyses['002856'].price：close=20.35，prev_close=18.5，return_pct=10.000000000000009
- **唯一强势确认的那只，恰好被同批选股卡的候选筛选排除在外:** 同批 quant 卡的 tradeable_codes 是对该卡展示的十只候选按「可交易且未收盘涨停封死」筛出的 7 个代码，属于这份摘要的候选范围，不是全市场的可下单集合。002856 本身 tradeable=true，被排除的原因是 limit_up_close=1；同一份 Top10 里 605580 因同样理由、688825 因上市未满 60 交易日或长期停牌被排除。要注意 limit_up_close 是 9 月 4 日收盘快照上的封板标记，它说明当日收盘处于涨停封死状态，不能据此断定整个交易日没有任何成交窗口；反过来，日后进入这份候选列表也只是筛选口径上的变化，不等于实时可成交。这与本页新仓条件第一条「必须存在真实可成交窗口」指向同一个问题：高分不能直接读成可执行。
  - Evidence: quant.decision_inputs.tradeable_codes = ['688133','300615','300720','300506','603922','600730','301117']（7 个，无 002856）；其来源是 decision_inputs.top 这 10 只候选
  - Evidence: quant.facts.rows 中 002856：tradeable=true、limit_up_close=1、score=0.1493689993699678
  - Evidence: quant.decision_inputs.top 中另有 605580 limit_up_close=true、688825 tradeable=false（tradeable_reason=上市未满60交易日或长期停牌）
  - Evidence: stock facts.analyses['002856'].trade_plan.new_conditions[0] = 必须存在真实可成交窗口，封板状态本身不等于可执行收益
- **五只模型分位都在 99.9% 以上，但板块与因子没有跟上:** 模型侧五只几乎顶格：分位从 1.0 递减到 0.9992，对应 lightgbm 在 5148 只里的第 1 至第 5 名。板块与因子却是另一幅样子：002856 板块拖累（建材，中位超额 -0.251）而因子是五只中唯一的「中短期趋势偏强」；688133、300615 同样板块拖累且因子「中期趋势偏弱」；300720 连宽题材都没匹配上；300506 板块「共振不明确」，中位超额虽为正（+0.0996）但因子仍偏弱。按本页判据，三者同向才算共振，因此五只全部不构成共振——模型的高排名尚未得到板块和因子的一致支持。这不等于全部无佐证：至少对美芝，因子画像与当日封板事实都指向偏强，只是板块拖累使三条腿无法同向。
  - Evidence: model_percentile 依次为 1.0、0.9998057120652808、0.9996114241305615、0.9994171361958423、0.999222848261123，model_universe=5148
  - Evidence: 002856 sector：subject_name=建材，state=板块拖累，median_excess_pct=-0.25102368959908916，breadth_excess=-0.07868711545421642；factor_state=中短期趋势偏强
  - Evidence: 688133 sector：AI生物合成，median_excess_pct=-1.7549413685885862；300615 sector：英伟达6GAI-RAN基站，median_excess_pct=-1.6573340333424114；两者 factor_state 均为中期趋势偏弱
  - Evidence: 300720 sector.available=false，state=未匹配宽题材；300506 sector：摘帽概念，state=共振不明确，median_excess_pct=0.09956390076749089
  - Evidence: 五只 verdict.cross_day_evidence 一致为「因子体系跨日未获统计支持」
- **事件条数最多的一只，证据仍然只到题材关联:** 海川智能 300720 展示了 16 条事件，是五只里最多的，但因果等级仍是 theme_only，也就是只有题材扩散或间接关注；当天它反而跌 5.37%。美芝股份只有 1 条展示事件，等级却是 unverified_gap，并带未解决映射缺口，这是全卡唯一的健康告警。unverified_gap 的读法是：市场结果（涨停）已确认，但事件采集存在未解决缺口，因此在本卡内无法把事件与涨停连成因果。需要说明的是，卡内没有给出这条事件的首发时间或实际采集时间，「事件仅在盘后补录」是五只逐字相同的失效条件模板文本，不能据此认定美芝这条事件事实上就是盘后补录的；卡内也没有这些离散标签的等级定义，theme_only 与 unverified_gap 之间不存在可证明的高低次序。
  - Evidence: facts.analyses['300720'].events：display_row_count=16，causal_level=theme_only，unresolved_mapping_gap=false；price.return_pct=-5.373902512867101
  - Evidence: facts.analyses['002856'].events：display_row_count=1，causal_level=unverified_gap，causal_label=市场结果已确认，事件采集存在未解决缺口，unresolved_mapping_gap=true
  - Evidence: health 唯一一条：level=P3，code=H-MISSING，msg=002856: 事件采集存在未解决缺口
  - Evidence: 688133、300615、300506 causal_level 同为 theme_only，display_row_count 分别为 1、2、1
  - Evidence: 「事件仅在盘后补录，不能倒推为盘中因果」出现在五只 trade_plan.invalidation[0]，文本完全一致，卡内无逐条事件的时间字段
- **持有与新仓条件是统一模板，价值在于说明该盯什么，而不是给出个股专属参数:** 五只的持有条件、新仓条件、失效条件三组文本逐字相同：持有端看下一交易日题材是否明显相对转弱、开盘后主动卖出是否持续压过主动买入、价格是否放量跌破本次强势日官方收盘价形成的观察位；新仓端看是否有真实可成交窗口、事件催化或题材扩散是否有新增证据、前 15 分钟卖压与板块广度；失效端是补录事件不能倒推因果、题材中位涨幅与上涨家数同时跌回全市场以下、强势日后放量破位且主动卖出占优。差异只在动作标签：002856 是「条件持有 / 不无条件追高」，其余四只是「按趋势与风险条件复核 / 等待事件和资金共同确认」。因此这些条件应当读成共用的观察清单，不是逐票算出来的止损价或仓位。
  - Evidence: 五只 trade_plan.invalidation 三条文本完全相同，首条为「事件仅在盘后补录，不能倒推为盘中因果」
  - Evidence: 五只 trade_plan.existing_conditions[2] 均为「价格不放量跌破本次强势日官方收盘价形成的观察位」，卡内未给任何具体价位
  - Evidence: 002856：trade_plan.existing=条件持有、new=不无条件追高；688133/300615/300720/300506：existing=按趋势与风险条件复核、new=等待事件和资金共同确认
  - Evidence: decision_inputs.stocks[].invalidation 与 facts 一致，均被截断为 3 条
- **本次六个请求都返回成功，但可靠性字段明确否定了严格历史时点资格:** 这一批取数本身跑通了：五只都返回结果、每只都真算了一次而非命中缓存、没有一只落到降级路径，集群状态正常。这只说明本次请求链路完成，不能扩成整套系统没有问题。业务可靠性侧的结论完全不同：五只 strict_pit_eligible 全为 false；美芝带 3 条警告，其余四只多出第 4 条「因子快照与官方收盘口径存在偏差：ret_1d 已覆盖修正，其余滚动价格因子降级为画像」。也就是说除 ret_1d 外的滚动价格因子只能当画像用。接口跑通与结论可信是两件事。
  - Evidence: decision_inputs.n_ok=5，cluster_mode=distributed；facts.cluster={ok:true, mode:distributed}
  - Evidence: 五只 runtime：route=remote_worker、cache_hit=false、degraded=false；worker_elapsed_ms 2106/687/485/491/494
  - Evidence: facts.cluster_nodes：[internal host](primary, ok, 32ms)、[internal host](standby, ok, 32ms)
  - Evidence: 五只 reliability.strict_pit_eligible=false；688133/300615/300720/300506 的 warnings[3]=因子快照与官方收盘口径存在偏差：ret_1d 已覆盖修正，其余滚动价格因子降级为画像
  - Evidence: freshness={status:fresh, lag_minutes:0, rule:请求时现算}；source 中 6 个端点全部 status=200

### Risks and boundaries

- 五只的持有、新仓、失效条件文本逐字相同，是统一条件模板而非逐票计算的风控参数；卡里没有任何具体价位、比例或仓位，不能把「跌破观察位」当成已知的止损价。
- 五只 reliability.strict_pit_eligible 全为 false，四只另有滚动价格因子降级为画像的警告，且五只 cross_day_evidence 都是「因子体系跨日未获统计支持」；模型分位 99.9% 以上不能换算成胜率或预期收益。
- 美芝的 same_day_model_eligible=0 是排除同日模型资格，不是否定封板事实本身；反过来也不能因为看到封板确认就说这只票当天可被选中买入。
- quant 的 tradeable_codes 只是该卡 Top10 候选按可交易且未收盘涨停封死筛出的结果，既不是全市场可下单名单，也不是盘中可成交性的保证。
- facts.analyses['688133'].name 与 ['300506'].name 都是空串，本文写出的「泰坦科技」「名家汇」来自同批 quant 卡的 stock_name，属跨页补名，不是个股接口自身返回的确认。
- 覆盖面只有 5 只，来自选股信号 codes[:5]，既不是 Top30 也不是 5148 只全市场；本页任何结论都不能扩成市场结论。
- 002856 的 unresolved_mapping_gap=true 说明事件采集有未解决缺口，事件与涨停之间在本卡内无法建立因果；300720 的 16 条事件同样只到题材关联。卡内没有事件明细与时间，缺口的具体内容和可补性都无法判断。
- 这是 2026-09-07T10:52:46+08:00 那一批取数对 9 月 4 日材料的解读，不是 9 月 7 日的实时行情，也不构成任何一只的下单建议。

### Watchpoints

- 美芝 002856：看它在下一批选股卡里是否离开收盘涨停封死状态、从而进入该卡的候选代码列表；进入只是候选口径的变化，真实可成交窗口仍要看当时的盘中成交情况。
- 美芝的事件未解决映射缺口是否转为已解决、因果等级是否离开 unverified_gap；在有可核查的新增事件证据之前，涨停与事件只能并列陈述，不能写成因果。标签本身换一个值也可能只是另一种不确定状态。
- 四只 theme_only 的板块状态是否由「板块拖累 / 未匹配 / 共振不明确」转正，以及因子状态是否由「中期趋势偏弱」转强——本页判据要求三者同向才算共振，当前一只都没有。
- reliability.strict_pit_eligible 是否有任一只转 true、「滚动价格因子降级为画像」的警告是否消失；这两项变化只说明相应数据资格或口径变了，因子结论要从画像升级为统计证据，还得有足够样本和检验，卡内当前明确写着跨日未获统计支持。
- 后续批次若出现请求失败、resolved_date 落后于目标日、runtime.degraded=true 或关键业务字段缺失，本页结论需要重新核对；worker 由主节点切到备节点只是运行路由变化，卡内没有任何规则表明备节点会给出较差的业务数据。
- 300720 的展示事件条数若继续增加而因果等级仍停在 theme_only，条数增加本身不证明因果支持增强，仍需核查新增条目的内容与时点。

### Data quality

- Status: caution
- Notes: 取数批次 2026-09-07T10:52:46+08:00，逐票现算时间落在当日 10:53:25~10:53:39，行情与因子的数据日统一为 2026-09-04；五只全部返回成功，无降级，新鲜度规则是「请求时现算」。健康告警只有 1 条 P3（002856 事件采集未解决缺口）。判为 caution 而不是 usable 的原因不在链路：五只严格历史时点资格为 false、四只滚动价格因子降级为画像、跨日统计未获支持，且覆盖只有榜单前 5 只，结论只能用于解释 9 月 4 日这批快照。
