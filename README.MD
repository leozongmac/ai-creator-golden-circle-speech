# AI 造物主｜黄金圈演讲法则

一个用于构建客户演讲核心逻辑的 Codex Skill。它基于 Simon Sinek 的 Golden Circle（Why → How → What）框架，帮助使用者把零散的产品卖点、客户痛点、品牌信念和行动号召，整理成真正能打动目标客户的演讲架构。

![项目总览](assets/ai-creator-golden-circle-speech-illustrations/01-project-overview.png)

## 这个项目解决什么问题

大多数商业演讲失败，不是因为信息不够，而是因为顺序错了。

常见演讲会先讲：

- 我们做什么
- 我们有哪些功能
- 我们比别人强在哪里
- 你为什么应该买

这是一种从外到内的表达。听众能理解，但不一定会被打动。

这个 Skill 的目标是反过来：先找到演讲者和目标客户共同相信的 Why，再解释独特的 How，最后让产品、服务或行动号召作为 What 自然出现。

![黄金圈结构](assets/ai-creator-golden-circle-speech-illustrations/02-golden-circle-structure.png)

## 核心优势

### 1. 不只是写稿，而是搭建演讲底层逻辑

它不会直接把产品介绍润色成更漂亮的广告词，而是先诊断用户材料中 Why、How、What 的比例，识别演讲是否过度堆叠功能、数据和卖点。

### 2. 从客户信念出发，而不是从公司自我介绍出发

Skill 会要求明确目标客户、客户当前状态、客户想要相信什么，以及演讲结束后希望客户采取什么行动。这样产出的演讲更像一次信念招募，而不是一次产品说明。

### 3. 内置经典案例参考

项目整理了 Simon Sinek TED 演讲中的三个关键案例：

- Apple：如何把产品选择变成身份选择
- Wright brothers：如何用信念招募长期投入
- Martin Luther King Jr.：如何把演讲变成群体共识

这些案例被整理成中文参考文件，不是简单搬运逐字稿，而是拆解它们如何应用黄金圈逻辑。

![案例库](assets/ai-creator-golden-circle-speech-illustrations/03-case-library.png)

### 4. 输出结构可直接用于路演、发布会和销售演讲

Skill 的输出不是抽象建议，而是一套可落地的演讲架构：

- Audience：目标受众与决策场景
- Core Why：一句能被重复的核心信念
- Golden Circle Map：Why / How / What
- Speech Arc：开场张力、信念声明、方法、证明、行动号召
- Customer Transformation：客户从理解到相信再到行动的转化
- Risk Check：识别空泛 Why、过度功能化、证据不足等问题

![客户转化](assets/ai-creator-golden-circle-speech-illustrations/04-customer-transformation.png)

## 适用场景

- 创始人路演
- 产品发布会
- 客户拜访演讲
- 销售提案
- 品牌故事
- 主题演讲
- 团队动员
- 从产品文档改写为对外演讲

## 项目结构

```text
ai-creator-golden-circle-speech/
├── SKILL.md
├── README.MD
├── agents/
│   └── openai.yaml
├── references/
│   └── golden-circle-cases.md
└── assets/
    └── ai-creator-golden-circle-speech-illustrations/
        ├── 01-project-overview.png
        ├── 02-golden-circle-structure.png
        ├── 03-case-library.png
        └── 04-customer-transformation.png
```

## 如何使用

在 Codex 中调用：

```text
Use $ai-creator-golden-circle-speech to build a customer-facing speech around Why, How, and What.
```

也可以直接提出具体任务：

```text
用 AI 造物主｜黄金圈演讲法则，帮我把这份产品介绍改成一个 15 分钟客户演讲。
```

```text
帮我诊断这篇路演稿为什么不打动客户，并用黄金圈重构。
```

## 参考来源

核心参考来自 Simon Sinek 的 TED 演讲：

- [How great leaders inspire action | TED](https://www.ted.com/talks/simon_sinek_how_great_leaders_inspire_action)
- [用户参考视频：YouTube](https://www.youtube.com/watch?v=qp0HIF3SfI4)

项目中的案例文件位于：

```text
references/golden-circle-cases.md
```

## 设计原则

这个 Skill 遵循一个简单判断：

> 好的客户演讲，不是让客户记住更多卖点，而是让客户觉得“这也是我相信的事”。

当客户相信同一个 Why，产品才不只是功能集合，而会变成他们表达身份、解决焦虑和采取行动的证据。
