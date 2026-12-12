# make-knowledge-cards

## 项目解决什么问题

从文章或笔记里找出值得复习的知识点，再逐条写成卡片，需要手工筛选和去重。这个 Codex Skill 把原文整理成可以逐条复习和自测的 Markdown 卡片。

## 主要功能

- 接受粘贴的文章，以及 Codex 可读取的本地 Markdown（`.md`、`.markdown`）或 TXT（`.txt`）文件。
- 提取重要知识并合并重复内容。通常生成 5～8 张卡片，要点不足时按实际数量输出，超过 8 个时保留最重要的 8 个。
- 每张卡只讲一个知识点，包含标题、核心知识、简明解释，以及一个原文例子或一道自测题。卡片内容以原文为依据，并保留理解要点所需的条件和证据限制。
- 默认在对话中直接返回 Markdown。目前不支持网页抓取、PDF、Anki 或独立图形界面。

## 安装方法

准备好 Codex 和本项目文件。在项目根目录执行以下命令，将整个 Skill 目录复制到 Codex 扫描的项目级 `.agents/skills/`。这个 Skill 无需安装额外依赖。[Codex 官方文档](https://learn.chatgpt.com/docs/build-skills#where-codex-loads-local-skills)

```sh
mkdir -p .agents/skills
cp -R skills/make-knowledge-cards .agents/skills/
```

从项目根目录打开 Codex。如果技能列表里还看不到 `make-knowledge-cards`，重启 Codex 后再查看。

## 使用方法

在 Codex CLI 或 IDE 扩展中，输入 `$` 并选择 `make-knowledge-cards`，然后粘贴正文或给出本地文件路径。下面的提示词以会议纪要为例，使用时把路径换成实际存在的文件。[Codex 官方文档](https://learn.chatgpt.com/docs/build-skills#how-chatgpt-and-codex-use-skills)

> 使用 `$make-knowledge-cards`，把 `./notes/会议纪要.md` 整理成知识卡片。

也可以在项目对话中直接请 Codex 读取 `skills/make-knowledge-cards/SKILL.md`，并按其中的规则处理正文。[Skill 文件](skills/make-knowledge-cards/SKILL.md)

## 输入与输出示例

**输入**

> 使用 `$make-knowledge-cards`，把下面这段文字整理成知识卡片。
>
> 每项行动都记录一位负责人和一个截止日期，方便从清单上查到谁负责、何时完成。下次会议先查看逾期行动项，再根据检查结果决定是否调整截止日期或工作范围。

**输出**（短文包含两个独立要点，因此生成两张卡片。）

```markdown
## 行动项需要负责人和截止日期

**核心知识** 每项行动都记录一位负责人和一个截止日期。

**简明解释** 这两项让查阅清单的人知道由谁负责、何时完成。

**自测问题** 一项行动写进清单时，需要记录哪两项信息？

## 先检查逾期事项，再决定是否调整

**核心知识** 下次会议先查看逾期行动项，再决定是否调整截止日期或工作范围。

**简明解释** 检查结果是决定是否调整的依据。

**自测问题** 决定是否调整逾期事项时，第一步是什么？
```
