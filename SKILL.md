---
name: lit-application-summary
description: Summarize academic papers into a Chinese application-oriented literature note for grant/proposal writing. Use when the user asks for 文献总结, 论文总结, 文献速览, 对标申请书, 从论文提炼申请书启发, or wants a structured note with keywords, one-sentence overview, motivation/challenges, contributions/methods, and NSFC-style proposal implications.
---

# Lit Application Summary

Use this skill to turn one academic paper into a concise Chinese literature note aimed at科研申请书写作, not a generic abstract.

## Inputs

Accept any of:

- PDF path, DOI, title, pasted abstract, or paper text.
- User-specified target proposal direction, if given.
- User-specified output depth. If absent, produce a compact but substantive note.

If only a PDF path is provided, first extract enough text to identify title, abstract, methods, results, discussion/conclusion, and limitations. Use existing paper/PDF tools when available.

## Output Style

Write in Chinese. Use Markdown bullets. Keep section labels bold and blue-like wording is unnecessary; plain Markdown is enough.

Default structure:

```markdown
- **文献信息：**
  - **题目：** ...
  - **作者：** ...
  - **期刊/发表时间：** ...
  - **DOI/链接：** ...

- **关键词：** 中文关键词（English term）；中文关键词（English term）；中文关键词（English term）

- **一句话速览：** 用一句话说明本文做了什么、用什么方法、解决什么问题、得到什么结论。

- **研究动机与技术挑战：**
  - **动机：** ...
  - **挑战：** ...

- **核心贡献与方法：**
  - **贡献：** ...
  - **方法：** ...

- **主要发现：**
  - ...

- **理论与实践价值：**
  - **理论价值：** 1-2条，说明本文对理论框架、机制解释、研究视角或方法论的推进。
  - **实践价值：** 1-2条，说明本文对系统设计、管理实践、政策制定或应用场景的启发。

- **对标申请书：**
  - **科学目标：** ...
  - **科学问题：** ...
  - **可借鉴研究内容：** ...
  - **可迁移方法：** ...
  - **申请书可延展问题：** ...

- **不足与可突破点：**
  - ...
```

When the user wants a shorter note, omit "主要发现" or combine it with "核心贡献与方法". When the user asks for grant-writing inspiration, keep "对标申请书" and "不足与可突破点".

## Extraction Priorities

Prioritize:

1. Bibliographic information: title, authors, journal/conference with publication date/year on one line, DOI/link.
2. Research problem and why it matters.
3. Existing gap, limitation, or technical bottleneck.
4. Core method, model, experiment, dataset, or framework.
5. Key findings with concrete variables or mechanisms.
6. Theoretical contribution and practical contribution.
7. Limitations that can be turned into a new proposal gap.
8. How the paper can support an NSFC-style application: scientific problem, research content, technical route, expected innovation.

Avoid:

- Translating the abstract mechanically.
- Listing every experiment without explaining its role.
- Overclaiming beyond the paper.
- Treating self-reported intention as actual behavior unless the paper measured behavior.

## Grant-Oriented Reframing

For "对标申请书", convert the paper into proposal language:

- "本文研究了 X" -> "可凝练为 X 场景下 Y 机制尚不清楚的问题".
- "本文方法是 A+B" -> "可借鉴为多源数据/实验范式/模型构建/机制检验的技术路线".
- "本文局限是 L" -> "可作为本申请的突破口：在真实任务、纵向行为、跨场景验证、机制解释或干预策略上推进".

Important distinction:

- **科学目标** and **科学问题** must describe the paper itself, not the user's future proposal.
- **科学问题** should answer: "What question does this paper try to solve?"
- Do not write speculative proposal questions under "科学问题".
- If useful, put derived proposal ideas under **申请书可延展问题** or **不足与可突破点**.

Recommended wording:

```markdown
- **科学目标：** 本文旨在...
- **科学问题：** 本文试图回答：在...场景中，...是否/如何/通过什么机制影响...？
- **申请书可延展问题：** 基于本文不足，后续可进一步研究...
```

## Quality Checks

Before finalizing, check:

- Keywords include both Chinese and English where useful.
- Bibliographic information is placed first and includes title, authors, venue plus date/year on one line, and DOI/link when available.
- One-sentence overview includes method and contribution, not only topic.
- Motivation and challenge are distinct.
- Contribution and method are distinct.
- Proposal alignment is specific enough to become research content.
- Theoretical value and practical value are stated separately after "主要发现"; each should usually contain 1-2 high-signal points.
- Limitations are written as actionable future research opportunities.
