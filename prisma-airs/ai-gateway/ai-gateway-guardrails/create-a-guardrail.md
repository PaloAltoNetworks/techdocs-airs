---
description: Create a Basic or PRO guardrail in AI Gateway to inspect LLM requests and responses for sensitive data, prompt injection, or policy violations.
source_url: https://docs.paloaltonetworks.com/prisma-airs/ai-gateway/ai-gateway-guardrails/create-a-guardrail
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

# Create a Guardrail

<a href="https://docs.paloaltonetworks.com/content/dam/techdocs/en_US/pdf/prisma-airs/ai-gateway.pdf" class="button secondary" data-icon="file-pdf">Download PDF</a>

{% columns %}
{% column width="50%" %}
<img src="../../.gitbook/assets/integration-gears.svg" alt="" data-size="line"> **Where Can I Use This?**

* Prisma AIRS AI Gateway (Americas region)
{% endcolumn %}

{% column width="50%" %}
<img src="../../.gitbook/assets/approved-check.svg" alt="" data-size="line"> **What Do I Need?**

<i class="fa-clone">:clone:</i> AI Gateway activated

<i class="fa-clone">:clone:</i> A routing configuration to attach the guardrail to
{% endcolumn %}
{% endcolumns %}

Guardrails are created in Strata Cloud Manager and assigned a `pg-` prefixed ID. After creation, you reference the guardrail in a routing configuration's `before_request_hooks` or `after_request_hooks` array. This procedure covers Basic and PRO guardrails. For the Prisma AIRS Partner guardrail, see [Configure the Prisma AIRS Guardrail](configure-ai-runtime-api-guardrail.md).

{% stepper %}
{% step %}
In Strata Cloud Manager, select **Security Services** > **Policies & Profiles** > **Guardrails** and click **Add Guardrail**.
{% endstep %}

{% step %}
In **Guardrail Name**, enter a descriptive name.
{% endstep %}

{% step %}
For **Guardrail Type**, choose **Basic** or **PRO**.
{% endstep %}

{% step %}
Select the checks you want to enable for this guardrail.

For a PRO guardrail, available checks include **No PII**, **Content Moderation**, and **Topic Control**. For No PII, you can choose whether violations result in a deny action or in redaction of the detected values.
{% endstep %}

{% step %}
In the **Actions** tab, for **On Failure**, choose **Deny** to block the request when the guardrail fires, or choose **Log Only** to allow the traffic and record the violation without blocking.
{% endstep %}

{% step %}
Click **Save** and note the `pg-` prefixed ID shown in the guardrail list.
{% endstep %}

{% step %}
Add the guardrail to a routing configuration by editing the configuration's JSON and adding the guardrail ID to `before_request_hooks` (to inspect requests before they reach the provider) or `after_request_hooks` (to inspect responses before they reach the caller):

{% code overflow="wrap" %}
```
{
  "before_request_hooks": [
    {
      "id": "<pg_guardrail_id>"
    }
  ],
  "after_request_hooks": [
    {
      "id": "<pg_guardrail_id>"
    }
  ]
}
```
{% endcode %}
{% endstep %}

{% step %}
Click **Commit** to apply the configuration.
{% endstep %}
{% endstepper %}
