# Jiuying Research Terminal

> Public read-only snapshot. Administrative endpoints and write operations are not public.

- Data date: 2026-09-04
- Snapshot generated: 2026-09-07T10:52:46+08:00
- Pages: 1

## 🏭因子工厂

- Page ID: `factory`
- Group: 量化后台
- Data as of: 2026-09-04T17:10:01+08:00
- Analysis status: ready

### 本周两只因子由正常转入观察，28 个候选里 8 个过闸；但整页仍是影子研究，判定不驱动任何生产权重

这是周五批的研究页：数据日 2026-09-04，产物生成于当日 17:10，卡内说明写得很直白——影子研究页，等级与判定不驱动任何生产权重，阈值多为待标定的参考值。三条健康告警都是 P3，也都对得上具体字段：审计样本冻结在 2026-07-15（已 54 天，明确标注不再更新）、40 项阈值只标定了 5 项、本周有两条等级迁移。业务上按判据看三件事：迁移是 ma_dev_5d 与 pv_corr_rank_10d 双双由正常转入观察，方向都是变差；准入判决为通过的有 8 个（成交额分布熵、APM 隔夜日内差、5 日与 20 日均量、量价协方差秩、隔夜收益均值、量变与日内收益相关、收益峰度）；衰减观察名单 7 个。要注意成交额分布熵同时出现在两张名单里，这并不矛盾：准入四道闸与衰减监控是两套互相独立的审核维度。还要分清一件事——影子状态说的是这些判决不进入生产权重，不是没有跑出结果：四道闸对展示的 15 个因子都给出了通过或拒绝的判决与拒绝闸口。

### Findings

- **「原始 IC 为负」和「方向对齐后为正」说的是同一个数:** 卡里两个字段看起来会打架：5 日均量的 IC 均值是 -0.0647、IC_IR 是 -0.648，但闸口记录的 IR 是 0.6479830218849773，判决为通过。原因在卡内已写明：IC 历史那一节的口径是「滚动全样本 · 原始向(未方向对齐) · 日频T+5 RankIC」，而有效性那一节是「月度准入批 · 方向对齐后过四道闸」。逐条核对可以看到，本批因子按各自既定方向对齐后符号翻转，数值大致对应：-0.648 对 0.64798、-0.625 对 0.62536、-0.609 对 0.60950；正向因子同样如此，0.775 对 0.77530（展示的 IC_IR 是三位小数显示值，不是精确相等）。所以对负方向因子来说，负的原始 IC 恰恰是它按预期方向工作的表现，不能当作「这个因子是负的所以不好」。但这只是这一批的情况：方向对齐用的是各因子已确定的方向，不是无条件取绝对值——如果某个因子未来相对既定方向失效，符号翻转不会让它变好。
  - Evidence: facts.section_meta.ic_history.caliber=滚动全样本 · 原始向(未方向对齐) · 日频T+5 RankIC；validity.caliber=月度准入批 · 方向对齐后过四道闸
  - Evidence: volume_mean_5d：direction=-1，ic_mean=-0.0647，ic_ir=-0.648，pos_ratio=0.236，gate.ir=0.6479830218849773，verdict=accept
  - Evidence: ret_kurt_60d：direction=-1，ic_ir=-0.625，gate.ir=0.6253577236437706；volume_mean_20d：ic_ir=-0.609，gate.ir=0.6095005882325006
  - Evidence: pv_cov_rank_5d：direction=1，ic_mean=0.0516，ic_ir=0.775，gate.ir=0.7752996104790281（展示 ic_ir 仅保留三位小数）
  - Evidence: facts.pipeline 方向对齐：caliber=IC 缓存均值符号, 83日实测静态表兜底，status=live
- **过闸 8 个与观察 7 个是两套维度，同一因子可以同时在两张名单上:** 准入判决来自四道闸（IC→IR→单调加扣成本→NW t），衰减等级来自衰减监控状态机，两者各判各的。最直接的证据是成交额分布熵：准入判决为通过，同时衰减等级是观察；反过来量价开盘相关是衰减等级观察且准入判决为拒绝（卡在 NW-t 闸）。所以「过闸」不等于「健康」，「进观察」也不等于「被拒」。展示的 15 个因子里 8 个通过、7 个被拒，被拒的闸口分布是：分组单调/成本闸 2 个（收益偏度、量比20日）、NW-t 闸 2 个（量价开盘相关、Amihud 非流动）、IR 闸 3 个（5 日均额、60 日收益、额比20日）。
  - Evidence: decision_inputs.gate_pass（8 个）=['amt_entropy_20d','apm_20d','volume_mean_5d','volume_mean_20d','pv_cov_rank_5d','overnight_ret_mean_20d','dvol_intraret_corr_6d','ret_kurt_60d']
  - Evidence: decision_inputs.observe（7 个）=['intraday_range','volatility_20d','volatility_60d','amt_entropy_20d','pv_corr_rank_10d','ret_5d','ma_dev_5d']
  - Evidence: amt_entropy_20d：gate.verdict=accept，decay_level=OBSERVE，decay_advice_label=观察，ic_ir=0.415，n_days=91
  - Evidence: pv_corr_rank_10d：gate.verdict=reject，failed_gate_label=NW-t闸，decay_level=OBSERVE，ic_ir=0.373
  - Evidence: facts.factors 15 条中 reject 的 failed_gate_label 分布：分组单调/成本闸 2、NW-t闸 2、IR闸 3
