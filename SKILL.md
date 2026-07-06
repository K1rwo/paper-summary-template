---
name: paper-summary-template
description: Summarize, explain, and deeply analyze a single academic paper with one evidence-aligned Markdown plus Chinese chat-answer workflow. Use when the user asks to read, understand, summarize, make notes on, extract methods/results, explain inputs/outputs, produce a detailed research-method breakdown, or create reusable citation-ready notes for one paper from a PDF, DOI, URL, abstract, screenshots, or full text. By default, this skill writes a Markdown note and also returns a concise Simplified Chinese answer in chat.
---

# Paper Summary Template

## Purpose

Use this skill as the single default workflow for understanding one academic paper.

The output should do two things at the same time:

1. Create a reusable Markdown paper note with detailed, evidence-aligned research information.
2. Return a normal Codex chat answer that helps a reader who has not read the paper understand the paper quickly.

Default language is Simplified Chinese unless the user explicitly asks for another language. This applies to both the saved Markdown file and the chat answer.

Default deliverable is both:

- a saved Markdown file (`.md`) in the current thread's `outputs/` directory when a projectless outputs directory is available, otherwise in a clearly named local output path inside the workspace;
- a concise chat answer in Simplified Chinese that links to the saved Markdown file and summarizes the most important understanding points.

Create DOCX, PDF, canvas, slide deck, or other artifact formats only when the user explicitly asks for them.

## Core Rule

Every factual claim about the paper's data, method, equipment, model, variables, results, limitations, or contribution should be traceable to the paper.

Use evidence locations whenever possible:

- page
- section
- figure
- table
- appendix
- supplementary material
- paragraph-level description when page numbers are unavailable

Separate these three layers:

- **论文内容**: what the authors explicitly state.
- **我的理解**: simplification, interpretation, or reader-friendly explanation.
- **批判性判断**: uncertainty, weakness, missing evidence, or overclaiming.

Do not fabricate page numbers, figures, metrics, sample sizes, citations, or quotes. If extraction is incomplete, say so and mark the affected items as uncertain.

## Workflow

1. Identify bibliographic metadata: title, authors, year, venue/status, DOI/arXiv/URL, field, paper type, and material used.
2. Extract the paper's core problem, object of study, inputs, outputs, methods, experiments, results, limitations, and contributions.
3. Build a reader-friendly explanation before dense details: what the paper tries to do, what it studies, what it can and cannot do, and why it matters.
4. Build a rigorous methods record: data source, equipment or corpus, sample size, preprocessing, variables, definitions, model/statistical pipeline, controls, ablations, metrics, and validation.
5. Preserve numbers exactly where possible: sample size, dataset size, device count, camera count, resolution, frame rate, duration, model size, thresholds, p-values, confidence intervals, and metric values.
6. Explain the method first as a simple pipeline, then as detailed modules or steps.
7. For important claims, include evidence locations in the same row or bullet.
8. Write the full note to a Markdown file.
9. Return a concise chat answer that links the file, gives the paper's core idea, method, strongest result, main limitation, and how the user can reuse the paper.

## Output Modes

Choose the output mode from the user's wording.

- **导读模式**: Use when the user says "读懂", "解释", "看不懂", "这篇讲什么", or asks broad conceptual questions. Prioritize accessible explanation, examples, input/output blocks, and common misunderstandings.
- **研究笔记模式**: Use when the user says "总结", "Markdown", "论文笔记", "详细方法", "结果表", "引用点", or asks for detailed comparison-ready notes. Prioritize tables, evidence locations, exact numbers, and writing value.
- **混合模式**: Use by default when the user asks for a complete or detailed answer. Combine guide mode first, then research-note detail.

## Saved Markdown Requirements

The saved Markdown file should be the complete output. Use a readable filename derived from the paper title when possible, for example:

```text
outputs/<paper-title-slug>-paper-summary.md
```

If the title is unknown, use:

```text
outputs/paper-summary-YYYYMMDD-HHMM.md
```

The Markdown file must contain the full standard structure unless the user asks for a shorter note. The file should be useful even if read outside the chat.

## Chat Answer Requirements

After saving the Markdown file, reply in chat with a compact Chinese answer:

1. State that the Markdown note has been generated and link to it.
2. Give a 3-6 bullet summary covering:
   - 论文一句话概括
   - 研究对象和输入/输出
   - 方法主线
   - 最关键结果或结论
   - 最大限制或不确定点
   - 这篇论文最适合怎样复用
3. Mention any extraction caveats, such as missing pages, unreadable figures, incomplete supplement, or uncertain metadata.

Do not paste the whole Markdown file back into chat unless the user explicitly asks for full inline output.

## Standard Markdown Structure

Use this structure unless the user asks for a different format. For short requests, compress sections but keep the same logic. In Chinese output, render all headings and table labels in natural Simplified Chinese.

### 1. 论文基本信息

Include: title, authors, year, venue/status, DOI/arXiv/URL, field, paper type, and material used.

### 2. 这篇论文到底想解决什么问题

Explain the core problem, goal, significance, prior-work gap, what the paper is not trying to do, and a one-sentence summary.

### 3. 研究对象到底是什么

Clarify the object being studied, processed, or modeled, and make common misunderstandings explicit.

### 4. 它能做什么，不能做什么

For each capability, include:

```text
能做: ...
不能做: ...
具体例子: ...
适用场景: ...
不要误解为: ...
```

For non-system papers, translate "can do" into what the study can support, estimate, compare, explain, or falsify.

### 5. 输入与输出

Make the interface explicit. If there are multiple tasks, use a table:

