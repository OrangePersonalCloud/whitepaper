---
description: Lead follow-up, campaign analysis, coffee preorders, and small application development.
---

# Chapter 5 · Use cases: lead management, campaign analysis, and product development

These cases show what an operator needs to provide, what the workflow can return, and how to review it. They include a published product walkthrough, a reproducible simulated campaign, and a coffee-roastery example.

## 5.1 Tasks from lead generation through delivery

| Activity | Input | Deliverable for review |
| --- | --- | --- |
| Set priorities | Current objective, budget, and data | Priorities with calculation definitions |
| Research and prepare outreach | Product information, existing leads, target sectors | Customer segments, target list, and outreach drafts |
| Follow up | Responses, needs, and next steps | CRM stages and follow-up list |
| Create campaign material | Selling points, channel rules, operating information, brand assets | Draft copy, headlines, and release checklist |
| Develop a product | Requirements, source material, and acceptance steps | Testable first build, release notes, and open issues |
| Review operating results | Spend, leads, orders, and revenue | Reproducible metrics and an idea for the next test |

In the published lead-generation walkthrough, the operator uploads a product brief, prepares research and outreach by segment, and collects responses and follow-up actions. Contact lists come from the operator or authorized sources. The operator reviews recipients and facts before sending or publishing. [OPC Product Overview, slides 6 and 10–15](https://docs.google.com/presentation/d/1giSPMHueO0u9M81ETqEdyzowF3m2lq6y-brCnZeqwk8/edit)

## 5.2 Three cases and their acceptance criteria

### Case A: An ad studio chooses what to test next

On December 2, 2026, a workspace test used simulated clients and seven days of data for two channels. The test covered a supplied lead list, campaign drafts, and channel analysis. The workspace retained manually maintained CRM stages, produced draft launch copy, and calculated cost per lead, lead-to-order conversion, and revenue ROAS from the data provided.

| Channel | Spend (CNY) | Leads | Orders | Revenue (CNY) | Cost per lead (CNY) | Lead-to-order conversion | Revenue ROAS |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| A | 1,200 | 30 | 6 | 3,600 | 40 | 20% | 3.0 |
| B | 800 | 10 | 2 | 1,600 | 80 | 20% | 2.0 |
| Combined | 2,000 | 40 | 8 | 5,200 | 50 | 20% | 2.6 |

![With simulated inputs, cost per lead is CNY 40 for Channel A, CNY 80 for B, and CNY 50 overall](../.gitbook/assets/opc-2026/en/channel-cpl.png)

Both channels converted 20% of leads into orders. Channel A had a lower cost per lead and a higher revenue ROAS. Channel B generated CNY 800 per order compared with CNY 600 for A. An operator can verify attribution and retest a budget change over a comparable period. Net profit also requires fulfillment, labor, and other costs.

{% hint style="info" %}
The campaign figures were simulated inputs. The test covered manually supplied leads, draft ad copy, and analysis of supplied data. Live lead discovery, the requested poster dimensions, and automated ad account monitoring require separate validation.
{% endhint %}

### Case B: A coffee roastery plans production from preorders

In Nathan McArthur's published example, customers select products and pickup windows on a preorder page. The owner compares demand, inventory, and roasting capacity to plan batches, add stock, or close a full slot. Acceptance checks can confirm the promise sent to the customer, the order against actual inventory, and the fulfillment record. [Coffee roastery video](https://library.orangepilotcrew.com/en/#nathan)

### Case C: An independent operator develops a small selection app

The product deck shows an apparel selection app. The operator identifies the sizing and use information customers need, defines the first release, and splits interface, content, and code into reviewable work. Changes are checked in independent worktrees before integration. The example includes a testable build, release notes, and a feedback channel. Completion rates, feedback, and revision costs can inform whether to continue. [OPC Product Overview, slides 13 and 16–20](https://docs.google.com/presentation/d/1giSPMHueO0u9M81ETqEdyzowF3m2lq6y-brCnZeqwk8/edit)

<details>

<summary>Copy an acceptance checklist before assigning a task</summary>

- Objective: one decision and a time period.
- Inputs: materials, responsible people, sources, fields, and permissions.
- Deliverable: file format, required fields, deadline, and delivery location.
- Review: calculation definitions, human reviewer, and release conditions.
- Follow-up: actual usage, delivery quality, customer feedback, and the next action.

</details>
