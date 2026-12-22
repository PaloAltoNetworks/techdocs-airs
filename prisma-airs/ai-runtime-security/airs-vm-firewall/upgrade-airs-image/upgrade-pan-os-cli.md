---
description: 'Upgrade Prisma AIRS AI Runtime: Network intercept with PAN-OS CLI.'
source_url: https://docs.paloaltonetworks.com/prisma-airs/ai-runtime-security/airs-vm-firewall/upgrade-airs-image/upgrade-pan-os-cli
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

# Upgrade using PAN-OS CLI

<a href="https://docs.paloaltonetworks.com/content/dam/techdocs/en_US/pdf/prisma-airs/prisma-airs-ai-runtime-security.pdf" class="button secondary" data-icon="file-pdf">Download PDF</a>

{% columns %}
{% column width="50%" %}
<img src="../../../.gitbook/assets/integration-gears.svg" alt="" data-size="line"> **Where Can I Use This?**

* Upgrade Prisma AIRS AI Runtime: Network intercept
{% endcolumn %}

{% column width="50%" %}
<img src="../../../.gitbook/assets/approved-check.svg" alt="" data-size="line"> **What Do I Need?**

<i class="fa-clone">:clone:</i> [PAN-OS CLI](../../../../ngfw/pan-os-cli-quick-start/get-started-with-the-cli/README.md)
{% endcolumn %}
{% endcolumns %}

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
