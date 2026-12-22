---
description: 'Download, install, and upgrade an Prisma AIRS AI Runtime: Network intercept image.'
source_url: https://docs.paloaltonetworks.com/prisma-airs/ai-runtime-security/airs-vm-firewall/upgrade-airs-image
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

# Upgrade Prisma AIRS AI Runtime: Network Intercept

<a href="https://docs.paloaltonetworks.com/content/dam/techdocs/en_US/pdf/prisma-airs/prisma-airs-ai-runtime-security.pdf" class="button secondary" data-icon="file-pdf">Download PDF</a>

{% columns %}
{% column width="50%" %}
<img src="../../../.gitbook/assets/integration-gears.svg" alt="" data-size="line"> **Where Can I Use This?**

* Upgrade Prisma AIRS AI Runtime: Network intercept
{% endcolumn %}

{% column width="50%" %}
<img src="../../../.gitbook/assets/approved-check.svg" alt="" data-size="line"> **What Do I Need?**

<i class="fa-clone">:clone:</i> [Prisma AIRS Licenses](../../prisma-airs-licenses.md)
{% endcolumn %}
{% endcolumns %}

You can upgrade the Prisma AIRS AI Runtime: Network intercept image using the following methods:

* PAN-OS web interface
* PAN-OS CLI
* Panorama

{% hint style="info" icon="file-pen" %}
A minimum of 14GB of memory is required to upgrade to PAN-OS version 12.2.2 from any prior PAN-OS version. Any new installations or version upgrades to PAN-OS 12.2.2 performed on firewalls configured with memory less than 14GB will automatically enter *maintenance mode*.
{% endhint %}

**Download Image from Customer Support Portal**

Search and download the latest firewall image from the Customer Support Portal, then [manually deploy and bootstrap](../../airs-managed-saas-firewall/manual-bootstrap-ai-firewall.md) it in your cloud environment.

