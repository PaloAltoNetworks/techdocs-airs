---
description: Learn about Azure cloud account onboarding prerequisites and the onboarding workflow in Strata Cloud Manager .
source_url: https://docs.paloaltonetworks.com/prisma-airs/ai-inventory/cloud-resource-discovery/onboard-and-activate-cloud-account-in-scm/azure-onboarding-prereqs-and-steps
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

# Azure Cloud Account Onboarding

<a href="https://docs.paloaltonetworks.com/content/dam/techdocs/en_US/pdf/prisma-airs/ai-inventory.pdf" class="button secondary" data-icon="file-pdf">Download PDF</a>

{% columns %}
{% column width="50%" %}
<img src="../../../.gitbook/assets/integration-gears.svg" alt="" data-size="line"> **Where Can I Use This?**

* Prisma AIRS AI Runtime Security in Azure
{% endcolumn %}

{% column width="50%" %}
<img src="../../../.gitbook/assets/approved-check.svg" alt="" data-size="line"> **What Do I Need?**

<i class="fa-clone">:clone:</i> [Prisma AIRS Licenses](../../prisma-airs-licenses.md)

<i class="fa-clone">:clone:</i> [Azure CLI](https://learn.microsoft.com/en-us/cli/azure/install-azure-cli)
{% endcolumn %}
{% endcolumns %}

Onboarding your Azure cloud account connects it to Strata Cloud Manager so Prisma® AIRS™ can discover and protect your AI workloads. Without onboarding, Prisma AIRS cannot see your cloud resources or intercept AI traffic flowing through virtual machines, containers, or Azure OpenAI services in your Azure environment.

The onboarding process uses a Terraform template you download from Strata Cloud Manager to create a service account in your Azure tenant. The service account grants Prisma AIRS the permissions it needs to read virtual network flow logs, enumerate assets such as AKS clusters, virtual machines, and Azure OpenAI resources, and—if you choose— orchestrate security VNETs and redirect application traffic through the AI Runtime firewall. [Azure Required Permissions](azure-required-permissions.md) lists the specific permissions requested for each function you enable.

Before running the onboarding workflow in Strata Cloud Manager, complete the [Azure Cloud Account Onboarding Prerequisites](azure-onboarding-prerequisites.md): create a storage account for flow log and audit log storage, enable VNet flow logs and Azure OpenAI audit logs, add Prisma AIRS IP addresses to the storage account allow list, and—if you plan to onboard more than one subscription on the same tenant—assign the required Azure roles.

After completing the prerequisites, use [Onboard Azure Cloud Account in Strata Cloud Manager](onboard-azure-cloud-account-in-scm.md) to select permission scopes, define application boundaries for asset grouping, download and apply the Terraform template in Azure, and validate asset discovery.
