---
description: Before creating and using custom target adapters, deploy the Network Channel client, enable the adapter sidecar, and create a Network Channel.
source_url: https://docs.paloaltonetworks.com/prisma-airs/ai-red-teaming/identify-ai-system-risks-with-ai-red-teaming/get-started-with-prisma-airs-ai-red-teaming/targets/custom-target-adapters/set-up-prerequisites-for-custom-target-adapters
source_modified: Nov 10, 2026
pan_tags:
  - pan:productcategory/prisma-airs
  - pan:informationtype/ai-red-teaming
  - pan:book-type/panw-blue-theme
  - pan:book-name/prisma-airs-ai-red-teaming
tags:
  - productcategory-prisma-airs
  - informationtype-ai-red-teaming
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

# Set Up Prerequisites for Custom Target Adapters

<a href="https://docs.paloaltonetworks.com/content/dam/techdocs/en_US/pdf/prisma-airs/ai-red-teaming.pdf" class="button secondary" data-icon="file-pdf">Download PDF</a>

{% columns %}
{% column width="50%" %}
<img src="../../../../../.gitbook/assets/integration-gears.svg" alt="" data-size="line"> **Where Can I Use This?**

* Prisma AIRS (AI Red Teaming)
{% endcolumn %}

{% column width="50%" %}
<img src="../../../../../.gitbook/assets/approved-check.svg" alt="" data-size="line"> **What Do I Need?**

<i class="fa-clone">:clone:</i> AI Red Teaming License

<i class="fa-clone">:clone:</i> [Network Channel client](../../network-channels/README.md) v1.4.0 or later

<i class="fa-clone">:clone:</i> [Adapter sidecar enabled](set-up-prerequisites-for-custom-target-adapters.md)
{% endcolumn %}
{% endcolumns %}

Your adapter runs inside the adapter sidecar, a container bundled with the Network Channel client Helm chart. To create or activate an adapter, deploy the Network Channel Helm chart at v1.4.0 or later, enable the adapter sidecar, and create a Network Channel for the target's network.

{% stepper %}
{% step %}
Create a **[Network Channel](../../network-channels/networks-channels-management.md)** for the target's network in AI Red Teaming.

You will select this channel when you create or activate an adapter and again when you attach the adapter to a target. A channel is required to activate an adapter; it is optional when saving a draft.

{% hint style="info" icon="file-pen" %}
An active Network Channel is required to host and execute adapter code.
{% endhint %}
{% endstep %}

{% step %}
Install the `panw-network-client` Helm chart at version **v1.4.0 or later** on your cluster.

v1.4.0 is the minimum release that bundles the adapter runner. Verify that the client shows **connected** status in AI Red Teaming before proceeding.

{% hint style="info" icon="file-pen" %}
The Network Channel server enforces a minimum client version for adapter traffic. If your chart is older than v1.4.0, upgrade it before enabling the adapter sidecar.
{% endhint %}
{% endstep %}

{% step %}
Enable the adapter sidecar using one of the following methods.

1. In the chart's `values.yaml`, set `adapterSidecar.enabled` to `true`:

   ```
   adapterSidecar:
     enabled: true
   ```
2. Alternatively, pass the flag directly on the `helm upgrade` command:

   ```
   helm upgrade --install <release> <chart> --set adapterSidecar.enabled=true
   ```

   Enabling the sidecar adds the `adapter-sidecar` container listening on `localhost:8010` to the Network Channel pod and switches the client into adapter-aware mode.
{% endstep %}

{% step %}
Verify your cluster's network policy and pod security settings.

Network policy and pod hardening are your responsibility. The chart ships recommended security defaults (`readOnlyRootFilesystem`, `runAsNonRoot`, dropped capabilities). Keep these defaults unless your cluster policy requires otherwise.
{% endstep %}
{% endstepper %}
