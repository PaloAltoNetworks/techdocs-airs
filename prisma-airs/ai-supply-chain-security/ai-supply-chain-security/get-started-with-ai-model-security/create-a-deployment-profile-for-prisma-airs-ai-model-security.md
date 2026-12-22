---
description: Learn how to create a deployment profile for Prisma AIRS AI Supply Chain Security.
source_url: https://docs.paloaltonetworks.com/prisma-airs/ai-supply-chain-security/ai-supply-chain-security/get-started-with-ai-model-security/create-a-deployment-profile-for-prisma-airs-ai-model-security
source_modified: Thu Nov 19 23:57:39 PST 2026
pan_tags:
  - pan:productcategory/prisma-airs
  - pan:informationtype/ai-supply-chain-security
  - pan:book-type/panw-blue-theme
  - pan:book-name/prisma-airs-ai-supply-chain-security
tags:
  - productcategory-prisma-airs
  - informationtype-ai-supply-chain-security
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

# Create a Deployment Profile for Prisma AIRS AI Supply Chain Security

<a href="https://docs.paloaltonetworks.com/content/dam/techdocs/en_US/pdf/prisma-airs/ai-supply-chain-security.pdf" class="button secondary" data-icon="file-pdf">Download PDF</a>

{% columns %}
{% column width="50%" %}
<img src="../../../.gitbook/assets/integration-gears.svg" alt="" data-size="line"> **Where Can I Use This?**

* Prisma AIRS (AI Supply Chain Security)
{% endcolumn %}

{% column width="50%" %}
<img src="../../../.gitbook/assets/approved-check.svg" alt="" data-size="line"> **What Do I Need?**

<i class="fa-clone">:clone:</i> Prisma AIRS AI Supply Chain Security License
{% endcolumn %}
{% endcolumns %}

Use this information to deploy a tenant for AI Supply Chain Security. Consider the following when creating a deployment profile:

* AI Supply Chain Security is licensed through NGFW credits.
* The deployment profile is accessible to all Strata Cloud Manager Pro users.
* The deployment profile is accessible on the Customer Support Portal.
* The deployment profile name is **AI Supply Chain Security**.

{% hint style="info" icon="file-pen" %}
You need an active deployment profile and have a proper Identity & Access to view the AI Supply Chain Security and its features in Prisma AIRS.
{% endhint %}

Creating a deployment profile for AI Supply Chain Security includes the following steps:

1. Create the deployment profile.
2. Associate the deployment profile with a tenant.

## Create a Deployment Profile for Prisma AIRS AI Supply Chain Security in the Customer Support Portal <a href="#task-g2p_kcx_b2c" id="task-g2p_kcx_b2c"></a>

{% stepper %}
{% step %}
Log in to the Palo Alto [Customer Support Portal](https://support.paloaltonetworks.com/Support/Index) (CSP).
{% endstep %}

{% step %}
Navigate to **Products** > **Software/Cloud NGFW Credits**.
{% endstep %}

{% step %}
Locate your credit pool and click **Create Deployment Profile**.
{% endstep %}

{% step %}
Under **Select firewall type**, expand **Prisma AIRS** and select **AI Supply Chain Security**.

<figure><img src="../../../.gitbook/assets/ai-model-security-create-deployment-profile.png" alt=""></figure>
{% endstep %}

{% step %}
Select **Next**.
{% endstep %}

{% step %}
Enter a **Profile Name**.

{% hint style="success" icon="lightbulb" %}
Click **Calculate Estimated Cost** to view the credits used for AI Supply Chain Security.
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
* If a new tenant is created, a Strata Cloud Manager instance is created; this process can take approximately 15-20 minutes to complete.
* If you are using an existing tenant, a Strata Cloud Manager instance is typically associated with it.
* Because AI Supply Chain Security is accessible for all Strata Cloud Manager Pro users, you'll see Strata Cloud Manager and Strata Logging Service (SLS) instances being created; these elements are part of the Strata Cloud Manager Pro license.

To associate the deployment profile with a tenant:

{% stepper %}
{% step %}
In the CSP dashboard, locate your deployment profile and click **Finish Setup**; this redirects you to the Palo Alto Networks hub.

<figure><img src="../../../.gitbook/assets/finish-set-up.png" alt=""></figure>
{% endstep %}

{% step %}
Select the name of the CSP account in which you created the deployment profile.

{% hint style="info" icon="file-pen" %}
If you select a new tenant, also select the region where the tenant should be created. This is referred to as the platform region. AI Supply Chain Security determines which regions are supported.

AI Supply Chain Security with model scanning is available in eight regions: US, EU-Netherlands, Japan, Singapore, UK, Germany, Australia, and India. Skill scanning is only available in the US region.
{% endhint %}
{% endstep %}

{% step %}
Select the deployment profile that you want to associate with the tenant.
{% endstep %}

{% step %}
Select **None** in **Additional Services**.

<figure><img src="../../../.gitbook/assets/ai-model-security-set-up-dp.png" alt=""></figure>
{% endstep %}

{% step %}
Agree to the terms, then click **Activate**.

{% hint style="info" icon="file-pen" %}
Deployment Profile activation may take up to two hours. Once activated, the AI Supply Chain Security will be visible in the Strata Cloud Manager web interface (**Insights** > **Prisma AIRS** > **Model Security**).
{% endhint %}

You're redirected to the Tenant Management page which shows the instances for the tenant.
{% endstep %}

{% step %}
Verify the TSG association in the [Hub](https://apps.paloaltonetworks.com/apps). To do this:

1. Navigate to **Common Services** > **Tenant Management**.
2. Select the tenant and switch to **Deployment Profiles**.
3. Confirm that the **Profile Association Status** is **Complete**.

   <figure><img src="../../../.gitbook/assets/tenant-management-complete.png" alt=""></figure>
{% endstep %}
{% endstepper %}

## Edit or Update a Deployment Profile <a href="#task-xfd_wjg_bhc" id="task-xfd_wjg_bhc"></a>

You can edit an existing deployment profile on the CSP as long as AI Supply Chain Security supports your updates to the deployment profile. These changes may include changing the number of scans allocated per month.

{% stepper %}
{% step %}
Log in to the Palo Alto [Customer Support Portal](https://support.paloaltonetworks.com/Support/Index) (CSP).
{% endstep %}

{% step %}
In the CSP dashboard, click on the three dots (ellipsis or overflow menu) next to your deployment profile.

<figure><img src="../../../.gitbook/assets/edit-deployment-profile.png" alt=""></figure>
{% endstep %}

{% step %}
Edit, delete or deactivate the deployment profile.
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
{% endstep %}
{% endstepper %}
