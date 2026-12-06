---
description: From dashboard priorities through AI task coordination to company memory.
---

# Chapter 4 · OPC Workspace: dashboard, lead AI agent, and company memory

Operators put their goals and source material in OPC Workspace. The lead AI agent assigns work across research, growth, sales, operations, strategy, and product. Each run has tasks, deliverables, and usage records. The operator reviews the result, requests revisions, and decides what to do next. [OPC Product Overview, slides 5–15](https://docs.google.com/presentation/d/1giSPMHueO0u9M81ETqEdyzowF3m2lq6y-brCnZeqwk8/edit)

## 4.1 Why a single operator still needs a team

Acquiring a customer can involve market research, campaign materials, outreach, and follow-up. Each stage relies on the same customer context. When roles share it, sales can build on research and use the latest customer response in the next draft. The operator retains responsibility for progress, budget, priorities, and approval.

## 4.2 Measure business activity and delivery separately

For business outcomes, track customer stages and the channels that merit another test. For delivery, record who completed each task and whether the output was usable on time. Customer stages and channel metrics inform operating decisions. Task counts and credits show work and resource use. Together they help pinpoint a problem with data, execution, or the initial assumption.

## 4.3 Three ways to organize a small team

| Setup | Responsibilities | Suitable work |
| --- | --- | --- |
| One operator, one task | The operator reviews one assigned AI output | Weekly reports, interviews, campaign drafts |
| One operator, multiple AI roles | The lead agent coordinates roles while the operator approves decisions | Lead generation plans, campaigns, prototypes |
| A small team sharing a project | Staff provide context and review, and AI roles handle research, analysis, and execution | Complex campaigns and ongoing business tools |

## 4.4 Dashboard, task coordination, and company memory

![The lead AI agent coordinates research, strategy, growth, sales, operations, and product](../.gitbook/assets/opc-2026/en/role-tree.png)

{% tabs %}
{% tab title="Dashboard" %}

Compare task progress, customer feedback, and available business data. For an ad decision, confirm the period, attribution, and coverage before reviewing spend, leads, orders, and revenue.

{% endtab %}
{% tab title="Task coordination" %}

Provide the objective and materials so the lead AI agent can assign roles and define deliverables. Check the task instructions and credit budget before running it. Review the resulting report, outreach draft, or application build against the agreed criteria.

{% endtab %}
{% tab title="Company memory" %}

Retain approved context, conversations, deliverables, and feedback for future work. Label earlier versions, external sources, and information awaiting confirmation so the next assignment uses the right material.

{% endtab %}
{% endtabs %}

## 4.5 From a business decision to an accepted result

```mermaid
flowchart TD
    A["Operator supplies objective, data, and criteria"] --> B["Review data and priorities in the dashboard"]
    B --> C["Lead AI agent assigns roles and tasks"]
    C --> D["Roles execute and combine deliverables"]
    D --> E{"Operator review"}
    E -->|"Needs more input or revision"| C
    E -->|"Accept"| F["Save context, output, and feedback in company memory"]
    F --> B
```

Personal cloud supports delivery, and the marketplace provides a place to select tasks and apps. The published development example takes a requirement through worktree collaboration, personal-cloud delivery, and release. Available connectors, automation, and release actions depend on the workspace and its permissions. [OPC Product Overview, slides 13–23](https://docs.google.com/presentation/d/1giSPMHueO0u9M81ETqEdyzowF3m2lq6y-brCnZeqwk8/edit)

{% hint style="info" %}
Before contacting customers or releasing work, the operator approves material permissions, budget, recipients, and the deliverable version. Customer communications use reviewed materials.
{% endhint %}
