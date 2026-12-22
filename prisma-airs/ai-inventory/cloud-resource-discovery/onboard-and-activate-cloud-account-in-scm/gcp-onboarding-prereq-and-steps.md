---
description: Learn about GCP cloud account onboarding prerequisites and the onboarding workflow in Strata Cloud Manager .
source_url: https://docs.paloaltonetworks.com/prisma-airs/ai-inventory/cloud-resource-discovery/onboard-and-activate-cloud-account-in-scm/gcp-onboarding-prereq-and-steps
source_modified: Fri Nov 06 05:17:23 PST 2026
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

# GCP Cloud Account Onboarding

<a href="https://docs.paloaltonetworks.com/content/dam/techdocs/en_US/pdf/prisma-airs/ai-inventory.pdf" class="button secondary" data-icon="file-pdf">Download PDF</a>

{% columns %}
{% column width="50%" %}
<img src="../../../.gitbook/assets/integration-gears.svg" alt="" data-size="line"> **Where Can I Use This?**

* Prisma AIRS AI Runtime Security in GCP
{% endcolumn %}

{% column width="50%" %}
<img src="../../../.gitbook/assets/approved-check.svg" alt="" data-size="line"> **What Do I Need?**

<i class="fa-clone">:clone:</i> [Prisma AIRS Licenses](../../prisma-airs-licenses.md)

<i class="fa-clone">:clone:</i> [Create and Associate a Deployment Profile for Prisma AIRS AI Runtime Firewall](../../create-an-ai-instance-deployment-profile-in-csp.md)

<i class="fa-clone">:clone:</i> [Add a template and device group in Panorama](../../../ai-runtime-security/airs-vm-firewall/panorama-config-protect-vms-k8s-post-deployment/README.md)

<i class="fa-clone">:clone:</i> [gcloud](https://console.cloud.google.com/)
{% endcolumn %}
{% endcolumns %}

Onboarding your Google Cloud Platform account connects it to Strata Cloud Manager so Prisma® AIRS™ can discover and protect your AI workloads. Without onboarding, Prisma AIRS cannot see your cloud resources or intercept AI traffic flowing through virtual machines, GKE clusters, or Vertex AI services in your GCP environment.

The onboarding process uses a Terraform template you download from Strata Cloud Manager to create a service account in your GCP project. The service account grants Prisma AIRS the permissions it needs to read VPC flow logs and Vertex AI audit logs, enumerate assets such as GKE clusters, Compute Engine instances, and AI models, and route discovered assets into the AI Runtime firewall protection workflow.

Before running the onboarding workflow in Strata Cloud Manager, complete the [GCP Cloud Account Onboarding Prerequisites](discovery-onboarding-prerequisites-for-gcp.md): enable VPC flow logs and Vertex AI Data Access Audit Logs, create a Cloud Storage bucket and Log Router sink to collect those logs, assign the required IAM permissions to your Terraform user, and create the GCP service identity.

After completing the prerequisites, use [Onboard GCP Cloud Account in Strata Cloud Manager](onboard-gcp-cloud-account-in-scm.md) to select permission scopes, define application boundaries for asset grouping, download and apply the Terraform template in GCP, and validate asset discovery. Logs can take up to an hour to populate in the storage bucket after initial onboarding.