* Log in to the Palo Alto Networks [Customer Support Portal](https://support.paloaltonetworks.com/Support/Index).
* Select **Updates** > **Software Updates**.
* In the **Content type**, search for **PAN-OS for AI Runtime Security**.
* Select the **Release type** as **Other**.
* Download the image with the `*.aingfw` extension.

<figure><img src="../../../.gitbook/assets/download-airs-image-on-csp.png" alt=""></figure>

{% tabs %}
{% tab title="Upgrade using PAN-OS Web Interface" %}
Upgrade Prisma AIRS AI Runtime: Network intercept using PAN-OS web interface.

<img src="../../../.gitbook/assets/integration-gears.svg" alt="" data-size="line"> **Where Can I Use This?**

* Upgrade Prisma AIRS AI Runtime: Network intercept

<img src="../../../.gitbook/assets/approved-check.svg" alt="" data-size="line"> **What Do I Need?**

<i class="fa-clone">:clone:</i> [PAN-OS](../../../../ngfw/getting-started/get-started-with-ngfws/README.md) 11.2.2 and above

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
{% endtab %}

{% tab title="Upgrade using PAN-OS CLI" %}
Upgrade Prisma AIRS AI Runtime: Network intercept with PAN-OS CLI.

<img src="../../../.gitbook/assets/integration-gears.svg" alt="" data-size="line"> **Where Can I Use This?**

* Upgrade Prisma AIRS AI Runtime: Network intercept

<img src="../../../.gitbook/assets/approved-check.svg" alt="" data-size="line"> **What Do I Need?**

<i class="fa-clone">:clone:</i> [PAN-OS CLI](../../../../ngfw/pan-os-cli-quick-start/get-started-with-the-cli/README.md)

Use the CLI command on your firewall to upgrade the firewall image. These steps show upgrading the firewall image `11.2.4-h5.aingfw` to `11.2.4-h6.aingfw`, follow the similar steps for your image version.

{% stepper %}
{% step %}
Connect to your firewall server.
{% endstep %}

{% step %}
Check the available versions loaded on the firewall:

{% code overflow="wrap" %}
```
admin@AI-Runtime-Security> request system software check

Version                          Size    Released on          Downloaded
---------------------------------------------------------------------------
11.2.4-h6.aingfw                 1192MB   2025/04/22 07:21:40  no
11.2.4-h5.aingfw                 1192MB   2025/04/22 07:18:01  yes
```
{% endcode %}

The above output shows that the `11.2.4-h6.aingfw` is not downloaded.

{% hint style="info" icon="file-pen" %}
**(PAN-OS 11.2.11 / 12.1.6 and earlier)**: If two entries appear for the same PAN-OS version, they have different SHA-256 values (one regular, one ARM). If the download fails due to a platform mismatch, cancel and download the other image.
{% endhint %}
{% endstep %}

{% step %}
Download a specific version of the firewall image:

{% code overflow="wrap" %}
```
admin@ip-10-100-0-10> request system software download version 11.2.4-h6.aingfw
Download job enqueued with jobid 15
15
```
{% endcode %}
{% endstep %}

{% step %}
Check detailed download logs for a specific job ID from the above output:

{% code overflow="wrap" %}
```
admin@ip-10-100-0-10> show jobs id 15
Enqueued              Dequeued           ID                              Type                         Status Result Completed
------------------------------------------------------------------------------------------------------------------------------
2025/04/22 15:22:29   15:22:29           15                            Downld                            FIN     OK 15:24:14
Warnings:
Details:Successfully downloaded
 Software version: 11.2.4-h6.aingfw
Preloading into software manager
Successfully loaded into software manager
```
{% endcode %}
{% endstep %}

{% step %}
Recheck the available firewall versions loaded on the firewall:

{% code overflow="wrap" %}
```
> request system software check
Version                          Size    Released on          Downloaded
---------------------------------------------------------------------------
11.2.4-h6.aingfw                 1192MB   2025/04/22 07:21:40  yes
11.2.4-h5.aingfw                 1192MB   2025/04/22 07:18:01  yes
```
{% endcode %}

The `11.2.4-h6.aingfw` image is now downloaded.
{% endstep %}

{% step %}
Install the downloaded software (firewall image):

{% code overflow="wrap" %}
```
admin@ip-10-100-0-10> request system software install version 11.2.4-h6.aingfw


Executing this command will install a new version of software. It will not take effect until system is restarted. Warning: PAN-OS install should be performed in a maintenance window to avoid any disruption in traffic. If the system is part of an HA configuration, put it in suspended state before starting the installation. Do you want to continue? (y or n)
Software install job enqueued with jobid 16. Run 'show jobs id 16' to monitor its status. Please reboot the device after the installation is done.
16
```
{% endcode %}
{% endstep %}

{% step %}
View the detailed logs for the above job ID:

{% code overflow="wrap" %}
```
admin@ip-10-100-0-10> show jobs id 16
Enqueued              Dequeued           ID                              Type                         Status Result Completed
------------------------------------------------------------------------------------------------------------------------------
2025/04/22 15:27:45   15:27:45           16                         SWInstall                            FIN     OK 15:29:37
Warnings:
Details:
Software installation of version 11.2.4-h6.aingfw successfully completed. Please reboot to switch to the new version.
```
{% endcode %}
{% endstep %}

{% step %}
Check the current software version:

{% code overflow="wrap" %}
```
admin@ip-10-100-0-10> show system info | match sw-version
sw-version: 11.2.5-h1.aingfw
```
{% endcode %}
{% endstep %}

{% step %}
Restart the firewall:

{% code overflow="wrap" %}
```
admin@ip-10-100-0-10> request restart system


Executing this command will disconnect the current session. Do you want to continue? (y or n) Please type "y" for yes or "n" for no.
Broadcast message from root (pts/1) (Tue Apr 22 15:31:09 2025):
The system is going down for reboot NOW!
Connection to 54.198.183.141 closed.
```
{% endcode %}
{% endstep %}

{% step %}
Ensure the current software version is now upgraded:

{% code overflow="wrap" %}
```
admin@ip-10-100-0-10> show system info | match sw-version
sw-version: 11.2.4-h6.aingfw
```
{% endcode %}
{% endstep %}
{% endstepper %}
{% endtab %}

{% tab title="Upgrade using Panorama" %}
Upgrade Prisma AIRS AI Runtime: Network intercept using Panorama.

<img src="../../../.gitbook/assets/integration-gears.svg" alt="" data-size="line"> **Where Can I Use This?**

* Upgrade Prisma AIRS: Network intercept

<img src="../../../.gitbook/assets/approved-check.svg" alt="" data-size="line"> **What Do I Need?**

<i class="fa-clone">:clone:</i> [Create Prisma AIRS AI Runtime: Network Intercept Deployment Profile for Panorama](../ai-runtime-deployment-profile-panorama.md)

<i class="fa-clone">:clone:</i> Panorama **Software Version:** 11.2.5 and above

<i class="fa-clone">:clone:</i> Prisma AIRSAI Runtime: Network intercept

{% stepper %}
{% step %}
Locally download and install the Prisma AIRS AI Runtime: Network intercept image with `*.aingfw` extension.

When the image is successfully downloaded, the Panorama web interface shows the filename version with `*.aingfw` extension and platform as "AI Runtime Security".

{% hint style="info" icon="file-pen" %}
There is a known issue (PAN-288025) wherein Panorama can’t centrally manage the Prisma AIRS AI Runtime: Network intercept image.

You can **download** (**Panorama > Device Deployment > Software** and **Check Now)** a Panorama managed Prisma AIRS AI Runtime: Network intercept from the Customer Support portal with the `*.aingfw` extension; however, you can't manage it through Panorama. This is because, the device group and template don’t connect when installing the image.

Workaround: Download the image and manually deploy it on the firewall directly with the web interface or PAN-OS CLI commands.

On standalone AIRS firewalls running PAN-OS 11.2.11/12.1.6 or earlier, two images with different SHA-256 checksums may appear for the same PAN-OS version — one for the regular (x86) platform and one for the ARM platform. If you download the wrong platform image, the installation will fail with a *"wrong platform (vmarm)"* error. Cancel the download, select the other image for the same version, and retry. This issue is resolved in PAN-OS 11.2.12 and 12.1.7 (PAN-317773)
{% endhint %}

<figure><img src="../../../.gitbook/assets/airs-upgrade-image-on-panorama.png" alt=""></figure>
{% endstep %}
{% endstepper %}
{% endtab %}
{% endtabs %}
