---
description: Set up AI Agent Discovery to detect and monitor AI agents running in your cloud environments.
source_url: https://docs.paloaltonetworks.com/prisma-airs/ai-inventory/agent-discovery/configure-agent-discovery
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

# Setup AI Agent Discovery

<a href="https://docs.paloaltonetworks.com/content/dam/techdocs/en_US/pdf/prisma-airs/ai-inventory.pdf" class="button secondary" data-icon="file-pdf">Download PDF</a>

{% columns %}
{% column width="50%" %}
<img src="../../.gitbook/assets/integration-gears.svg" alt="" data-size="line"> **Where Can I Use This?**

* Prisma AIRS AI Runtime Security
{% endcolumn %}

{% column width="50%" %}
<img src="../../.gitbook/assets/approved-check.svg" alt="" data-size="line"> **What Do I Need?**

<i class="fa-clone">:clone:</i> [Prisma AIRS AI Runtime: Network Intercept Prerequisites and Limitations](../../ai-runtime-security/airs-managed-saas-firewall/ai-runtime-firewall-prerequisites.md)
{% endcolumn %}
{% endcolumns %}

To configure AI Agent Discovery, the primary requirement is to set up the necessary permissions and roles in your AWS and Azure accounts for the discovery system to access agent configurations and logs. The initial setup also includes enabling log forwarding for runtime monitoring. After setting up permissions, you can onboard AI agents. There are a few key points to consider:

* For new accounts, onboard a cloud account if one is not present in the tenant.
* For existing accounts in an *enabled* state, you need to re-apply the Terraform to provide AI Agent Discovery access for existing onboarded accounts. This process updates the inline discovery permissions.
* For existing accounts in a *disabled* state (that is, cloud accounts that are disabled), attempts to re-enable the account results in failed validation. To resolve this issue, download the onboarding Terraform before enabling the account again.

  <div data-gb-custom-block data-tag="hint" data-style="success" data-icon="lightbulb" class="hint hint-success"><p>These issues apply to both AWS and Azure accounts.</p></div>

## Setup AWS Bedrock <a href="#task-pqh_ycl_fhc" id="task-pqh_ycl_fhc"></a>

The goal when setting up AWS Bedrock is to enable AI Agent Discovery to inventory agents and access invocation logs. There are two primary steps for setting up AI Agent Discovery in an AWS Bedrock environment:

1. Set the appropriate permissions. You’ll need to grant an **IAM Role** to the discovery account with the permissions required to list and read agent configurations and related resources.
2. Set up runtime logging. You need to enable Bedrock Log forwarding to an S3 bucket to capture runtime interactions. This setup provides the logs necessary to parse Agent to Model, Agent to Tool, Agent to Knowledge Base, and Agent to Agent interactions.

To setup AWS Bedrock, you need to perform the tasks noted in the [AWS Cloud Account Prerequisites](../cloud-resource-discovery/onboard-and-activate-cloud-account-in-scm/aws-onboarding-prerequisites.md) page. Specifically:

{% stepper %}
{% step %}
[Create an AWS S3 Bucket](../cloud-resource-discovery/onboard-and-activate-cloud-account-in-scm/aws-onboarding-prerequisites.md).
{% endstep %}

{% step %}
Ensure that [Model Invocation Logging](../cloud-resource-discovery/onboard-and-activate-cloud-account-in-scm/aws-onboarding-prerequisites.md) is set up. See step 5 for using the [AWS Bedrock](https://docs.aws.amazon.com/bedrock/latest/userguide/model-access.html) Console to manage model permissions and enable model access.
{% endstep %}
{% endstepper %}

## Setup Azure Support for AI Foundry/Open AI Service <a href="#task-oyh_g1m_fhc" id="task-oyh_g1m_fhc"></a>

The goal when setting up Azure for AI Foundry/Open AI Service is to enable AI Agent Discovery to read agent and assistant configurations. To do this, you will need to set the appropriate permissions by granting minimal permissions, which include read access for AI Services agents, assets, OpenAI assistants, and files. Additionally, you’ll need to allow perimeter firewall public IPs.

{% hint style="info" icon="file-pen" %}
Runtime logging is not currently supported; Azure model logs are currently not supported; the dashboard will only show static, configured information.
{% endhint %}

To set up Azure for AI Agent Discovery, you need to perform the tasks noted in the [Azure Cloud Account Onboarding Prerequisites](../cloud-resource-discovery/onboard-and-activate-cloud-account-in-scm/azure-onboarding-prerequisites.md) page.

{% hint style="info" icon="file-pen" %}
When setting up the Azure cloud account it is important to grant access to the storage account from specific IP addresses. To do this, see the Grant Access to Storage Account from IP Addresses section of the [Azure Cloud Account Onboarding Prerequisites](../cloud-resource-discovery/onboard-and-activate-cloud-account-in-scm/azure-onboarding-prerequisites.md).
{% endhint %}
