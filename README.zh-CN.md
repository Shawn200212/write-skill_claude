# write-skill（Claude Code 版）

从你的真实经历写申请文书、简历和求职信，动笔前先查清每个项目对 AI 的规定。

版本 1.3.0 · 2026-12-23 · 技能本体需邀请 · [双语页](README.md) · [Codex 版](https://github.com/Shawn200212/write-skill_codex)

## 示例

| 原稿 | 改后 |
|---|---|
| **目的陈述**<br>Ferry crews work in shifts. Paper logs are common. Voice input has improved. I built a prototype. Safety is important. | Ferry crews work in shifts, so what one watch learns reaches the next only through a paper log. The log is filled in at the end of the watch, when the crew is tired and the first events are eight hours old. At that hour speaking is easier than writing, which is why my prototype asked for thirty seconds of talk at the gangway. |
| **校招简历里的一条**<br>负责基于 Python 的补货预测脚本开发，使用 pandas 和 Excel VBA 优化数据清洗流程，大幅提升了采购同学的工作效率，目前仍在完善中。 | 写出补货预测脚本，采购清洗数据的时间从每周【需要你补充：原来几小时】降到【现在几小时】。用到 Python、pandas 和 Excel VBA。 |

两位申请人都是虚构的。第一例补上的原因来自申请人自己的记录。第二例的“大幅提升”没有数字支持，所以它留出空位来问你。

## 做什么

适合目的陈述、个人陈述、研究陈述、学术简历、求职简历、求职信和套磁信。

- 先读每个项目现在对 AI 的规定，再决定能帮到哪一步：只提问、只改语言，还是写参考稿。
- 所有文书共用一份清单，记下事实、数字和论文状态，陈述和简历就不会互相矛盾。
- 动笔之前先想清楚：每个结果为什么会这样，没解决的问题难在哪里，第一项研究要改变什么。
- 全文一口气写完，分清每句是事实、看法还是计划，再请一位新读者对照你的记录核对事实。

## 不做什么

- 不编造经历、数字、联系记录和导师的承诺。缺什么，它来问你。
- 项目禁止用 AI 起草时，它不写任何提交用的文字。没查到规定，也不算允许。
- 不帮你隐瞒用过 AI，也不替你上传或发送。
- 日常文字用 [humanizer-informal](https://github.com/Shawn200212/humanizer_informal_claude-public)，论文用 [humanizer-formal](https://github.com/Shawn200212/humanizer_formal_claude)。

## 测试结果

盲评由三位 AI 评审和一位事实核对员来做，对手是不用技能的同一个模型。当天前两轮都输了。

| 检查 | 结果 | 日期 |
|---|---|---|
| 第十二轮：两位虚构申请人的陈述 | 两篇都排第一。5.44 分（满分 7）；旧版 4.50；不用技能 5.19 | 2026‑12‑23 |
| 同一轮：记录里没有的内容 | 用技能 3 处，不用技能 9 处 | 2026‑12‑23 |
| 同一轮：事先写好的标准 | 5 条达到 3 条。有一篇只有 1 位评审愿意原样寄出 | 2026‑12‑23 |
| 第十、十一轮，规则更长的版本 | 输给了不用技能的版本。那些规则已经去掉 | 2026‑12‑23 |
| 写好的测试用例 | 写了 38 个，还没有跑 | 2026‑12‑23 |

## 文件与获取

核心仓库里有一份主说明、七份参考文件，还有两个脚本，一个检查文章结构，一个核对各份文书里的事实。想用的话，在这里开一个 issue，写明用途。安装步骤见[双语页](README.md)的最后一节。

© 2026 Shawn200212，保留所有权利。
