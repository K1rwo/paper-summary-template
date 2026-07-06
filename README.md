# Paper Summary Template Skill

Reusable Codex skill for understanding one academic paper with a single combined workflow:

1. generate a complete Markdown paper note for later reuse;
2. return a concise Simplified Chinese chat answer so the user can immediately understand the paper.

Default language is Simplified Chinese unless the user explicitly asks for another language.

## What It Does

This skill turns a single paper into a structured guide/research note that covers:

- bibliographic metadata
- core problem and research gap
- study object and common misunderstandings
- what the method/system/study can and cannot do
- inputs, outputs, and intermediate representations
- subjects, data sources, datasets, or corpus construction
- experimental equipment, sensors, cameras, software, or data collection protocol
- data scale, preprocessing, annotation, splits, and quality control
- method pipeline explained first in plain language, then in technical detail
- variables, categories, behavior definitions, and evaluation metrics
- experimental design, controls, baselines, ablations, and statistical tests
- main results with exact numbers and evidence locations
- author interpretation and critical assessment
- contributions, limitations, credibility, and writing value
- citable points, glossary, simplest summary, and a final synthesis table

## Default Output

By default, the skill produces both outputs:

- a saved `.md` file in the thread's `outputs/` directory when available;
- a short Chinese chat response linking to the file and summarizing the paper's core idea, method, result, limitation, and reuse value.

It creates DOCX, PDF, canvas, slide decks, or other artifact formats only when the user explicitly asks.

## When To Use

Use this skill when asking Codex to:

- read or explain one academic paper
- summarize a PDF, DOI, arXiv paper, abstract, screenshot, or full text
- create a Markdown-style paper note
- extract detailed methods, data, equipment, results, limitations, and writing value
- explain input/output, model pipeline, experiment design, or statistical logic
- prepare citation-ready notes with page, figure, table, section, or appendix evidence locations

## Output Modes

- **导读模式**: for "读懂", "解释", "看不懂", "这篇讲什么", or conceptual questions.
- **研究笔记模式**: for "总结", "Markdown", "论文笔记", "详细方法", "结果表", "引用点", or citation-ready notes.
- **混合模式**: default for complete or detailed requests; combines explanation and rigorous method extraction.

## Standard Flow

```text
1. 论文基本信息
2. 这篇论文到底想解决什么问题
3. 研究对象到底是什么
4. 它能做什么，不能做什么
5. 输入与输出
6. 研究对象与数据来源
7. 实验设备、数据采集与环境
8. 数据规模、预处理与质量控制
9. 方法流程：先讲人话，再讲细节
10. 关键变量、类别、定义与评价指标
11. 实验设计、对照、消融与统计检验
12. 主要结果
13. 作者如何解释结果
14. 贡献与创新点
15. 局限性与可信度评估
16. 对用户研究或写作的价值
17. 可引用点
18. 术语表
19. 最简单的理解方式
20. 最终综合表
```

## Evidence Rule

Every factual claim about the paper's methods, data, results, limitations, or contribution should be traceable to the paper. Use page, section, figure, table, appendix, supplementary material, or paragraph-level locations whenever possible.
