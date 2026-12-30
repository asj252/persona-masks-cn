---
type: critic_log
project: "{项目名}"
instance: "#Demo"
total_reviews: 0
blocking_catches: 0
verdict_or_status: "active"
updated: "YYYY-MM-DD"
---

# 送审记录

<!-- 模板：复制为 `persona_masks/critic/log.md`；删除本注释。 -->

每轮提示与报告一回来就先存档、记一行，再处理意见；登记提示与报告路径（未设独立 critic log 时登记在任务书的送审记录）。事后由 a 回填「结果」栏（真的挡下了错，还是误报）：c 多半已经结束，a 在判定或结案时填；c 仍在且已知道结果的可以先填，a 核对。
**回看**：定期（{日期或每单元结束}）数一数挡下几次、误报几次、花了多少时间、有几次是事前送审；只是多了仪式就撤掉。

| 日期 | 实例/单元 | 待审物 | 事前/事后 | 阻断/建议/提问 | 载体 | 结果（挡下／误报／待定） | 回应在哪 |
|---|---|---|---|---|---|---|---|
| {YYYY-MM-DD} | `#Demo/U{编号}` | `T{编号}` v1 | 事前 | {n}/{n}/{n} | {子 agent／session} | 待定 | {任务书修订记录} |
