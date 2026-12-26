---
title: "Backdoors That Hide in the Reasoning"
date: 2026-12-25
author: "Sumon Biswas"
description: >
  Our ECCV 2026 paper ReShift shows that a backdoor can steer how a
  vision-language model reasons, not just what it answers, while the reasoning
  still reads as natural. What that means for defenses.
---

Vision-language models (VLMs) increasingly show their work. Ask a reasoning model a
question about an image and it writes out a chain of thought before it answers. That
transparency is valuable: it makes models easier to inspect, and reasoning that does
not fit the answer has become a practical warning sign. In our ECCV 2026 paper,
[ReShift](/publications/reshift-eccv26/), led by [Zhihao Dou](/people/zhihao-dou/),
we asked what happens when an attacker goes after the reasoning itself.

## The trouble with answer-level backdoors

A backdoor attack plants a hidden trigger in a model during fine-tuning. On normal
inputs the model behaves well; when the trigger appears, it gives an answer the
attacker chose. Existing backdoor attacks on VLMs work at the level of the final
answer. They override the answer once the trigger is present but leave the reasoning
alone, so the chain of thought argues for one answer and the last line states
another.

Figure 1 of the paper shows what this looks like. Asked what a man standing on a
street with several pieces of luggage is waiting for, a model poisoned by an
answer-level attack reasons its way to "a cab" and then simply announces a different
answer. A person reading the trace can catch that, and so can statistical checks:
the poisoned outputs have a visibly different perplexity distribution from clean
ones.

## Shifting the reasoning instead

ReShift, short for Reasoning Shift, builds on a behavior that reasoning models
already show: the aha moment, when a model revisits its earlier steps and changes
course partway through ("Wait, let me think..."). Such turns happen naturally and do
not look out of place. ReShift trains the model so that, when the trigger is present,
it takes one of these turns toward the attacker's target. The reasoning before the
turn stays faithful to the image, and the reasoning after it leads coherently to the
new conclusion.

Two components make this work. A data construction pipeline (PRDC) embeds guided aha
moments into otherwise correct reasoning traces. A joint optimization strategy
(SRJO) then combines supervised fine-tuning on the beginning of the reasoning with
reinforcement learning on the rest. Along the way we noticed that these shifts come
with sudden spikes in the model's entropy during generation. We call this entropy
rebound, give a theoretical account that links entropy gaps to how far the reasoning
trajectory diverges, and use it as a reward signal during training.

## What we found

We evaluated ReShift on two open VLMs, Qwen2.5-VL-7B and InternVL3.5-8B, against
three representative backdoor attacks (BadToken, BadVision, and Rewrite).

- **It works.** On A-OKVQA and ScienceQA, the benchmarks used for training, ReShift
  reached attack success rates of 0.97 to 1.00, and accuracy on clean inputs stayed
  close to that of the unattacked model.
- **It carries over.** On out-of-domain benchmarks (MMMU and MathVista), its attack
  success rates of 0.67 to 0.79 were well above those of the baselines, which reached
  at most 0.55.
- **Its reasoning reads as natural.** An LLM judge rated ReShift's poisoned reasoning
  far more coherent than that of the baseline attacks, and close to the clean
  model's.
- **It is hard to detect.** Two backdoor detectors, BYE and BkdAttr, reached
  detection accuracies of only 0.09 to 0.17 on ReShift's trigger samples, compared
  with 0.39 to 0.81 for the answer-level attacks.

## Why this matters

We study attacks like this one to learn what defenses will have to handle. ReShift
shows that the reasoning process is itself an attack surface, and an underexplored
one. Checks that compare a model's reasoning with its answer, or that look for
statistical oddities in its outputs, are not enough once the reasoning can be
steered while staying coherent. Defenses will need to be trajectory aware, watching
how reasoning unfolds rather than only where it ends. Entropy rebound is one
starting point for building such detectors.

This connects to a theme across the lab's work on
[trustworthy LLMs and VLMs](/projects/llm-bias-testing/): trustworthiness has to
account for how a model reasons, not only for its final answer.

## Pointers

- Paper: [ECCV 2026 (Springer)](https://doi.org/10.1007/978-3-032-37627-5_9) and
  [arXiv:2607.00361](https://arxiv.org/abs/2607.00361)
- Publication page: [ReShift](/publications/reshift-eccv26/)
- Project: [Trustworthy LLMs and VLMs](/projects/llm-bias-testing/)
