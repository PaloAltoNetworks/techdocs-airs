---
description: View, filter, and inspect AI Gateway transaction logs to monitor LLM usage, costs, latency, and guardrail results across workspaces.
source_url: https://docs.paloaltonetworks.com/prisma-airs/ai-gateway/ai-gateway-observability/view-ai-gateway-logs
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

# View AI Gateway Logs

<a href="https://docs.paloaltonetworks.com/content/dam/techdocs/en_US/pdf/prisma-airs/ai-gateway.pdf" class="button secondary" data-icon="file-pdf">Download PDF</a>

{% columns %}
{% column width="50%" %}
<img src="../../.gitbook/assets/integration-gears.svg" alt="" data-size="line"> **Where Can I Use This?**

* Prisma AIRS AI Gateway (Americas region)
{% endcolumn %}

{% column width="50%" %}
<img src="../../.gitbook/assets/approved-check.svg" alt="" data-size="line"> **What Do I Need?**

<i class="fa-clone">:clone:</i> AI Gateway activated

<i class="fa-clone">:clone:</i> Traffic sent through at least one workspace
{% endcolumn %}
{% endcolumns %}

AI Gateway logs every transaction in Strata Cloud Manager. Each log entry records the workspace, model, provider, cost, latency, and the full request and response payloads. Logs are retained for one year. You can filter logs by workspace, model, time range, or other criteria, and you can export them for SIEM integration.

{% hint style="success" icon="lightbulb" %}
If a log entry shows metadata (workspace, model, cost) but the request/response content panel on the right is empty, the content may not have synced yet from the gateway data plane. Wait a few seconds and refresh the page.
{% endhint %}

{% stepper %}
{% step %}
In Strata Cloud Manager, select **AI Security** > **AI Gateway** > **Observability** > **Logs**.
{% endstep %}

{% step %}
Use the filter bar to narrow results by workspace, model, provider, time range, or Config Status (cache hit, guardrail result, config type applied).
{% endstep %}

{% step %}
Click a log entry to expand it.

The left panel shows metadata sourced from Strata Cloud Manager: workspace, model, provider, gateway API key used, token counts, flex credit cost, request latency, and Config Status.

The right panel shows the request and response content sourced from the gateway data plane. Select **Original** to see the request as it was sent to the provider, or **Transformed** to see the version after guardrail redaction.
{% endstep %}

{% step %}
(`Optional`) To export logs to an external SIEM or observability platform, select **AI Security** > **AI Gateway** > **Observability** > **Export Settings** and configure the OpenTelemetry endpoint.

For Hybrid deployments, you can also export logs to Amazon S3 from this screen.
{% endstep %}
{% endstepper %}
