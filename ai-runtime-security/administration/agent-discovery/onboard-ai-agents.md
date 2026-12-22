---
description: Learn how to onboard AI agents for use with Agent Discovery.
source_url: https://docs.paloaltonetworks.com/ai-runtime-security/administration/agent-discovery/onboard-ai-agents
source_modified: Mon Aug 24 04:41:52 PDT 2026
hidden: true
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
    visible: true
  actions:
    visible: true
  anchors:
    visible: true
---

# Onboard Enterprise AI Agents

<a href="https://docs.paloaltonetworks.com/content/dam/techdocs/en_US/pdf/ai-runtime-security/ai-runtime-security-administration.pdf" class="button secondary" data-icon="file-pdf">Download PDF</a>

{% columns %}
{% column width="50%" %}
<img src="../../.gitbook/assets/integration-gears.svg" alt="" data-size="line"> **Where Can I Use This?**

* Prisma AIRS AI Runtime Security
{% endcolumn %}

{% column width="50%" %}
<img src="../../.gitbook/assets/approved-check.svg" alt="" data-size="line"> **What Do I Need?**

<i class="fa-clone">:clone:</i> [Prisma AIRS AI Runtime: Network Intercept Prerequisites and Limitations](../../../prisma-airs/ai-runtime-security/airs-managed-saas-firewall/ai-runtime-firewall-prerequisites.md)
{% endcolumn %}
{% endcolumns %}

After configuring the prerequisites for AI Agent Discovery, you’ll need to onboard a cloud account, a process that includes:

* Onboarding a cloud account.
* Ensure that the proper permissions for agent discovery are obtained during the onboarding process.

## Onboard an Azure Cloud Account in Strata Cloud Manager <a href="#task-l32_fcq_ghc" id="task-l32_fcq_ghc"></a>

This section describes how to onboard an Azure cloud account in Strata Cloud Manager. It includes information you'll use to create and download an onboarding Terraform template. When you apply this template in your cloud environment, it generates a service account with sufficient permissions. These permissions enable discovery within your cloud environment, granting access to network flow logs, asset inventory details, and other essential cloud resources.

See the page [Onboard Azure Cloud Account in Strata Cloud Manager](../../../prisma-airs/ai-inventory/cloud-resource-discovery/onboard-and-activate-cloud-account-in-scm/onboard-aws-cloud-account-in-scm.md) for instructions on setting up a new cloud account for AI Agent Discovery.

When you onboard an Azure cloud account, consider the following:

* For new accounts, you'll need to onboard a cloud account if one is not present in the tenant.
* For existing accounts in an *enabled* state, you need to re-apply the Terraform to provide AI Agent Discovery access for existing onboarded accounts. This process updates the inline discovery permissions. To re-apply the onboarding Terraform, refer to **Step 10 (Download Terraform)** in [Onboard Azure Cloud Account in Strata Cloud Manager](../../../prisma-airs/ai-inventory/cloud-resource-discovery/onboard-and-activate-cloud-account-in-scm/onboard-aws-cloud-account-in-scm.md):

  <figure><img src="../../.gitbook/assets/ai-agent-discovery-generate-service-account-download-terrform.png" alt=""></figure>
* For existing accounts in a *disabled* state (that is, cloud accounts that are disabled), attempts to re-enable the account results in failed validation. To resolve this issue, download the onboarding Terraform before enabling the account again.

### Onboard an AWS Cloud Account in Strata Cloud Manager

This section describes how to onboard an AWS cloud account in Strata Cloud Manager. It includes information you'll use to create and download an onboarding Terraform template. When you apply this template in your cloud environment, it generates a service account with sufficient permissions. These permissions enable discovery within your cloud environment, granting access to network flow logs, asset inventory details, and other essential cloud resources.

See the page [Onboard AWS Cloud Account in Strata Cloud Manager](../../../prisma-airs/ai-inventory/cloud-resource-discovery/onboard-and-activate-cloud-account-in-scm/onboard-aws-cloud-account-in-scm.md) for instructions on setting up a new cloud account for AI Agent Discovery.

When you onboard an AWS cloud account, consider the following:

* For new accounts, you'll need to onboard a cloud account if one is not present in the tenant.
* For existing accounts in an *enabled* state, you need to re-apply the Terraform to provide AI Agent Discovery access for existing onboarded accounts. This process updates the inline discovery permissions. To re-apply the onboarding Terraform, refer to **Step 10 (Download Terraform)** in [Onboard AWS Cloud Account in Strata Cloud Manager](../../../prisma-airs/ai-inventory/cloud-resource-discovery/onboard-and-activate-cloud-account-in-scm/onboard-aws-cloud-account-in-scm.md):

  <figure><img src="../../.gitbook/assets/ai-agent-discovery-generate-service-account-download-terrform.png" alt=""></figure>
* For existing accounts in a *disabled* state (that is, cloud accounts that are disabled), attempts to re-enable the account results in failed validation. To resolve this issue, download the onboarding Terraform before enabling the account again.
