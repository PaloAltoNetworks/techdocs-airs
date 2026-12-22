---
description: Create a routing configuration in Strata Cloud Manager to control load balancing, fallback, caching, retry, and guardrail behavior for AI Gateway requests.
source_url: https://docs.paloaltonetworks.com/prisma-airs/ai-gateway/ai-gateway-configs/create-a-gateway-config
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

# Create a Gateway Routing Configuration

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

Gateway routing configurations are JSON objects that define how AI Gateway routes, retries, caches, and applies guardrails to LLM requests. After you create a config, it is assigned a `pc-` prefixed identifier and synced to the gateway data plane within 30 seconds. Applications reference the config in requests using the `config` field in the request body, or by using a gateway API key that has the config attached. For an overview of what configs can do, see [AI Gateway Routing Configurations](README.md).

{% stepper %}
{% step %}
In Strata Cloud Manager, select **Security Services** > **Policies & Profiles** > **Configuration** and click **Add Configuration**.
{% endstep %}

{% step %}
In **Configuration Name**, enter a descriptive name.
{% endstep %}

{% step %}
In the JSON editor, enter the configuration object.

The following example creates a load-balanced config that distributes requests evenly between two targets and retries on failure:

{% code overflow="wrap" %}
```
{
  "strategy": {
    "mode": "loadbalance"
  },
  "targets": [
    {
      "virtualKey": "<workspace_virtual_key_1>",
      "weight": 50
    },
    {
      "virtualKey": "<workspace_virtual_key_2>",
      "weight": 50
    }
  ],
  "retry": {
    "attempts": 3,
    "onStatusCodes": [
      429,
      500,
      502,
      503
    ]
  }
}
```
{% endcode %}

To add guardrails, include a `before_request_hooks` or `after_request_hooks` array referencing guardrail IDs. Guardrail IDs use a `pg-` prefix; you create these in [Create a Guardrail](../ai-gateway-guardrails/create-a-guardrail.md).
{% endstep %}

{% step %}
Click **Save**.

The config is assigned a `pc-` prefixed ID visible in the configuration list. The gateway syncs the new config within 30 seconds; wait at least one minute before testing.
{% endstep %}

{% step %}
(`Optional`) To attach this config to a gateway API key so that it applies automatically to all requests using that key, edit the key and select this config from the **Default Config** list. See [Manage Gateway API Keys](manage-gateway-api-keys.md).
{% endstep %}

{% step %}
Click **Commit** to apply the configuration.

{% hint style="success" icon="lightbulb" %}
To restore a previous version, select the config in the configuration list, click **Version History**, and click **Restore** next to the version you want to roll back to.
{% endhint %}
{% endstep %}
{% endstepper %}
