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

## 1. Two Layers of Trust

It helps to separate two questions:

| Question | Who answers it | Mechanisms |
|---|---|---|
| **What happens to data on its way to and from the model?** | Mostly the platform | Einstein Trust Layer |
| **What is the agent allowed to see and do?** | Mostly you | Running user, permissions, sharing, subagent and action scope, approvals, outbound controls, monitoring |

```
 USER / CONTENT ─► AGENT ─► ACTIONS ─► DATA AND SYSTEMS
                     │
                     ▼
         ┌─────────────────────────┐
         │  EINSTEIN TRUST LAYER   │   protects the model call
         │  retrieval · toxicity   │
         │  audit · zero retention │
         └───────────┬─────────────┘
                     ▼
                    LLM

 Your guardrails surround everything else:
 identity · permissions · scope · confirmation · outbound URLs · monitoring
```

The Trust Layer protects the model call. Your guardrails decide how much damage any single failure can cause.

---

## 2. What the Trust Layer Does

| Component | What it does | Design implication |
|---|---|---|
| **Secure data retrieval and grounding** | Grounds prompts in CRM data while respecting the executing user's permissions and field-level security | Grounding is only as safe as the permissions of the user it runs as |
| **Toxicity detection** | Scores model generations for harmful content | Treat scores as a monitoring signal; tune thresholds so legitimate questions are not blocked |
| **Audit trail and feedback** | Records prompts, responses, safety scores, and feedback | The audit store itself contains personal data and needs its own retention policy |
| **Zero data retention** | Agreements with third-party model providers that they do not retain your data | Retention at the provider is zero; retention in your own org is not |
| **Prompt defense** | System-level policies that reduce harmful or manipulated outputs | Helpful, but not a guarantee against injection |

Two practical notes:

- **Audit and observability depend on Data 360.** Audit data and session traces are stored in Data 360, and several of these features must be turned on before they record anything. A control that is not enabled protects nothing.
- **Zero retention is not zero retention everywhere.** The model provider does not keep your data, but your audit trail does. Decide how long you keep it, who can query it, and when you export it if your obligations run longer than the platform's retention window.

---

## 3. What the Trust Layer Does Not Do for Agents

### 3.1 Masking Is Not Your Data Control

Salesforce's Trailhead material states that **data masking for LLMs is currently disabled for agents**. Masking still applies to some embedded generative features, but an agent's prompts are not masked before they reach the model.

The consequence is simple and important:

> **For agents, what the agent can reach is what it can expose.** Permissions, not masking, are the primary data protection.

### 3.2 It Does Not Decide Scope, Identity, or Actions

The Trust Layer does not decide which records the agent may read, which actions it may call, which domains it may link to, or whether a refund needs approval. Those are configuration and design decisions, and they belong to you.

### 3.3 It Does Not Cover Every Obligation

Some obligations sit outside the data pipeline entirely. For example, the EU AI Act's transparency rules for customer-facing AI, in effect since August 2026, concern how the agent presents itself to users, which masking and audit logs do not address.

---

## 4. The Shared Responsibility Model

Salesforce's Help article **"Agentforce Security and the Shared Responsibility Model"** (February 2026) divides the work:

| Salesforce provides | You configure and own |
|---|---|
| Platform security and the Einstein Trust Layer | Least-privilege access for every agent |
| Audit logging | Permission sets, field-level security, and sharing |
| Detection of threats such as toxicity and prompt injection | Agent guardrails that restrict subagents and actions |
| Secure infrastructure for model calls | Monitoring and review |
| | Human-in-the-loop controls for custom actions |

The rest of this post is about the right-hand column.

---

## 5. Identity: Who the Agent Runs As

Everything an agent touches is bounded by the identity it runs as.

| Agent type | Runs as | Implication |
|---|---|---|
| **Employee agent** | The logged-in user | Inherits that user's permissions; a powerful user means a powerful agent |
| **Customer-facing (service) agent** | A dedicated agent user created with minimal access | Every permission it has was granted deliberately |

Design principles:

- **One narrow permission set per agent**, built for that agent's job list and nothing else.
- **Watch for silent widening.** Role hierarchy, org-wide defaults, and sharing rules can grant more access than the permission set suggests.
- **Verification is not authorization.** Confirming a customer's identity does not limit what the agent can read. Each lookup must still be scoped to the verified customer.
- **System context bypasses the running user.** Actions implemented in Apex or Flow that run in system mode ignore the running user's permissions. Use user-mode or sharing-aware execution unless system context is a deliberate, documented decision.

---

## 6. Scope: Narrow Subagents and Actions

A narrow agent is a safer agent. Each subagent and action is a capability that a manipulated conversation could try to use.

- **Expose only the actions a subagent needs.** An action that is not available cannot be misused.
- **Prefer specific actions over open-ended ones.** Never give the model a general query or general update capability.
- **Hide risky actions until conditions are met**, such as successful verification, using deterministic availability conditions rather than instructions.
- **Filter retrieval by audience.** Customers must never be able to retrieve internal-only content, and filters are more reliable than instructions for this.

---

## 7. Prompt Injection: Contain, Don't Just Detect

Prompt injection hides instructions inside content the agent reads: a lead form, a case description, an email, a web page, a retrieved article. Industry guidance, including OWASP, is clear that there is **no foolproof prevention**. The goal is containment.

### 7.1 What Salesforce Provides

