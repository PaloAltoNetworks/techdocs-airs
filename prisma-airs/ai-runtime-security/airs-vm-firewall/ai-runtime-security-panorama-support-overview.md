---
description: 'Manage Prisma AIRS AI Runtime: Network intercept through Panorama .'
source_url: https://docs.paloaltonetworks.com/prisma-airs/ai-runtime-security/airs-vm-firewall/ai-runtime-security-panorama-support-overview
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

# Panorama Managed Prisma AIRS AI Runtime: Network Intercept Overview

<a href="https://docs.paloaltonetworks.com/content/dam/techdocs/en_US/pdf/prisma-airs/prisma-airs-ai-runtime-security.pdf" class="button secondary" data-icon="file-pdf">Download PDF</a>

{% columns %}
{% column width="50%" %}
<img src="../../.gitbook/assets/integration-gears.svg" alt="" data-size="line"> **Where Can I Use This?**

* Panorama managed Prisma AIRS AI Runtime: Network intercept
{% endcolumn %}

{% column width="50%" %}
<img src="../../.gitbook/assets/approved-check.svg" alt="" data-size="line"> **What Do I Need?**

<i class="fa-clone">:clone:</i> [Prisma AIRS Licenses](../prisma-airs-licenses.md)

<i class="fa-clone">:clone:</i> [Create Prisma AIRS AI Runtime: Network Intercept Deployment Profile for Panorama](ai-runtime-deployment-profile-panorama.md)

<i class="fa-clone">:clone:</i> [Prisma AIRS AI Runtime Firewall Prerequisites](../airs-managed-saas-firewall/ai-runtime-firewall-prerequisites.md)
{% endcolumn %}
{% endcolumns %}

You can manage your Prisma AIRS AI Runtime: Network intercept through Panorama, providing centralized control and visibility. This feature enables seamless integration with your existing Panorama managed infrastructure, enhancing your ability to protect AI workloads across your network.

You can configure the deployment configuration for Panorama [standalone](../../../panorama/administration/manage-log-collection/log-collection-deployments/deploy-panorama-virtual-appliances-with-local-log-collectors.md) and [Panorama High Availability](../../../panorama/administration/configure-panorama-for-high-availability/README.md) (HA).

Review the [Panorama Managed Prisma AIRS AI Runtime Onboarding Prerequisites](ai-runtime-security-panorama-onboarding-prerequisities.md) before you begin configuration.

**Workflow**

* [Create Prisma AIRS AI Runtime: Network Intercept Deployment Profile for Panorama](ai-runtime-deployment-profile-panorama.md).
* [Panorama Managed Prisma AIRS AI Runtime Onboarding Prerequisites](ai-runtime-security-panorama-onboarding-prerequisities.md).
* [Onboard and Activate a Cloud Account in Strata Cloud Manager](../../ai-inventory/cloud-resource-discovery/onboard-and-activate-cloud-account-in-scm/README.md) for your cloud provider.
* [Deploy Prisma AIRS AI Runtime: Nework intercept for Panorama managed firewall](deploy-panorama-managed-airs-firewall.md).
* Post deployment, [configure Panorama to secure VM workloads and Kubernetes clusters](panorama-config-protect-vms-k8s-post-deployment/README.md).
* [Create an AI security profile](create-ai-security-profile/README.md) in Panorama.
* Monitor logs and alerts through [Panorama](../../../ngfw/administration/monitoring/view-and-manage-logs/README.md) and [Strata Cloud Manager](detect-and-alert-on-malicious-traffic/README.md) for comprehensive visibility into Prisma AIRS threats and activities.

The following diagram shows the post-deployment network architecture for the Panorama managed Prisma AIRS AI Runtime: Network intercept.

<figure><img src="../../.gitbook/assets/airs-managed-by-panorama-network-architecture.png" alt=""></figure>

The architecture shows Prisma AIRS AI Runtime: Network intercept is deployed in your private or public cloud environment and is managed by Panorama. You configure the template stack and add a device group in Panorama to manage the Prisma AIRS AI Runtime: Network intercept. It monitors the traffic and sends the threat and AI security logs to Panorama and Strata Cloud Manager.
