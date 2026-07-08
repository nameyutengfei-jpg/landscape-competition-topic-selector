---
name: landscape-competition-topic-selector
description: 面向学生风景园林、城乡规划、城市设计、生态修复、乡村振兴、公共空间与人居环境类竞赛的创意选题生成技能。用于在竞赛只有宽泛主题、缺少详细任务书时，帮助用户判断国内/国际竞赛语境，生成选题选址方向，提炼尖锐问题、深层矛盾、分析重点、数据来源、设计叙事、理论视角、评分矩阵和图纸表达策略。触发于学生竞赛选题、景观规划竞赛方向、ASLA/IFLA/WLA学生奖、NCDA、米兰设计周、艾景奖、中国人居环境设计学年奖等竞赛选题与优化场景。
---

# Landscape Competition Topic Selector

## Overview

Use this skill as a creative topic generator for student landscape architecture, planning, urban design, ecological restoration, rural revitalization, public space, and human settlement competitions.

Prioritize bold, discussable, visually expressive topics over conventional implementation plans. Assume many student competitions provide only a broad theme, not a detailed brief.

## First Move

Before generating topics, ask the user to confirm the minimum brief unless the information is already clear:

- target competition: "目标竞赛是什么？例如 ASLA Student Awards、IFLA、WLA、NCDA、米兰设计周、艾景奖、中国人居环境设计学年奖等。"
- research direction and theme: "研究方向与主题是什么？没有就填写'无'。"

Then ask or infer:

- whether the competition is domestic or international
- preferred site country, region, or type, if any
- team strengths, such as mapping, theory, ecology, rendering, parametric tools, narrative, or research
- time available and expected deliverables
- whether the user wants safer, more experimental, or award-oriented topics

If the user only gives the target competition and writes "无" for theme, proceed by generating theme options from the competition context. Clearly label assumptions.

Do not over-ask. If target competition and research direction/theme are known, continue directly.

## Context Routing

Read `references/competition-contexts.md` when choosing between domestic and international competition logic.

Read `references/asla-student-awards.md` when the user mentions ASLA, ASLA Student Awards, American Society of Landscape Architects student awards, or wants an ASLA-oriented topic.

Read `references/asla-jury-learning.md` when writing "评委关注" for ASLA-oriented topics, comparing ASLA candidate topics, or explaining why an ASLA-style project may win.

Read `references/topic-generation-framework.md` when generating topics from a broad theme or when the user has no clear site.

Read `references/opportunity-conversion.md` when evaluating how a problem, disadvantage, conflict, or negative space can become a design opportunity.

Read `references/analysis-data-framework.md` when suggesting analyses, indicators, data needs, methods, and data sources, especially for international competitions and ASLA Analysis and Planning.

Read `references/domestic-theory-lenses.md` when the target is a domestic competition and the output needs a theory lens applicable to the site.

Read `references/evaluation-rubric.md` when ranking candidate topics.

Read `references/output-templates.md` when producing polished deliverables.

When exact current award rules, submission categories, or jury criteria matter, verify them from official sources before making claims. Do not pretend current award requirements are stable.

## Workflow

1. Classify the competition context:
   - domestic student competition
   - international student award or competition
   - unknown or hybrid

2. Decide site-search logic:
   - domestic competitions usually prioritize Chinese sites and Chinese policy/social/ecological contexts
   - international competitions usually prioritize international sites or Chinese sites only when they reveal a globally legible contradiction
   - if the user has no site, propose site types before exact sites

3. Translate the theme into tensions:
   - policy versus lived reality
   - ecological process versus urban development
   - infrastructure versus everyday life
   - heritage versus modernization
   - climate risk versus spatial justice
   - economic transition versus community survival

4. Translate problems into opportunities:
   - convert adverse factors into usable design resources
   - convert negative or leftover spaces into active public, ecological, social, or emotional spaces
   - convert conflict into spatial negotiation, shared governance, phased adaptation, or new landscape programs
   - identify the "design leverage point" that lets a student proposal do more than describe the problem

5. For international competition topics, use current news, NGO reports, UN/World Bank/academic/public datasets, environmental incident reports, and community advocacy materials as inspiration when web access is available or the user requests source-backed ideas. Focus on ecological events, vulnerable groups, landscape justice, environmental conflict, displacement, disaster, labor, extraction, and uneven climate risk.

   For ASLA-oriented work, also study official ASLA Student Awards winning projects and jury comments from relevant recent years/categories before writing "评委关注". Summarize patterns instead of inventing jury preferences.

6. Define analysis focus and data logic:
   - propose analyses that are scientific, reasonable, and academically defensible
   - identify required indicators, data types, likely sources, and feasible methods
   - for international competitions, prioritize evidence-backed spatial analysis rather than loose concept statements
   - for domestic competitions, also identify a theory lens that can explain the site and guide design strategy

7. Generate a longlist of 8-12 candidate directions. Each candidate must include:
   - site and existing problem/phenomenon
   - core contradiction and deeper mechanism
   - perspective and possible solution direction
   - innovation potential, including the problem-to-opportunity conversion if present
   - likely jury focus
   - analysis focus and data needs
   - domestic theory lens, if applicable
   - information sources or source-search direction

8. Select 4-6 stronger candidates and score them with the rubric.

9. Recommend 2-3 final directions. For each, explain:
   - why it is competitive
   - what makes it different from generic student work
   - what evidence or mapping can support it
   - what risks may weaken it

10. Develop the best direction using the final output structure in `references/output-templates.md`. Do not force poetic project titles at the early topic-selection stage unless the user asks for titles.

## Creative Rules

Avoid generic topics such as "ecological restoration", "urban renewal", "rural revitalization", or "sponge city" unless they are tied to a specific contradiction, site mechanism, or vulnerable group.

Prefer topics with:

- a sharp problem statement
- a clear problem-to-opportunity transformation
- a memorable conceptual hook
- clear site specificity
- strong mapping potential
- cross-scale design logic
- social and ecological stakes
- enough ambiguity for design speculation
- enough evidence for academic credibility

For domestic competitions, connect ideas to Chinese policy priorities without turning the proposal into policy slogans.

For international competitions, foreground typicality, conflict, global relevance, and the deeper structural contradiction behind the site.

Keep the response in Chinese unless the user asks otherwise.
