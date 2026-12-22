---
description: Learn how to decommission AI Runtime Firewalls and associated cloud resources that you deployed with the Auto-Execute process.
source_url: https://docs.paloaltonetworks.com/prisma-airs/ai-runtime-security/airs-managed-saas-firewall/manage-auto-execute-deployed-firewalls
source_modified: Fri Nov 20 09:12:20 PST 2026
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

# Manage Auto-Execute Deployed Firewalls

<a href="https://docs.paloaltonetworks.com/content/dam/techdocs/en_US/pdf/prisma-airs/prisma-airs-ai-runtime-security.pdf" class="button secondary" data-icon="file-pdf">Download PDF</a>

{% columns %}
{% column width="50%" %}
<img src="../../.gitbook/assets/integration-gears.svg" alt="" data-size="line"> **Where Can I Use This?**

* Strata Cloud Manager
* Prisma AIRS AI Runtime Firewall
{% endcolumn %}

{% column width="50%" %}
<img src="../../.gitbook/assets/approved-check.svg" alt="" data-size="line"> **What Do I Need?**

<i class="fa-clone">:clone:</i> [Onboard Cloud Account in AWS](../../ai-inventory/cloud-resource-discovery/onboard-and-activate-cloud-account-in-scm/aws-onboarding-prereqs-and-steps.md)

<i class="fa-clone">:clone:</i> [Onboard Cloud Account in Azure](../../ai-inventory/cloud-resource-discovery/onboard-and-activate-cloud-account-in-scm/onboard-aws-cloud-account-in-scm.md)
{% endcolumn %}
{% endcolumns %}

You might need to decommission some deployed firewalls and cloud resources as your network changes. To decommission a auto-executed firewall, delete a Terraform template of an auto-execute deployment, the associated firewalls, and any cloud resources deployed in your cloud environment. Additionally, this process releases the Software NGFW credits used to license the deployed firewalls. This process does not modify or delete your cloud account, so you can deploy more firewalls in that cloud account as needed.

{% hint style="info" icon="file-pen" %}
If you have mesh-enabled firewalls deployed in AWS or you have an AWS account onboarded for orchestration, but not yet deployed any mesh-enabled firewalls,ensure that you have added the permission `"ec2:RevokeSecurityGroupIngress"` to your IAM roles. Then reapply the Terraform template to sync your IAM Role with the latest permissions required by Prisma AIRS orchestration.
{% endhint %}

{% stepper %}
{% step %}
Log in to Strata Cloud Manager.
{% endstep %}

{% step %}
[Disable and reenable the cloud account](../../ai-inventory/cloud-resource-discovery/manage-onboarded-cloud-accounts.md).
{% endstep %}

{% step %}
Select **AI Security** > **AI Runtime** > **AI Runtime Firewall**.
{% endstep %}

{% step %}
Click the shield<img src="../../.gitbook/assets/shield-icon.png" alt="" data-size="line"> icon.
{% endstep %}

{% step %}
Click the **Terraform Templates** tab.
{% endstep %}

{% step %}
Select the delete <img src="../../.gitbook/assets/delete-icon.png" alt="" data-size="line"> icon to decommission the Terraform template and cloud resources deployed by Prisma AIRS.

<figure><img src="../../.gitbook/assets/decommission-1.png" alt=""></figure>
{% endstep %}
{% endstepper %}

## Monitor the Decomissioning Process <a href="#task-kjp_bpr_qhc" id="task-kjp_bpr_qhc"></a>

You can monitor the progress of the removal on the Cloud Task log tab. If any errors occur, the removal fails and the log states the reason for the failure.

{% stepper %}
{% step %}
Select **AI Security** > **AI Runtime** > **AI Runtime Firewall**.
{% endstep %}

{% step %}
Click the shield<img src="../../.gitbook/assets/shield-icon.png" alt="" data-size="line"> icon.
{% endstep %}

{% step %}
Select the **Cloud Task log** tab.
{% endstep %}

{% step %}
Locate the Terraform template by entering its name in the search bar.

<figure><img src="../../.gitbook/assets/decommission-2.png" alt=""></figure>

The decommission might succeed but some errors might be logged. In the following example, the decommission succeeded but the Cloud Task log displayed errors in the **Purge MSF Managed Folders from Strata Cloud Manager**.

{% hint style="info" icon="file-pen" %}
The **Purge MSF Managed Folders from Strata Cloud Manager** activity within the Decommission task may currently log an error if other active firewall clusters exist in the same folder, but this error has no functional impact on the system.
{% endhint %}

<figure><img src="../../.gitbook/assets/decommission-3.png" alt=""></figure>

<figure><img src="../../.gitbook/assets/decommission-4.png" alt=""></figure>
{% endstep %}
{% endstepper %}
