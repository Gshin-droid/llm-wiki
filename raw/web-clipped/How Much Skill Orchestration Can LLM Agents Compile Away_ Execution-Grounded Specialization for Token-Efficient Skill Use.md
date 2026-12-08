---
title: "\"How Much Skill Orchestration Can LLM Agents Compile Away? Execution-Grounded Specialization for Token-Efficient Skill Use\""
source: "https://arxiv.org/abs/2611.10022"
author:
  - "[[Jiayi Ni]]"
  - "[[Zac Wang]]"
  - "[[Alex Zhang]]"
  - "[[Zheng Liu]]"
  - "[[Roopa Prabhu]]"
published:
created: 2026-11-20
description: "Abstract page for arXiv paper 2611.10022: How Much Skill Orchestration Can LLM Agents Compile Away? Execution-Grounded Specialization for Token-Efficient Skill Use"
tags:
  - "clippings"
url: "\"https://arxiv.org/abs/2611.10022\""
fetched: " 2026-11-20T11:32:29+05:00"
---
## Computer Science > Software Engineering

## Title:How Much Skill Orchestration Can LLM Agents Compile Away? Execution-Grounded Specialization for Token-Efficient Skill Use

Authors:

[

Jiayi Ni

](https://arxiv.org/search/cs?searchtype=author&query=Ni,+J)

,

[

Zac Wang

](https://arxiv.org/search/cs?searchtype=author&query=Wang,+Z)

,

[

Alex Zhang

](https://arxiv.org/search/cs?searchtype=author&query=Zhang,+A)

,

[

Zheng Liu

](https://arxiv.org/search/cs?searchtype=author&query=Liu,+Z)

,

[

Roopa Prabhu

](https://arxiv.org/search/cs?searchtype=author&query=Prabhu,+R)

[

View PDF

](https://arxiv.org/pdf/2611.10022)[

HTML (experimental)

](https://arxiv.org/html/2611.10022v1)

> Abstract:
> 
> Reusable skills guide large language model (LLM) agents through recurring requests, but each invocation still requires the model to interpret the skill and reconstruct its orchestration.
> 
> Can agents automatically compile this orchestration into an executable fast path without human intervention?
> 
> We first study zero-shot skill specialization, which compiles without execution evidence, and find that despite the skill's procedural guidance, incorrect assumptions about runtime bindings can make generated plans brittle and recovery costly. This
> 
> motivates SkillCache, a one-trace skill specialization method that compiles a completed invocation into a parameterized capsule of programs and natural-language steps, replays it before reuse, and drives it with a plan executor that returns control to the model only when needed, keeping the source skill for recovery. With
> 
> the Claude Code harness, warm execution of the same request reduces tokens on 87 SkillsBench tasks by 81% with Claude Sonnet 4.6 and by 74% with Claude Opus 4.8 at comparable reward, and capsules stay effective under controlled request changes.
> 
> Capsules also transfer across models, raising three open-weight models' mean reward by 12-25 percentage points while reducing their tokens by 72-81%, suggesting that execution-grounded compilation is a promising approach to efficient repeated skill use and cross-model transfer.

| Comments: |  |
| --- | --- |
| Subjects: | Software Engineering (cs.SE)  ; Artificial Intelligence (cs.AI); Computation and Language (cs.CL); Machine Learning (cs.LG) |
| Cite as: | [  arXiv:2611.10022  ](https://arxiv.org/abs/2611.10022)  \[cs.SE\] |
|  | (or  [  arXiv:2611.10022v1  ](https://arxiv.org/abs/2611.10022v1)  \[cs.SE\]  for this version) |
|  | [  https://doi.org/10.48550/arXiv.2611.10022  ](https://doi.org/10.48550/arXiv.2611.10022)  Focus to learn more |

## Submission history

From: Jiayi Ni \[

[

view email

](https://arxiv.org/show-email/77dac91d/2611.10022)

\]

  
**

\[v1\]

**

Thu, 5 Nov 2026 00:01:07 UTC (664 KB)