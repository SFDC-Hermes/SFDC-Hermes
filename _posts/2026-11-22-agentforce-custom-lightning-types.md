---
layout: single
title: "Beyond the Wall of Text: Custom Lightning Types for Rich Agentforce Experiences"
date: 2026-11-22
categories:
  - Agentforce
tags:
  - Salesforce
  - Agentforce
  - LightningTypes
  - LWC
  - AgentActions
  - UX
  - Architecture
---

By default, an Agentforce conversation is text in and text out. The agent asks for an order number, a date, a product, and a quantity one message at a time, and it answers with paragraphs that the user has to read carefully to find the one value they need. That works for simple exchanges. It breaks down when the task needs structured input, validation, or a result that is easier to *see* than to read.

**Custom Lightning types** solve this. They let an action's inputs and outputs use **Lightning Web Components** inside the conversation: a form with dropdowns and validation instead of five back-and-forth questions, a set of cards instead of a wall of text. This post explains how they work, where they are supported, how to design them so they do not fail silently, and what I ran into when using them in a real implementation.

> **TL;DR**
> - A Lightning type defines a **data shape** plus how that shape is **edited** (input) and **rendered** (output).
> - A custom type is a **Lightning type bundle**: a required **schema**, plus an optional **editor** and **renderer** configuration that point to LWCs.
> - Apex defines the data shape and business logic. The LWC handles presentation only.
> - Support differs **by channel**: Lightning Experience, mobile, Enhanced Chat v2, and Experience Builder each have their own rules.
> - Two failure modes dominate: a **silent fallback to plain text** caused by naming mismatches, and **inconsistent rendering** because the model decides whether to show the component. Make critical UI **deterministic** instead of hoping the model chooses it.

---

## 1. The Problem With Text-Only Actions

| Text-only interaction | Consequence |
|---|---|
| The agent collects five inputs through five questions | Slow, and each answer is a chance for a misread value |
| Free text for structured values such as dates or picklists | The model has to parse and validate what a form control would enforce |
| Results returned as paragraphs | Users scan for the key value; comparisons across items are hard |
| No visual action in the response | Users must type the next request instead of acting on what they see |

The previous posts made actions reliable as contracts. Lightning types make the **user-facing side** of that contract as structured as the data behind it.

---

## 2. What a Lightning Type Is

A **Lightning type** is a JSON-based data type that defines, validates, and displays data. Salesforce provides **standard types**, such as text, number, date, date-time, boolean, URL, rich text, and object, each with a default editor and renderer.

**Custom Lightning types** replace the default UI with your own components for business-specific data, including nested objects and lists. They come in two categories:

| Category | Schema source | Where it is used |
|---|---|---|
| **Apex-based** | References an existing Apex class | Agentforce Employee agents in Lightning Experience and on mobile; Agentforce Service agents through Enhanced Chat v2 |
| **Object-based** | JSON structure defined directly, without Apex | Experience Builder, and Prompt Builder and Flows through structured outputs |

For agent actions, **Apex-based types** are the main pattern: the same Apex class that defines the action's input or output also defines the type's shape.

---

## 3. Anatomy of a Lightning Type Bundle

A custom type is deployed as a **Lightning type bundle** (available from API version 64.0), with one folder per type.

| Part | Required | Role |
|---|---|---|
| **Schema** (`schema.json`) | Yes | Defines the data structure and validation, or points to an Apex class |
| **Editor** (`editor.json`) | No | Defines the **input** UI: which LWC collects the data and how fields are laid out |
| **Renderer** (`renderer.json`) | No | Defines the **output** UI: which LWC displays the data |

Editor and renderer configurations live in **channel-specific subfolders**, so one type can look different in Lightning Experience, on mobile, and in a customer chat.

Three layers work together:

