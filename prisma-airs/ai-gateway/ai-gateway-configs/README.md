---
description: Gateway routing configurations are JSON policy objects that control how AI Gateway routes, retries, caches, and load-balances LLM requests.
source_url: https://docs.paloaltonetworks.com/ai-runtime-security/administration/configure-ai-gateway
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

# AI Gateway Routing Configurations

<a href="https://docs.paloaltonetworks.com/content/dam/techdocs/en_US/pdf/prisma-airs/ai-gateway.pdf" class="button secondary" data-icon="file-pdf">Download PDF</a>

{% columns %}
{% column width="50%" %}
<img src="../../.gitbook/assets/integration-gears.svg" alt="" data-size="line"> **Where Can I Use This?**

* Prisma AIRS AI Gateway (Americas region)
{% endcolumn %}

{% column width="50%" %}
<img src="../../.gitbook/assets/approved-check.svg" alt="" data-size="line"> **What Do I Need?**

<i class="fa-clone">:clone:</i> AI Gateway activated

<i class="fa-clone">:clone:</i> At least one LLM integration configured
{% endcolumn %}
{% endcolumns %}

A routing configuration (config) is a saved JSON object that tells AI Gateway how to handle a request beyond simple forwarding. Configs are created in Strata Cloud Manager under Policies & Profiles → Configuration and are referenced in API requests by a `pc-` prefixed identifier. Once created, a config is synced to the gateway data plane every 30 seconds.

Configs support the following capabilities:

AI Gateway configuration capabilities

<table>
<thead><tr><th width="255">Capability</th><th width="511">Description</th></tr></thead>
<tbody>
<tr><td><strong>Load balancing</strong></td><td>Distributes requests across multiple LLM targets using weighted routing. Useful for spreading traffic across providers or model versions.</td></tr>
<tr><td><strong>Fallback</strong></td><td>Tries alternative targets in priority order if the primary target returns an error. Supported error conditions include HTTP 429, 500, 502, 503, and 504.</td></tr>
<tr><td><strong>Retry</strong></td><td>Automatically retries failed requests up to 3 times before returning an error to the caller.</td></tr>
<tr><td><strong>Simple cache</strong></td><td>Returns cached responses for semantically identical requests, reducing latency and provider costs for repeated queries.</td></tr>
<tr><td><strong>Semantic cache</strong></td><td>Returns cached responses for semantically similar requests using embedding comparison, not exact-match.</td></tr>
<tr><td><strong>Conditional routing</strong></td><td>Routes requests to different targets based on request properties such as model name, user identity, or metadata values.</td></tr>
<tr><td><strong>Guardrail hooks</strong></td><td>Runs guardrails before the request is forwarded to the provider (<code>before_request_hooks</code>) or after the response is received (<code>after_request_hooks</code>).</td></tr>
</tbody>
</table>

Configs can be versioned. Each time you save a config, Strata Cloud Manager stores the previous version so you can restore it if needed. You can also attach a config to a gateway API key so every request authenticated with that key automatically uses the config, without requiring the application to reference it in the request body. To prevent applications from overriding the attached config with inline JSON, enable **Block Inline Configurations** in AI Gateway settings.

To create a config, see [Create a Gateway Routing Configuration](create-a-gateway-config.md). To apply guardrails within a config, see [AI Gateway Guardrails](../ai-gateway-guardrails/README.md).
