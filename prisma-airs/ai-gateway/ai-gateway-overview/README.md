---
description: Prisma AIRS AI Gateway gives you centralized control, security, and observability over every AI request your teams and applications make to LLMs.
source_url: https://docs.paloaltonetworks.com/prisma-airs/ai-gateway/ai-gateway-overview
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

# AI Gateway Overview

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

Prisma® AIRS™ AI Gateway sits between your users and applications and every large language model (LLM) provider they call. Without a gateway, AI traffic flows directly to providers with no visibility, no access controls, and no way to enforce consistent security policy. AI Gateway solves this by acting as a single proxy through which all LLM requests pass, giving you a complete record of what was asked, who asked it, what the model returned, and what it cost.

AI Gateway connects to more than 1,600 LLMs across 50 or more providers — including OpenAI, Anthropic, Google, AWS Bedrock, Azure OpenAI, Mistral, Cohere, and self-hosted models — through a single API endpoint. Your developers send requests to AI Gateway using the standard OpenAI API format, and the gateway routes each request to the correct provider. Switching providers or adding fallback models requires no application code changes.

The gateway is built on [workspaces](ai-gateway-workspaces.md), which are logical containers that let you manage LLM access, budgets, rate limits, and guardrail policies per team or application. Each workspace issues a virtual key — a scoped credential that controls which LLMs the workspace can reach and how much it can spend. Guardrails run inline on every request and response, blocking prompt injection attempts, detecting sensitive data, and enforcing topic restrictions before traffic reaches the provider or your users.

AI Gateway is available in two deployment models: **SaaS**, where Palo Alto Networks hosts the gateway data plane on your behalf, and **Hybrid**, where you host the data plane in your own Kubernetes cluster so that request and response payloads never leave your environment. Both models are managed from Strata Cloud Manager. For details on choosing a model, see [AI Gateway Deployment Models](ai-gateway-deployment-models.md).
