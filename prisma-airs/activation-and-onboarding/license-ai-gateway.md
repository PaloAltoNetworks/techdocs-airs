---
description: AI Gateway uses a consumption-based token metering model funded through Software NGFW credits, with tiered volume discounts.
source_url: https://docs.paloaltonetworks.com/prisma-airs/activation-and-onboarding/license-ai-gateway
source_modified: Sep 23, 2026
pan_tags:
  - pan:productcategory/prisma-airs
  - pan:informationtype/activation-and-onboarding
  - pan:book-type/panw-blue-theme
tags:
  - productcategory-prisma-airs
  - informationtype-activation-and-onboarding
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

# AI Gateway Metering and Licensing

<a href="https://docs.paloaltonetworks.com/content/dam/techdocs/en_US/pdf/prisma-airs/prisma-airs-activation-onboarding.pdf" class="button secondary" data-icon="file-pdf">Download PDF</a>

{% columns %}
{% column width="50%" %}
<img src="../.gitbook/assets/integration-gears.svg" alt="" data-size="line"> **Where Can I Use This?**

* AI Gateway
{% endcolumn %}

{% column width="50%" %}
<img src="../.gitbook/assets/approved-check.svg" alt="" data-size="line"> **What Do I Need?**

<i class="fa-clone">:clone:</i> Software NGFW Credits
{% endcolumn %}
{% endcolumns %}

AI Gateway employs a consumption-based metering model. All AI traffic — including MCP, LLM, and A2A payloads routed through the Gateway — is measured in `tokens`.

Token consumption calculation:

1. Prompts (request/responses) — token values returned by the LLM.
2. MCP tool calls — industry-standard conversion rate of **1 token per 4 plaintext (UTF-8) characters**.
3. A2A requests — industry-standard conversion rate of **1 token per 4 plaintext (UTF-8) characters**.

This standard applies consistently across both SaaS and Hybrid deployment environments.

In alignment with the broader Prisma AIRS portfolio, AI Gateway uses [Software NGFW credits](activate-your-software-ngfw-credits.md) for licensing. Total credit requirements are estimated based on your anticipated token usage. The model includes built-in tiered volume discounts — as you reach higher usage tiers, the cost per billion tokens decreases.

Contact your Palo Alto Networks sales representative with your expected token consumption, and your account team will calculate the exact credits needed for your deployment.
