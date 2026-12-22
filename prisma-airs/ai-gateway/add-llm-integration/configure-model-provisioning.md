---
description: Define which LLM models a workspace can access within an integration, and set a fallback model for when the primary model is unavailable.
source_url: https://docs.paloaltonetworks.com/prisma-airs/ai-gateway/add-llm-integration/configure-model-provisioning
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

# Configure Model Provisioning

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

Model provisioning controls the allowlist of models a workspace can call within a given LLM integration. By default, all models available from the provider are accessible. You can restrict a workspace to a specific set of models to enforce governance requirements, reduce cost variance, or prevent the use of deprecated or experimental models. You can also designate a fallback model that AI Gateway uses automatically when the primary model returns a 429 or 503 from the provider.

{% stepper %}
{% step %}
During LLM integration setup, select the workspace row for which you want to configure model provisioning and click **Model Provisioning**.
{% endstep %}

{% step %}
For **Model Access**, choose **All Models** to allow access to every model the provider offers, or choose **Specific Models** to create an allowlist.
{% endstep %}

{% step %}
If you chose **Specific Models**, select each model to include in the allowlist.

Requests from this workspace for any model not in the allowlist are rejected by AI Gateway before they reach the provider.
{% endstep %}

{% step %}
(`Optional`) To set a fallback model, select a model from the **Fallback Model** list.

The fallback model is used when the primary model requested in the API call returns a provider-side rate limit (HTTP 429) or service unavailability (HTTP 503). The fallback can be any model available on this integration, including models not in the allowlist.
{% endstep %}

{% step %}
(`Optional`) To adjust the pricing used for flex credit calculation on a specific model, click **Set Price** next to the model and enter the input and output token prices in USD per million tokens.
{% endstep %}
{% endstepper %}
