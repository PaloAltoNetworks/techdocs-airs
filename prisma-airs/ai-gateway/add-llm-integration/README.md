---
description: Add a large language model provider integration in AI Gateway so workspaces can route requests to that provider's models.
source_url: https://docs.paloaltonetworks.com/prisma-airs/ai-gateway/add-llm-integration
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

# Add an LLM Integration

<a href="https://docs.paloaltonetworks.com/content/dam/techdocs/en_US/pdf/prisma-airs/ai-gateway.pdf" class="button secondary" data-icon="file-pdf">Download PDF</a>

{% columns %}
{% column width="50%" %}
<img src="../../.gitbook/assets/integration-gears.svg" alt="" data-size="line"> **Where Can I Use This?**

* Prisma AIRS AI Gateway (Americas region)
{% endcolumn %}

{% column width="50%" %}
<img src="../../.gitbook/assets/approved-check.svg" alt="" data-size="line"> **What Do I Need?**

<i class="fa-clone">:clone:</i> AI Gateway activated

<i class="fa-clone">:clone:</i> API key from the LLM provider

<i class="fa-clone">:clone:</i> Strata Cloud Manager access
{% endcolumn %}
{% endcolumns %}

An LLM integration connects AI Gateway to a specific provider (such as OpenAI, Anthropic, AWS Bedrock, or Google Gemini) using the provider's API key. After you create an integration, you can provision it to specific workspaces, set budget and rate limits, and control which models are available. Provider API keys are encrypted at rest and are not retrievable after they are saved. For private or self-hosted models, use the custom endpoint option.

{% stepper %}
{% step %}
In Strata Cloud Manager, select **AI Security** > **AI Gateway** > **LLM Integrations** and click **Add Integration**.
{% endstep %}

{% step %}
Select your LLM provider from the list, or select **Custom** for a private or self-hosted model.
{% endstep %}

{% step %}
In **Integration Name**, enter a unique name for this integration.

Use a descriptive name that identifies the provider and intended use, for example, `openai-prod` or `bedrock-us-east`. The slug generated from this name is used in API requests to reference the integration.
{% endstep %}

{% step %}
In **API Key**, enter the API key from your LLM provider.

The key is encrypted at rest immediately after you save. You cannot retrieve the value after saving — if you need to rotate the key, edit the integration and enter the new key.
{% endstep %}

{% step %}
(`Optional`) For providers that support additional authentication or regional routing, complete any additional fields displayed on the form, such as **Resource Name** or **API Version** for Azure OpenAI, or **Region** for AWS Bedrock.
{% endstep %}

{% step %}
(`Optional`) For a custom endpoint, enter the base URL in **Custom Host** and add any required headers in the **Custom Headers** section.
{% endstep %}

{% step %}
(`Optional`) To adjust how AI Gateway calculates flex credit consumption for this integration, set a **Pricing Multiplier**.

The multiplier applies a scaling factor to the token-to-credit conversion. A value of `1.0` uses the standard rate (1 flex credit = 4 characters). Enter a value less than 1 to apply a discount, or greater than 1 to apply a surcharge.
{% endstep %}

{% step %}
Click **Next** to proceed to workspace provisioning.

Workspace provisioning controls which workspaces can use this integration and sets per-workspace budget and rate limits. Continue with the steps in [Configure Workspace Provisioning](configure-workspace-provisioning.md), [Configure Rate Limits](configure-rate-limits.md), [Configure Budget Limits](configure-budget-limits.md), and [Configure Model Provisioning](configure-model-provisioning.md) before clicking **Create Integration**.
{% endstep %}

{% step %}
Click **Create Integration**.
{% endstep %}

{% step %}
Click **Commit** to apply the configuration.
{% endstep %}
{% endstepper %}
