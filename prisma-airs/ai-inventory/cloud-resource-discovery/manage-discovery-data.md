---
description: Learn how to manage your discovered cloud data.
source_url: https://docs.paloaltonetworks.com/prisma-airs/ai-inventory/cloud-resource-discovery/manage-discovery-data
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

# Manage Discovery Data

<a href="https://docs.paloaltonetworks.com/content/dam/techdocs/en_US/pdf/prisma-airs/ai-inventory.pdf" class="button secondary" data-icon="file-pdf">Download PDF</a>

{% columns %}
{% column width="50%" %}
<img src="../../.gitbook/assets/integration-gears.svg" alt="" data-size="line"> **Where Can I Use This?**

* Strata Cloud Manager
* Prisma AIRS
{% endcolumn %}

{% column width="50%" %}
<img src="../../.gitbook/assets/approved-check.svg" alt="" data-size="line"> **What Do I Need?**

<i class="fa-clone">:clone:</i> [Onboard and Activate a Cloud Account in Strata Cloud Manager](onboard-and-activate-cloud-account-in-scm/README.md)
{% endcolumn %}
{% endcolumns %}

You can delete historical discovery data for cloud accounts while keeping the accounts active and operational within Prisma Cloud. This feature addresses data compliance requirements when you need to remove collected asset information, flow logs, and audit logs without disrupting your security posture or removing the cloud account from monitoring.

When you initiate discovery data deletion, the system validates your request and checks for active firewall deployments. Prisma AIRS temporarily disables monitoring for the account and marks it with a deletion-in-progress status while a background process removes all associated data from storage systems. This process removes asset data from discovery databases and log data from your monitoring infrastructure. Manually-deployed firewalls continue to inspect traffic during this process, ensuring continuous security coverage. Auto-deployed firewalls, however, do not continue to inspect traffic; the data deletion process automatically deletes the associated Terraform template which then deletes the firewall. Once deletion completes, the account becomes inactive and no longer collects any data.

The deletion process runs asynchronously to avoid impacting system performance. You cannot modify account settings or enable additional monitoring features while deletion is in progress. The system maintains audit timestamps to track when deletion was requested and completed, providing visibility into data lifecycle management activities for compliance reporting purposes.

{% hint style="info" icon="file-pen" %}
If you delete a Terraform template associated with an auto-deployed firewall, Prisma AIRS deletes all firewall resources deployed by that template.
{% endhint %}

## Delete Discovery Data <a href="#task-s4r_tjs_hhc" id="task-s4r_tjs_hhc"></a>

{% stepper %}
{% step %}
Log in to Strata Cloud Manager.
{% endstep %}

{% step %}
Select **AI Security** > **AI Runtime Firewall**.
{% endstep %}

{% step %}
Click the cloud account icon <img src="../../.gitbook/assets/cloud-account-icon.png" alt="" data-size="line"> in the upper right.
{% endstep %}

{% step %}
Locate the cloud account from the Cloud Account Manager list.
{% endstep %}

{% step %}
Click the delete icon.
{% endstep %}

{% step %}
Confirm the deletion.

<figure><img src="../../.gitbook/assets/cloud-account-manager-delete.png" alt=""></figure>
{% endstep %}

{% step %}
If you manually deployed the firewall instances with a Terraform template, you can manually delete the templates associated with the account.

1. Click the shield icon <img src="../../.gitbook/assets/shield-icon.png" alt="" data-size="line"> in the upper right and navigate to the **Terraform Templates** tab.
2. Locate the template(s) and click the delete icon <img src="../../.gitbook/assets/delete-icon.png" alt="" data-size="line"> .
3. Confirm the deletion.
{% endstep %}
{% endstepper %}

## Enable a Previously Disabled Account <a href="#task-ttx_nns_hhc" id="task-ttx_nns_hhc"></a>

{% stepper %}
{% step %}
Log in to Strata Cloud Manager.
{% endstep %}

{% step %}
Select **AI Security** > **AI Runtime Firewall**.
{% endstep %}

{% step %}
Click the cloud account icon <img src="../../.gitbook/assets/cloud-account-icon.png" alt="" data-size="line"> in the upper right.
{% endstep %}

{% step %}
Locate the cloud account.
{% endstep %}

{% step %}
Click the enable icon <img src="../../.gitbook/assets/enable-icon.png" alt="" data-size="line"> .
{% endstep %}

{% step %}
Confirm the activation.
{% endstep %}
{% endstepper %}
