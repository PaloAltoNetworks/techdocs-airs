---
description: Set per-workspace request-per-minute and request-per-day ceilings on an LLM integration to prevent runaway usage and ensure equitable access across teams.
source_url: https://docs.paloaltonetworks.com/prisma-airs/ai-gateway/add-llm-integration/configure-rate-limits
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

# Configure Rate Limits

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

Rate limits control the volume of requests a workspace can make to an LLM integration within a given time window. They protect against application bugs or unexpected traffic spikes that could exhaust your LLM provider quota or drive unexpected costs. Rate limits apply to the number of API calls, not to token consumption — use budget limits to cap spending. When a workspace exceeds a rate limit, AI Gateway returns HTTP 429.

{% stepper %}
{% step %}
During LLM integration setup, select the workspace row for which you want to set rate limits.
{% endstep %}

{% step %}
In **Requests Per Minute**, enter the maximum number of API requests allowed per minute for this workspace on this integration.

Leave blank to apply no per-minute limit. The provider's own rate limit still applies.
{% endstep %}

{% step %}
In **Requests Per Day**, enter the maximum number of API requests allowed per calendar day (UTC) for this workspace.

Leave blank to apply no daily limit. The daily counter resets at 00:00 UTC.
{% endstep %}

{% step %}
Repeat for each workspace that requires a rate limit.

When a workspace reaches its request-per-minute limit, AI Gateway immediately returns HTTP 429 (Too Many Requests) for subsequent requests until the minute window expires. When a workspace reaches its daily request limit, HTTP 429 is returned for the remainder of that calendar day. Rate limit events are recorded in the observability logs.
{% endstep %}
{% endstepper %}
