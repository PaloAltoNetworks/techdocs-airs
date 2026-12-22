---
description: Control which workspaces can access an LLM integration and set per-workspace spending and usage limits when adding or editing an integration.
source_url: https://docs.paloaltonetworks.com/prisma-airs/ai-gateway/add-llm-integration/configure-workspace-provisioning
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

# Configure Workspace Provisioning

<a href="https://docs.paloaltonetworks.com/content/dam/techdocs/en_US/pdf/prisma-airs/ai-gateway.pdf" class="button secondary" data-icon="file-pdf">Download PDF</a>

{% columns %}
{% column width="50%" %}
<img src="../../.gitbook/assets/integration-gears.svg" alt="" data-size="line"> **Where Can I Use This?**

* Prisma AIRS AI Gateway (Americas region)
{% endcolumn %}

{% column width="50%" %}
<img src="../../.gitbook/assets/approved-check.svg" alt="" data-size="line"> **What Do I Need?**

<i class="fa-clone">:clone:</i> AI Gateway activated

<i class="fa-clone">:clone:</i> At least one LLM integration in progress or saved

<i class="fa-clone">:clone:</i> Workspaces created
{% endcolumn %}
{% endcolumns %}

Workspace provisioning is the step in the LLM integration workflow where you decide which workspaces can use the integration and configure per-workspace limits. You can provision an integration to all workspaces or to a specific subset. Each provisioned workspace gets its own budget and rate limit settings for that integration, independent of other workspaces. When you create a workspace, AI Gateway automatically generates a virtual key for it.

{% stepper %}
{% step %}
During LLM integration setup (or when editing an existing integration), select the **Workspace Provisioning** tab or section.
{% endstep %}

{% step %}
For **Provision To**, choose whether to provision this integration to **All Workspaces** or **Specific Workspaces**.
{% endstep %}

{% step %}
If you chose **Specific Workspaces**, select each workspace that should have access to this integration.
{% endstep %}

{% step %}
For each selected workspace, configure budget limits as described in [Configure Budget Limits](configure-budget-limits.md).
{% endstep %}

{% step %}
For each selected workspace, configure rate limits as described in [Configure Rate Limits](configure-rate-limits.md).
{% endstep %}

{% step %}
Configure model provisioning as described in [Configure Model Provisioning](configure-model-provisioning.md).
{% endstep %}

{% step %}
Click **Create Integration** (for a new integration) or **Save** (for an existing integration).
{% endstep %}

{% step %}
Click **Commit** to apply the configuration.
{% endstep %}
{% endstepper %}
