---
description: AI Gateway Policies and Profiles let you define and enforce budget limits, rate limits, routing configurations, access policies, guardrails, and agent endpoint rules that govern every LLM request flowing through your workspace.
source_url: https://docs.paloaltonetworks.com/prisma-airs/ai-gateway/ai-gateway-policies-profiles
source_modified: Sep 25, 2026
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

# AI Gateway Policies and Profiles

<a href="https://docs.paloaltonetworks.com/content/dam/techdocs/en_US/pdf/prisma-airs/ai-gateway.pdf" class="button secondary" data-icon="file-pdf">Download PDF</a>

{% columns %}
{% column width="50%" %}
<img src="../.gitbook/assets/integration-gears.svg" alt="" data-size="line"> **Where Can I Use This?**

* Prisma AIRS AI Gateway (Americas region)
{% endcolumn %}

{% column width="50%" %}
<img src="../.gitbook/assets/approved-check.svg" alt="" data-size="line"> **What Do I Need?**

<i class="fa-clone">:clone:</i> AI Gateway activated

<i class="fa-clone">:clone:</i> At least one LLM integration and workspace configured
{% endcolumn %}
{% endcolumns %}

[AI Gateway Policies and Profiles](https://docs.gw.prismaairs.com/docs/aigw/product/policies/budget-limits) enforce central control over your AI traffic by applying rate limits, cost caps, routing logic, and guardrails directly at the workspace or API key level. Managed in Strata Cloud Manager under **AI Security** > **AI Gateway** > **Policies & Profiles**, these rules take effect on every request automatically—with zero code changes required.

The Policies & Profiles section has six tabs:

* **Budget Limits** — Financial guardrails that cap spending per workspace. You can set cost-based limits (in USD) or token-based limits (maximum tokens consumed). When the limit is reached, the associated key is expired to prevent further spending. Budget limits support alert thresholds for advance notification and periodic reset options (weekly or monthly) for recurring workloads. For fine-grained control scoped per user, API key, model, provider, or metadata condition, use policy-based budget rules configured through the Admin API.
* **Rate Limits** — Velocity controls that cap how many requests a workspace can make per minute and per day. Rate limits prevent runaway usage from exhausting provider quotas and protect other workspaces from being affected by a single high-traffic consumer.
* **Configuration** — Reusable routing profiles (configs) that define how the gateway routes requests. A config can specify load balancing across multiple providers, automatic fallback to a secondary model when the primary is unavailable, response caching to reduce costs and latency, and inline content policies. Configs can be attached to an API key so that the routing profile applies to every request authenticated with that key.
* **Access Policies** — Fine-grained authorization rules that control which models, providers, and resources a workspace or API key is permitted to access. Access policies let you enforce model allow- and deny-lists at the policy level, independently of the catalog's model provisioning settings.
* **Guardrails** — Inline content policies that run on every request and response. Guardrails detect and block prompt injection attempts, identify sensitive data such as PII or credentials, enforce topic restrictions, and can invoke the Prisma AIRS AI Runtime Security inspection policy for deeper threat analysis. Guardrails execute before traffic reaches the provider and before responses reach the caller, so threats are blocked without any post-processing step.
* **Agent Endpoint** — Rules that govern AI Gateway's Agent Gateway capability. Agent endpoint policies control how autonomous agents authenticate when calling other agents or MCP servers through the gateway, and define what operations each registered agent is permitted to perform.

For complete documentation on configuring each policy type, including examples of policy-based budget rules scoped by user, model, or metadata condition, see the [AI Gateway Policies](https://docs.gw.prismaairs.com/docs/aigw/product/policies/budget-limits) documentation.
