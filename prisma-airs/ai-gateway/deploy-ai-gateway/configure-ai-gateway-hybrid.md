---
description: Deploy AI Gateway in Hybrid mode to keep LLM traffic within your environment by hosting the data plane on your own Kubernetes cluster.
source_url: https://docs.paloaltonetworks.com/prisma-airs/ai-gateway/deploy-ai-gateway/configure-ai-gateway-hybrid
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

# Hybrid

<a href="https://docs.paloaltonetworks.com/content/dam/techdocs/en_US/pdf/prisma-airs/ai-gateway.pdf" class="button secondary" data-icon="file-pdf">Download PDF</a>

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
