# Jiuying Research Terminal

> Public read-only snapshot. Administrative endpoints and write operations are not public.

- Data date: 2026-09-04
- Snapshot generated: 2026-09-07T10:52:46+08:00
- Pages: 1

## 事件向量

- Page ID: `vector`
- Group: 题材·事件
- Data as of: 2026-09-07T00:00:00+08:00
- Analysis status: ready

### 可见映射中，短剧出海与 AI长剧重合 3 只，厄尔尼诺两侧未重合。

这份卡的数据日是 2026-09-07（01:31 那一班），目标目录是 9 月 4 日，两者不同，所以卡里的叙事都不能说成 9 月 4 日当时已知。569 条叙事的生命周期分布是活跃 165、衰退 236、加速 23、初生 145，衰退最多——这是文本簇的阶段分布，不是股票涨跌家数。审计里未校准与成分冲击两项都为真（对应本卡唯一一条 P3），所以强度只能看排序、不能看绝对值，更不能跨日比较。跨页核对按 skill 要求用题材雷达决策段的 6 只映射股口径做代码交集：结果只有一条成立——短剧出海与精品化制作对 AI长剧 重合 300413、601595、300133 共 3 只，达到「重合不少于 2 只记叙事佐证」；名字几乎相同的厄尔尼诺农产品供给冲击对厄尔尼诺(模板) 是 0 只重合，按规则判未佐证。这个结论在两个展示范围内都一样：明细候选 15 条里除这两条外其余 13 条、决策候选 10 条里除这两条外其余 8 条，与四个观察题材的交集全部为 0。

### Findings

- **映射交集：AI长剧 3 只成立，厄尔尼诺 0 只:** 短剧出海与精品化制作的代表个股是 300413、601595、300133、300426、603721，题材雷达 AI长剧 的 6 只映射股是 300413、300364、601595、300133、001330、603533，交集为 300413、601595、300133 共 3 只，超过 2 只的门槛，所以 AI长剧 这条主线在叙事侧拿到了佐证。另一边，厄尔尼诺农产品供给冲击的代表个股是 000626、002637、002852、300999、601118，题材雷达 厄尔尼诺(模板) 的 6 只是 601099、000061、601872、600737、600026、600127，一只都不重合——名字几乎一样但成分完全不同，按 skill 明写的「不做名字交集」，这条判为未佐证。两个候选范围要分开说：明细候选共 15 条，除上述两条外的 13 条对四个题材交集全为 0；决策候选共 10 条，除上述两条外的 8 条同样全为 0。这两个数不能共用一个余数。
  - Evidence: facts.candidates / decision_inputs.candidates 短剧出海与精品化制作 top_stocks=[300413, 601595, 300133, 300426, 603721]；关联卡 themeradar decision_inputs AI长剧 stocks=[300413, 300364, 601595, 300133, 001330, 603533]；交集={300133, 300413, 601595}，共 3 只。
  - Evidence: facts.candidates / decision_inputs.candidates 厄尔尼诺农产品供给冲击 top_stocks=[000626, 002637, 002852, 300999, 601118]；关联卡 themeradar 厄尔尼诺(模板) stocks=[601099, 000061, 601872, 600737, 600026, 600127]；交集为空。
  - Evidence: 本次对 facts.candidates（15 条）与 decision_inputs.candidates（10 条）分别与四个题材求交集：除上述一条命中外，明细侧其余 13 条、决策侧其余 8 条全部为 0。
  - Evidence: 本页 skill 判据原文：与题材雷达 themes[].stocks 重合 ≥2 只 = 该主线的叙事佐证；重合 0 = 未佐证；不做名字交集。
- **这条佐证的边界：它不改变总闸，也不是机构型加速:** 短剧出海与精品化制作的生命周期是活跃而不是加速，来源类型是混合，来源数 3，成员 15 条，强度 1.333916，当日强度变化 +1.146974，存续 5 天。它能说明的是 AI长剧 这条主线在叙事侧有代码级的重合佐证，不能说明它是机构型加速主线，也不能推翻同批题材雷达的退潮总闸——总闸与叙事佐证是两个层级。关于那个 +1.146974：本卡明确标了成分冲击、强度跨日不可比，所以只能报告「系统记录的当日变化值为正」，在成分变化没有被排除之前，不能据此确认这条叙事真的升温了。它的三条代表事件里有一条是具体的产业口径描述（新剧上线与海外发行计划），属于可核查线索，但本卡不含原文，本次没有核实。
  - Evidence: facts.candidates 短剧出海与精品化制作：narrative_id=N20260901-82、lifecycle=active、lineage_event=continue、strength=1.333916、strength_delta=1.146974、member_count=15、unique_source_count=3、mix_type=mixed、life_days=5、limit_up_count=177、max_streak=4、uncalibrated=1。
  - Evidence: health[0]：level=P3、code=H-RANGE、msg=「composition_shock=1：语料成分冲击，强度跨日不可比」；decision_inputs.uncalibrated=true。
  - Evidence: facts.candidates 同条 top_events 含「最快9月11日新剧上线腾讯/芒果；下周启动约200部海外发行；年底100部制作、5部精品剧。」
  - Evidence: 关联卡 themeradar decision_inputs：regime_state=退潮、mainline=[厄尔尼诺(模板), AI长剧]。
