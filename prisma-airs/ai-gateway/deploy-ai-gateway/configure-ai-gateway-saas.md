---
description: Enable AI Gateway in SaaS mode and create your first workspace to begin routing AI traffic through Palo Alto Networks infrastructure.
source_url: https://docs.paloaltonetworks.com/prisma-airs/ai-gateway/deploy-ai-gateway/configure-ai-gateway-saas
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

# SaaS

<a href="https://docs.paloaltonetworks.com/content/dam/techdocs/en_US/pdf/prisma-airs/ai-gateway.pdf" class="button secondary" data-icon="file-pdf">Download PDF</a>

The SaaS deployment model is enabled by default when you activate AI Gateway. Use this procedure to verify that SaaS mode is enabled and to create a workspace so your developers can start sending requests.

{% stepper %}
{% step %}
In Strata Cloud Manager, select **AI Security** > **AI Gateway** > **Settings**.
{% endstep %}

{% step %}
Verify that **Enable AI Gateway** is enabled and that the deployment type is set to **SaaS**.

If AI Gateway is not enabled, enable it and click **Save**.
{% endstep %}

{% step %}
Copy the endpoint URL displayed in the settings page.

This is the URL your developers configure in their AI applications. It uses the format `https://aigw.portkey.ai/v1/`.
{% endstep %}

{% step %}
Select **AI Security** > **AI Gateway** > **Workspaces** and click **Add Workspace**.
{% endstep %}

{% step %}
In **Workspace Name**, enter a name for the workspace, then click **Save**.

The gateway automatically generates a virtual key for the workspace. Copy the virtual key from the workspace details panel — you will need it to authenticate requests. The key is only shown once.
{% endstep %}

{% step %}
Click **Commit** to apply the configuration.

The SaaS AI Gateway is enabled and your first workspace is ready. Developers can authenticate requests by including the virtual key in the `x-portkey-virtual-key` request header when calling the AI Gateway endpoint.
{% endstep %}
{% endstepper %}
