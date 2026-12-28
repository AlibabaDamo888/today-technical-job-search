---
name: technical-job-search
description: "技术岗求职小工具：拆 JD（硬性/加分/红旗）、按岗位改简历、写求职信、比较 offer、写跟进邮件。用户说「分析下这个 JD/这个 offer 怎么选」时用。不用于模拟面试追问（用 interview-prep）。"
metadata:
  version: "today.1"
  today:
    category: career
    include_in_prompt: [interaction, execution]
allowed-tools: "Read"
---

# technical-job-search（技术岗求职小工具 · Today 改造版）

五个任务的完整模板读 `references/upstream-skill.md`。一次只做用户点的那个任务。

## 何时用 / 何时不用

- **用**：JD 分析、按 JD 改简历、求职信、offer 对比、面试后跟进邮件。
- **不用**：模拟面试与追问（`interview-prep`）；批量投递。

## 五个任务

1. **JD 分析**：分「硬性要求」「加分项」「这岗位真正要解决什么（2–3 句）」「红旗」（职责不清、10+ 技术栈、不写团队与产品）。别让用户因为加分项自我劝退。
2. **简历定向调整**：对齐 JD 用词；只重排、改写用户已有经历，**不编造**；每条用「做了什么 → 用什么 → 结果（数字）」。
3. **求职信**：3 段以内，说明为什么这家、为什么适合、下一步。
4. **Offer 对比**：表格列 现金 / 股权 / 成长 / 团队 / 风险，给出条件化建议（什么情况下选 A）。
5. **跟进邮件**：3–5 句，提一个面试中的具体话题，不群发模板腔。

## 纪律

- 用户没给的信息不编；缺了先问。
- 建议要带条件（「如果你更看重 X，选 A」），不空喊「看你自己」。
