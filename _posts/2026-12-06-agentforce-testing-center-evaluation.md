---
layout: single
title: "Testing a Non-Deterministic System: Agent Evaluation with Agentforce Testing Center"
date: 2026-12-06
categories:
  - Agentforce
tags:
  - Salesforce
  - Agentforce
  - TestingCenter
  - Evaluation
  - QualityAssurance
  - DevOps
  - Architecture
---

Traditional software testing rests on one assumption: the same input produces the same output. An Agentforce agent breaks that assumption. The same question can be routed differently, call a different action, or be answered in different words, and some of those differences are perfectly acceptable while others are serious defects.

That does not make agents untestable. It changes what a test is. Instead of asserting an exact output, you evaluate **decisions** (which subagent, which actions) and **qualities** (was the answer correct, complete, and appropriate). Agentforce Testing Center is built around exactly that idea.

This post explains how Testing Center evaluates an agent, what changed in 2026, how to design a test suite that catches real regressions, and where Testing Center's coverage ends.

> **TL;DR**
> - A test case is an **utterance** plus the **expected subagent**, **expected actions**, and **expected response**. Each is evaluated separately.
> - Subagent and action checks test **decisions**; response checks test **quality**, scored by an LLM judge.
> - Since April 2026, Testing Center also runs **conversation-level tests with personas** and **custom evaluations** written in natural language.
> - Build the suite in layers: routing, action selection, response quality, multi-turn behavior, and adversarial cases.
> - Iterate on **mocked data**, sign off on **live data**, and rerun the suite after every agent change and every platform release.

---

## 1. What Changes When the System Is Non-Deterministic

| Traditional test | Agent test |
|---|---|
| Assert an exact output | Evaluate whether a decision was correct |
| One run proves the behavior | One run is a sample; pass rates matter |
| Failures are reproducible | Some failures appear only occasionally |
| Code change is the only source of regressions | Instructions, descriptions, data, models, and platform releases all change behavior |

Two consequences shape everything that follows:

- **Separate decisions from wording.** Whether the agent chose the right subagent and action is close to binary. Whether its wording is good is a judgment. Test them differently.
- **Think in pass rates, not single results.** A case that passes once may still fail one time in five. Repeat important cases and track trends.

---