- **本周两条迁移都是往观察方向走，其中一条当前同时被四道闸拒绝:** 迁移只有两条：ma_dev_5d 由正常转观察、pv_corr_rank_10d 由正常转观察，方向都是变差。量价开盘相关的完整画像在因子表里可见：IC 均值 0.025、IC_IR 0.373、正比例 0.62、样本 92 天，准入判决为拒绝（NW-t 闸）。要准确表述这两件事的关系：本卡显示的是「当前衰减等级为观察」与「当前准入判决为拒绝」同时存在；卡内没有任何历史准入判决记录，因此不能说它「本来就没进过闸名单」或「以前通过过」。ma_dev_5d 不在展示的 15 条里（展示按 IC_IR 绝对值取前 15），因此本卡看不到它的 IC、IR 与闸口判决，只能确认它进了观察名单。按本页判据，生产在用的因子进入观察要在简报里点名——但本卡没有任何字段标明这两个因子是否在生产中使用，因此这条判据本轮落不到具体结论。
  - Evidence: facts.transitions=[{factor:ma_dev_5d, from:NORMAL, to:OBSERVE}, {factor:pv_corr_rank_10d, from:NORMAL, to:OBSERVE}]
  - Evidence: health[2]：level=P3，code=H-RANGE，msg=本周有等级迁移: ma_dev_5d:NORMAL→OBSERVE; pv_corr_rank_10d:NORMAL→OBSERVE
  - Evidence: facts.factors 中 pv_corr_rank_10d：ic_mean=0.025，ic_ir=0.373，pos_ratio=0.62，n_days=92，gate={verdict:reject, failed_gate_label:NW-t闸}
  - Evidence: ma_dev_5d 不在 facts.factors 展示的 15 条内（按 |ic_ir| 降序取前 15），卡内无其 IC/IR/门闸信息
  - Evidence: 卡内无历史准入判决字段，也无生产使用映射字段
- **8 个过闸因子里有 6 个在本卡缺少冻结样本的对照值，另有 3 个因子标了审计符号翻转:** 审计这一节的口径是「冻结研究样本(71日) · 原始向 · 不再更新」，时点停在 2026-07-15。结果是：8 个通过的因子里有 6 个的审计 IC 均值为空（量价协方差秩、收益峰度、量变与日内收益相关、隔夜收益均值、APM 隔夜日内差、成交额分布熵，标签上都带批 1/批 1b/批 2a/批 4a 新），只有 5 日均量（-0.0426）与 20 日均量（-0.0425）有审计值。准确的表述是：本卡对这 6 条没有提供可读的冻结样本对照值——至于是没有计算、没有收录还是结果不可用，卡内没有说明，不能扩大成它们不存在任何独立对照。另一头，标记为审计符号翻转的有 3 个：Amihud 非流动（当前 +0.046，审计 -0.0052）、60 日收益（当前 -0.0532，审计 +0.0031）、额比 20 日（当前 -0.0324，审计 +0.0003）——三个审计值的绝对值约为 0.0003 至 0.0053，历史平均 IC 接近零，但卡内未给这些均值的统计不确定性，不能据此断言没有信号或解释符号翻转的成因。这三个当前都是拒绝。
  - Evidence: facts.section_meta.audit：asof=2026-07-15，caliber=冻结研究样本(71日) · 原始向 · 不再更新；health[0] 记 54 天
  - Evidence: 8 个 accept 中 audit_ic_mean=null 的 6 个：pv_cov_rank_5d、ret_kurt_60d、dvol_intraret_corr_6d、overnight_ret_mean_20d、apm_20d、amt_entropy_20d（卡内未说明为空的原因）
  - Evidence: volume_mean_5d audit_ic_mean=-0.04259157851018428；volume_mean_20d audit_ic_mean=-0.0425133777692477，两者 audit_sign_flip=false
  - Evidence: audit_sign_flip=true 的三个：amihud_1d（0.046 / -0.005228651084081609）、ret_60d（-0.0532 / 0.003146135909613453）、amount_ratio_20d（-0.0324 / 0.00030596138739399887），三者 gate.verdict 均为 reject
