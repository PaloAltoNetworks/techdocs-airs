---
description: Set a cost-based or token-based spending cap on a workspace's LLM integration to prevent unexpected charges and control flex credit consumption.
source_url: https://docs.paloaltonetworks.com/prisma-airs/ai-gateway/add-llm-integration/configure-budget-limits
source_modified: Fri Sep 25 06:29:14 PDT 2026
hidden: true
pan_tags:
  - pan:productcategory/prisma-airs
  - pan:informationtype/ai-gateway
  - pan:book-type/panw-blue-theme
tags:
  - productcategory-prisma-airs
  - informationtype-ai-gateway
layout:
  width: default
  title:
    visible: true
  description:
    visible: false
  tableOfContents:
    visible: true
  outline:
    visible: true
  pagination:
    visible: true
  metadata:
    visible: true
  tags:
    visible: false
  actions:
    visible: true
  anchors:
    visible: true
---

# Configure Budget Limits

<a href="https://docs.paloaltonetworks.com/content/dam/techdocs/en_US/pdf/prisma-airs/ai-gateway.pdf" class="button secondary" data-icon="file-pdf">Download PDF</a>

{% columns %}
{% column width="50%" %}
<img src="../../.gitbook/assets/integration-gears.svg" alt="" data-size="line"> **Where Can I Use This?**

* Prisma AIRS AI Gateway (Americas region)
{% endcolumn %}

{% column width="50%" %}
<img src="../../.gitbook/assets/approved-check.svg" alt="" data-size="line"> **What Do I Need?**

<i class="fa-clone">:clone:</i> AI Gateway activated

<i class="fa-clone">:clone:</i> LLM integration in progress or saved
{% endcolumn %}
{% endcolumns %}

Budget limits cap the total spending for a workspace on a specific LLM integration, either in USD cost or in token count. AI Gateway tracks consumption per request and stops routing traffic from the workspace once the limit is reached. Budget limits complement rate limits: rate limits control request velocity, while budget limits control total spending over a period. When a workspace exhausts its budget, AI Gateway returns HTTP 412 (Precondition Failed) until the budget resets or is raised.

AI Gateway tracks flex credit consumption at 1 flex credit per 4 characters of LLM input or output. When you set a token-based budget, the limit is applied to the total token count across all model calls from that workspace.

{% stepper %}
{% step %}
During LLM integration setup, select the workspace row for which you want to set a budget limit.
{% endstep %}

{% step %}
For **Budget Type**, choose **Cost (USD)** or **Tokens**.
{% endstep %}

{% step %}
In the budget amount field, enter the spending cap.

Minimum values: $1 USD for cost-based budgets, or 100 tokens for token-based budgets.
{% endstep %}

{% step %}
For **Reset Period**, choose how often the budget resets: **No Reset**, **Daily**, **Weekly**, or **Monthly**.

Daily budgets reset at 00:00 UTC. Weekly budgets reset on Monday at 00:00 UTC. Monthly budgets reset on the first day of each calendar month at 00:00 UTC. If you select **No Reset**, the budget is a lifetime cap and requests are blocked permanently once the limit is reached until you manually raise it.
{% endstep %}

{% step %}
Repeat for each workspace that requires a budget limit.

When a workspace exhausts its budget, AI Gateway returns HTTP 412 (Precondition Failed) for all subsequent requests until the budget period resets. Budget consumption and limit events are visible in the observability logs.
{% endstep %}
{% endstepper %}
