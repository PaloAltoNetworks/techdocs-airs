---
description: Onboard and activate your cloud account in Strata Cloud Manager for asset discovery.
source_url: https://docs.paloaltonetworks.com/prisma-airs/ai-inventory/onboard-and-activate-cloud-account-in-scm
source_modified: Fri Nov 06 05:17:23 PST 2026
hidden: true
pan_tags:
  - pan:productcategory/prisma-airs
  - pan:informationtype/ai-inventory
  - pan:book-type/panw-blue-theme
tags:
  - productcategory-prisma-airs
  - informationtype-ai-inventory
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

# Onboard and Activate a Cloud Account in Strata Cloud Manager

<a href="https://docs.paloaltonetworks.com/content/dam/techdocs/en_US/pdf/prisma-airs/ai-inventory.pdf" class="button secondary" data-icon="file-pdf">Download PDF</a>

{% columns %}
{% column width="50%" %}
<img src="../../.gitbook/assets/integration-gears.svg" alt="" data-size="line"> **Where Can I Use This?**

* Onboarding cloud account in Strata Cloud Manager for assets discovery
{% endcolumn %}

{% column width="50%" %}
<img src="../../.gitbook/assets/approved-check.svg" alt="" data-size="line"> **What Do I Need?**

<i class="fa-clone">:clone:</i> [Prisma AIRS Licenses](../prisma-airs-licenses.md)

<i class="fa-clone">:clone:</i> [Create and Associate a Deployment Profile for Prisma AIRS AI Runtime Firewall](../create-an-ai-instance-deployment-profile-in-csp.md)

<i class="fa-clone">:clone:</i> [Prisma AIRS Licenses](../prisma-airs-licenses.md)

<i class="fa-clone">:clone:</i> [Add a template and device group in Panorama](../../ai-runtime-security/airs-vm-firewall/panorama-config-protect-vms-k8s-post-deployment/README.md)
{% endcolumn %}
{% endcolumns %}

Onboard your cloud account to enable cloud asset discovery, including AI and non-AI applications, models, and data. This workflow also discovers VM workloads, clusters, network traffic, and serverless workloads for Azure and AWS.

The discovery process monitors assets protected by:

* Prisma AIRS AI Runtime firewall managed by Strata Cloud Manager or Panorama.
* VM-Series firewall.

{% hint style="info" icon="file-pen" %}
Strata Cloud Manager will not detect or manage VM-Series deployed outside of the Prisma AIRS onboarding discovery workflow.
{% endhint %}

The discovery includes monitoring network traffic from VM workloads and clusters (pods). You can view your [discovered assets](../cloud-resource-discovery/discover-your-cloud-resources.md) after onboarding completes.

**Figure: Cloud account onboarding workflow overview**

<figure><img src="../../.gitbook/assets/prisma-airs-onboarding-workflow.png" alt=""></figure>

{% stepper %}
{% step %}
Follow the onboarding workflow for your cloud provider:

* [Onboard Cloud Account in GCP](gcp-onboarding-prereq-and-steps.md)
* [Onboard Cloud Account in AWS](aws-onboarding-prereqs-and-steps.md)
* [Onboard Cloud Account in Azure](azure-onboarding-prereqs-and-steps.md)
{% endstep %}
{% endstepper %}
