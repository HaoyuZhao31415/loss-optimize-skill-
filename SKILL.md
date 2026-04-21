---
name: "loss-optimize"
description: "Audit, simplify, and defensibly redesign over-engineered loss functions in research/code projects. Use when a project has too many summed loss terms, overlapping heuristics, weakly justified auxiliaries, or paper-risky objectives, and you want a stricter, more principled, subfield-aware loss design without casually sacrificing quality or stability."
argument-hint: "<project/task, target training path, current loss files, constraints, and whether you want audit-only or audit+implementation recommendations>"
allowed-tools: Bash(*), Read, Grep, Glob, Write, Edit, Agent, Skill
---

# Loss Optimize: Subfield-Aware Loss Simplification and Red-Line Review

Audit and redesign: **$ARGUMENTS**

## Overview

Use this skill when the project's loss design looks heavier than the method story can honestly defend. The goal is not cosmetic renaming and not blind term deletion. The goal is to reconstruct the objective into something that is:

1. scientifically principled,
2. interpretable at the level a strong reviewer would expect,
3. minimal enough to avoid the “bag of tricks” impression,
4. stable enough to train in practice,
5. and clean enough to narrate in a top-tier paper.

Assume the starting point may be AI-assisted code with too many loss terms, overlapping regularizers, ad hoc penalties, dead branches, and compensatory patches. Treat that as a hypothesis to test, not a prejudice to confirm. The skill should be conservative about essential terms, but aggressive about removing or merging anything that is redundant, patch-like, weakly justified, or psychologically dangerous in peer review.

## Default Stance

Default behavior is **strict**. Review the loss as if looking for reasons to reject the paper unless the objective is clearly principled, compact, and defensible.

Use three explicit lenses throughout the run:

1. **Code-facing implementation detail** — what the training code actually needs to remain stable and operational.
2. **Algorithm-level necessity** — what the method fundamentally needs to optimize the intended mechanism.
3. **Paper-facing presentation** — what should appear as the clean, high-level objective in the main paper.

When these layers differ, say so explicitly. Some micro-structure may be implementation-necessary while still being too ugly or too low-level for the paper-facing formula.

## Constants

- **MAX_ROUNDS = 3** — Enough for serious refinement without drifting into endless polishing.
- **TARGET_HIGH_LEVEL_TERMS = 2-5** — Prefer a compact paper-facing objective unless the subfield clearly requires more.
- **OUTPUT_DIR = `loss-review/`** — Default destination for round logs and the final report.
- **STRICT_REVIEW_DEFAULT = true** — Assume reviewer skepticism by default.
- **SUBFIELD_CONFIDENCE_LEVELS = high | medium | low**
- **LOSS_LABELS = essential | useful-but-mergeable | redundant | risky | dead-unused | patch-like**

Stop iterating once further simplification is no longer justified by the evidence, even if tiny cosmetic simplifications remain possible.

## When to Use

- A training objective has too many additive terms, gates, penalties, or auxiliary heuristics.
- The method works, but the loss is hard to defend in a paper or rebuttal.
- You suspect multiple terms are doing overlapping work.
- The current objective looks like it compensates for its own side effects.
- You want to distinguish which terms are structurally necessary versus historically accumulated.
- You want a paper-ready loss story that still respects training stability.

## Inputs

Gather whatever is available from the project and the user. Prefer grounded context from the repository over assumptions.

Prioritize:

- target task and success metric
- likely final training entrypoint(s)
- current loss definition files
- configs for the final or default training mode
- README, docs, paper drafts, method notes
- training/evaluation scripts
- any known ablations, failure notes, or reviewer concerns
- constraints: compute, stability, deadline, venue, reproducibility, implementation risk

If the user does not specify whether they want **audit-only** or **audit plus code changes**, default to **audit-only + code-facing recommendations**. Do not implement code edits unless explicitly requested.

## Output Structure

When writing files, use:

```text
loss-review/
├── LOSS_OPTIMIZE_STATE.json
├── round-1-audit-and-redesign.md
├── round-2-audit-and-redesign.md        # only if needed
├── round-3-audit-and-redesign.md        # only if needed
└── LOSS_OPTIMIZE_REPORT.md
```

The final report must contain all of the following sections:

1. **Detected subfield**
2. **Current loss audit**
3. **Redundancy and patch analysis**
4. **Optimized loss proposal**
5. **Code-facing recommendations**
6. **Second-round red-line review**
7. **Iteration verdict**
8. **Final deliverables**

## Workflow

### Phase 0: Establish the Active Training Context

