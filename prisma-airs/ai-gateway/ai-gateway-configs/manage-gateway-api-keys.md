---
description: Create and manage AI Gateway API keys to authenticate application requests, and optionally attach a routing configuration so every request using that key.
source_url: https://docs.paloaltonetworks.com/prisma-airs/ai-gateway/ai-gateway-configs/manage-gateway-api-keys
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

# Manage Gateway API Keys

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

AI Gateway uses two types of credentials to authenticate requests: the gateway API key and the virtual key. The **gateway API key** (sent in the `x-portkey-api-key` header) authenticates the application or service making the request to AI Gateway. The **virtual key** (sent in the `x-portkey-virtual-key` header) identifies the workspace and grants access to that workspace's LLM integrations. Both headers are required for most requests.

You can optionally attach a routing [configuration](README.md) to an API key. When a config is attached, every request that uses that API key automatically applies the config's load balancing, fallback, caching, or guardrail settings, regardless of whether the request body specifies a config explicitly. This lets you enforce a standard routing policy for an application without requiring the developer to reference a config in every call.

Gateway API keys are scoped to one of three roles: organization service (`ORGANISATION_SERVICE`), workspace user (`WORKSPACE_USER`), or workspace service (`WORKSPACE_SERVICE`). Organization service keys have the broadest scope; workspace-scoped keys are limited to a single workspace.

{% stepper %}
{% step %}
In Strata Cloud Manager, select **AI Security** > **AI Gateway** > **API Keys** and click **Add API Key**.
{% endstep %}

{% step %}
In **Name**, enter a descriptive name for this key.
{% endstep %}

{% step %}
For **Key Type**, choose the scope: **Organisation Service**, **Workspace User**, or **Workspace Service**.
{% endstep %}

{% step %}
If you chose a workspace-scoped key type, select the target workspace from the **Workspace** list.
{% endstep %}

{% step %}
(`Optional`) To attach a routing configuration, select a config from the **Default Config** list.

When a config is attached, it takes effect for every request authenticated with this key. Inline configs passed in the request body are blocked when the **Block Inline Configurations** setting is enabled in AI Gateway settings.
{% endstep %}

{% step %}
Click **Save**.

The API key value is shown once and cannot be retrieved after you close the dialog. Copy it now and store it securely.
{% endstep %}

{% step %}
Click **Commit** to apply the configuration.

The gateway API key is ready. Applications send the key in the `x-portkey-api-key` header when calling the AI Gateway endpoint. Include a workspace virtual key in `x-portkey-virtual-key` to route the request to a specific workspace's LLM integrations.
{% endstep %}
{% endstepper %}
