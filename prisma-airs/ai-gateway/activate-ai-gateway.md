---
description: Create an AI Gateway deployment profile in Strata Cloud Manager and activate the AI Gateway service to begin routing AI traffic.
source_url: https://docs.paloaltonetworks.com/prisma-airs/ai-gateway/activate-ai-gateway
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

# Activate AI Gateway

<a href="https://docs.paloaltonetworks.com/content/dam/techdocs/en_US/pdf/prisma-airs/ai-gateway.pdf" class="button secondary" data-icon="file-pdf">Download PDF</a>

{% columns %}
{% column width="50%" %}
<img src="../.gitbook/assets/integration-gears.svg" alt="" data-size="line"> **Where Can I Use This?**

* Prisma AIRS AI Gateway (Americas region)
{% endcolumn %}

{% column width="50%" %}
<img src="../.gitbook/assets/approved-check.svg" alt="" data-size="line"> **What Do I Need?**

<i class="fa-clone">:clone:</i> Prisma AIRS license with Software NGFW credits

<i class="fa-clone">:clone:</i> Strata Cloud Manager access
{% endcolumn %}
{% endcolumns %}

Before you can deploy and use AI Gateway, you create a deployment profile that links the service to your Strata Cloud Manager tenant. The deployment profile generates a registration token that the gateway data plane uses to authenticate to the management plane. After activation, AI Gateway is licensed using Software NGFW flex credits, where 1 token equals 4 characters of LLM input or output. Tokens are then converted to flex credits based on applicable conversion rates.

{% stepper %}
{% step %}
In Strata Cloud Manager, select **AI Security** > **Home**.
{% endstep %}

{% step %}
On the AI Gateway tile, click **Get Started**.
{% endstep %}

{% step %}
Click **Create Deployment Profile**.
{% endstep %}

{% step %}
In **Deployment Profile Name**, enter a descriptive name for this profile, then click **Next**.
{% endstep %}

{% step %}
Review the summary and click **Save**.

Strata Cloud Manager creates the deployment profile and returns you to the AI Gateway home page.
{% endstep %}

{% step %}
On the AI Gateway tile, click **Activate**.
{% endstep %}

{% step %}
Select your deployment profile from the list and click **Activate**.

The AI Gateway service is activated. The tile status changes to **Active**.
{% endstep %}

{% step %}
Click **Commit** to apply the configuration.

AI Gateway is activated for your tenant. The SaaS deployment model is enabled by default.
{% endstep %}
{% endstepper %}