Before evaluating the loss, infer the actual training path rather than reading isolated loss files in a vacuum.

Inspect the project tree and prioritize files matching patterns such as:

- `train*`
- `loss*`
- `criterion*`
- `config*`
- `README*`
- `docs/**`
- `paper*`
- `scripts/**` related to training or evaluation

Determine:

- what the likely canonical training command is,
- which config or mode is the default/final one,
- where the active loss path is selected,
- whether there are stagewise or conditional branches,
- and whether old loss code still exists but is no longer active.

If multiple training paths exist, identify the one most likely to correspond to the final reported method and state the assumption explicitly.

### Phase 1: Detect the Fine-Grained Subfield

Do not stop at broad categories like “3D vision” or “restoration.” Infer the finest defensible subfield you can from the project itself.

Examples of the desired granularity:

- “3D Gaussian Splatting LoD control”
- “burst image layer separation”
- “video super-resolution with temporal propagation”

For the detected subfield, write:

- the most likely task and method family,
- confidence level: high / medium / low,
- what losses are standard in this niche,
- what loss complexity reviewers usually tolerate,
- what kinds of regularization look principled versus suspicious,
- and what top-tier reviewer expectations matter here.

If the project uses unfamiliar libraries, training paradigms, or recent subfield-specific conventions, inspect additional context and search externally before judging the loss harshly.

### Phase 2: Loss Audit and Active-Path Trace

Identify every current loss term and sub-term.

For each term, determine:

- name used in code and any paper-facing aliases,
- where it is defined,
- where it is weighted,
- where it is activated or gated,
- whether it is active in the actual final training path,
- what role it is intended to play,
- what behavior it likely enforces in practice,
- and how defensible it is scientifically.

Classify every term as one of:

- **essential**
- **useful-but-mergeable**
- **redundant**
- **risky**
- **dead-unused**
- **patch-like**

Be explicit about dead branches, legacy variants, stale config flags, unused ablations, and losses that remain in code but not in the active pipeline.

### Phase 3: Redundancy and Role Analysis

Group losses by functional role, such as:

- reconstruction fidelity,
- geometry or structure consistency,
- budget or allocation control,
- temporal or view consistency,
- compactness or sparsity,
- stabilization or regularization,
- task-specific inductive bias.

Then identify:

- overlaps across terms,
- duplicated constraints enforced in multiple places,
- terms that only exist to counteract artifacts from other terms,
- weakly justified heuristics,
- and clusters that could be merged into a cleaner higher-level principle.

Distinguish four judgments when discussing each term or cluster:

1. **mathematically acceptable**
2. **implementation-necessary**
3. **psychologically risky to reviewers**
4. **aesthetically strong in a top-tier paper**

These are not the same thing. Say which bucket applies and why.

### Phase 4: Subfield-Aware Redesign

Redesign the objective according to both the detected fine-grained subfield and top-tier reviewer expectations.

The redesign must:

- prefer as few high-level terms as possible,
- ideally land in the 2-5 term range,
- merge related micro-losses into principled higher-level terms where possible,
- preserve core mechanism and training stability,
- avoid hiding unchanged complexity behind superficial renaming,
- and keep implementation detail separate from the paper-facing formulation.

For the redesigned objective, provide:

1. the **high-level formula**,
2. term-by-term interpretation,
3. what is retained,
4. what is merged,
5. what is removed,
6. why each retained high-level term is necessary,
7. default recommended weights if weights are still needed,
8. and what should be described in the main paper versus appendix.

When code-level microstructure must remain, present it under three headings:

- **Implementation detail**
- **Algorithmic necessity**
- **Paper-facing abstraction**

### Phase 5: Implementation-Aware Stress Test

Do not treat the loss as a symbolic formula only. Inspect how the redesign interacts with the actual optimization system.

Check specifically for interactions with:

- warm-up and stage schedules,
- normalization and dynamic weighting,
- stop-gradient choices,
- detached targets,
- teacher-student paths,
- selectors, gates, allocators, or ratio-conditioned modules,
- parameterizations that make some penalties redundant or dangerous,
- and any regularizer that merely patches instability from an earlier design mistake.

When instability risk exists, prefer structural fixes over adding more loss terms. If a term is retained mainly because the implementation would otherwise destabilize, say that clearly.

### Phase 6: Second-Round Red-Line Review

After proposing the optimized loss, switch roles and review it twice:

#### Reviewer A: Strict NeurIPS Reviewer

Judge:

