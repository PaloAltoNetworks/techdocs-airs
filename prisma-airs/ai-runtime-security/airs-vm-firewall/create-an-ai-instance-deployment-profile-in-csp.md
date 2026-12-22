---
description: Create AI Runtime firewall deployment profile in the Palo Alto Networks customer support portal and associate it with a tenant service .
source_url: https://docs.paloaltonetworks.com/prisma-airs/ai-runtime-security/airs-vm-firewall/create-an-ai-instance-deployment-profile-in-csp
source_modified: Nov 20, 2026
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

# Create and Associate a Deployment Profile for Prisma AIRS AI Runtime Firewall

<a href="https://docs.paloaltonetworks.com/content/dam/techdocs/en_US/pdf/prisma-airs/prisma-airs-ai-runtime-security.pdf" class="button secondary" data-icon="file-pdf">Download PDF</a>

{% columns %}
{% column width="50%" %}
<img src="../../.gitbook/assets/integration-gears.svg" alt="" data-size="line"> **Where Can I Use This?**

* Prisma AIRS AI Runtime Security
{% endcolumn %}

{% column width="50%" %}
<img src="../../.gitbook/assets/approved-check.svg" alt="" data-size="line"> **What Do I Need?**

<i class="fa-clone">:clone:</i> [Prisma AIRS Licenses](../prisma-airs-licenses.md)

<i class="fa-clone">:clone:</i> [Activate Strata Logging Service](../activate-strata-logging-service.md)
{% endcolumn %}
{% endcolumns %}

To deploy Prisma AIRS AI Runtime firewall, create a deployment profile in the Palo Alto Networks Customer Support Portal and associate it with a Tenant Service Group (TSG). The deployment profile defines how many vCPUs and instances you plan to use, and allows the system to allocate credits appropriately.

{% hint style="info" icon="file-pen" %}
Licensing Capacity Limit: Limited to processing up to 10K AI transactions per day per vCPU of Prisma AIRS AI Runtime firewall.
{% endhint %}

{% hint style="success" icon="lightbulb" %}
When you create or associate a deployment profile ensure that you have *registered* the firewall. Registration requires access to the Palo Alto Networks [customer support portal](https://support.paloaltonetworks.com/) and a support account; if you do not have an account, you can [create one](../../../vm-series/activation-and-onboarding/vm-series-firewall-licensing/create-a-support-account.md); see the [registration page](../../../vm-series/activation-and-onboarding/software-ngfw/register-the-vm-series-firewall-software-ngfw-credits.md) for registration steps.
{% endhint %}

{% stepper %}
{% step %}
Log in to the Palo Alto Networks [Customer Support Portal](https://support.paloaltonetworks.com/Support/Index).
{% endstep %}

{% step %}
Select **Products** > **Software/Cloud NGFW Credits**.
{% endstep %}

{% step %}
Locate your credit pool and click **Create Deployment Profile**. This lets you define how credits will be allocated for Prisma AIRS instances.
{% endstep %}

{% step %}
Select **Prisma AIRS: AI Runtime Security (Firewalls)** and click **Next**.
{% endstep %}

{% step %}
Select **PAN-OS 11.2.2 and above** and click **Next**.

PAN-OS is required for managing deployment compatibility and service integration.
{% endstep %}

{% step %}
Enter the Prisma AIRS details:

1. Deployment **Profile Name**.
2. **Number of Prisma AIRS instances**.
3. **Planned vCPU per instances**.

Review the [Prisma AIRS AI Runtime firewall Setup Prerequisites and Limitations](../airs-managed-saas-firewall/ai-runtime-firewall-prerequisites.md) to validate your configuration.
{% endstep %}

{% step %}
`Optional` **Panorama for Management (with Log Collector)** to create a deployment profile for Panorama maanged firewall.
{% endstep %}

{% step %}
Select **Create Deployment Profile**.

{% hint style="info" icon="file-pen" %}
The subscriptions and services used by Prisma AIRS AI Runtime firewall are bundled and pre-configured. That is why, you cannot customize or modify them as part of this deployment.
{% endhint %}

<figure><img src="../../.gitbook/assets/create-deployment-profile-2.png" alt=""></figure>

You’ve now created and associated a deployment profile for Prisma AIRS AI Runtime firewall. This enables you to allocate resources and begin securing AI network traffic across your selected tenant environment.
{% endstep %}
{% endstepper %}

## Associate a Deployment Profile with a TSG <a href="#task-mp1_qbk_wbc" id="task-mp1_qbk_wbc"></a>

After creating a deployment profile for Prisma AIRS, the next step is to associate it with a Tenant Service Group (TSG). This association links your deployment to a specific tenant environment and is required to activate thePrisma AIRS services.

{% hint style="info" icon="file-pen" %}
You must complete this step before onboarding cloud accounts or using runtime services.
{% endhint %}

{% stepper %}
{% step %}
Log in to Palo Alto Networks [Customer Support Portal](https://support.paloaltonetworks.com/Support/Index).
{% endstep %}

{% step %}
Select **Products** > **Software/Cloud NGFW Credits**.
{% endstep %}

{% step %}
Locate the credit pool you used to create the deployment profile and click **Details**.
{% endstep %}

{% step %}
Locate the Prisma AIRS AI Runtime firewall deployment profile and click **Finish Setup**.

<figure><img src="../../.gitbook/assets/associate-tsg-1.png" alt=""></figure>
{% endstep %}

{% step %}
In the **Activate Subscriptions based on Deployment Profile(s)** form, select the following:
{% endstep %}

{% step %}
Select the **Customer Support Account** used to create your deployment profile from the available list.
{% endstep %}

{% step %}
**Select Tenant**.

{% hint style="info" icon="file-pen" %}
Verify that the Strata Logging Service is enabled for this tenant.
{% endhint %}
{% endstep %}

{% step %}
Select a **Region**.
{% endstep %}

{% step %}
In **Select Deployment Profile**, select the deployment profile you created previously.
{% endstep %}

{% step %}
Click **Done**.

{% hint style="info" icon="file-pen" %}
Keep existing deployment profiles checked to maintain their association with the tenant.
{% endhint %}
{% endstep %}

{% step %}
Enable **Cloud Identity Engine** or create a new one for centralized, cloud-based user identity management and enhanced security policy enforcement across your entire Palo Alto Networks deployment.
{% endstep %}

{% step %}
Agree to the **Terms and Conditions**.
{% endstep %}

{% step %}
Click **Activate** and record the Auth Code.

<figure><img src="../../.gitbook/assets/add-to-tsg.png" alt=""></figure>
{% endstep %}

{% step %}
Verify that the TSG association succeeded by logging into the [Hub](https://apps.paloaltonetworks.com/), selecting **Common Services** > **Tenant Management**, and selecting your tenant.

{% hint style="info" icon="file-pen" %}
The initial association between the deployment profile and TSG may take up to 30 minutes.
{% endhint %}

<figure><img src="../../.gitbook/assets/verify-tsg-association.png" alt=""></figure>

{% hint style="info" icon="file-pen" %}
Make sure your Strata Logging Service license is active. If it has expired, renew it before onboarding a cloud account to avoid issues with onboarding or Terraform generation.
{% endhint %}
{% endstep %}
{% endstepper %}