- **加速共 23 条，但可判断来源类型的只有明细里的 2 条，优先组合是否为空无法确定:** 本页优先看的是既加速又是机构型的叙事。加速总数是 23 条，但决策字段只列出其中 15 个名字，而且只有名字、没有来源类型；带来源类型的明细里，进到强候选（强度不低于 0.55 且未衰退）的加速条目只有两条——种植养殖种业全产业链与谷歌AI算力光纤供应链，两条都是情绪型，不是机构型。所以能确定的只有一句：所示强候选中的两条加速者都不是机构型。其余 21 条加速叙事的来源类型在本卡内看不到，因此不能说「23 条没有一条机构型」，也不能宣布优先组合本批为空。另外，全体来源分布里机构型有 376 条最多，但跨源聚类比例只有 0.1353，说明相当比例的簇只来自单一来源；机构型是来源通道分类，不是「多家机构独立确认」。
  - Evidence: facts.lifecycle_counts={active:165, fading:236, accelerating:23, birth:145}，四项相加=569=facts.n。
  - Evidence: decision_inputs.accelerating 只列出 15 个名字（总数 23），每项仅为名称字符串，无 mix_type 字段。
  - Evidence: facts.candidates 共 15 条，其中 lifecycle=accelerating 的两条：种植养殖种业全产业链（strength=1.460964、strength_delta=0.334256、mix_type=sentiment、unique_source_count=1）与谷歌AI算力光纤供应链（strength=1.005385、strength_delta=0.847243、mix_type=sentiment、unique_source_count=1）。
  - Evidence: facts.mix_counts={sentiment:174, mixed:19, institutional:376}；facts.audit.cross_source_cluster_ratio=0.1353。
- **首现有两个口径；可见的 15 条里有 8 条名称是没有归一化的原帖标题:** 生命周期里的初生是 145 条，谱系里的首次建立是 142 条，差 3；谱系里的分裂正好也是 3 条，数字上对得起来，但卡内没有字段能证实两者的关系，只能记为一个尚未验证的巧合。展示上，首现明细只保留 142 条中的前 15 条，决策字段的新出现名单就是这 15 个名字，不能说成「今天新增 15 条」。这 15 条的质量值得注意：其中 8 条的名称直接是被截断的原帖正文（券商晨会标题、金股推荐、舆情汇总等），这 8 条全部标为机构型，成员数只有 1 到 3。可以确定的是这批可见首现里存在名称未归一化的单帖聚类，读的时候不能把它们当题材名；但这是 15 条样本内的观察，不能推广到全部 376 条机构型叙事。
  - Evidence: facts.lifecycle_counts.birth=145 与 facts.lineage_counts.birth=142，差 3；facts.lineage_counts={continue:423, birth:142, merge:1, split:3}，四项相加=569；卡内无字段关联两者。
  - Evidence: facts.births 共 15 条（取 142 条中前 15），decision_inputs.new_today 为同样 15 个名字。
  - Evidence: 本次逐条检查 facts.births：名称为截断原帖正文的 8 条（N20260907-1 member_count=3、-9 member_count=1、-10 member_count=3、-12 member_count=1、-13 member_count=3、-14 member_count=2、-15 member_count=1、-16 member_count=2），mix_type 全部为 institutional。