- **Prompt injection detection (Beta):** an org-level setting in Einstein Trust Layer setup that monitors for injection attempts and reports results in Data 360 dashboards.
- **Trusted URL enforcement:** after the **ForcedLeak** research in 2025, in which hidden instructions in a Web-to-Lead form caused data to be sent to an expired, re-registered allowlisted domain, Salesforce began enforcing Trusted URL allowlists for Agentforce. In February 2026, the broad `*.salesforce.com` wildcard was removed from the default allowlist in favor of specific domains.
- **Confirmation by default:** in September 2025, Salesforce made confirmation required for all standard Agentforce actions to reduce injection risk.

### 7.2 What You Design

| Control | What it limits |
|---|---|
| **Treat all external content as data, not instructions** | Defines trust boundaries before content enters the agent's context |
| **Least-privilege running user** | The blast radius of a successful injection |
| **Narrow subagents and actions** | What an injected instruction can ask the agent to do |
| **Confirmation and approval on consequential actions** | Writes, refunds, and outbound messages triggered by manipulation |
| **Restricted outbound destinations** | Data exfiltration through links and callouts |
| **Monitoring** | How quickly an attempt is noticed |

### 7.3 Confirmation Is Not Always Approval

In a customer-facing agent, **the customer is the one confirming**. If the customer is the attacker, or has been manipulated, confirmation adds little protection. Refunds, record changes, and outbound messages in customer-facing agents need a **staff approval step** enforced in automation, not just a confirmation prompt.

---

## 8. Instructions Are Not Controls

Instructions such as "Never reveal internal pricing" or "Do not discuss other customers" are useful for tone and behavior. They are **not security controls**, for a simple reason: they live inside the model's context, which is exactly where injected text arrives.

| Guardrail | Where it lives | Can injected text get past it? |
|---|---|---|
| Instructions in the prompt | Inside the model's context | Yes |
| Action availability conditions | Platform logic | No |
| Permissions and sharing | Platform security model | No |
| Approval steps in automation | Outside the model | No |
| Trusted URL allowlist | Platform configuration | Much harder |

This is the same principle as in the subagent design post: **if a rule must always hold, enforce it deterministically.**

---

## 9. External Tools: Govern MCP Like Any Integration

Agentforce can now connect to external MCP servers, and Salesforce Hosted MCP Servers became generally available in 2026. Each connected tool is a new capability, so govern it like any integration:

- **Allowlist servers and individual tools**, not entire catalogs.
- **Assign tools to specific agents** rather than making them broadly available.
- **Choose the identity model deliberately.** A service account acts as one shared identity; per-user authentication carries the requesting person's identity and permissions.
- **Apply rate and quota limits** to bound the cost and impact of misuse.

---

## 10. Monitoring and Audit

You cannot defend what you cannot see.

- **Turn on what is off by default.** Audit data, session tracing, and injection detection require setup and Data 360.
- **Use session tracing** to see user input, planner decisions, action calls, and final output when investigating an incident.
- **Review toxicity and injection signals regularly**, not only after a complaint.
- **Export audit data** on a schedule if your retention obligations exceed the platform window.
- **Test adversarially.** Run the agent as a low-privilege user and request records that user should not see; as customer A, ask for customer B's orders; plant instructions in test leads, cases, and emails; and confirm every write triggers confirmation or approval.
- **Re-test after every release.** A model or platform update is a change to your agent's behavior, even if you changed nothing.

---

## Anti-Patterns

- Answering "Is it safe?" with "It has the Trust Layer."
- Assuming masking protects agent prompts.
- Giving customer-facing agents broad permission sets "to be safe."
- Treating identity verification as data scoping.
- Running actions in system context without a documented reason.
- Using instructions as the only barrier for sensitive data or actions.
- Relying on customer confirmation for refunds or outbound messages.
- Leaving broad entries in the Trusted URL list.
- Connecting MCP servers without per-tool allowlisting.
- Never turning on audit, tracing, or injection detection.

## Security Checklist

- [ ] Each agent has its own narrow permission set; access is reviewed for silent widening.
- [ ] Customer-facing lookups are scoped to the verified customer.
- [ ] Actions run with user-aware permissions unless system context is documented.
- [ ] Subagents expose only the actions they need; risky actions are gated deterministically.
- [ ] Consequential actions require confirmation, and customer-facing writes require staff approval.
- [ ] Trusted URLs list specific, owned domains only.
- [ ] MCP servers and tools are allowlisted and assigned per agent.
- [ ] Prompt injection detection, audit trail, and session tracing are enabled.
- [ ] Audit retention and export are defined.
- [ ] Adversarial tests run before go-live and after every release.

---

## Conclusion

The Einstein Trust Layer makes the model call safe. It does not make the agent safe on its own. Agent security comes from architecture: a narrow identity, deliberate permissions, limited scope, approvals outside the model, controlled outbound paths, and monitoring you actually turn on. Design so that when something goes wrong, and eventually something will, the damage it can cause is small, visible, and recoverable.

In the next post, we turn to **testing**: how to use Testing Center to evaluate agents systematically, including routing accuracy, action selection, and the adversarial cases described here.

---

### References

- Salesforce Developers: [Trust Layer](https://developer.salesforce.com/docs/ai/agentforce/guide/trust.html)
- Aperion AI: [Agentforce Governance and Security Guide](https://aperion.ai/blog/agentforce-governance-guide/)
- Jazz Security: [Agentforce Security Controls Before Customer Data](https://jazz.security/dlp-explained/dlp-basics/agentforce-security-controls-before-customer-data/)
- Salesforce Break: [Salesforce AI Guardrails: An Admin's Guide to Permissions, FLS, and Agentforce](https://salesforcebreak.com/2026/10/08/admin-permissions-agentforce/)
- Enterprise Dreamin: [Agentforce and EU AI Act Article 50](https://enterprisedreamin.org/articles/agentforce-eu-ai-act-article-50-disclosure-2026/)
