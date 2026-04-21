# loss-optimize

<p align="left">
  <img src="https://img.shields.io/badge/OpenCode-Local%20Skill-5B5BD6" alt="OpenCode Local Skill" />
  <img src="https://img.shields.io/badge/Focus-Loss%20Redesign-0A7EA4" alt="Focus Loss Redesign" />
  <img src="https://img.shields.io/badge/Mode-Strict%20Review-BD3E3E" alt="Mode Strict Review" />
  <img src="https://img.shields.io/badge/Output-Structured%20Report-2E8B57" alt="Output Structured Report" />
  <img src="https://img.shields.io/badge/Scope-Subfield--Aware-8A2BE2" alt="Scope Subfield Aware" />
</p>

> **A subfield-aware loss audit and redesign skill for research/code projects.**  
> **一个面向研究代码项目的、具备细粒度子领域意识的 loss 审计与重构技能。**

`loss-optimize` is designed for projects whose training objectives have become too complex, too heuristic, or too hard to defend in a top-tier paper.  
`loss-optimize` 适用于那些训练目标已经变得过于复杂、过于启发式、或者很难在顶会论文中自洽 defend 的项目。

It does **not** try to reduce the number of loss terms mechanically. It tries to reconstruct the objective into something more **principled, interpretable, minimal, and reviewer-defensible**, while preserving quality and training stability whenever possible.  
它**不是**机械地减少 loss 项数，而是尽量在不牺牲质量和训练稳定性的前提下，把目标函数重构成一个更**有原理性、可解释、紧凑、且更容易被 reviewer 接受**的设计。

## Highlights | 核心亮点

- **Trace the active training path, not just the formula.**  
  **先追踪真实训练路径，而不是只读公式。**
- **Detect the finest defensible subfield before judging the loss.**  
  **先识别足够细的子领域，再判断 loss 是否合理。**
- **Separate code-facing detail, algorithmic necessity, and paper-facing presentation.**  
  **明确区分代码实现细节、算法层必要性和论文叙事层表达。**
- **Run a strict red-line review before stopping.**  
  **在停止前强制做一轮严格红线审查。**
- **Prefer principled compactness over cosmetic simplification.**  
  **追求有原理的紧凑设计，而不是表面上的“变少了”。**

## Table of Contents | 目录导航

