# today-37signals-way

```yaml
skill: 37signals-way
repo: https://github.com/AlibabaDamo888/today-37signals-way
for: Today (todayai.cn) local skill
category: productivity
what: "37signals 做法：定死期限压缩范围（不是压工期）、砍功能、少开会、用固定时间盒替代冲刺——小团队把事做完的方法。"
use_when:
  - "「项目总延期怎么改」「这个功能要不要做」"
  - "小团队定节奏、砍需求"
not_for:
  - "大厂多团队协同规划"
  - "替代 OKR 体系"
triggers:
  - "项目总延期"
  - "怎么砍需求"
  - "小团队怎么做项目"
  - "要不要做这个功能"
skill_path: ~/.today/skills/user/37signals-way/SKILL.md
install: |
  git clone https://github.com/AlibabaDamo888/today-37signals-way.git ~/.today/skills/user/37signals-way
commands:
  - "读 references/upstream-skill.md 的完整流程（wondelai/skills）"
input: "项目现状、需求清单"
output: "6 周周期计划 + 砍单清单"
runtime: "纯提示词"
upstream: https://github.com/wondelai/skills
upstream_stars: "4,373"
upstream_license: MIT
license: MIT
modified_from_upstream: true
```

> 上面这段是给 AI 读的固定摘要（字段固定、可直接解析）；下面是人读的说明。

改自 [wondelai/skills](https://github.com/wondelai/skills)（2026-12-28：4,373 ★ · MIT）。

## 装上就能用

```bash
git clone https://github.com/AlibabaDamo888/today-37signals-way.git ~/.today/skills/user/37signals-way
```

说「这个项目又延期了，按 37signals 的方法重排」。

## 实测（2026-12-28，Today Linux 沙箱）

纯提示词。

## 目录

```
.gitignore
LICENSE
NOTICE.md
SKILL.md
references/betting-cycles.md
references/build-less.md
references/case-studies.md
references/opinionated-software.md
references/shaping-work.md
references/small-teams-execution.md
references/upstream-skill.md
references/ux-ui-copy.md
```

## 致谢

- 上游：[wondelai/skills](https://github.com/wondelai/skills)

## 许可证

MIT，见 `LICENSE`。
