# 学术表达与汇报设计 Skill

**当前版本 v1.5.1　｜　更新于 2026.12.22**

一场有说服力的学术汇报，能让听众从几项成果的联系中看清整项研究推进了什么，从你选择研究策略的理由中看出你对科学问题的判断。

这套 Skill 可以帮助你构思汇报主线、组织研究成果、打磨科学论证、筛选关键图表、优化已有 PPT、撰写讲稿及准备答辩。

无论是组会、文献汇报、课程展示、毕业答辩、项目申请，还是学术会议，都可以从现有材料开始。即使只有一个研究主题，也可以先生成汇报框架和逐页初稿。

**[⬇ 下载最新版 v1.5.1（ZIP）](https://github.com/riverbuilds-687/academic-writing-and-presentations/releases/download/refine-research-presentation-structure-v1.5.1/refine-research-presentation-structure-v1.5.1.zip)**

[快速上手](#安装与使用)　｜　[版本更新记录](#历次版本更新记录)　｜　[评估方法](#评估方法与版本决策)　｜　[专业能力介绍](#专业能力介绍)

---

## 安装与使用

### 第一步　发送安装包

打开你常用的 AI，将下载好的压缩包直接发给它，无需解压。

### 第二步　安装工具

发送以下内容即可。

> 请帮我安装这个工具，安装完成后告诉我怎么使用。如果需要我配合，直接提示我即可。

### 第三步　开始使用

安装成功后，直接告诉 AI 你的汇报主题或需求。已有的论文、PPT、讲稿等材料也可以直接发送。

> 我要做一个10分钟的课程汇报，主题是废塑料回收。我不想把各种回收方法简单罗列一遍，帮我设计一下汇报主线和每页讲什么。

<p align="center">
  <a href="../../assets/refine-research-presentation-structure/06-getting-started.png"><img src="../../assets/refine-research-presentation-structure/06-getting-started.png" width="600" alt="安装与使用示意图，发送 ZIP、安装工具、开始使用"></a>
</p>

*以上为操作示意，具体安装方式取决于所使用的 AI 客户端。*

<details>
<summary><strong>安装成功后，可以用它做什么？</strong>　查看完整欢迎语和七种用法</summary>

<p align="center">
  <a href="../../assets/refine-research-presentation-structure/07-welcome.png"><img src="../../assets/refine-research-presentation-structure/07-welcome.png" width="600" alt="安装成功后的完整欢迎语，含从零开始、科研逻辑、已有 PPT、现场表达、场合适配、答辩和时间控制七种用法"></a>
</p>

</details>

直接发送你的主题或材料，像平常聊天一样告诉 AI 你的需求即可，无需学习提示词。

---

## 历次版本更新记录

### 2026.11.23 — 2026.11.30

<p align="center">
  <a href="../../assets/refine-research-presentation-structure/04-versions-1.0-to-1.4.0.png"><img src="../../assets/refine-research-presentation-structure/04-versions-1.0-to-1.4.0.png" width="600" alt="2026.11.23 至 11.30，v1.0.x 至 v1.4.0 版本记录"></a>
</p>

### 2026.11.30 — 2026.12.22

<p align="center">
  <a href="../../assets/refine-research-presentation-structure/05-versions-1.4.1-to-1.5.1.png"><img src="../../assets/refine-research-presentation-structure/05-versions-1.4.1-to-1.5.1.png" width="600" alt="2026.11.30 至 12.22，v1.4.1 至 v1.5.1 版本记录"></a>
</p>

[查看完整文字版更新记录](./references/release-notes.md)　｜　[查看历史发布版本](https://github.com/riverbuilds-687/academic-writing-and-presentations/releases)

---

## 评估方法与版本决策

### 01　多版本对照与消融实验

以原有版本为基线，并行构建多个候选版本，通过模块级消融实验评估各组指令的边际贡献，结合反例测试、跨任务泛化测试及回归测试，考察不同版本的综合表现。

其中一轮对照实验设置了 **5 组实验条件、17 项陌生任务，每项重复 3 次，共计 255 份答稿。**

| 实验条件 | 双评审通过数 |
|---|---:|
| 无专项 Skill 指引 | 36/51 |
| v1.4.2 | 41/51 |
| v1.5.0 | 45/51 |
| 候选版（仅核心指令） | 43/51 |
| 候选版（完整架构） | 42/51 |

进一步采用同题配对比较及逐题剔除分析，检验版本间表现差异的稳定性。

### 02　独立盲评与模拟听众复述

隐去版本信息，由两名 AI 评审依据预设标准独立评分，对失分项进行归因分析与针对性复测。上述 255 份答稿中，两名评审的评分一致率为 **93.3%**，仅双方均判定可直接使用时计为通过。

此外，引入模拟听众复述测试。隔离原始研究材料与评分标准，仅依据汇报页面及口述内容进行复述，反向评估科学信息传递的完整性与准确性。

### 03　整场汇报评估与版本决策

选取两组陌生研究材料，分别设计文献成果汇报与实验计划汇报任务，共形成 **24 份整场讲稿及 24 次局部修改**，从整体结构、科学联系、证据组织、现场口述及研究贡献与后续决策五个维度进行评估。

最终，v1.5.0 与第三个候选版均有 11/12 份整场讲稿通过评审。部分新增设计在专项测试中表现出优势，但未能稳定减少整场汇报的返工。

因此，**v1.5.1 保留原有核心架构，将新增经验整理为六类按需调用的独立案例。**

> 以上为内部版本评估，作答、评审及听众复述均由同一 AI 模型在独立对话环境中完成。

---

## 专业能力介绍

<details>
<summary><strong>01　研究主线与科学论证</strong></summary>

围绕共同的科学问题安排成果顺序。几项工作彼此递进，就讲清前一阶段的认识怎样成为下一步研究的基础。几项工作并列或交叉，就讲清它们各自回答了哪一部分，又怎样相互补充。

对于每项研究，进一步梳理为什么选择这项策略，以及为什么会产生这样的效果。

<p align="center">
  <a href="../../assets/refine-research-presentation-structure/01-research-narrative.png"><img src="../../assets/refine-research-presentation-structure/01-research-narrative.png" width="600" alt="研究主线与科学论证，梳理多项成果的关系及研究策略的选择依据"></a>
</p>

</details>

<details>
<summary><strong>02　成果提炼与汇报框架</strong></summary>

有了这项研究结果，原来做不到、做不好或说不清的事，现在有了什么改变？

突破性能限制、揭示新的规律、厘清原先不明确的作用关系，都可以是这项工作的科学贡献。

在此基础上，组织成果总览、单项研究与总结展望，明确每张图表在科学论证中承担的作用，并根据听众的专业背景和汇报目的调整内容取舍。

<p align="center">
  <a href="../../assets/refine-research-presentation-structure/02-findings-and-structure.png"><img src="../../assets/refine-research-presentation-structure/02-findings-and-structure.png" width="600" alt="成果提炼与汇报框架，从实验结果中提炼贡献并诊断论证问题"></a>
</p>

</details>

<details>
<summary><strong>03　独立审查与分层校验</strong></summary>

完成初稿后，独立审查汇报结构、科学论证及证据对结论的支持程度，追溯关键科学判断的来源。

将修改意见定位到具体页面、原句或图表，区分需要补充依据的科学问题与可以直接调整的表达问题。修改完成后，进一步复核相关页面、图表与讲稿之间的一致性。

<p align="center">
  <a href="../../assets/refine-research-presentation-structure/03-independent-review.png"><img src="../../assets/refine-research-presentation-structure/03-independent-review.png" width="600" alt="独立审查与分层校验，从证据追溯到跨页复核"></a>
</p>

</details>

---

## 其他安装方式

<details>
<summary><strong>在 Codex 中手动安装</strong></summary>

1. 下载并解压最新版安装包。
2. 将完整的 `refine-research-presentation-structure` 文件夹放入个人技能目录。
3. Windows 用户可使用 `%USERPROFILE%\.codex\skills\` 目录。
4. 新建对话，输入 `$refine-research-presentation-structure`，并附上研究主题或汇报材料。

</details>

---

**[⬇ 下载学术表达与汇报设计 Skill v1.5.1](https://github.com/riverbuilds-687/academic-writing-and-presentations/releases/download/refine-research-presentation-structure-v1.5.1/refine-research-presentation-structure-v1.5.1.zip)**

如有使用建议或问题，欢迎通过 [GitHub Issues](https://github.com/riverbuilds-687/academic-writing-and-presentations/issues) 反馈。

[查看 Skill 主文件](./SKILL.md)　｜　[使用说明](./使用说明.md)
