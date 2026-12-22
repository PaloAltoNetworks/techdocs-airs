---
description: Manage your deployment profiles.
source_url: https://docs.paloaltonetworks.com/prisma-airs/activation-and-onboarding/manage-a-deployment-profile
source_modified: Wed Sep 23 09:42:31 PDT 2026
pan_tags:
  - pan:productcategory/prisma-airs
  - pan:informationtype/activation-and-onboarding
  - pan:book-type/panw-blue-theme
tags:
  - productcategory-prisma-airs
  - informationtype-activation-and-onboarding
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

# Manage a Deployment Profile

<a href="https://docs.paloaltonetworks.com/content/dam/techdocs/en_US/pdf/prisma-airs/prisma-airs-activation-onboarding.pdf" class="button secondary" data-icon="file-pdf">Download PDF</a>

{% columns %}
{% column width="50%" %}
<img src="../.gitbook/assets/integration-gears.svg" alt="" data-size="line"> **Where Can I Use This?**

* Palo Alto Networks Customer Support Portal
* Prisma AIRS (Managed by Strata Cloud Manager)
{% endcolumn %}

{% column width="50%" %}
<img src="../.gitbook/assets/approved-check.svg" alt="" data-size="line"> **What Do I Need?**

<i class="fa-clone">:clone:</i> Prisma AIRS Software NGFW Credits subscription

<i class="fa-clone">:clone:</i> Existing deployment profile
{% endcolumn %}
{% endcolumns %}

After you create your deployment profile, you can edit, copy, or delete it. Additionally, you can transfer a deployment profile from one credit pool to another.

* [Edit a Deployment Profile](#edit-a-deployment-profile)
* [Clone a Deployment Profile](#clone-a-deployment-profile)
* [Transfer a Deployment Profile](#transfer-a-deployment-profile)
* [Delete a Deployment Profile](#delete-a-deployment-profile)

## Edit a Deployment Profile <a href="#edit-a-deployment-profile" id="edit-a-deployment-profile"></a>

Use the CSP to edit a Software NGFW credits profile.

{% stepper %}
{% step %}
Select **Products** > **Software NGFW Credits** and click **Details** on the credit pool you used to create your profile.
{% endstep %}

{% step %}
Select the **Current Deployment Profiles** tab.
{% endstep %}

{% step %}
On the far right, select the vertical ellipsis (More Options) and select **Edit Profile**.
{% endstep %}

{% step %}
Make your changes and select **Update Deployment Profile**.
{% endstep %}

{% step %}
Select the **Audit Trail** tab and use search to locate your profile.

Expand the row to view the configuration you specified when you created the profile.
{% endstep %}
{% endstepper %}

## Clone a Deployment Profile <a href="#clone-a-deployment-profile" id="clone-a-deployment-profile"></a>

Use the CSP to clone a Software NGFW credits profile.

{% stepper %}
{% step %}
Select **Products** > **Software NGFW Credits** and click **Details** on the credit pool you used to create your profile.
{% endstep %}

{% step %}
On the far right, select the vertical ellipsis (More Options) and select **Clone Profile**.
{% endstep %}

{% step %}
Change the profile name, make any other changes, and select **Create Deployment Profile**.
{% endstep %}

{% step %}
Select the **Audit Trail** tab and use search to locate your profile.

Expand the row to view the configuration you cloned. It is a new configuration with a different Profile Name and auth code.
{% endstep %}
{% endstepper %}

## Transfer a Deployment Profile <a href="#transfer-a-deployment-profile" id="transfer-a-deployment-profile"></a>

Transfer a deployment profile from one credit pool to another.

{% stepper %}
{% step %}
Select **Products** > **Software NGFW Credits** and click **Details** on the credit pool you used to create your profile.
{% endstep %}

{% step %}
On the far right, select the vertical ellipsis (More Options) and select **Transfer Profile**.
{% endstep %}

{% step %}
Select the target credit pool and click **Transfer**.

<figure><img src="../.gitbook/assets/transfer-deployment-profile.png" alt=""></figure>
{% endstep %}
{% endstepper %}

## Delete a Deployment Profile <a href="#delete-a-deployment-profile" id="delete-a-deployment-profile"></a>

Delete a Software NGFW credits deployment profile.

Before deleting a deployment profile, you must [deactivate any firewall](../../vm-series/activation-and-onboarding/software-ngfw/deactivate-a-firewall.md) using the deployment profile and then [deactivate the VM](../../vm-series/activation-and-onboarding/vm-series-models/deactivate-the-licenses/deactivate-vm.md).

{% hint style="info" icon="file-pen" %}
If your deployment profile was used to enable Panorama, you must deprovision that Panorama instance before deleting the deployment profile.
{% endhint %}

{% stepper %}
{% step %}
Select **Products** > **Software NGFW Credits** and click **Details** on the credit pool you used to create your profile.
{% endstep %}

{% step %}
On the far right, select the vertical ellipsis (More Options) and select **Delete**.
{% endstep %}
{% endstepper %}
