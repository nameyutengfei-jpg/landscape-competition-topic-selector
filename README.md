# Landscape Competition Topic Selector

一个面向学生风景园林、城乡规划、城市设计与人居环境类竞赛的 Codex Skill，用于辅助竞赛选题、选址判断、问题建构、分析重点设计、数据来源规划与评委视角评估。

这个 skill 特别适合在竞赛只有宽泛主题、缺少详细任务书时使用，帮助学生从普通议题中提炼更有冲突性、场地性、研究深度和图纸表达潜力的选题方向。

## 适用场景

- 风景园林、城乡规划、城市设计、生态修复、乡村振兴、公共空间、人居环境类学生竞赛
- 国内竞赛：NCDA、米兰设计周、艾景奖、中国人居环境设计学年奖等
- 国际竞赛：ASLA Student Awards、IFLA Student Competition、WLA Student Awards 等
- ASLA Analysis and Planning 等重视研究、分析、数据和规划逻辑的赛道

## 核心能力

- 根据目标竞赛和研究主题生成选题选址方向
- 区分国内竞赛与国际竞赛的选题逻辑
- 将问题、矛盾、不利因素和消极空间转化为设计契机
- 为 ASLA 方向参考历年获奖作品与 jury comments，总结评委关注点
- 为国际竞赛提出具有科学性、合理性和学术性的分析重点与数据来源
- 为国内竞赛补充适用于场地的理论视角
- 输出候选方向、核心矛盾、关注视角、创新点潜力、评委关注、分析重点与数据、信息来源等

## 使用方式

将本仓库放入 Codex skills 目录，例如：

```powershell
cd "C:\Users\<你的用户名>\.codex\skills"
git clone https://github.com/nameyutengfei-jpg/landscape-competition-topic-selector.git
```

然后在 Codex 中调用：

```text
使用 $landscape-competition-topic-selector，我准备参加明年 ASLA 学生奖的分析与规划赛道，帮我构思几个合适的选题。
```

或：

```text
使用 $landscape-competition-topic-selector，我准备参加中国人居环境设计学年奖，主题是“空间的情感”，帮我构思选题选址。
```

## 输出结构

典型输出会包含：

1. 选址与其存在的问题/现象
2. 核心矛盾与其深层机制
3. 关注视角与可能的解决方向
4. 创新点潜力
5. 评委关注
6. 分析重点与数据
7. 理论视角（国内竞赛必填，国际竞赛可选）
8. 信息来源
9. 研究问题
10. 策略框架
11. 图纸目录
12. 需要补充的资料
13. 下一步行动

## 目录结构

```text
landscape-competition-topic-selector/
  SKILL.md
  agents/
    openai.yaml
  references/
    analysis-data-framework.md
    asla-jury-learning.md
    asla-student-awards.md
    competition-contexts.md
    domestic-theory-lenses.md
    evaluation-rubric.md
    opportunity-conversion.md
    output-templates.md
    topic-generation-framework.md
```

## 设计思路

这个 skill 的目标不是替学生直接生成一个漂亮标题，而是帮助学生建立更扎实的竞赛选题判断：

- 这个场地为什么值得做？
- 问题背后的机制是什么？
- 不利条件能否转化为设计机会？
- 需要哪些分析支撑？
- 数据从哪里来？
- 评委为什么会关注这个方向？
- 这个选题如何避免变成普通课程作业？

## 说明

竞赛规则、时间、赛道和评审要求可能每年变化。使用本 skill 处理具体年份的 ASLA、IFLA、WLA 或国内竞赛时，应优先核对官方发布的最新征集文件、类别说明和提交要求。