```
 ┌─────────────────────────┐
 │ AGENT DEFINITION        │  declares which action inputs and outputs
 │ (Agent Script / Builder)│  use a custom type and should be shown as UI
 └───────────┬─────────────┘
             ▼
 ┌─────────────────────────┐
 │ LIGHTNING TYPE BUNDLE   │  schema → Apex data shape
 │                         │  editor / renderer → LWC per channel
 └───────────┬─────────────┘
             ▼
 ┌─────────────────────────┐
 │ LIGHTNING WEB COMPONENT │  renders the form or the result
 │                         │  inside the conversation
 └─────────────────────────┘
```

The separation of concerns is the point: **Apex owns the data shape and the business rules; the LWC owns presentation.**

---

## 4. Connecting a Type to an Action

Wiring a custom type into an agent involves four agreements:

1. **The action parameter references the custom type** as its complex data type.
2. **Inputs are marked as user input**, which tells the platform to show the editor instead of collecting values through chat.
3. **Outputs are marked as displayable**, which tells the platform to show the renderer.
4. **The subagent's instructions tell the agent to collect the input through the UI**, rather than asking for each value in text.

Two behaviors matter for the LWC itself:

- **Editors report the complete form state** every time a value changes, not just the field that changed. The platform needs the whole object to pass to the action.
- **Renderers receive the action output** as their data. They should display it, not recompute or re-fetch it.

---

## 5. Channels and Override Levels

Support is defined per channel, and the differences shape what you can build.

| Channel | Surface | Editor | Renderer | Top-level override | Property-level override |
|---|---|---|---|---|---|
| `lightningDesktopGenAi` | Employee agent in Lightning Experience | Yes | Yes | Yes | No |
| `lightningMobileGenAi` | Employee and Service agents on mobile | Yes | Yes | Yes | No |
| `enhancedWebChat` | Service agent through Enhanced Chat v2 | Yes | Yes | Yes | No |
| `experienceBuilder` | Experience Builder | Yes | No | Yes | Yes |

Three rules to remember:

- **Top-level override** uses one LWC for the entire type, such as a complete order form or a summary card. This is the standard pattern for agents.
- **Collection renderer override** renders a whole list at once, which is the right choice for results such as "your three open orders" displayed as a table or a set of cards.
- **Fallback:** if `enhancedWebChat` has no configuration, it falls back to the `lightningDesktopGenAi` configuration. Design for the customer channel explicitly instead of relying on the fallback, because what suits an internal desktop user rarely suits a customer on a phone.

---

## 6. Design Principles

### 6.1 Use It Where Structure Adds Value

| Good fit | Poor fit |
|---|---|
| Inputs with several related fields, choices, or validation | A single free-text answer |
| Results the user compares or scans, such as lists and statuses | A short factual sentence |
| Confirmation screens before a write action | Purely conversational turns |

A rich component is a cost: more metadata, more testing per channel, more to maintain. Use it where it removes real friction.

### 6.2 Keep Logic Out of the Component

- **Validation in the editor is for usability; validation in Apex is for correctness.** The action must still validate every value, because the server is the authority.
- **No business rules in the LWC.** If the component decides eligibility or calculates prices, the logic is duplicated and will drift.
- **The renderer displays what the action returned.** Fetching more data from the component bypasses the action contract and its security checks.

### 6.3 Remember the Model Still Reads the Data

A custom renderer changes what the **user sees**. It does not remove the need for the output to be meaningful to the **model**. Keep output fields well described, and decide deliberately which outputs the model should keep in its context and which exist only for display.

### 6.4 Design per Channel

- Mobile and chat widgets have narrow layouts; design for them first.
- Customer-facing components need plain language and accessible controls.
- Test the same type on every channel where the agent is deployed.

---

## 7. The Most Common Failure: Silent Fallback

When something in the chain does not line up, the platform does not raise an error. It **silently falls back to the default text UI**. The agent still works, so the problem is easy to miss until someone notices the form never appears.

Names must align across every layer:

