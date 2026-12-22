---
description: Workspaces are logical containers in AI Gateway that scope LLM access, budgets, rate limits, and guardrail policies to a specific team or application.
source_url: https://docs.paloaltonetworks.com/prisma-airs/ai-gateway/ai-gateway-overview/ai-gateway-workspaces
source_modified: Fri Sep 25 06:29:14 PDT 2026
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

# AI Gateway Workspaces

<a href="https://docs.paloaltonetworks.com/content/dam/techdocs/en_US/pdf/prisma-airs/ai-gateway.pdf" class="button secondary" data-icon="file-pdf">Download PDF</a>

{% columns %}
{% column width="50%" %}
<img src="../../.gitbook/assets/integration-gears.svg" alt="" data-size="line"> **Where Can I Use This?**

* Prisma AIRS AI Gateway (Americas region)
{% endcolumn %}

{% column width="50%" %}
<img src="../../.gitbook/assets/approved-check.svg" alt="" data-size="line"> **What Do I Need?**

<i class="fa-clone">:clone:</i> Prisma AIRS license

<i class="fa-clone">:clone:</i> Strata Cloud Manager access
{% endcolumn %}
{% endcolumns %}

A workspace is AI Gateway's unit of isolation. When you create a workspace, the gateway automatically generates a **virtual key** — a scoped API credential that grants access to exactly the LLM integrations, models, and spending limits you define for that workspace. Developers include the virtual key in the `x-portkey-virtual-key` request header. Requests that arrive without a valid virtual key are rejected.

Each workspace maps to a specific use case, team, or application. For example, you might create one workspace for your engineering team's internal chat assistant, another for a customer-facing support bot, and a third for a batch processing pipeline. Each workspace can have its own:

* LLM integrations — the providers and models available to that workspace
* Budget limits — a cost-based or token-based spending cap, with a configurable reset period
* Rate limits — request-per-minute and request-per-day ceilings to prevent runaway usage
* Model provisioning — an allowlist that restricts which models the workspace can call

Workspaces exist within an organization, which corresponds to your Strata Cloud Manager tenant service group (TSG). The organization-level settings — such as LLM provider integrations — are inherited by all workspaces, but each workspace can override rate and budget limits independently.

Because all LLM traffic for a workspace passes through a single virtual key, you get unified observability: every request logged in AI Gateway records which workspace made it, which model was used, how many tokens were consumed, and what the request cost in currency (For example, dollars and cents).