- [What it does | 这个技能做什么](#what-it-does--这个技能做什么)
- [What it does not do | 这个技能不做什么](#what-it-does-not-do--这个技能不做什么)
- [When to use | 适用场景](#when-to-use--适用场景)
- [Default behavior | 默认行为](#default-behavior--默认行为)
- [Core review lenses | 三个核心视角](#core-review-lenses--三个核心视角)
- [Repository layout | 目录结构](#repository-layout--目录结构)
- [Invocation | 调用方式](#invocation--调用方式)
- [Workflow | 工作流](#workflow--工作流)
- [Loss labels | Loss 项标签](#loss-labels--loss-项标签)
- [Expected outputs | 预期输出](#expected-outputs--预期输出)
- [Suggested artifacts | 建议产出文件](#suggested-artifacts--建议产出文件)
- [Recommended inputs | 推荐提供的信息](#recommended-inputs--推荐提供的信息)
- [Example prompts | 示例调用](#example-prompts--示例调用)
- [Design principle | 设计原则总结](#design-principle--设计原则总结)

---

## What it does | 这个技能做什么

This skill treats over-engineered loss design as a scientific and paper-quality problem, not just a coding cleanup task. It inspects the real training path, traces active loss branches, identifies redundant or patch-like terms, and proposes a cleaner high-level objective that still respects implementation constraints.  
这个技能把过度工程化的 loss 设计视为一个**科学性问题**和**论文质量问题**，而不只是代码清理问题。它会检查真实训练路径，追踪实际生效的 loss 分支，识别冗余或 patch-like 的项，并提出一个更干净的高层目标函数，同时尊重实现层面的约束。

Typical outcomes include:  
典型产出包括：

- active loss path tracing instead of isolated formula reading  
  不只看公式，而是追踪真实 active 的 loss 路径
- fine-grained subfield detection instead of broad labels  
  不是停留在大类，而是自动识别细粒度子领域
- explicit keep / merge / remove / risky / dead judgments  
  对每一项给出 keep / merge / remove / risky / dead 判断
- a paper-facing high-level objective with fewer, stronger terms  
  输出一个更适合论文表述的高层目标函数，项数更少但更强
- code-facing recommendations that separate necessity from baggage  
  给出 code-facing 建议，把“真正必要”与“历史包袱”分开

---

## What it does **not** do | 这个技能**不做**什么

This skill should **not**:  
这个技能**不应该**：

- merely rename many losses into fewer names without real analysis  
  只是把很多 loss 改名成更少的名字，却不做真实分析
- delete terms blindly without considering performance or stability  
  不顾性能和稳定性，盲目删项
- assume that fewer losses are always better  
  默认认为 loss 越少越好
- optimize only for paper aesthetics while breaking the method  
  只顾论文好看，却把方法本身搞坏
- stop after the first simplification if the result still looks patchy  
  在结果仍然很 patchy 时，过早停止第一轮简化

---

## When to use | 适用场景

Use `loss-optimize` when:  
在以下场景中适合使用 `loss-optimize`：

- a project has too many summed loss terms, gates, or auxiliary penalties  
  项目中存在过多的 loss 项、门控项或辅助 penalty
- several terms seem to constrain the same thing in slightly different ways  
  多个项似乎在用不同写法约束同一件事
- some losses look like patches added to fix other losses  
  某些 loss 看起来像是为了修补其他 loss 的副作用
- the method works in code but the loss story looks weak in a paper  
  代码上能跑通，但论文里的 loss 叙事显得很弱
- you want a reviewer-defensible objective without casually sacrificing stability  
  你想得到一个 reviewer 更容易接受的目标函数，同时不轻易牺牲稳定性

---

## Default behavior | 默认行为

By default, the skill is **strict**. It reviews the current loss as if looking for reasons a strong reviewer would reject the objective unless it is already clearly principled, compact, and defensible.  
默认情况下，这个技能采取**严格模式**。它会像一个强 reviewer 一样审视当前 loss，优先寻找目标函数中那些足以导致拒稿的薄弱点，除非它已经足够 principled、compact、且 defensible。

Also by default:  
同时，默认行为还包括：

- **audit first**  
  **先做审计**
- **produce redesign recommendations**  
  **先给出重构建议**
- **do not edit training code unless explicitly requested**  
  **除非用户明确要求，否则不直接修改训练代码**

If the user does not specify whether they want audit-only or implementation work, the safe default is:  
如果用户没有明确说明是只审计还是要落地改代码，安全默认值是：

> **audit-only + code-facing recommendations**  
> **只做审计 + 输出面向代码的修改建议**

---

## Core review lenses | 三个核心视角

The skill always separates the loss into three layers:  
这个技能始终要求把 loss 分成三层来看：

1. **Code-facing implementation detail**  
   What the training code currently needs to remain operational and stable.  
   训练代码为了保持可运行和稳定，当前真正依赖的细节。

2. **Algorithm-level necessity**  
   What the method fundamentally needs in order to optimize the intended mechanism.  
   这个方法在算法层面为了优化核心机制而真正需要的东西。

3. **Paper-facing presentation**  
   What should appear as the clean, high-level objective in the main paper.  
   在主论文中应该以什么样的干净、高层形式来表述目标函数。

These three layers are often different. Something may be implementation-necessary, algorithmically ugly, and too low-level to expose directly in the main paper.  
这三层往往并不一致。某些东西可能在实现上暂时必要，但在算法上并不优雅，也不应该原样暴露在主论文里。

---

## Repository layout | 目录结构

```text
loss-optimize/
├── README.md
└── SKILL.md
```

- `README.md`: GitHub-facing overview and usage guide  
  `README.md`：面向 GitHub 展示的说明与使用指南
- `SKILL.md`: the actual local skill contract used by OpenCode / Codex  
  `SKILL.md`：供 OpenCode / Codex 实际调用的本地技能定义

---

## Invocation | 调用方式

Typical invocations:  
典型调用方式：

```text
/loss-optimize
/loss-optimize 请审查当前项目的最终训练 loss，判断哪些项是冗余或 patch-like
/loss-optimize 针对 video super-resolution with temporal propagation，重构当前 loss 设计，保持训练稳定优先
/loss-optimize audit-only：检查 train.py、losses.py、configs/final.yaml，给出 paper-facing loss 重构方案
```

You can also steer the skill explicitly by naming the scope, target files, subfield, or whether you want audit-only vs. implementation recommendations.  
你也可以通过明确指出范围、目标文件、子领域、以及是只审计还是需要落地建议，来更精确地控制这个技能。

---

## Workflow | 工作流

`loss-optimize` should not jump straight to “simplify the loss.” It should first understand the actual project.  
`loss-optimize` 不应该一上来就直接“简化 loss”，而是要先理解项目本身的真实训练路径。

| Phase | What it does | 中文说明 |
|---|---|---|
| 0 | Establish the active training context | 确认真实训练入口、最终 config、active loss 分支，以及是否存在 stage-wise / warm-up / 历史遗留路径 |
| 1 | Detect the fine-grained subfield | 自动识别尽可能细粒度的任务与子领域，而不是停留在大类 |
| 2 | Audit every loss term and sub-term | 审计每一个 loss 项和子项，判断定义位置、权重位置、激活路径与实际作用 |
| 3 | Analyze redundancy and patch behavior | 判断哪些项在重复约束同一件事，哪些项像补丁，哪些项只是为了补别的项的副作用 |
| 4 | Redesign the objective | 基于子领域习惯和顶会 reviewer 预期，重构为更 principled 的高层目标函数 |
| 5 | Stress-test implementation interactions | 检查 warm-up、schedule、normalization、stop-gradient、teacher-student、gates 等交互影响 |
| 6 | Run a second-round red-line review | 分别以 strict NeurIPS reviewer 和该子领域强作者视角再审一轮 |
| 7 | Decide whether another round is justified | 判断是否还有必要继续迭代，直到进一步简化不再合理 |

---

## Loss labels | Loss 项标签

Each term should be classified with one of the following labels:  
每一个 loss 项都应当被归入以下标签之一：

- `essential`
- `useful-but-mergeable`
- `redundant`
- `risky`
- `dead-unused`
- `patch-like`

This is important because the skill is not only deciding what is mathematically valid. It is also deciding what is implementation-necessary, reviewer-risky, and paper-worthy.  
这个分类很重要，因为技能判断的不只是“数学上是否可行”，还包括“实现上是否必要”“对 reviewer 是否危险”“是否值得在论文里这样呈现”。

---

## Expected outputs | 预期输出

For each full run, the skill should produce a structured report with at least these sections:  
每次完整运行，技能至少应输出一份结构化报告，包含以下部分：

1. **Detected subfield**  
   检测到的细粒度子领域
2. **Current loss audit**  
   当前 loss 审计结果
3. **Redundancy and patch analysis**  
   冗余与 patch 分析
4. **Optimized loss proposal**  
   优化后的 loss 方案
5. **Code-facing recommendations**  
   面向代码的修改建议
6. **Second-round red-line review**  
   第二轮红线式审查
7. **Iteration verdict**  
   是否继续迭代的判断
8. **Final deliverables**  
   最终可交付的 loss 公式与论文叙事结论

---

## Suggested artifacts | 建议产出文件

When the skill writes artifacts into a project, the recommended structure is:  
如果技能把结果写入项目中，推荐使用如下目录结构：

```text
loss-review/
├── LOSS_OPTIMIZE_STATE.json
├── round-1-audit-and-redesign.md
├── round-2-audit-and-redesign.md
├── round-3-audit-and-redesign.md
└── LOSS_OPTIMIZE_REPORT.md
```

This keeps the redesign process auditable, reviewable, and easy to reuse in paper writing, rebuttal, or follow-up ablations.  
这样可以让整个 loss 重构过程保持可审查、可复查，也方便后续写论文、做 rebuttal 或补 ablation。

---

## Recommended inputs | 推荐提供的信息

The more grounded context you provide, the better the skill can judge what is truly necessary.  
你提供的上下文越扎实，技能就越能判断哪些复杂性是真必要，哪些只是历史包袱。

Recommended inputs include:  
推荐提供的信息包括：

- training entrypoint files  
  训练入口文件
- loss definition files  
  loss 定义文件
- final or default configs  
  最终或默认 config
- README, docs, or paper draft  
  README、文档、论文草稿
- the task’s main metrics  
  当前任务最关心的指标
- known instability symptoms or failure modes  
  已知的不稳定现象或失败模式
- whether code changes are allowed, or audit-only is preferred  
  是否允许改代码，还是只想做审计

---

## Example prompts | 示例调用

### 1. Audit the final training loss | 审查最终训练 loss

```text
/loss-optimize 请检查当前项目的最终训练路径，审计所有 active losses，删除 paper-risky 的冗余项，并给出更 principled 的高层公式。
```

### 2. Audit-only mode | 只做审计，不改代码

```text
/loss-optimize audit-only：读取 train.py、losses.py、criterion.py、configs/final.yaml，判断当前 loss 设计是否像 bag of tricks，并输出 reviewer-facing 重构建议。
```

### 3. Subfield-aware review | 强调子领域语境

```text
/loss-optimize 项目属于 video super-resolution with temporal propagation。请基于这个细粒度子领域，判断当前 temporal consistency、reconstruction、stability regularizers 哪些是标准、哪些过重、哪些需要合并。
```

### 4. Paper-facing abstraction | 强调论文叙事层

```text
/loss-optimize 请把当前复杂 loss 分成 code-facing、algorithm-level、paper-facing 三层，给出 main paper 中应该如何写公式，哪些细节应留到 appendix。
```

---

## Design principle | 设计原则总结

If the final result only looks like “many small losses were renamed into a few bigger names,” then the skill did **not** do its job.  
如果最后的结果只是“把很多小 loss 改名成几个更大的名字”，那这个技能就**没有真正完成任务**。

The goal is not fewer terms for their own sake. The goal is a loss that feels like it was designed by a strong, publication-minded researcher in the project’s actual subfield: necessary, interpretable, stable, and defensible.  
目标并不是为了少项而少项，而是得到一个更像强研究者在该细粒度子领域中设计出来的目标函数：结构必要、解释清楚、训练稳定、审稿可 defend。
