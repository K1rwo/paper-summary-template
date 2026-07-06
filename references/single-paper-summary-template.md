# Reference: Single-Paper Understanding And Method Template

This reference contains the canonical section list and table patterns for the `paper-summary-template` skill.

## Canonical Flow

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

## Evidence-Aligned Table

```markdown
| 项目 | 论文内容 | 我的解释 | 证据位置 | 复用价值 |
|---|---|---|---|---|
| ... | ... | ... | page/figure/table/section | ... |
```

## Input/Output Table

```markdown
| 任务 | 输入 | 输出 | 中间表示 | 具体例子 | 证据位置 |
|---|---|---|---|---|---|
| ... | ... | ... | ... | ... | ... |
```

## Definition And Metric Table

```markdown
| 项目 | 论文定义 | 我的解释 | 数值/阈值 | 证据位置 |
|---|---|---|---|---|
| ... | ... | ... | ... | ... |
```

## Result Table

```markdown
| 结果项目 | 论文报告 | 关键数值/证据 | 支持的结论 | 不能说明什么 | 证据位置 |
|---|---|---|---|---|---|
| ... | ... | ... | ... | ... | ... |
```

## Citable Points Table

```markdown
| 可引用角度 | 中文表述 | 原文证据位置 | 适合写入哪一部分 |
|---|---|---|---|
| ... | ... | page/figure/table/section | introduction/methods/results/discussion |
```

## Simplest Understanding Block

```text
这项研究的对象是: ...

它使用的方法是: ...

它支持的结论是: ...

它不支持的结论是: ...
```

## Chat Response Template

```markdown
已生成 Markdown 笔记：[文件名](绝对路径)

- 一句话概括：...
- 研究对象与输入/输出：...
- 方法主线：...
- 关键结果：...
- 主要限制：...
- 复用价值：...
```