- **四道闸已经在跑并给出判决，但整条流水线的后三步都只在影子状态，中性化只做到近似:** 流水线七步的状态并不齐：去极值、标准化、方向对齐是已上线；中性化是部分完成，口径写明用 20 日均额的对数作规模代理，理由是「真市值覆盖不足」；准入四道闸、衰减监控、冗余审计三步都是影子状态。这里的读法要分清：影子指的是这些判定不驱动任何生产权重，而不是功能没有执行——本卡的 8 个通过与 7 个拒绝（含具体拒绝闸口）就是四道闸实际跑出来的输出，衰减监控也给出了等级与迁移。真正需要单列的限制是中性化：用成交额作规模代理是近似处理，卡内未给残余暴露检验，因此不能确认真实市值暴露已充分剥离，这会直接影响 IC 与闸口判决的解读。去极值那一步的口径还注明「分位待标定」，与 40 项阈值只标定 5 项互相印证。
  - Evidence: facts.pipeline：去极值(1%/99% 分位截尾(卡03, 分位待标定), live)、标准化(同截面 Z, live)、中性化(ln(amount_mean_20d) 规模代理(真市值覆盖不足), partial)、方向对齐(IC 缓存均值符号, 83日实测静态表兜底, live)
  - Evidence: facts.pipeline：准入四道闸(IC→IR→单调+扣成本→NW t(卡07), shadow)、衰减监控(五级状态机+分离闸(卡08), shadow)、冗余审计(逐日截面两两 Spearman(卡13), shadow)
  - Evidence: facts.factors 15 条均带 gate.verdict（8 accept / 7 reject）与 decay_level，说明这两步有实际输出
  - Evidence: facts.calibration={total:40, pending:35, calibrated:5}；health[1]：P3 H-RANGE 阈值待标定 35/40
  - Evidence: facts.note=shadow-only 研究页: 等级/判定不驱动任何生产权重; 阈值多为「待标定」KB 参考值；facts.shadow_only=true
- **IC 量级与样本长度都很小，8 个过闸因子多数只有 92 天历史:** 展示的 15 个因子里 IC 均值绝对值区间是 0.0233 到 0.0772，IC_IR 绝对值区间 0.259 到 0.775——这是 RankIC 的常见量级，本身不构成可交易的收益预期。样本长度分两档：带批次「新」标签的因子 92 天（成交额分布熵 91 天），老因子 110 天。8 个通过的因子里有 6 个只有 92 天上下的 IC 历史，约合四个半月。正比例也要按方向读：正向的量价协方差秩是 0.761，负向的 5 日均量是 0.236；若样本不含零值，对齐后的正比例约为 0.764，与前者接近，卡内未给零值数量。
  - Evidence: facts.factors 15 条 ic_mean 绝对值区间 0.0233（ret_skew_60d）~0.0772（apm_20d）；ic_ir 绝对值区间 0.259（amount_ratio_20d）~0.775（pv_cov_rank_5d）
  - Evidence: n_days：新批因子 92（amt_entropy_20d 为 91），老因子 110（volume_mean_5d/20d、volume_ratio_20d、amihud_1d、amount_mean_5d、ret_60d、amount_ratio_20d）
  - Evidence: pos_ratio：pv_cov_rank_5d 0.761（direction=1）对 volume_mean_5d 0.236（direction=-1）
  - Evidence: facts.asof=2026-09-04，generated_at=2026-09-04T17:10:01（周五批），directions_asof=2026-08-07
- **与因子字典页的「最好因子」名称相近但不可互证:** 同批因子字典卡把「量比」列在最好名单第一位，而本页有一个「量比(20日)」，判决是拒绝（分组单调/成本闸），IC 均值 -0.0326、IC_IR -0.356、审计 IC -0.0027。两者不能互相印证也不能互相反驳，原因有三：因子字典的名单来自 2026-04-30 那份已停更 130.4 天的矩阵，且卡内只给名称与分类、没有任何数值；本页是 2026-09-04 的影子批，口径是方向对齐后的 T+5 RankIC；两个名字也没有参数信息可以确认是同一个因子。这条对照的价值在于提醒：名称相同不构成同一对象，停更矩阵里的「最好因子」也不能当作当前有效的结论。
  - Evidence: factory facts.factors volume_ratio_20d：label=量比(20日)，direction=-1，ic_mean=-0.0326，ic_ir=-0.356，audit_ic_mean=-0.002723140427448222，gate={verdict:reject, failed_gate_label:分组单调/成本闸}
  - Evidence: factor 卡 decision_inputs.best[0]=量比（facts.best[0]：layer=derived，source=面板矩阵派生，primary=技术面择时因子，secondary=量价关系因子，无数值字段）
  - Evidence: factor 卡 facts.summary：matrix_asof=2026-04-30 01:49，matrix_age_days=130.4，matrix_stale=true
  - Evidence: 两卡均未提供可确认同一因子的参数或标识