| Layer | What must match |
|---|---|
| Agent definition | The action parameter's type reference and its input/output flags |
| Lightning type bundle | The type name and the Apex class it points to |
| Apex | Wrapper field names that match the action's parameter names |
| LWC metadata | The target type the component declares for input or output |
| Instructions | Wording that tells the agent to collect input through the UI |

Practical advice:

- **Start in the Agentforce Builder UI**, which enforces naming rules, before customizing in code.
- **When the UI does not appear, check alignment first.** It is the most frequent cause.
- **Preview components in isolation** with the Salesforce Live Preview extension before testing inside the agent.

---

## 8. Field Notes: What I Ran Into in a Real Implementation

Everything above can be correctly configured and the experience can still feel unreliable. In my own implementation, two problems stood out, and neither is a naming issue.

### 8.1 The Component Appears Sometimes, and Sometimes Does Not

**Symptom.** With identical configuration and similar requests, the agent sometimes showed the custom component and sometimes answered in plain text.

**Cause.** Salesforce documents this behavior directly: rendering of custom Lightning types can be **non-deterministic because the decision relies on the LLM**. When an action is offered to the model as a tool, the model decides whether to call it and whether to display its output. Probabilistic decisions produce probabilistic UI.

**Mitigation 1: Reinforce the instruction at three levels.** The documented workaround is to state the same guidance in three places:

| Location | Guidance |
|---|---|
| Subagent instructions | Run the named action to show the result; its output is always renderable and must always be shown to the user |
| The action's description | The same guidance |
| The output parameter's description | The same guidance |

This raises consistency, but it is still a request to the model, not a guarantee.

**Mitigation 2: Make it deterministic.** The structural fix is to take the decision away from the model:

- **Run the action deterministically.** If the result must be shown whenever a condition is met, run the action every time that condition holds, instead of exposing it as an optional tool.
- **Bind the action to a response format.** Winter '27 lets Agent Script bind a specific action's output to a fixed response format for a given connection, so the platform renders it directly instead of asking the model to choose. Salesforce Engineering describes this as the path to **deterministic rendering** for critical UI such as forms and compliance disclosures.

The general lesson is the same as in the subagent design post: **if something must happen every time, it does not belong to the model's discretion.**

### 8.2 The Component Overwrites the Agent's Text

**Symptom.** The agent began writing its response, and then the custom component appeared and **replaced the text**. The explanation the agent had been writing disappeared, and only the component remained.

**What the documentation shows.** I could not find an official article describing this behavior. In Salesforce's own Agent Script recipe, text and component **coexist**: the agent says it is submitting the request, the confirmation card renders, and the agent follows up with the case number in text. So the overwrite is not the intended design, and the causes below are hypotheses to verify in your own org.

| Suspected cause | What to check |
|---|---|
| **The output is hidden from the agent's context** | If the displayable output is excluded from the model's context, the agent has nothing to say about the result after the component renders. The recipe keeps the output available to the agent so it can write a follow-up message. |
| **The action is configured to show its output and end the turn** | Winter '27 adds an option that sends structured output to the client and ends the turn. With it, no text follows the component by design. |
| **Streaming text is replaced by the final response** | Text streamed during the turn may be replaced when the displayable output becomes the final response. Winter '27 adds per-agent runtime settings, including streaming, which are worth testing. |
| **Testing in Draft** | Salesforce notes that the renderer card does not appear in the Builder preview while the agent is in Draft. Preview behavior can differ from the activated agent, so verify in the real channel. |

**The robust design answer.** Do not let critical information depend on text that might be replaced. If the user must see an explanation, a status message, or a next step, **include it as a field in the action's output and display it inside the component**. The renderer then carries both the data and its explanation, and nothing is lost if the surrounding text is not shown.

If the overwrite still reproduces, document the steps and raise a case with Salesforce Support. Behavior that is not covered by documentation is exactly what support cases are for.

---

## 9. Where This Is Heading

Custom Lightning types are the foundation of Salesforce's **Headless Experience Layer (HXL)**, announced at TDX 2026, which aims to bring agent UI to more surfaces.

