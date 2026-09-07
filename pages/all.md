# Jiuying Research Terminal

> Public read-only snapshot. Administrative endpoints and write operations are not public.

- Data date: 2026-09-04
- Snapshot generated: 2026-09-07T10:52:46+08:00
- Pages: 1

## 全部题材

- Page ID: `all`
- Group: 题材·事件
- Data as of: unknown
- Analysis status: ready

### 本页这次一个字节都没取到：题材树接口被远端断开，题材成分与层级核对整体不可用。

为目标日 2026 年 9 月 4 日生成这张卡时，题材树接口没有返回任何数据，连接在几秒后被远端直接关闭，事实区与决策输入区都是空对象，数据时间也解析不出来。卡上三条红灯——请求失败、必需字段缺失、时间缺失——是同一次失败的连锁结果，不是三起独立故障。要点在于区分两件事：这是「没有响应」，不是「响应正常但题材数为零」，所以既不能说题材树被清空，也不能反过来说上游周批出了问题，两种判断都需要一次成功读取才谈得上。按 skill，本页本来就是低权重的「库」，用来核对题材成分与层级、不做择时，现在这个用途在本次取数中整体失效；同一批次里题材库的另一条取数路径能正常响应，说明可以确定的只是「这一次树调用失败」，故障边界到哪里，本卡定不了。本页不得用于当日决策，其他页面的题材结论也不能借本页佐证。

### Findings

- **缺的是响应内容，不是观察到了空库:** 「没有响应」和「响应正常但题材数为 0」是两种完全不同的结论，本卡属于前者。因此不能说题材树被清空、没有题材，也不能推断上游周批没有运行——这些判断都需要一次成功读取或另有作业状态证据。
  - Evidence: source[0]: path=/api/v2/subject-tree?limit=80&days=7, status=-1, bytes=0, elapsed_s=6.73, error=RemoteDisconnected: Remote end closed connection without response。
  - Evidence: facts={}、decision_inputs={}、as_of=null。
- **三条 P1 是一条因果链，不是三起独立故障:** 第一条是请求失败，第二、三条是它的下游后果（没有响应体自然没有必需字段、也解析不出时间）。统计本轮缺陷数时不能按 3 计，否则会高估故障面。
  - Evidence: health[0] P1 H-MISSING：/api/v2/subject-tree: RemoteDisconnected；health[1] P1 H-MISSING：必需字段缺失或为空: main；health[2] P1 H-MISSING：as_of 缺失或无法解析。
- **跨页：同一批次另一条取数路径能响应，但故障边界仍未确定:** 同批新收录卡在同一取数时间下成功读到了 9 月 4 日的题材列表，说明这次读不到不是本机取数流程整体中断。可以确定的只有「另一路能响应、本次题材树调用失败」；服务端哪一层出问题、影响范围多大，卡内没有证据，不能写成故障已限定在某个端点。反向同样不成立：另一路正常，不能证明题材树的数据仍然完好。
  - Evidence: 同批 new 卡 source[0]: path=/api/v2/subject-list?date=2026-09-04, status=200, bytes=5509311, elapsed_s=0.25；facts.subject_count=745。
  - Evidence: 两张卡的 run_at 同为 2026-09-07T10:52:46+08:00。
- **连新鲜度规则本身都无法评估:** 本页规则是最新日期节点不超过 7 天，允许周批带来的正常滞后。现在没有任何日期节点可比，所以这不是「晚了几天」，而是无从评估；注册表里的期望时间是推算值，不能当成树实际覆盖到了那一天。
  - Evidence: freshness: status=missing, expected=2026-08-31T10:52:46.617630+08:00, lag_minutes=null, rule=最新日期节点 ≤ 7 天。
  - Evidence: as_of_field=main[0].name，as_of=null。

### Risks and boundaries

- 本页没有可陈述的题材层级事实；若用其他日期的缓存补写而不标注，会掩盖这次失败。
- P1 卡不得用于当日决策：即使别的页面对某个题材有结论，也不能借本页「补」成分或层级证据。
- 不能由这一次连接断开推断上游 child_tree 周批的运行状态（本轮未查作业日志、未重跑抽取器），也不能据此判断故障影响到哪些其他服务。
- 本页权重低、总线不引用，其失败也不能反过来说明其他页面失效。

### Watchpoints

- 重试成功后先看最新日期节点下的题材数：低于本页预期上限 80 时，应回头核对生成与裁剪环节的原因；但到达 80 也只说明取到了上限条数，不等于全量正确。
- 若再次失败，配合服务端同时刻日志区分负载、网络与接口实现，并保留本次缺失记录而不是覆盖。
- 恢复后核对最新日期与日期列表：落后目标日数日属周批正常，不要当成延迟故障处理。

### Data quality

- Status: unavailable
- Notes: 请求失败、零字节，事实、决策输入与数据时间全部缺失，三条 P1 已明确记录；本页不可用于当前的题材成分与层级核对，同批其他页面的题材结论也不能借本页佐证。
