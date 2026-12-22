---
description: 'Upgrade Prisma AIRS AI Runtime: Network intercept using PAN-OS web interface.'
source_url: https://docs.paloaltonetworks.com/prisma-airs/ai-runtime-security/airs-vm-firewall/upgrade-airs-image/upgrade-airs-panos-web-interface
source_modified: Nov 20, 2026
hidden: true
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

# Upgrade using PAN-OS Web Interface

<a href="https://docs.paloaltonetworks.com/content/dam/techdocs/en_US/pdf/prisma-airs/prisma-airs-ai-runtime-security.pdf" class="button secondary" data-icon="file-pdf">Download PDF</a>

{% columns %}
{% column width="50%" %}
<img src="../../../.gitbook/assets/integration-gears.svg" alt="" data-size="line"> **Where Can I Use This?**

* Upgrade Prisma AIRS AI Runtime: Network intercept
{% endcolumn %}

{% column width="50%" %}
<img src="../../../.gitbook/assets/approved-check.svg" alt="" data-size="line"> **What Do I Need?**

<i class="fa-clone">:clone:</i> [PAN-OS](../../../../ngfw/getting-started/get-started-with-ngfws/README.md) 11.2.2 and above
{% endcolumn %}
{% endcolumns %}

{% stepper %}
{% step %}
Log in to your firewall web interface where the Prisma AIRS instance is hosted to initiate the upgrade.
{% endstep %}

{% step %}
Select **DEVICE** > **Software**, and select **check now**.
{% endstep %}

{% step %}
Search for the Prisma AIRS AI Runtime: Network intercept version with the `*.aingfw` extension to upgrade.
{% endstep %}

{% step %}
Select the version you want to install.

{% hint style="info" icon="file-pen" %}
**(PAN-OS 11.2.11 / 12.1.6 and earlier)**: If two entries appear for the same version, select one. If the download fails with a *"wrong platform (vmarm)"* error, cancel and select the other image for the same version.
{% endhint %}
{% endstep %}

{% step %}
Click **Download** to download the selected image.
{% endstep %}

{% step %}
After the download completes, click **Install** for the selected version.
{% endstep %}

{% step %}
Select the desired installation options:

* Reboot the device after installation
* Install and reboot later
{% endstep %}

{% step %}
Click **OK** to confirm and begin installation, and monitor the installation progress.
{% endstep %}

{% step %}
If you didn't select automatic reboot, go to **Device** > **Setup** > **Operations** and click **Reboot Device after installation completes**.
{% endstep %}

{% step %}
After reboot, verify the installed version at **Dashboard** or **Device** > **Software**.

<figure><img src="../../../.gitbook/assets/upgrade-airs-pan-os-web-interface.png" alt=""></figure>
{% endstep %}
{% endstepper %}
