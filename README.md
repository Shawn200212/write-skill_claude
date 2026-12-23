# write-skill for Claude Code

**English**

Builds statements, CVs and cover letters from your real record, within each program's rules on AI.

**中文**

从你的真实经历写申请文书、简历和求职信，动笔前先查清每个项目对 AI 的规定。

Version 1.3.0 · 2026-12-23 · Skill files by invitation / 技能本体需邀请 · [中文单页](README.zh-CN.md) · [Codex edition / Codex 版](https://github.com/Shawn200212/write-skill_codex)

## Example / 示例

| Draft<br>原稿 | Rewrite<br>改后 |
|---|---|
| **Statement of purpose**<br>**目的陈述**<br>Ferry crews work in shifts. Paper logs are common. Voice input has improved. I built a prototype. Safety is important. | Ferry crews work in shifts, so what one watch learns reaches the next only through a paper log. The log is filled in at the end of the watch, when the crew is tired and the first events are eight hours old. At that hour speaking is easier than writing, which is why my prototype asked for thirty seconds of talk at the gangway. |
| **Line in a Chinese resume**<br>**校招简历里的一条**<br>负责基于 Python 的补货预测脚本开发，使用 pandas 和 Excel VBA 优化数据清洗流程，大幅提升了采购同学的工作效率，目前仍在完善中。 | 写出补货预测脚本，采购清洗数据的时间从每周【需要你补充：原来几小时】降到【现在几小时】。用到 Python、pandas 和 Excel VBA。 |

**English**

Both applicants are invented. The first rewrite takes its reasons from the applicant's record. In the second, no number supports "greatly improved", so the skill leaves a gap and asks.

**中文**

两位申请人都是虚构的。第一例补上的原因来自申请人自己的记录。第二例的“大幅提升”没有数字支持，所以它留出空位来问你。

## What it does / 做什么

**English**

Use it for statements of purpose, personal and research statements, academic CVs, resumes, cover letters and a first email to an advisor.

- It reads each program's current rule on AI, and then decides how far it may help: questions only, language edits, or a reference draft.
- It keeps one list of facts, numbers and paper statuses for all documents, so the statement and the CV agree.
- Before the prose, it works out why each result came out as it did, what makes the open problem hard and what a first study would change.
- It writes the text once, marks each sentence as fact, view or plan, and lets a fresh reader check the facts against your record.

**中文**

适合目的陈述、个人陈述、研究陈述、学术简历、求职简历、求职信和套磁信。

- 先读每个项目现在对 AI 的规定，再决定能帮到哪一步：只提问、只改语言，还是写参考稿。
- 所有文书共用一份清单，记下事实、数字和论文状态，陈述和简历就不会互相矛盾。
- 动笔之前先想清楚：每个结果为什么会这样，没解决的问题难在哪里，第一项研究要改变什么。
- 全文一口气写完，分清每句是事实、看法还是计划，再请一位新读者对照你的记录核对事实。

## What it refuses / 不做什么

**English**

- It never invents an experience, a number, a contact or an agreement. It asks you.
- Where a program forbids AI drafting, it writes no text for the submission. "No rule found" does not count as permission.
- It does not hide the use of AI, and it uploads and sends nothing.
- Everyday text goes to [humanizer-informal](https://github.com/Shawn200212/humanizer_informal_claude-public), and papers go to [humanizer-formal](https://github.com/Shawn200212/humanizer_formal_claude).

**中文**

- 不编造经历、数字、联系记录和导师的承诺。缺什么，它来问你。
- 项目禁止用 AI 起草时，它不写任何提交用的文字。没查到规定，也不算允许。
- 不帮你隐瞒用过 AI，也不替你上传或发送。
- 日常文字用 [humanizer-informal](https://github.com/Shawn200212/humanizer_informal_claude-public)，论文用 [humanizer-formal](https://github.com/Shawn200212/humanizer_formal_claude)。

## Tests / 测试结果

**English**

Blind rounds with three AI judges and a fact checker compared it with the same AI model without a skill. Two earlier rounds on this day were lost.

**中文**

盲评由三位 AI 评审和一位事实核对员来做，对手是不用技能的同一个模型。当天前两轮都输了。

| Check<br>检查 | Result<br>结果 | Date<br>日期 |
|---|---|---|
| Round 12: two statements of invented applicants<br>第十二轮：两位虚构申请人的陈述 | First on both. 5.44 of 7; the earlier version 4.50; no skill 5.19<br>两篇都排第一。5.44 分（满分 7）；旧版 4.50；不用技能 5.19 | 2026‑12‑23 |
| The same round: statements that the record does not hold<br>同一轮：记录里没有的内容 | 3 with the skill, 9 without<br>用技能 3 处，不用技能 9 处 | 2026‑12‑23 |
| The same round: criteria written beforehand<br>同一轮：事先写好的标准 | 3 of 5 met. One statement was ready to send for 1 judge of 3<br>5 条达到 3 条。有一篇只有 1 位评审愿意原样寄出 | 2026‑12‑23 |
| Rounds 10 and 11, with longer rules<br>第十、十一轮，规则更长的版本 | Lost to no skill. Those rules are removed<br>输给了不用技能的版本。那些规则已经去掉 | 2026‑12‑23 |
| Written test cases<br>写好的测试用例 | 38 written, 0 run<br>写了 38 个，还没有跑 | 2026‑12‑23 |

## Files and access / 文件与获取

**English**

The core holds one instruction file, seven reference files, and two scripts that check the structure and the facts of a draft. To use it, open an issue here and say what you would use it for.

**中文**

核心仓库里有一份主说明、七份参考文件，还有两个脚本，一个检查文章结构，一个核对各份文书里的事实。想用的话，在这里开一个 issue，写明用途。

<details>
<summary>Setup after you are invited / 受邀后的安装</summary>

The first `install.py` run shows the plan. The second fills in the paths of your computer. The last line starts Claude Code with the skill. Then give it your notes and say "review my SOP", or type `/write-skill:write-skill`.

第一次运行 `install.py` 只显示计划，第二次才把路径改成你电脑上的位置。最后一行带着这个技能启动 Claude Code。装好后把笔记给它，说一句“帮我改文书”，或者输入 `/write-skill:write-skill`。

```text
git clone https://github.com/Shawn200212/write-skill_claude-core.git
cd write-skill_claude-core
python install.py
python install.py --apply
claude --plugin-dir .
```

</details>

© 2026 Shawn200212. All rights reserved. / 保留所有权利。
