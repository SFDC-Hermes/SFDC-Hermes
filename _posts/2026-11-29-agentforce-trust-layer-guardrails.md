---
layout: single
title: "Trust Is an Architecture: The Einstein Trust Layer and Guardrails for Agentforce"
date: 2026-11-29
categories:
  - Agentforce
tags:
  - Salesforce
  - Agentforce
  - TrustLayer
  - Security
  - Guardrails
  - PromptInjection
  - Architecture
---

Every enterprise conversation about Agentforce eventually reaches the same question: *Is it safe?* The usual answer is "Yes, it has the Einstein Trust Layer." That answer is true, and dangerously incomplete.

The Trust Layer is a strong set of platform controls between your data and the model. But an agent is more than a model call. It has an identity, permissions, actions that write data, links it can emit, and content it reads from places you do not control. Most real agent incidents happen in those places, not inside the model call.

This post explains what the Trust Layer actually does, what it does not do for agents, and which guardrails remain your responsibility, reflecting the platform as of late 2026.

> **TL;DR**
> - The Trust Layer protects the **path to and from the model**: secure retrieval and grounding, toxicity detection, audit trail and feedback, and zero data retention with model providers.
> - **LLM data masking is currently disabled for agents.** What an agent can reach is what it can expose, so **permissions are your primary data control**.
> - Salesforce describes security as a **shared responsibility**: Salesforce secures the platform; you configure identity, permissions, scope, approvals, and monitoring.
> - Prompt injection has no complete technical fix. Design so a successful injection **cannot reach anything that matters**: least privilege, narrow scope, confirmation on consequential actions, and restricted outbound destinations.
> - Instructions are not controls. **If a rule must always hold, enforce it outside the prompt.**

---
