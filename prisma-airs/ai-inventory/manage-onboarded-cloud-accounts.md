---
description: Manage onboarded cloud accounts in Strata Cloud Manager .
source_url: https://docs.paloaltonetworks.com/prisma-airs/ai-inventory/manage-onboarded-cloud-accounts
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

# Manage Onboarded Cloud Accounts in Strata Cloud Manager

<a href="https://docs.paloaltonetworks.com/content/dam/techdocs/en_US/pdf/prisma-airs/ai-inventory.pdf" class="button secondary" data-icon="file-pdf">Download PDF</a>

{% columns %}
{% column width="50%" %}
<img src="../.gitbook/assets/integration-gears.svg" alt="" data-size="line"> **Where Can I Use This?**

* Manage Cloud Accounts
{% endcolumn %}

{% column width="50%" %}
<img src="../.gitbook/assets/approved-check.svg" alt="" data-size="line"> **What Do I Need?**

<i class="fa-clone">:clone:</i> [Onboard and Activate a Cloud Account in Strata Cloud Manager](onboard-and-activate-cloud-account-in-scm/README.md)
{% endcolumn %}
{% endcolumns %}

After you successfully onboard the cloud accounts, use the Strata Cloud Manager (cloud icon) to manage the accounts.

{% stepper %}
{% step %}
Log in to [Strata Cloud Manager](https://stratacloudmanager.paloaltonetworks.com/).
{% endstep %}

{% step %}
Select **AI Security** > **AI Runtime** > **AI Runtime Firewall**.
{% endstep %}

{% step %}
Click the **Cloud Account Manager** (cloud icon).
{% endstep %}

{% step %}
Enabling sync configuration settings from Strata Cloud Manager to the Prisma AIRS AI Runtime or VM-Series firewall in the cloud account, while disabling stops the sync.

1. To **disable** a cloud account, click the pause icon <img src="../.gitbook/assets/pause-icon.png" alt="" data-size="line"> .
2. To **enable** a disabled cloud account, click the enable icon <img src="../.gitbook/assets/enable-icon.png" alt="" data-size="line">
{% endstep %}

{% step %}
Select the **Edit** icon to edit an onboarded cloud account & regenerate the Terraform template.

<figure><img src="../.gitbook/assets/cloud-account-manager.png" alt=""></figure>
{% endstep %}

{% step %}
Click **Add Cloud Account** to onboard a new cloud account and follow the cloud-specific onboarding steps. For details, see how to [Onboard and Activate a Cloud Account in Strata Cloud Manager](onboard-and-activate-cloud-account-in-scm/README.md).
{% endstep %}
{% endstepper %}
