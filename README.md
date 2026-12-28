# today-technical-job-search

```yaml
skill: technical-job-search
repo: https://github.com/AlibabaDamo888/today-technical-job-search
for: Today (todayai.cn) local skill
category: career
what: "技术岗求职中的五个离散任务：JD 分析、简历定向调整、求职信、offer 评估、跟进邮件；每次只做一个任务。"
use_when:
  - "拿到一份 JD 想看硬性要求与红旗"
  - "按 JD 微调简历/求职信"
  - "比较两个 offer"
  - "面试后写感谢/跟进邮件"
not_for:
  - "模拟面试与追问练习（用 interview-prep）"
  - "批量海投或自动投递"
triggers:
  - "帮我分析这个 JD"
  - "按这个岗位改改简历"
  - "这两个 offer 怎么选"
  - "面试完写封跟进邮件"
skill_path: ~/.today/skills/user/technical-job-search/SKILL.md
install: |
  git clone https://github.com/AlibabaDamo888/today-technical-job-search.git ~/.today/skills/user/technical-job-search
commands:
  - "读 references/upstream-skill.md 的五个任务模板"
input: "JD 原文 / 简历 / offer 条件 / 面试情况"
output: "对应任务的结构化清单或草稿"
runtime: "纯提示词"
upstream: https://github.com/github/awesome-copilot
upstream_stars: "42,499"
upstream_license: MIT
license: MIT
modified_from_upstream: true
```

> 上面这段是给 AI 读的固定摘要（字段固定、可直接解析）；下面是人读的说明。

改自 [github/awesome-copilot](https://github.com/github/awesome-copilot)（2026-12-28：42,499 ★ · MIT）。

上游五个任务的模板在 `references/upstream-skill.md`。Today 版加了一条：只按用户真实经历改简历，不替他编造项目。

## 装上就能用

```bash
git clone https://github.com/AlibabaDamo888/today-technical-job-search.git ~/.today/skills/user/technical-job-search
```

直接说「分析这个 JD」并贴原文；或「按这个 JD 改简历」把两份都贴来。

## 实测（2026-12-28，Today Linux 沙箱）

纯提示词，无需脚本。已核对 YAML 摘要可解析、技能已装入 `~/.today/skills/user/technical-job-search/`。

## 目录

```
.gitignore
LICENSE
NOTICE.md
SKILL.md
references/
  upstream-skill.md
```

## 致谢

- 上游：[github/awesome-copilot](https://github.com/github/awesome-copilot)

## 许可证

MIT，见 `LICENSE`。