### Risks and boundaries

- 整页是影子研究，卡内明写等级与判定不驱动任何生产权重；8 个通过是研究性判决，不能读成「可以晋级生产」或「已投入使用」。
- 中性化只做到部分完成（用 20 日均额的对数代理规模，因真市值覆盖不足），不能确认真实市值暴露已充分剥离；这是解读 IC 与闸口判决时最实质的口径限制。
- 40 项阈值只标定 5 项、35 项待标定（含去极值的分位），因此多数判定用的是参考值而非标定后的阈值。
- 审计样本冻结在 2026-07-15（71 日样本，明确不再更新）：8 个通过的因子里有 6 个在本卡没有可读的审计对照值，卡内未说明原因；3 个标了审计符号翻转的因子，其审计 IC 绝对值约为 0.0003 至 0.0053，接近零。
- IC 均值绝对值全部不超过 0.0772、IC_IR 绝对值不超过 0.775，且多数因子只有 92 天左右的 IC 历史；这些是诊断量级，不能换算成收益、胜率或权重。
- 因子表只展示按 IC_IR 绝对值排序的前 15 条，候选共 28 个；ma_dev_5d 等未展示因子在本卡看不到 IC 与闸口信息，观察名单里也有 4 个（日内振幅、20 日与 60 日波动率、5 日收益）无法在本卡查到细节。
- 本卡没有任何字段标明哪些因子正被生产使用，因此「生产在用的因子进入观察要点名」这条判据本轮无法落到具体结论，也不能据此擅自调整权重。
- 与因子字典页的名称相近因子不能互证：一边是停更 130.4 天且无数值的 4 月矩阵排名，一边是 9 月 4 日的影子批 IC/IR，口径与时间都不同。

### Watchpoints

- ma_dev_5d 与 pv_corr_rank_10d 在下一个周五批里是留在观察、继续下滑，还是回到正常；连续出现同方向变化值得复核，但卡内没有给出判定趋势的统计规则，几周算数不能自定。
- 通过名单是否从 8 个变化，尤其是 6 个在本卡没有审计对照的新批因子能否在样本变长后仍然通过。
- 阈值待标定项是否从 35 下降（当前只标定 5 项）；仍需逐项区分哪些闸口沿用参考值、哪些已完成标定，卡内未给阈值与闸口的对应表。
- 流水线里「准入四道闸」「衰减监控」「冗余审计」是否从影子转为上线，以及中性化能否从部分完成转为完整（需要真市值覆盖补齐）；这是本页判决能否进入生产的前提。
- 审计样本按卡内说明是冻结的 71 日研究样本、不再更新，因此不应期待它换一个时点；新批因子若要拿到独立对照，需要的是另建一份可比较的新样本或独立验证，而不是把这份冻结审计改到新日期。同时也不能说只有这份旧样本才能提供独立对照。
- 成交额分布熵这类同时通过又在观察的因子后续走向哪一边——它是当前唯一同时出现在两张名单上的因子。
- 产物生成时间是否按周五批推进（当前 2026-09-04T17:10:01）；周一到周四读到的都是上一个周五的同一份结果，不构成新证据。

### Data quality

- Status: unavailable
- Notes: 关联摘要卡含 P1 或时间无效，本页数据不得用于当日决策。数据接口本次正常返回，新鲜度为 fresh（规则是生成时间 ≤8 天，实际是 2026-09-04T17:10:01 的周五批），数据日与目标日一致，IC 数值无越界。三条告警都是 P3 且都指向研究状态本身：审计样本冻结在 2026-07-15 已 54 天、阈值待标定 35/40、本周两条等级迁移。判为 caution 的核心理由是这页整体属影子研究——等级与闸口判定不驱动生产权重，四道闸、衰减监控、冗余审计三步流水线仍在影子状态，中性化只用成交额作规模代理；加上 8 个通过的因子里有 6 个在本卡没有审计对照值、多数只有 92 天 IC 历史，展示面也只有 28 个候选中的 15 个。