- **涨停计数字段没有定义分母，也没有说明成员的单位，不能按字面读:** 强度榜首的 AI跨界赋能传统产业涨停计数报 1416，华为软硬件生态布局报 565，连一个存续 1 天的首现叙事也报了 139。卡里既没有给这个字段的统计窗口，也没有给分母，所以既不知道它是「成员股当日涨停数」还是「存续期内的涨停次数」，也不知道它到底数的是股票还是记录。成员数的单位未明确，不能把它当作股票数，也不能用它乘存续天数构造涨停次数上限。能确定的只有一句：这个字段口径未定义，绝不能当作当日涨停家数或热度绝对值使用。
  - Evidence: facts.candidates AI跨界赋能传统产业：limit_up_count=1416、member_count=17、life_days=19；华为软硬件生态布局：limit_up_count=565、member_count=7、life_days=8。
  - Evidence: facts.births N20260907-1：limit_up_count=139、member_count=3、life_days=1；N20260907-6「AI算力与端侧应用落地」limit_up_count=225、member_count=15、life_days=1。
  - Evidence: 卡内无 limit_up_count 的窗口/分母定义，也无 member_count 的单位说明。
- **审计口径：噪声没超线，但未校准与成分冲击都在，强度只能看排序:** 噪声比 0.2188 没有越过 0.5 的报警线，警告列表为空，知识星球全文命中率 0.9943、相邻日聚类一致性 0.8431 都算高，匹配率 0.7452。但未校准与成分冲击两项都为 1，其中成分冲击已经生成本卡唯一一条 P3，明写「强度跨日不可比」。按本页判据，只要这两项有一项异常，强度就只能看排序不能看绝对值。再加上强度本身没有上界（本批最高 3.506），把 3.5 读成概率或涨幅都是错的。
  - Evidence: facts.audit：asof=2026-09-07、n_cluster=569、noise_ratio=0.2188、cross_source_cluster_ratio=0.1353、match_rate=0.7452、uncalibrated=1、composition_shock=1、zsxq_fulltext_hit_ratio=0.9943、adjacent_ari=0.8431498780598423、warnings=[]。
  - Evidence: health[0]：level=P3、code=H-RANGE、msg=「composition_shock=1：语料成分冲击，强度跨日不可比」。
  - Evidence: decision_inputs：uncalibrated=true、composition_shock=true、noise_ratio=0.2188；facts.candidates 最高 strength=3.506486。

### Risks and boundaries

- 数据日是 2026-09-07 而目标日是 9 月 4 日：这份快照不能证明其中的叙事在 9 月 4 日当时已可见，同样也不能证明这些叙事此前不存在。卡内新鲜度规则写成「date == 今日（01:31 批）」，而 skill 文档写「date ≥ T」，两处措辞不同，本批都满足，但 fresh 不代表与目标日对齐。
- 本页与 /radar 页读的是同一份 JSON，两页不能算作两份独立证据。
- 交集结论只在可见范围内成立：明细候选 15 条、决策候选 10 条、每条代表个股最多 5 只、题材雷达每题材 6 只；不能扩成「569 条叙事对 4 个题材都没有佐证」。
- 加速共 23 条而决策字段只给 15 个名字且不带来源类型，因此「加速且机构型」这个优先条件在本批内既不能确认成立，也不能确认为空。
- 来源数只是这条簇被记到的来源通道个数，不代表这些材料彼此独立，也不代表内容已被交叉验证。
- 衰退 236 条只是文本簇的阶段分布，不能翻译成多少只股票下跌，也不能反推市场宽度。
- 0.55 的强候选阈值来自 2026-07-06 阶段 1 校准，观测期内不调；本批处于未校准状态，阈值与强度的对应关系本身也没有重新验证。

### Watchpoints

- 下一批未校准与成分冲击是否清零。清零只是解除这两项提示，强度的跨日可比性仍要另行验证过口径才能用绝对值。
- 短剧出海与 AI长剧 的 3 只重合股是否维持；按规则重合必须不少于 2 只，所以一旦降为 1 只或 0 只，AI长剧 的叙事佐证就不再成立。
- 持续检查厄尔尼诺两侧可见代表股是否重合；若仍为 0，核对完整映射及其生成口径，不能据截断结果直接判定同名题材的成分定义不同。
- 决策字段能否补出加速条目的来源类型；补上之后「加速且机构型」这一项才谈得上有没有命中。
- 首现名单里未归一化的原帖标题占比是否下降；占比高会持续污染「今日首现」这一项的可读性。

### Data quality

- Status: caution
- Notes: 源摘要卡取数于 2026-09-07 10:52:46 这一批，叙事数据日为 2026-09-07（01:31 批），目标日为 2026-09-04，本次没有重新抓取语料。接口返回 200、1262803 字节，三组计数（生命周期、谱系、来源）各自相加都等于 569，数量上自洽。但存在 1 条 P3（成分冲击），且未校准同时为真，因此强度只能看排序、不能看绝对值、不可跨日比较；候选与首现均为截断视图，加速名单不带来源类型，涨停计数与成员数的口径都未定义。
