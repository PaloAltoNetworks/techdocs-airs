---
description: Harvest IP-tags from containers secured by Panorama-managed Prisma AIRS AI Runtime Firewall.
source_url: https://docs.paloaltonetworks.com/prisma-airs/ai-runtime-security/airs-vm-firewall/harvest-ip-tags-for-panorama-managed-firewalls
source_modified: Nov 20, 2026
pan_tags:
  - pan:productcategory/prisma-airs
  - pan:informationtype/ai-runtime-security
  - pan:book-type/panw-blue-theme
tags:
  - productcategory-prisma-airs
  - informationtype-ai-runtime-security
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

# Harvest IP-Tags from Kubernetes Clusters Secured by Panorama Managed Prisma AIRS AI Runtime Firewall

<a href="https://docs.paloaltonetworks.com/content/dam/techdocs/en_US/pdf/prisma-airs/prisma-airs-ai-runtime-security.pdf" class="button secondary" data-icon="file-pdf">Download PDF</a>

Learn how to secure your container traffic using Panorama-managed Prisma AIRS AI Runtime Firewall. These configurations enable you to harvest IP-tags from applications running within your secured Kubernetes clusters, enhancing your overall security posture.

{% columns %}
{% column width="50%" %}
<img src="../../.gitbook/assets/integration-gears.svg" alt="" data-size="line"> **Where Can I Use This?**

* Secure Containter Traffic with Prisma AIRS AI Runtime Firewall
{% endcolumn %}

{% column width="50%" %}
<img src="../../.gitbook/assets/approved-check.svg" alt="" data-size="line"> **What Do I Need?**

<i class="fa-clone">:clone:</i> [Activate the Cloud Identity Engine](../../../identity/activation-and-onboarding/get-started-with-the-cloud-identity-engine/activate-the-cloud-identity-engine/README.md)

<i class="fa-clone">:clone:</i> [Prisma AIRS AI Runtime Firewall Deployment Profile for Panorama](ai-runtime-deployment-profile-panorama.md)

<i class="fa-clone">:clone:</i> Onboard Panorama to [Strata Logging Service](../../../strata-logging-service/activation-and-onboarding/onboard-overview/README.md)

<i class="fa-clone">:clone:</i> [Onboard and Activate a Cloud Account in Strata Cloud Manager](../../ai-inventory/cloud-resource-discovery/onboard-and-activate-cloud-account-in-scm/README.md)

<i class="fa-clone">:clone:</i> Deploy Panorama in [standalone](../../../panorama/administration/manage-log-collection/log-collection-deployments/deploy-panorama-virtual-appliances-with-local-log-collectors.md) or [High Availability](../../../panorama/administration/configure-panorama-for-high-availability/README.md) (HA) mode

<i class="fa-clone">:clone:</i> [Panorama Plugin for Kubernetes](../../../cn-series/activation-and-onboarding/install-the-kubernetes-plugin-for-cn-series.md) version 3.0.4, only if you have container workloads

<i class="fa-clone">:clone:</i> Deploy [Panorama-managed](deploy-panorama-managed-airs-firewall.md) Prisma AIRS Firewall
{% endcolumn %}
{% endcolumns %}

{% stepper %}
{% step %}
Follow the Panorama configuration steps to [secure VM workloads and Kubernetes clusters](panorama-config-protect-vms-k8s-post-deployment/README.md).

While installing the \`helm\` chart, ensure you annotate the namespace to secure all the pods within your annotated namespace.

Review the annotations in a namespace by running the following command:

{% code overflow="wrap" %}
```
kubecetl describe namespace <secure-namespace-name>
// output
Annotations: paloaltonetworks.com/firewall=pan-fw
```
{% endcode %}

{% hint style="info" icon="file-pen" %}
See [Configure Panorama to Secure a Kubernetes Deployment](../../../cn-series/deployment/cn-deployment/deploy-the-cn-series-firewalls-new/configure-panorama-to-secure-a-kubernetes-deployment-with-cn-series/README.md) for details on the following steps.
{% endhint %}
{% endstep %}

{% step %}
Onboard a cluster in Panorama for IP-tags harvesting.

Onboard [Panorama Plugin for Kubernetes](../../../plugins/vm-series-and-panorama-plugins-release-notes/panorama-plugin-for-kubernetes/README.md) version 3.0.4

(**Panorama** > **Plugins** > **Kubernetes** > **Setup** > **Cluster** and **Add Cluster**) for harvesting the application’s IP-tags from within the cluster.

Refer [here](../../../cn-series/activation-and-onboarding/install-the-kubernetes-plugin-for-cn-series.md) for details on setting up a cluster and its credentials.
{% endstep %}

{% step %}
Add a **Notify Group** to which you want to send the IP-address-to-tag mapping information.
{% endstep %}

{% step %}
Add a **Monitoring Definition** (**Panorama** > **Kubernetes** > **Monitoring Definition**) for each onboarded cluster.
{% endstep %}

{% step %}
Set up the **Dynamic Address Group** . This is needed to configure the Kubernetes plugin to push the tags to the specified device groups.
{% endstep %}

{% step %}
Create **security policy** rules by attaching the Dynamic Address Group you created above to the destination address. The following screenshot shows security policy rules securing different traffic paths.

<figure><img src="../../.gitbook/assets/panorama-ip-tag-harvesting-security-policy-rules.png" alt=""></figure>
{% endstep %}

{% step %}
Select **Commit** > **Commit and Push** to push the policy configurations from Panorama to the Panorama-managed firewall deployed in your workload.
{% endstep %}
{% endstepper %}

## Secure East-West Traffic Between Secured Pods: Demo Setup <a href="#task-a5r_2zb_t2c" id="task-a5r_2zb_t2c"></a>

This demo illustrates Prisma AIRS AI Runtime Firewall deployed in a single-arm architecture on AWS to secure container traffic. Follow similar steps to secure the container traffic on any other cloud such as GCP and Azure.

{% stepper %}
{% step %}
View the list of pods in your secured namespace, that you annotated while installing a Kubernetes application using \`helm\`.

{% code overflow="wrap" %}
```
kubectl get pods -A -o wide
```
{% endcode %}

The demo environment has two pods in the secured namespace and one pod in an unsecured namespace.
{% endstep %}

{% step %}
**Generate east-west traffic**: Enter one of the secured pods within the secured namespace and send an HTTP request to another secure pod:

{% code overflow="wrap" %}
```
// Enter the first secure pod
kubectl exec -it <secure-pod-name> -n <secure-namespace> --bash

// Send an HTTP request to the second pod
wget http://<another-secure-pod-IP-address>
```
{% endcode %}
{% endstep %}

{% step %}
**Monitor east-west traffic** on your Prisma AIRS AI Runtime Firewall.

The output confirms a “web-browsing” session between the two pods.

{% code overflow="wrap" %}
```
// Show pods-to-pods communication
show session all filter source <IP-address> # This is the IP address of the first source pod

// See the detailed session with the seesion Id from the previous command
show session id 30602

// The output indicates the east-west security policy rule being applied on this secure-to-secure traffic between the two pods:
rule: allow-all-E_W
```
{% endcode %}

<figure><img src="../../.gitbook/assets/panorama-ip-tag-web-browsing-traffic.png" alt=""></figure>

<figure><img src="../../.gitbook/assets/panorama-ip-tag-e2w-security-policy-rule-applied.png" alt=""></figure>
{% endstep %}
{% endstepper %}
