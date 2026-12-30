# natural-writing

An agent skill that rewrites Chinese business documents (PPT, SOW/WBS, proposals, research reports, analysis reports, API docs, manuals, speaker notes, client emails, weekly reports, audit reports) into natural professional wording. Facts, numbers and scope stay unchanged.

改写给人看的中文材料。标题、正文、备注和邮件按正式业务文字写，主张、数字和范围保持原样。

纯代码、SQL、日志，以及只要聊天结论、不要成文材料时，不用本技能。

## 文件

- [SKILL.md](SKILL.md)：完成标准、语域、动手顺序、过门
- [reference.md](reference.md)：各文种口径、禁词、拗口词
- [examples.md](examples.md)：改写对照

## 安装

```bash
# Cursor
git clone https://github.com/neemem/natural-writing ~/.cursor/skills/natural-writing
# Claude Code
git clone https://github.com/neemem/natural-writing ~/.claude/skills/natural-writing
# 其他支持 SKILL.md 的 Agent
git clone https://github.com/neemem/natural-writing ~/.agents/skills/natural-writing
```

## 用法

让 Agent 写或改中文文档时，说「用 natural-writing 过一遍」。用户说只指出问题、不要改文件时，只出审计意见。

## License

MIT
