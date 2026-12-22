---
description: 'Upgrade Prisma AIRS AI Runtime: Network intercept using Panorama .'
source_url: https://docs.paloaltonetworks.com/prisma-airs/ai-runtime-security/airs-vm-firewall/upgrade-airs-image/upgrade-airs-on-panorama
source_modified: Fri Nov 20 09:12:20 PST 2026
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

# Upgrade using Panorama

<a href="https://docs.paloaltonetworks.com/content/dam/techdocs/en_US/pdf/prisma-airs/prisma-airs-ai-runtime-security.pdf" class="button secondary" data-icon="file-pdf">Download PDF</a>

{% columns %}
{% column width="50%" %}
<img src="../../../.gitbook/assets/integration-gears.svg" alt="" data-size="line"> **Where Can I Use This?**

* Upgrade Prisma AIRS: Network intercept
{% endcolumn %}

{% column width="50%" %}
<img src="../../../.gitbook/assets/approved-check.svg" alt="" data-size="line"> **What Do I Need?**

<i class="fa-clone">:clone:</i> [Create Prisma AIRS AI Runtime: Network Intercept Deployment Profile for Panorama](../ai-runtime-deployment-profile-panorama.md)

<i class="fa-clone">:clone:</i> Panorama **Software Version:** 11.2.5 and above

<i class="fa-clone">:clone:</i> Prisma AIRSAI Runtime: Network intercept
{% endcolumn %}
{% endcolumns %}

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
