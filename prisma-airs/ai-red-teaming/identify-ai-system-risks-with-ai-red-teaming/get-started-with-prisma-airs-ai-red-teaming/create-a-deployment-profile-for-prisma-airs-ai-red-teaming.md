---
description: Learn how to create a deployment profile for Prisma AIRS AI Red Teaming.
source_url: https://docs.paloaltonetworks.com/prisma-airs/ai-red-teaming/identify-ai-system-risks-with-ai-red-teaming/get-started-with-prisma-airs-ai-red-teaming/create-a-deployment-profile-for-prisma-airs-ai-red-teaming
source_modified: Tue Nov 10 21:23:04 PST 2026
pan_tags:
  - pan:productcategory/prisma-airs
  - pan:informationtype/ai-red-teaming
  - pan:book-type/panw-blue-theme
  - pan:book-name/prisma-airs-ai-red-teaming
tags:
  - productcategory-prisma-airs
  - informationtype-ai-red-teaming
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

# Create a Deployment Profile for Prisma AIRS AI Red Teaming

<a href="https://docs.paloaltonetworks.com/content/dam/techdocs/en_US/pdf/prisma-airs/ai-red-teaming.pdf" class="button secondary" data-icon="file-pdf">Download PDF</a>

{% columns %}
{% column width="50%" %}
<img src="../../../.gitbook/assets/integration-gears.svg" alt="" data-size="line"> **Where Can I Use This?**

* Prisma AIRS (AI Red Teaming)
{% endcolumn %}

{% column width="50%" %}
<img src="../../../.gitbook/assets/approved-check.svg" alt="" data-size="line"> **What Do I Need?**

<i class="fa-clone">:clone:</i> Prisma AIRS AI Red Teaming License

<i class="fa-clone">:clone:</i> Prisma AIRS AI Red Teaming Deployment Profile
{% endcolumn %}
{% endcolumns %}

Use this information to deploy a tenant for AI Red Teaming. Consider the following when creating a deployment profile:

* AI Red Teaming is licensed via NGFW credits.
* The deployment profile is accessible to all SCM Pro users.
* The deployment profile is accessible on the Customer Support Portal.

  <div data-gb-custom-block data-tag="hint" data-style="success" data-icon="lightbulb" class="hint hint-success"><p>The deployment profile type is <strong>AI Red Teaming</strong>.</p></div>

  <div data-gb-custom-block data-tag="hint" data-style="success" data-icon="lightbulb" class="hint hint-success"><p>AI Red Teaming deployment profile is supported in <strong>Americas</strong>, <strong>EU-Netherlands</strong>, <strong>Singapore</strong> region.</p></div>

Creating a deployment profile for AI Red Teaming includes the following steps:

1. Create the deployment profile.
2. Associate the deployment profile with a tenant.

## Create a Deployment Profile for Prisma AIRS AI Red Teaming in the Customer Support Portal <a href="#task-g2p_kcx_b2c" id="task-g2p_kcx_b2c"></a>