- **HXL widgets (Beta)** are a declarative, output-only alternative: a renderer defined in JSON rather than an LWC, designed to work across Salesforce apps and third-party platforms through the Model Context Protocol.
- **Winter '27** shows an Apex action whose output is typed with a custom Lightning type and rendered as an HXL widget in the Agentforce Builder preview.
- **Structured outputs** in Prompt Builder and Flows use object-based Lightning types, so the same type system now spans generation and automation, not only agents.
- **Deterministic rendering** is becoming a first-class design option, which directly addresses the inconsistency described in the field notes above.

The direction is clear: one typed definition of the data, rendered predictably wherever the agent appears.

---

## Anti-Patterns

- Using custom UI for simple text answers.
- Putting business rules or extra data fetching in the LWC.
- Trusting editor validation without validating again in Apex.
- Designing only for desktop and relying on the chat fallback.
- Assuming the UI works because the agent did not report an error.
- Displaying a rich card while giving the model poorly described output.
- Leaving critical UI to the model's choice when it must appear every time.
- Putting essential information only in surrounding text that the component may replace.
- Judging rendering behavior from the Draft preview alone.

## Implementation Checklist

- [ ] The type removes real friction for the user.
- [ ] The data shape lives in Apex; the LWC handles presentation only.
- [ ] Inputs are validated again in the action.
- [ ] Input and output flags are set correctly on the action parameters.
- [ ] Instructions direct the agent to collect input through the UI.
- [ ] Names are aligned across agent, bundle, Apex, LWC, and instructions.
- [ ] Each target channel has its own configuration and has been tested.
- [ ] Lists use a collection renderer rather than repeated single renderers.
- [ ] UI that must always appear is rendered deterministically, not left to the model.
- [ ] Essential messages are part of the output and displayed inside the component.
- [ ] Rendering is verified on the activated agent in each real channel.

---

## Conclusion

Custom Lightning types turn an action from a text exchange into an interface. The architecture is simple once the roles are clear: Apex defines the shape, the bundle maps it to components per channel, and the LWC presents it. The harder part is reliability. Configuration alignment prevents silent fallbacks, but consistent display requires taking critical rendering decisions away from the model, and resilient design means the component itself carries everything the user needs.

In the next post, we turn to trust: the **Einstein Trust Layer and guardrails**, including data masking, toxicity detection, audit trails, and how permissions shape what an agent can see and do.

---

### References

- Salesforce Developers Blog: [Use Custom Lightning Types in Agent Script for Rich Agent UI](https://developer.salesforce.com/blogs/2026/05/use-custom-lightning-types-in-agent-script-for-rich-agent-ui)
- Salesforce Developers: [Get Started with Lightning Types](https://developer.salesforce.com/docs/platform/lightning-types/guide/lightning-types.html)
- Salesforce Developers: [Core Concepts of Custom Lightning Types](https://developer.salesforce.com/docs/platform/lightning-types/guide/lightning-types-core.html)
- Salesforce Developers: [Lightning Type UI Configuration](https://developer.salesforce.com/docs/platform/lightning-types/guide/lightning-types-ui-config.html)
- Salesforce Developers: [Agent Script Recipes: Custom Lightning Types](https://developer.salesforce.com/sample-apps/agent-script-recipes/action-configuration/custom-lightning-types)
- Salesforce Help: [Custom Lightning Types Not Rendering Consistently in the Agent](https://help.salesforce.com/s/articleView?id=005387411&language=en_US&type=1)
- Salesforce Engineering (summary on daily.dev): [Agentforce Deterministic Rendering for AI Agent UX](https://daily.dev/posts/agentforce-deterministic-rendering-for-ai-agent-ux-yl0dnxprz)
- Salesforce Developers: [The Salesforce Developer's Guide to the Winter '27 Release](https://developer.salesforce.com/blogs/2026/10/developers-guide-to-the-winter-27-release)
