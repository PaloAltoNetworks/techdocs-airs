---
description: Streamline firewall deployments with the same image for VM-Series and Prisma AIRS. This image offers flexible, license-driven operational modes.
source_url: https://docs.paloaltonetworks.com/prisma-airs/ai-runtime-security/airs-vm-firewall/universal-image-for-prisma-airs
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

# Deployment Workflow for VM-Series and Prisma AIRS

<a href="https://docs.paloaltonetworks.com/content/dam/techdocs/en_US/pdf/prisma-airs/prisma-airs-ai-runtime-security.pdf" class="button secondary" data-icon="file-pdf">Download PDF</a>

{% columns %}
{% column width="50%" %}
<img src="../../.gitbook/assets/integration-gears.svg" alt="" data-size="line"> **Where Can I Use This?**

* Prisma AIRS
* VM-Series
{% endcolumn %}

{% column width="50%" %}
<img src="../../.gitbook/assets/approved-check.svg" alt="" data-size="line"> **What Do I Need?**

<i class="fa-clone">:clone:</i> PAN-OS version 11.2.11, 12.1.5 or later

<i class="fa-clone">:clone:</i> VM-Series or Prisma AIRS authcode
{% endcolumn %}
{% endcolumns %}

The single image for Palo Alto Networks® software firewalls simplifies deployments and upgrades with a single image allowing a single image to operate dynamically as either a VM-Series firewall or a Prisma AI Runtime Security (AIRS) firewall. The associated license determines the operational mode at runtime, streamlining deployment and management by eliminating the need for separate images.

{% hint style="info" icon="file-pen" %}
Prisma AIRS deployment profiles are no longer bundled and are now available as Ala Carte options.

The Prisma AIRS firewall image file available on the CSP is now changed from **PanOSAINgfw\_vm-X.X.X.aingfw** to **PanOS\_vm-X.X.X**.
{% endhint %}

## Prerequisites for Prisma AIRS Devices <a href="#task-lgj_1ml_k3c" id="task-lgj_1ml_k3c"></a>

* **Minimum vCPU Requirements** - Ensure your firewall has a minimum of 2 vCPUs.
* **Supported Processor Architectures** - Prisma AIRS is now supported on both x86 and ARM starting with version 12.1.5 and 11.2.11

## Configure Universal Image Deployment Profiles <a href="#task-dgc_kml_k3c" id="task-dgc_kml_k3c"></a>

This section provides a step-by-step walkthrough for configuring new deployment profiles and migrating the existing ones.

{% hint style="info" icon="file-pen" %}
You can continue to use your existing deployment profile with this image as well.
{% endhint %}

{% stepper %}
{% step %}
Create Deployment Profile.

1. Log in to the Palo Alto Networks [Customer Support Portal](https://support.paloaltonetworks.com/Support/Index).
2. Select **Products** > **Software/Cloud NGFW Credits**.
3. Click **Create New Deployment Profile**
{% endstep %}

{% step %}
Select a Deployment Profile Type.

1. On the **Select Deployment Profile Type** screen, choose one of the following primary deployment types and click **Next**:
   * Prisma AIRS: There are two methods to create a Prisma AIRS deployment profile
     * Recommended workflow:
       * Select Virtual Firewall and click **Next**:
         * Select the licensing type: **Fixed vCPU models** or **Flexible vCPUs** (recommended) and click **Next**.
         * Click the firewall type: Prisma AIRS
       * Alternative workflow: Select **AI Runtime Security (Firewalls)** under Prisma AIRS and click **Next**.

       <div data-gb-custom-block data-tag="hint" data-style="info" data-icon="file-pen" class="hint hint-info"><p>Legacy AI-related deployment profile - <em>AI Runtime Security (Instance)</em>is now deprecated.</p></div>

       <figure><img src="../../.gitbook/assets/ui-cdp.png" alt=""></figure>
   * VM-Series: To create a **VM-Series deployment profile**, the recommended workflow is:
     1. Select Virtual Firewall and click **Next**.
     2. Select the licensing type: **Fixed vCPU models** or **Flexible vCPUs** (recommended) and click **Next**.
     3. Click firewall type: VM-Series.
{% endstep %}

{% step %}
(Recommended) Configure a Virtual Firewall Deployment Profile (Prisma AIRS or VM-Series).

1. Virtual Firewall deployment profiles allow you to choose the desired firewall type:
   * **Prisma AIRS (Recommended - Next-Gen VM-Series with many more new capabilities)**. This option includes all functionalities of VM-Series, plus Container Network Security, Micro-Perimeter, AI Security, and Hyperscale Security Fabric.
   * **VM-Series** - This option allows you to configure a standard VM-Series firewall.
2. If you selected **Prisma AIRS: AI Runtime Security (Firewalls)** in the previous step, the system navigates directly to the Virtual Firewall DP configuration screen with **Prisma AIRS** pre-selected and is not editable.
3. Configure the deployment profile details by referring to [Create and Associate a Deployment Profile for Prisma AIRS AI Runtime Firewall](create-an-ai-instance-deployment-profile-in-csp.md) (continue from step 6 onwards).
4. For VM-Series, configure the deployment profile details, by referring to the [VM-Series deployment profile](../../../vm-series/activation-and-onboarding/software-ngfw/create-a-deployment-profile-vm-series.md) (continue from the steps 1.b onwards).

   <div data-gb-custom-block data-tag="hint" data-style="info" data-icon="file-pen" class="hint hint-info"><p>You cannot create new deployment profiles for deprecated types such as AI Runtime Security (Instance). Instead use AI Runtime Security (Firewalls).</p></div>
{% endstep %}
{% endstepper %}

## Panorama Deployment <a href="#task-lgj_1m8_k7d" id="task-lgj_1m8_k7d"></a>

**Panorama Upgrade or Downgrade**:

{% stepper %}
{% step %}
For Panorama-managed upgrades to the 11.2.11+ or 12.1.5+ image, select **Device Deployment** > **Software** in Panorama.
{% endstep %}

{% step %}
Download the image with platform type **vm,AI Runtime Security**.

<figure><img src="../../.gitbook/assets/uni-image-panorama.png" alt=""></figure>

{% hint style="info" icon="file-pen" %}
Upgrade or Downgrade Prisma AIRS to version 11.2.11+:

1. To upgrade or downgrade Prisma AIRS to version 11.2.11, you must first download the 11.2.0 base image.
2. While downloading the 11.2.0 base image for Prisma AIRS device, you will encounter the following error, which is a known issue.

   `Image not for AI-Runtime-Security model.`

   `Failed to load into software manager. Please retry.`

   `Post processing failed. Please retry.`
3. The 11.2.0 image will download successfully to the device despite the error message.
{% endhint %}

<figure><img src="../../.gitbook/assets/uni-image-panorama2.png" alt=""></figure>
{% endstep %}

{% step %}
Close the error and proceed to deploy the required 11.2.11 image.
{% endstep %}
{% endstepper %}