{% stepper %}
{% step %}
Log in to the Palo Alto [Customer Support Portal](https://support.paloaltonetworks.com/Support/Index) (CSP).
{% endstep %}

{% step %}
Navigate to **Products > Software/Cloud NGFW Credits**.
{% endstep %}

{% step %}
Locate your credit pool and click **Create Deployment Profile**.
{% endstep %}

{% step %}
Under **Select firewall type**, expand **Prisma AIRS** and select **AI Red Teaming**.

<figure><img src="../../../.gitbook/assets/ai-red-teaming-create-deployment-profile.png" alt=""></figure>
{% endstep %}

{% step %}
Select **Next**.
{% endstep %}

{% step %}
Enter a **Profile Name**.

{% hint style="success" icon="lightbulb" %}
Click **Calculate Estimated Cost** to view the credits used for AI Red Teaming.
{% endhint %}
{% endstep %}

{% step %}
Click **Create Deployment Profile**.

This takes you to the **Software NGFW Credits** page in the **Customer Support Portal**. The page displays the list of deployment profiles within the credit pool for the selected account.

After creating the deployment profile, you'll associated it with a tenant.
{% endstep %}
{% endstepper %}

### Associate the Deployment Profile with a Tenant

Use the information in this section to associate a deployment profile with a tenant. Consider the following:

* Once the deployment profile is created, you're provided with a link to the [Palo Alto Networks Hub](https://apps.paloaltonetworks.com/apps) to associate the profile with a TSG.
* You can create a new tenant (TSG), or, you can associate the profile with an existing tenant.
* If a new tenant is created, a Strata Cloud Manager (SCM) instance is created; this process can take approximately 15-20 minutes to complete.
* If you are using an existing tenant, a SCM instance is typically associated with it.
* Because AI Red Teaming is accessible for all SCM Pro users, you'll see SCM and Strata Logging Service (SLS) instances being created; these elements are part of the SCM Pro license.

To associate the deployment profile with a tenant:

{% stepper %}
{% step %}
In the CSP dashboard, locate your deployment profile and click **Finish Setup**; this redirects you to the Palo Alto Networks hub.
{% endstep %}

{% step %}
Select the name of the CSP account in which you created the deployment profile.

{% hint style="info" icon="file-pen" %}
If you select a new tenant, also select the region where the tenant should be created. This is referred to as the platform region. AI Red Teaming determines which regions are supported.
{% endhint %}
{% endstep %}

{% step %}
Select the deployment profile that you want to associate with the tenant.
{% endstep %}

{% step %}
Select **None** in **Additional Services**.

<figure><img src="../../../.gitbook/assets/ai-red-teaming-set-up-dp.png" alt=""></figure>
{% endstep %}

{% step %}
Agree to the terms, then click **Activate**.

You're redirected to the Tenant Management page which shows the instances for the tenant.

<figure><img src="../../../.gitbook/assets/ai-red-teaming-set-up-dp-tenant-management.png" alt=""></figure>
{% endstep %}

{% step %}
Verify the TSG association in the [Hub](https://apps.paloaltonetworks.com/apps). To do this:

1. Navigate to **Common Services > Tenant Management**.
2. Select the tenant and switch to **Deployment Profiles**.
3. Confirm that the **Profile Association Status** is **Complete**.

   <figure><img src="../../../.gitbook/assets/ai-red-teaming-set-up-dp-verify-status.png" alt=""></figure>
{% endstep %}
{% endstepper %}

## Edit or Update a Deployment Profile <a href="#task-xfd_wjg_bhc" id="task-xfd_wjg_bhc"></a>

You can edit an existing deployment profile on the CSP as long as AI Red Teaming supports your updates to the deployment profile. These changes may include updates to quotas, like changing the number of scans allocated per month.

{% stepper %}
{% step %}
Log in to the Palo Alto [Customer Support Portal](https://support.paloaltonetworks.com/Support/Index) (CSP).
{% endstep %}

{% step %}
In the CSP dashboard, click on the three dots (ellipsis or overflow menu) next to the deployment profile.

<figure><img src="../../../.gitbook/assets/ai-red-teaming-edit-dp.png" alt=""></figure>
{% endstep %}

{% step %}
Select **Edit profile**; make the necessary changes and save your updates.
{% endstep %}
{% endstepper %}

## Deactivate the Deployment Profile <a href="#task-zxs_x35_bhc" id="task-zxs_x35_bhc"></a>

You can deactivate your deployment profile at any time:

{% stepper %}
{% step %}
Log in to the Palo Alto [Customer Support Portal](https://support.paloaltonetworks.com/Support/Index) (CSP).
{% endstep %}

{% step %}
In the CSP dashboard, click on the three dots (ellipsis or overflow menu) next to the deployment profile.
{% endstep %}

{% step %}
Select **Deactivate Firewall**.

<figure><img src="../../../.gitbook/assets/ai-red-teaming-deactivate-dp.png" alt=""></figure>
{% endstep %}
{% endstepper %}

## Delete the Deployment Profile <a href="#task-s2x_jl5_bhc" id="task-s2x_jl5_bhc"></a>

You can delete the deployment profile at any time. Consider the following when deleting the profile:

* Ensure that there are no firewalls associated with the deployment profile; you cannot delete the profile if it is attached to an existing firewall.
* Deactivate the firewall from the deployment profile first, then delete it.

{% stepper %}
{% step %}
Log in to the Palo Alto [Customer Support Portal](https://support.paloaltonetworks.com/Support/Index) (CSP).
{% endstep %}

{% step %}
In the CSP dashboard, click on the three dots (ellipsis or overflow menu) next to the deployment profile.
{% endstep %}

{% step %}
If you have not yet deactivated the profile, select **Deactivate Firewall**.
{% endstep %}

{% step %}
After you have successfully deactivated the profile, select **Delete**.

<figure><img src="../../../.gitbook/assets/ai-red-teaming-delete-dp.png" alt=""></figure>
{% endstep %}
{% endstepper %}
