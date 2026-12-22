---
description: Interchange and allocate credits among your Managed AIRS for AWS resources regardless of the cloud deployment method.
source_url: https://docs.paloaltonetworks.com/prisma-airs/ai-runtime-security/managed-ai-runtime-security-for-aws/managed-airs-for-aws-reference/credit-distribution/managed-airs-for-aws-procurement-and-management-with-legacy-cloud-ngfw-credits
source_modified: Nov 20, 2026
pan_tags:
  - pan:productcategory/prisma-airs
  - pan:book-type/panw-blue-theme
tags:
  - productcategory-prisma-airs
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

# Managed AIRS for AWS Procurement and Management with Legacy Cloud NGFW Credits

<a href="https://docs.paloaltonetworks.com/content/dam/techdocs/en_US/pdf/prisma-airs/prisma-airs-ai-runtime-security.pdf" class="button secondary" data-icon="file-pdf">Download PDF</a>

{% columns %}
{% column width="50%" %}
<img src="../../../../.gitbook/assets/integration-gears.svg" alt="" data-size="line"> **Where Can I Use This?**

* Managed AIRS for AWS
{% endcolumn %}

{% column width="50%" %}
<img src="../../../../.gitbook/assets/approved-check.svg" alt="" data-size="line"> **What Do I Need?**

<i class="fa-clone">:clone:</i> Managed AIRS for AWS subscription

<i class="fa-clone">:clone:</i> Palo Alto Networks Customer Support Portal account

<i class="fa-clone">:clone:</i> AWS Marketplace account

<i class="fa-clone">:clone:</i> Credit Admin or Super User role in Customer Support Portal
{% endcolumn %}
{% endcolumns %}

## Activate (Legacy) Cloud NGFW Credits <a href="#task-dh5_k3n_2cc" id="task-dh5_k3n_2cc"></a>

Once you book the order for credits, they become active immediately, and an email is sent to enable you to start using your credits; for example, if you purchased credits for a one year term on September 6, 2026, the credits are active from that day forward, while the term lasts, in the case of this example, until September 5, 2027. The person listed as the administrative contact in the quote receives the activation email. The email provides details about the subscription, the credit pool ID, the subscription start and end date, the number of credits purchased, and the description of the default credit pool. You can use these details to activate credits in your [Customer Support Portal (CSP)](https://support.paloaltonetworks.com/Support/Index) account.

{% hint style="info" icon="file-pen" %}
Palo Alto Networks recommends retaining this email to access information related to your account.
{% endhint %}

Select one of your CSP accounts for the credit pool during activation. Once your credit pool is active, you can manage and allocate the credits to your Managed AIRS for AWS tenants using the Credit Management Application described below.

{% stepper %}
{% step %}
In the email, click **Activate**.

<figure><img src="../../../../.gitbook/assets/managed-airs-aws-credits-email.png" alt=""></figure>
{% endstep %}

{% step %}
After clicking **Activate**, select the CSP account in which you want to activate the credits.
{% endstep %}

{% step %}
Select **Start Activation** to start using your credits by depositing them into the CSP and allocating the credits.

<figure><img src="../../../../.gitbook/assets/managed-airs-aws-credits-activate.png" alt=""></figure>
{% endstep %}

{% step %}
Select the Palo Alto Networks Customer Support Portal account (you can search by account number or name) where you want to deposit the credits and click **Deposit Credits**.

<figure><img src="../../../../.gitbook/assets/managed-airs-aws-credits-deposit-csp.png" alt=""></figure>
{% endstep %}

{% step %}
View your deposited credits in the Customer Support Portal (CSP).

1. In the left navigation pane, select **Product** > **Software/Cloud NGFW Credits**.
2. Verify that an active contract shows the credit pool on this page.
3. Use the **Account Selector** field to ensure that you're viewing the correct account. Select **Go to Details** for a specific pool to see more granular information, such as the deployment profiles (also known as parent deployment profiles) associated with that pool.
{% endstep %}

{% step %}
Click **Go to Cloud NGFW Credits** to access the Cloud NGFW Credit Management application in the [Palo Alto Networks hub](https://apps.paloaltonetworks.com/hub).

<figure><img src="../../../../.gitbook/assets/managed-airs-aws-credits-dashboard.png" alt=""></figure>
{% endstep %}
{% endstepper %}

### Associate Software NGFW Credits with Managed AIRS for AWS Tenant <a href="#associate-software-ngfw-credits-with-managed-airs-for-aws-tenant" id="associate-software-ngfw-credits-with-managed-airs-for-aws-tenant"></a>

Do the following:

* [Step 1: Create a Parent Deployment Profile in Customer Support Portal](#managed-airs-for-aws-procurement-with-legacy-cloud-ngfw-credits_task-eml_m4s_dkc)
* [Step 2: Create a Child Parent Deployment Profile in Credit Management Application](#associate-software-ngfw-credits-with-managed-airs-for-aws-tenant)

The Cloud NGFW [Credit Management Application](https://apps.paloaltonetworks.com/hub) provides a single location where you can manage your purchased credit pools, create deployment profiles, and associate them with your Managed AIRS for AWS tenants.

{% stepper %}
{% step %}
In the hub, click **Cloud NGFW Credit Management**.

<figure><img src="../../../../.gitbook/assets/managed-airs-aws-hub-credit-icon.png" alt=""></figure>

The Cloud NGFW Credit Management application displays the credit pools associated with the CSP account.

<figure><img src="../../../../.gitbook/assets/managed-airs-aws-hub-credit-icon.png" alt=""></figure>

Each credit pool, displayed as an individual tile, provides two options:

* **Check Details** — displays information about the credit pool. If a deployment profile already exists, it appears in the **Deployment Profile** table:

  <figure><img src="../../../../.gitbook/assets/managed-airs-aws-credits-detail-view.png" alt=""></figure>
* **Create Deployment Profile** — creates a deployment profile to consume activated credits from the pool.

{% hint style="success" icon="lightbulb" %}
Before you create a deployment profile, estimate the number of firewalls that will use the configuration. You don't have to deploy all the firewalls at once.
{% endhint %}
{% endstep %}

{% step %}
Click **Create Deployment Profile** and specify the following information:

1. In the **Name** field, use the drop-down to select the **Credit Pool ID** from the list of available options. Enter the corresponding name for the credit pool ID.
2. Choose **Amazon Web Services** for **Cloud Type**.
3. Use the drop-down to select the **Cloud NGFW Serial Number**.

   <div data-gb-custom-block data-tag="hint" data-style="info" data-icon="file-pen" class="hint hint-info"><p>If you don't see a Cloud NGFW Serial number in the drop-down, it's because of the following reasons:</p><ul><li>Your firewall in the Cloud Service Provider's portal isn't registered to the Palo Alto Networks CSP where your credit is deposited. Go to the Cloud Service Provider's portal and register the firewall to the CSP account.</li><li>Your firewall is registered in a different CSP account that you're not part of. Add yourself as an admin to the CSP account and visit the deployment profile screen again. It should display the serial number.</li></ul></div>
4. Specify the **Number of Credits** you want to allocate from the credit pool. The number of available credits from the credit pool appears.
5. (`Optional`) Enter a description.
6. Click **Save**.

After you successfully create the deployment profile, the **CNGFW Credits** page displays the newly created profile along with the number of allocated credits.

<figure><img src="../../../../.gitbook/assets/managed-airs-aws-credits-new-deployment-profile.png" alt=""></figure>
{% endstep %}
{% endstepper %}