| 任务 | 输入 | 输出 | 中间表示 | 具体例子 | 证据位置 |
|---|---|---|---|---|---|
| ... | ... | ... | ... | ... | ... |

State what the method does not output, especially when readers may confuse labels, probabilities, embeddings, skeletons, meshes, images, videos, causal proof, or clinical recommendations.

### 6. 研究对象与数据来源

Adapt fields to the paper type: subjects/materials/corpus/dataset/cases/simulations, sample size, inclusion/exclusion criteria, data source, setting, time span, sites, groups, conditions, annotations, and ethics.

### 7. 实验设备、数据采集与环境

For experimental or technical papers, include devices, sensors, cameras, instruments, software, hardware, count, model, placement, sampling rate, resolution, duration, environment, calibration, synchronization, protocol, and collection conditions.

For non-experimental papers, adapt to database/platform/source, search strategy, survey/interview instruments, computational environment, or corpus construction.

If the paper does not provide a number, write "论文未说明", not a guess.

### 8. 数据规模、预处理与质量控制

Include raw data scale, final analysis data scale, annotation or labeling, preprocessing, filtering, normalization, exclusions, train/validation/test split, quality control, missing data handling, and reproducibility materials.

### 9. 方法流程：先讲人话，再讲细节

First give a simple flow:

```text
原始输入
  -> 步骤 A
  -> 中间表示
  -> 步骤 B
  -> 最终输出/结论
```

Then explain architecture/design, modules, variables, procedures, training/inference/statistical analysis, losses/equations/thresholds/tests when central, why the method fits, and assumptions.

### 10. 关键变量、类别、定义与评价指标

Use a table when definitions matter:

| 项目 | 论文定义 | 我的解释 | 数值/阈值 | 证据位置 |
|---|---|---|---|---|
| ... | ... | ... | ... | ... |

### 11. 实验设计、对照、消融与统计检验

Include baselines, controls, ablations, sensitivity analyses, validation/test split, statistical tests, comparison methods, and what each proves. If none exists, say so and explain how that affects confidence.

### 12. 主要结果

Summarize by experiment, figure, table, or research question:

| 结果项目 | 论文报告 | 关键数值/证据 | 支持的结论 | 不能说明什么 | 证据位置 |
|---|---|---|---|---|---|
| ... | ... | ... | ... | ... | ... |

Explain what each metric means in plain language.

### 13. 作者如何解释结果

Include authors' interpretation, proposed mechanism, agreement/conflict with prior work, which explanations are strongly supported, and which are speculative.

### 14. 贡献与创新点

Assess theoretical, methodological, data/resource, empirical, practical, or application value. Mark weak or overstated contributions clearly.

### 15. 局限性与可信度评估

Include author-stated limitations, additional critical limitations, data/sample limits, method limits, generalization/external validity, causal inference limits, measurement limits, deployment/computation constraints, possible bias, and missing comparisons.

Give a confidence level: 高可信, 中等可信, or 谨慎可信. Explain the rating briefly.

### 16. 对用户研究或写作的价值

Explain how the paper can be used for literature review, research background, method borrowing, experiment design, comparison tables, thesis/manuscript writing, and future research questions.

### 17. 可引用点

Provide 5-10 reusable points when the paper is long enough.

| 可引用角度 | 中文表述 | 原文证据位置 | 适合写入哪一部分 |
|---|---|---|---|
| ... | ... | page/figure/table/section | introduction/methods/results/discussion/literature review |

Do not invent exact quotes. Use paraphrase unless the user specifically asks for exact wording.

### 18. 术语表

| 术语 | 简明解释 | 容易误解的地方 |
|---|---|---|
| ... | ... | ... |

### 19. 最简单的理解方式

End the narrative with:

```text
这项研究的对象是: ...

它使用的方法是: ...

它支持的结论是: ...

它不支持的结论是: ...
```

Then provide a one-sentence final summary.

### 20. 最终综合表

| 模块 | 论文内容 | 我的解释 | 证据位置 | 复用价值 |
|---|---|---|---|---|
| 研究问题 | ... | ... | ... | ... |
| 数据/对象 | ... | ... | ... | ... |
| 方法 | ... | ... | ... | ... |
| 实验/分析 | ... | ... | ... | ... |
| 结果 | ... | ... | ... | ... |
| 局限 | ... | ... | ... | ... |

## Adaptation Rules

- For dataset papers, emphasize dataset construction, annotations, splits, benchmarks, licenses, ethics, and reuse conditions.
- For method papers, emphasize inputs/outputs, architecture, training, baselines, ablations, metrics, runtime, and failure cases.
- For experimental biology or behavioral papers, emphasize subjects, apparatus, protocol, variables, behavioral definitions, statistics, and interpretation.
- For clinical papers, emphasize population, intervention/exposure, comparator, outcomes, study design, bias, and clinical relevance.
- For review papers, emphasize search/scope, inclusion logic, themes, disagreements, evidence quality, and what the review does not cover.
- For theory papers, emphasize assumptions, definitions, propositions, derivations, explanatory scope, and falsifiability.

## Quality Checklist

Before finalizing, verify:

- The Markdown file exists and contains the full note.
- The chat answer links to the Markdown file and does not duplicate the whole note.
- The reader can state the paper's core problem.
- The reader can say what object the paper studies or processes.
- Inputs, outputs, data, and method are explicit.
- Important methods are explained first in plain language and then in detail.
- Key numbers are preserved or marked as not reported.
- Major figures/tables/results are covered.
- Evidence and inference are separated.
- Controls, baselines, ablations, or missing validation are addressed.
- Limitations are concrete.
- Citable points have source locations.
- The final summary does not overclaim.
