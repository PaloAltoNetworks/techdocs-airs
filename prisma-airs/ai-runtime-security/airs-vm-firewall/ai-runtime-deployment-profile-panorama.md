---
description: 'Create Prisma AIRS AI Runtime: Network intercept deployment profile in Customer Support Portal for Panorama support.'
source_url: https://docs.paloaltonetworks.com/prisma-airs/ai-runtime-security/airs-vm-firewall/ai-runtime-deployment-profile-panorama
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

# Create Prisma AIRS AI Runtime: Network Intercept Deployment Profile for Panorama

<a href="https://docs.paloaltonetworks.com/content/dam/techdocs/en_US/pdf/prisma-airs/prisma-airs-ai-runtime-security.pdf" class="button secondary" data-icon="file-pdf">Download PDF</a>

{% columns %}
{% column width="50%" %}
<img src="../../.gitbook/assets/integration-gears.svg" alt="" data-size="line"> **Where Can I Use This?**

Panorama managed Prisma AIRS AI Runtime: Network intercept
{% endcolumn %}

{% column width="50%" %}
<img src="../../.gitbook/assets/approved-check.svg" alt="" data-size="line"> **What Do I Need?**

<i class="fa-clone">:clone:</i> [Prisma AIRS Licenses](../prisma-airs-licenses.md)

<i class="fa-clone">:clone:</i> [Activate Strata Logging Service](../activate-strata-logging-service.md)

<i class="fa-clone">:clone:</i> [Panorama Managed Prisma AIRS AI Runtime Onboarding Prerequisites](ai-runtime-security-panorama-onboarding-prerequisities.md)
{% endcolumn %}
{% endcolumns %}

This section helps you to create a deployment profile in the Customer Support Portal for Prisma AIRS AI Runtime: Network intercept for Panorama support.

Before you begin, bring up your Panorama using [Install the Panorama Virtual Appliance](../../../panorama/getting-started/set-up-panorama/set-up-the-panorama-virtual-appliance/install-the-panorama-virtual-appliance/README.md).

You can deploy the Panorama™ management server as a [virtual appliance](../../../panorama/getting-started/set-up-panorama/set-up-the-panorama-virtual-appliance/install-the-panorama-virtual-appliance/README.md) or hardware appliance ([M-Series appliance](../../../panorama/getting-started/set-up-panorama/set-up-the-m-series-appliance/README.md)). For a Panorama

virtual appliance, you can:

* [Add a firewall as a managed device](../../../panorama/administration/manage-firewalls/add-a-firewall-as-a-managed-device.md) and the serial number for the server on each firewall.
* Or, enable **Panorama for Management (with Log Collector)** in the deployment profile in the Customer Support Portal. This automatically generates a serial number that you can use to associate the deployment profile with the Hub.

**High-level workflow**:

* Create a deployment profile in the Customer Support Portal for Prisma AIRS AI Runtime: Network intercept managed by Panorama.
* Associate the deployment profile with a tenant service group (TSG).
* Provision Panorama.

{% stepper %}
{% step %}
Log in to the Palo Alto Networks [Customer Support Portal](https://support.paloaltonetworks.com/Support/Index).
{% endstep %}

{% step %}
Select **Products** > **Software/Cloud NGFW Credits**.
{% endstep %}

{% step %}
Locate your credit pool and click **Create Deployment Profile**.
{% endstep %}

{% step %}
Select **AI Runtime Security (Instance)** and click **Next**.

<figure><img src="../../.gitbook/assets/create-deployment-profile-1.png" alt=""></figure>
{% endstep %}

{% step %}
Select **PAN-OS 11.2.2 and above** and click **Next**.
{% endstep %}

{% step %}
Enter the Prisma AIRS details:

1. Deployment **Profile Name**.
2. **Number of Prisma AIRS instances**.
3. **Planned vCPU per instances**.

Review the [Prisma AIRS AI Runtime: Network intercept Setup Prerequisites and Limitations](../airs-managed-saas-firewall/ai-runtime-firewall-prerequisites.md) to validate your configuration.
{% endstep %}

{% step %}
Enable **Panorama for Management (with Log Collector)** to manage the firewall by Panorama. (Strata Cloud Manager is auto-selected by default).

<figure><img src="../../.gitbook/assets/panorama-create-deployment-profile.png" alt=""></figure>
{% endstep %}

{% step %}
Select **Create Deployment Profile**.
{% endstep %}
{% endstepper %}

## Associate a Deployment Profile to a Tenant Service Group (TSG) <a href="#task-p3r_sgt_32c" id="task-p3r_sgt_32c"></a>

After creating your deployment profile, associate the deployment profile with a TSG.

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
Locate your Prisma AIRS deployment profile for Panorama and click **Finish Setup** (Record the AUTH CODE).
{% endstep %}

{% step %}
In the **Activate Subscriptions based on Deployment Profile(s)** form, select the following details:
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
To verify the successful TSG association, log in to [Hub](https://apps.paloaltonetworks.com/).
{% endstep %}

{% step %}
Select **Common Services** > **Tenant Management**, and then select your tenant.

Ensure the **Profile Association Status** shows as **Complete**.

{% hint style="info" icon="file-pen" %}
The deployment profile for Panorama in the Customer Support Portal includes the following subscriptions.

<figure><img src="../../.gitbook/assets/airs-panorama-deployment-profile-subscriptions.png" alt=""></figure>
{% endhint %}
{% endstep %}

{% step %}
Automatically associate a deployment profile with the Hub:

1. **Provision Panorama**: Provision Panorama to generate a serial number and register it as an asset.
   1. Log in to the Palo Alto Networks [Customer Support Portal](https://support.paloaltonetworks.com/Support/Index).
   2. Select **Products** > **Software/Cloud NGFW Credits**.
   3. Locate the credit pool you used to create the deployment profile and click **Details**.
   4. Expand the details of your deployment profile by clicking the down arrow next to its name.
   5. In the upper left-hand corner next to your deployment profile name, click three dots (…) and select **Provision Panorama**.
2. **Confirm Serial Number**: To confirm the serial number for the provisioned Panorama, log in to the [Hub](https://apps.paloaltonetworks.com/).
   * Select **Common Services** > **Device Associations**, and then select your tenant.
3. **Add Serial Number to Panorama**: When you bring up Panorama, add this serial number to it by going to **Panorama > Setup > Management > General Settings**.

Panorama may take up to an hour to push the AI security profiles to the AI core service.
{% endstep %}
{% endstepper %}
