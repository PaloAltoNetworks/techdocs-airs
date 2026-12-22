---
description: Integrate AI Runtime Security API Intercept with AI Gateway as a Partner guardrail to apply deep LLM security inspection to all gateway traffic.
source_url: https://docs.paloaltonetworks.com/prisma-airs/ai-gateway/ai-gateway-guardrails/configure-ai-runtime-api-guardrail
source_modified: Sep 25, 2026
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

# Configure the Prisma AIRS Guardrail

<a href="https://docs.paloaltonetworks.com/content/dam/techdocs/en_US/pdf/prisma-airs/ai-gateway.pdf" class="button secondary" data-icon="file-pdf">Download PDF</a>

{% columns %}
{% column width="50%" %}
<img src="../../.gitbook/assets/integration-gears.svg" alt="" data-size="line"> **Where Can I Use This?**

* Prisma AIRS AI Gateway (Americas region)
{% endcolumn %}

{% column width="50%" %}
<img src="../../.gitbook/assets/approved-check.svg" alt="" data-size="line"> **What Do I Need?**

<i class="fa-clone">:clone:</i> AI Gateway activated

<i class="fa-clone">:clone:</i> AI Runtime Security (API Intercept) activated with a deployment profile

<i class="fa-clone">:clone:</i> A routing configuration to attach the guardrail to
{% endcolumn %}
{% endcolumns %}

The Prisma AIRS guardrail connects AI Gateway to the Prisma AIRS AI Runtime Security API Intercept service. When the guardrail fires, AI Gateway forwards the request payload to API Intercept for deep inspection — including detection of prompt injection, sensitive data exfiltration, and custom threat signatures — before forwarding the request to the LLM provider. This integration requires a deployed AI Runtime Security profile and an API key generated from that profile.

Configuration has three phases: (1) create the AI Runtime Security deployment profile and generate an API key, (2) register the provider integration in AI Gateway Admin Settings, and (3) create the Partner guardrail and attach it to a routing configuration.

{% stepper %}
{% step %}
Create an AI Runtime Security (API Intercept) deployment profile.

If you have not already done so, create a deployment profile for AI Runtime Security in Strata Cloud Manager and generate an API key for it. Record the API key and the deployment endpoint URL — you need both in the following steps.
{% endstep %}

{% step %}
In Strata Cloud Manager, select **AI Security** > **AI Gateway** > **Admin Settings** > **Plugins**.
{% endstep %}

{% step %}
On the **PANW Prisma AIRS** plugin tile, click **Configure**.
{% endstep %}

{% step %}
In **API Endpoint**, enter the AI Runtime Security API Intercept endpoint URL from your deployment profile.
{% endstep %}

{% step %}
In **API Key**, enter the API key generated from the AI Runtime Security deployment profile.
{% endstep %}

{% step %}
Click **Save**.

{% hint style="success" icon="lightbulb" %}
If this step returns HTTP 401, verify that the API key matches the one in your AI Runtime Security deployment profile. If it returns HTTP 400, check for typos in the API endpoint URL — the value is not validated at save time.
{% endhint %}
{% endstep %}

{% step %}
Select **Security Services** > **Policies & Profiles** > **Guardrails** and click **Add Guardrail**.
{% endstep %}

{% step %}
For **Guardrail Type**, choose **Partner**, then select **PANW Prisma AIRS Guardrail** from the provider list.
{% endstep %}

{% step %}
Configure the guardrail's security profile settings and action (Deny or Log Only), then click **Save**.

Note the `pg-` prefixed ID assigned to the guardrail.
{% endstep %}

{% step %}
Add the guardrail to a routing configuration's `before_request_hooks` array using its `pg-` ID. See [Create a Guardrail](create-a-guardrail.md) for the JSON format.
{% endstep %}

{% step %}
Click **Commit** to apply the configuration.
{% endstep %}
{% endstepper %}