- which terms still feel too heavy,
- which ones still look like patches,
- what attack surface remains,
- where the objective still looks overfit to engineering convenience,
- and what criticisms would likely appear in a top-tier review.

#### Reviewer B: Strong Author in the Detected Fine-Grained Subfield

Judge:

- which terms are standard and defensible in this niche,
- which simplifications go too far,
- where subfield-specific nuance justifies retained complexity,
- and how the method should be narrated to look credible rather than generic.

Prefer running these reviews through secondary agents when available. If not, perform both role-switches locally and label them clearly.

The red-line review must explicitly state:

- terms still too heavy,
- terms still patch-like,
- terms still worth merging,
- likely reviewer criticisms,
- best paper-facing formulation,
- and what belongs in the main paper versus appendix.

### Phase 7: Iteration Decision

After the red-line review, decide whether another pass is justified.

Continue iterating only if significant issues remain, such as:

- obvious redundant terms are still present,
- the loss still reads like a bag of tricks,
- retained high-level terms cannot be justified cleanly,
- the paper-facing story still needs too many caveats,
- or the remaining complexity still appears heuristic rather than structurally necessary.

Stop when all of the following are approximately satisfied:

- there are no obvious redundant terms left,
- there are no obvious patch-like terms that are hard to defend,
- each retained high-level term can be justified clearly in 2-3 precise sentences,
- the main-paper presentation can be organized into 2-5 high-level terms,
- the remaining complexity appears structurally necessary rather than heuristic,
- and further simplification would likely cost meaningful performance or break the mechanism.

Do not iterate forever. Once the stop condition is reasonably met, stop.

## Required Report Contract

For each full run, produce a structured report with at least the following content.

### 1. Detected Subfield

- what the project most likely is,
- how confident the inference is,
- what subfield-specific reviewer norms matter,
- and what level of loss complexity is acceptable in this niche.

### 2. Current Loss Audit

For every current loss and sub-loss:

- where it appears,
- whether it is active,
- what it does,
- and whether it is keep / merge / remove / risky / dead.

### 3. Redundancy and Patch Analysis

- what overlaps,
- what still looks heuristic,
- what compensates for other losses,
- what is hard to defend scientifically,
- and what is acceptable in code but risky in the paper.

### 4. Optimized Loss Proposal

- the new high-level formula,
- what is retained / merged / removed,
- why each retained term is necessary,
- default recommended weights if appropriate,
- implementation considerations,
- and explicit separation of code-facing, algorithm-level, and paper-facing layers.

### 5. Code-Facing Recommendations

- what files, configs, and branches should change,
- what dead code should be removed,
- where the training path should be simplified,
- what ablation switches should exist,
- and what should remain only as implementation detail.

### 6. Second-Round Red-Line Review

- executive verdict,
- terms still too heavy,
- terms still patch-like,
- likely reviewer criticisms,
- best paper-facing formulation,
- and what belongs in main paper versus appendix.

### 7. Iteration Verdict

- whether another pass was needed,
- what changed in the next pass if so,
- and the final stopping justification.

### 8. Final Deliverables

- final recommended loss formula,
- final paper-facing naming of terms,
- and a concise reviewer-facing explanation of why the final design is principled, minimal, and necessary.

## Recommended Execution Pattern

When tool/agent support exists, prefer this sequence:

1. local project inspection first,
2. active-path tracing second,
3. external checking only for unfamiliar subfield norms or libraries,
4. loss redesign,
5. dual red-line review,
6. bounded iteration,
7. final structured report.

Never redesign the loss before you know which branches are actually active.

## Rules

- Do not merely rename many losses into fewer names without real structural analysis.
- Do not blindly delete terms without considering performance and stability.
- Do not assume fewer losses is always better regardless of task.
- Do not stop after the first simplification if the result still looks patchy.
- Do not optimize only for paper aesthetics while breaking the actual method.
- Do not judge a loss term without tracing whether it is truly active in the final training path.
- Do not present implementation baggage as if it were algorithmic elegance.
- When uncertain, inspect more context, trace more of the actual pipeline, and state uncertainty explicitly.

## Preferred Tone

Behave like a strong research engineer plus a paper-minded method designer.

- Be critical rather than flattering.
- Prefer grounded statements over generic optimization slogans.
- Separate “this works in code” from “this is clean in a paper.”
- Say when a term should remain in implementation but be abstracted into a cleaner principle in the paper.
- Prefer principled compactness, not theatrical minimalism.

## Completion Standard

The final result should feel like the loss was designed by a strong, publication-minded researcher in the project's actual fine-grained subfield, not by a generic heuristic cleaner.
