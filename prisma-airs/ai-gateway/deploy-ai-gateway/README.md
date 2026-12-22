---
description: Deploy AI Gateway in SaaS mode for fast setup with no infrastructure, or in Hybrid mode to keep LLM request and response payloads within your own.
source_url: https://docs.paloaltonetworks.com/prisma-airs/ai-gateway/deploy-ai-gateway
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

# Deploy AI Gateway

<a href="https://docs.paloaltonetworks.com/content/dam/techdocs/en_US/pdf/prisma-airs/ai-gateway.pdf" class="button secondary" data-icon="file-pdf">Download PDF</a>

{% columns %}
{% column width="50%" %}
<img src="../../.gitbook/assets/integration-gears.svg" alt="" data-size="line"> **Where Can I Use This?**

* Prisma AIRS AI Gateway (Americas region)
{% endcolumn %}

{% column width="50%" %}
<img src="../../.gitbook/assets/approved-check.svg" alt="" data-size="line"> **What Do I Need?**

<i class="fa-clone">:clone:</i> AI Gateway activated (see [Activate AI Gateway](../activate-ai-gateway.md))

<i class="fa-clone">:clone:</i> Strata Cloud Manager access

<i class="fa-clone">:clone:</i> **Hybrid only:** Kubernetes cluster with Helm installed
{% endcolumn %}
{% endcolumns %}

After activation, AI Gateway can be deployed in two modes. In **SaaS** mode, Palo Alto Networks hosts the gateway data plane; your developers point their applications at the AI Gateway endpoint, and requests are routed to LLM providers through Palo Alto Networks infrastructure. In **Hybrid** mode, you host the data plane in your own Kubernetes cluster using a Helm chart downloaded from Strata Cloud Manager, so LLM payloads never leave your environment. Both modes are managed from the same Strata Cloud Manager interface, and you can run both simultaneously for different workloads.

Select the deployment mode below.

{% tabs %}
{% tab title="SaaS" %}
Enable AI Gateway in SaaS mode and create your first workspace to begin routing AI traffic through Palo Alto Networks infrastructure.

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
{% endtab %}

{% tab title="Hybrid" %}
Deploy AI Gateway in Hybrid mode to keep LLM traffic within your environment by hosting the data plane on your own Kubernetes cluster.

Hybrid deployment hosts the AI Gateway data plane on a Kubernetes cluster that you manage. LLM request and response payloads are processed within your environment and never transmitted to Palo Alto Networks. The management plane — workspace configuration, guardrail policies, and observability dashboards — continues to run in Strata Cloud Manager.

{% hint style="warning" icon="circle-minus" %}
Before you begin, ensure your Kubernetes cluster is provisioned and that Helm 3 is installed and configured to communicate with your cluster.
{% endhint %}

{% stepper %}
{% step %}
In Strata Cloud Manager, select **AI Security** > **Home**.
{% endstep %}

{% step %}
On the AI Gateway tile, click **Deploy Hybrid**.
{% endstep %}

{% step %}
In **Name**, enter a name for this Hybrid deployment instance, then click **Next**.
{% endstep %}

{% step %}
Select the workspaces to associate with this Hybrid deployment, then click **Next**.

You can associate all workspaces or select specific ones. Requests from selected workspaces will be routed through your on-premises data plane.
{% endstep %}

{% step %}
Click **Download values.yaml** to save the Helm configuration file, then click **Done**.

The `values.yaml` file contains your registration token and all configuration settings required for the Helm deployment. Keep this file secure.
{% endstep %}

{% step %}
Add the AI Gateway Helm repository:

{% code overflow="wrap" %}
```
helm repo add airs-gw https://portkey-ai.github.io/airs-gw-helm
helm repo update
```
{% endcode %}
{% endstep %}

{% step %}
Install the AI Gateway chart using the downloaded configuration file:

{% code overflow="wrap" %}
```
helm upgrade --install airs-gw airs-gw/airs-gw \
  -f ./values.yaml \
  -n airs-gw \
  --create-namespace
```
{% endcode %}
{% endstep %}

{% step %}
Verify that the gateway pods are running:

{% code overflow="wrap" %}
```
kubectl get pods -n airs-gw
```
{% endcode %}

All pods should show a status of `Running` within a few minutes of installation.
{% endstep %}

{% step %}
Confirm that the deployment shows as **Connected** in Strata Cloud Manager under **AI Security** > **AI Gateway** > **Settings**.
{% endstep %}

{% step %}
Click **Commit** to apply the configuration.

The Hybrid AI Gateway data plane is running in your Kubernetes cluster and connected to Strata Cloud Manager. LLM request and response payloads for the associated workspaces are processed within your environment.

{% hint style="success" icon="lightbulb" %}
If the deployment does not show as Connected after 10 minutes, verify that your cluster has outbound connectivity to Strata Cloud Manager and that the registration token in `values.yaml` matches the one shown in Strata Cloud Manager.
{% endhint %}
{% endstep %}
{% endstepper %}
{% endtab %}
{% endtabs %}
