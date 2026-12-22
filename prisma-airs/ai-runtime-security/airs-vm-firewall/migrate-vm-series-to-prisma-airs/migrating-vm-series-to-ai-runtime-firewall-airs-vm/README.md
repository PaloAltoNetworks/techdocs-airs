---
description: Migrate VM-Series firewalls to AI Runtime Firewall (AIRS VM) using Panorama, Strata Cloud Manager, or a standalone firewall.
source_url: https://docs.paloaltonetworks.com/prisma-airs/ai-runtime-security/airs-vm-firewall/migrate-vm-series-to-prisma-airs/migrating-vm-series-to-ai-runtime-firewall-airs-vm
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

# Migrating VM-Series to AI Runtime Firewall (AIRS VM)

<a href="https://docs.paloaltonetworks.com/content/dam/techdocs/en_US/pdf/prisma-airs/prisma-airs-ai-runtime-security.pdf" class="button secondary" data-icon="file-pdf">Download PDF</a>

{% columns %}
{% column width="50%" %}
<img src="../../../../.gitbook/assets/integration-gears.svg" alt="" data-size="line"> **Where Can I Use This?**

* AI Runtime Firewall (AIRS VM)
* VM-Series
{% endcolumn %}

{% column width="50%" %}
<img src="../../../../.gitbook/assets/approved-check.svg" alt="" data-size="line"> **What Do I Need?**

<i class="fa-clone">:clone:</i> VM-Series Firewall licensed by Software NGFW Credits

<i class="fa-clone">:clone:</i> PAN-OS 11.2.13 or later or 12.1.7 or later (for single image)

<i class="fa-clone">:clone:</i> Panorama management server running at the same or a higher PAN-OS version or

Strata Cloud Manager
{% endcolumn %}
{% endcolumns %}

This procedure outlines the steps to migrate an entire deployment profile from VM-Series to AI Runtime Firewall (AIRS VM).

{% tabs %}
{% tab title="Migration on Strata Cloud Manager Managed Firewalls" %}
Migrate Strata Cloud Manager-managed VM-Series firewalls to Prisma AIRS AI Runtime Firewall using Software NGFW Credits.

To migrate Strata Cloud Manager managed VM-Series firewall to AI Runtime Firewall (AIRS VM):

{% stepper %}
{% step %}
Log in to the **Customer Support Portal**.
{% endstep %}

{% step %}
Go to SWFW Credits and identify the **deployment profile** you want to migrate.
{% endstep %}

{% step %}
Select **Options** > **Edit Profile**.

<figure><img src="../../../../.gitbook/assets/migrate-vm-airs1.png" alt=""></figure>
{% endstep %}

{% step %}
Toggle the Firewall Type option from **VM-Series** to **Prisma AIRS**.

<figure><img src="../../../../.gitbook/assets/migrate-vm-airs2.png" alt=""></figure>
{% endstep %}

{% step %}
(Optional) Add or remove subscriptions as needed.
{% endstep %}

{% step %}
Click **Update Deployment Profile** to save changes.
{% endstep %}

{% step %}
Click **View Devices**.

<figure><img src="../../../../.gitbook/assets/migrate-vm-airs3.png" alt=""></figure>

After the migration is completed, you will observe the following on the Software NGFW Devices page:

* The authcode of the firewall remains the same.
* The Deployment Profile Product Type changes to VM or VM-AI based on migration.
* Software NGFW device changes to **AI-powered** under the serial number.

<figure><img src="../../../../.gitbook/assets/migrate-vm-airs4.png" alt=""></figure>

{% hint style="info" icon="file-pen" %}
For Strata Cloud Manager managed devices, the license fetch is triggered automatically once the migration is completed on the CSP.
{% endhint %}
{% endstep %}

{% step %}
Login to the Strata Cloud Manager console and access your tenant to view the revised firewall models after the migration is completed.

1. **Device Associations**: Select **System Settings** > **Device Associations** and view the model updated as AI Runtime Firewall.

   <figure><img src="../../../../.gitbook/assets/migrate-vm-airs10.png" alt=""></figure>
2. **Device Management**: Go to Device Management. The folder containing the devices associated with the migrated deployment profile will show the updated model. The new model details will also be displayed across various subscriptions, including AIOps, Cloud Identity Engine, Strata Logging Service and Command Center.

   <figure><img src="../../../../.gitbook/assets/migrate-vm-airs11.png" alt=""></figure>
{% endstep %}
{% endstepper %}

## High Availability (HA) Support <a href="#task-nqp_lsr_pjc" id="task-nqp_lsr_pjc"></a>

HA pairs can be migrated through Strata Cloud Manager by following the steps 1-7 in Migration on Strata Cloud Manager Managed Firewalls section.

## Migrating AI Runtime Firewall (AIRS VM) to VM-Series <a href="#task-n2b_hbs_pjc" id="task-n2b_hbs_pjc"></a>

To migrate from the **AI Runtime Firewall (AIRS VM)** back to the VM-Series follow the steps 1-7 in Migration on Strata Cloud Manager Managed Firewalls section. Ensure that in step 4, you switch the Firewall Type selection from **Prisma AIRS** to **VM-Series**.

{% hint style="info" icon="file-pen" %}
Migrating AI Runtime Firewall (AIRS VM) to VM-Series would consume lesser credits and the system checks for available credits and re-calculates it.
{% endhint %}
{% endtab %}

{% tab title="Migration on Panorama Managed Firewalls" %}
{% stepper %}
{% step %}
Log in to the **Customer Support Portal**.
{% endstep %}

{% step %}
Go to SWFW Credits and identify the **deployment profile** you want to migrate.
{% endstep %}

{% step %}
Select **Options** > **Edit Profile**.

<figure><img src="../../../../.gitbook/assets/migrate-vm-airs1.png" alt=""></figure>
{% endstep %}

{% step %}
Toggle the Firewall Type option from **VM-Series** to **Prisma AIRS**.

<figure><img src="../../../../.gitbook/assets/migrate-vm-airs2.png" alt=""></figure>
{% endstep %}

{% step %}
(Optional) Add or remove subscriptions as needed.
{% endstep %}

{% step %}
Click **Update Deployment Profile** to save changes.
{% endstep %}

{% step %}
Click **View Devices**.

<figure><img src="../../../../.gitbook/assets/migrate-vm-airs3.png" alt=""></figure>

After the migration is completed, you will observe the following on the Software NGFW Devices page:

* The authcode of the firewall remains the same.
* The Deployment Profile Product Type changes to VM or VM-AI based on migration.

  <figure><img src="../../../../.gitbook/assets/migrate-vm-airs4.png" alt=""></figure>
* Software NGFW devices change to **AI-powered** under the serial number.
* For the firewalls managed by Panorama, once the migration is complete on the CSP, a license refresh must be initiated from Panorama. This can be accomplished through either of the following methods:
  * Manually refresh the license through Managed Devices.
  * Utilize the nightly refresh job in Panorama.

{% hint style="info" icon="file-pen" %}
If your deployment profile contains more than 200 firewalls, the migration cannot be performed from the CSP. Contact [support](https://support.paloaltonetworks.com/Support/Index) to facilitate this migration.
{% endhint %}

<figure><img src="../../../../.gitbook/assets/migrate-vm-airs5.png" alt=""></figure>
{% endstep %}
{% endstepper %}

## Manual License Refresh through Managed Devices <a href="#task-dvr_zkr_pjc" id="task-dvr_zkr_pjc"></a>

{% stepper %}
{% step %}
Ensure that the Panorama has connectivity to the PaloAlto update server.
{% endstep %}

{% step %}
Go to Managed Devices to identify and select the specific firewalls for immediate migration and click **Refresh**. After the license update is complete, the firewall licenses will be updated and the model change is displayed.

<figure><img src="../../../../.gitbook/assets/migrate-vm-airs6.png" alt=""></figure>
{% endstep %}

{% step %}
To confirm the migration, inspect the Licenses section to ensure the new AIRS license is updated. This update can also be verified directly on the device.

<figure><img src="../../../../.gitbook/assets/migrate-vm-airs7.png" alt=""></figure>
{% endstep %}
{% endstepper %}

## Nightly License Refresh on Panorama <a href="#task-ezr_4pr_pjc" id="task-ezr_4pr_pjc"></a>

Panorama runs an automated nightly job to ensure license refreshes.

{% hint style="info" icon="file-pen" %}
For firewalls managed by Panorama, it is necessary to re-push the Traffic Objects and AI Profile settings to the newly migrated AIRS firewall.
{% endhint %}

## High Availability (HA) Support <a href="#task-nqp_lsr_pjc" id="task-nqp_lsr_pjc"></a>

HA pairs can be migrated through Strata Cloud Manager or Panorama by following the steps 1-7 in Migration on Panorama Managed Firewalls section.

## Migrating AI Runtime Firewall (AIRS VM) to VM-Series <a href="#task-n2b_hbs_pjc" id="task-n2b_hbs_pjc"></a>

To migrate from the **AI Runtime Firewall (AIRS VM)** back to the VM-Series follow the steps 1-7 in n Migration on Panorama Managed Firewalls section. Ensure that in step 4, you switch the Firewall Type selection from **Prisma AIRS** to **VM-Series**.

{% hint style="info" icon="file-pen" %}
Migrating AI Runtime Firewall (AIRS VM) to VM-Series would consume lesser credits and the system checks for available credits and re-calculates it.
{% endhint %}
{% endtab %}

{% tab title="Migration of Standalone Firewalls" %}
Migrate standalone VM-Series firewalls to Prisma AIRS AI Runtime Firewall using Software NGFW Credits.

To migrate standalone firewall to AI Runtime Firewall (AIRS VM):

{% stepper %}
{% step %}
Log in to the **Customer Support Portal**.
{% endstep %}

{% step %}
Go to SWFW Credits and identify the **deployment profile** you want to migrate.
{% endstep %}

{% step %}
Select **Options** > **Edit Profile**.

<figure><img src="../../../../.gitbook/assets/migrate-vm-airs1.png" alt=""></figure>
{% endstep %}

{% step %}
Toggle the Firewall Type option from **VM-Series** to **Prisma AIRS**.

<figure><img src="../../../../.gitbook/assets/migrate-vm-airs2.png" alt=""></figure>
{% endstep %}

{% step %}
(Optional) Add or remove subscriptions as needed.
{% endstep %}

{% step %}
Click **Update Deployment Profile** to save changes.
{% endstep %}

{% step %}
Click **View Devices**.

<figure><img src="../../../../.gitbook/assets/migrate-vm-airs3.png" alt=""></figure>

After the migration is completed, you will observe the following on the Software NGFW Devices page:

* The authcode of the firewall remains the same.
* The Deployment Profile Product Type changes to **VM** or **VM-AI** based on migration.
* Software NGFW device changes to **AI-powered** under the serial number.

<figure><img src="../../../../.gitbook/assets/migrate-vm-airs4.png" alt=""></figure>
{% endstep %}

{% step %}
[Refetch the license](../../../../../vm-series/activation-and-onboarding/vm-series-models/activate-the-license/activate-the-license-for-the-vm-series-firewall-standalone-version.md) on the device.

<figure><img src="../../../../.gitbook/assets/migrate-vm-airs8.png" alt=""></figure>
{% endstep %}

{% step %}
The model is updated, after the license is applied.

<figure><img src="../../../../.gitbook/assets/migrate-vm-airs9.png" alt=""></figure>
{% endstep %}
{% endstepper %}

## High Availability (HA) Support <a href="#task-nqp_lsr_pjc" id="task-nqp_lsr_pjc"></a>

HA pairs can be migrated through Strata Cloud Manager or Panorama by following the steps 1-7 in Migration of Standalone Firewalls section.

{% hint style="info" icon="file-pen" %}
For standalone pairs, an interim model mismatch will occur during migration, which temporarily prevents the synchronization of running configurations. To manage this, it is recommended that you refresh the license on the passive device first, followed by the active device.
{% endhint %}

## Migrating AI Runtime Firewall (AIRS VM) to VM-Series <a href="#task-n2b_hbs_pjc" id="task-n2b_hbs_pjc"></a>

To migrate from the **AI Runtime Firewall (AIRS VM)** back to the VM-Series follow the steps 1-7 in Migration of Standalone Firewalls section. Ensure that in step 4, you switch the Firewall Type selection from **Prisma AIRS** to **VM-Series**.

{% hint style="info" icon="file-pen" %}
Migrating AI Runtime Firewall (AIRS VM) to VM-Series would consume lesser credits and the system checks for available credits and re-calculates it.
{% endhint %}
{% endtab %}
{% endtabs %}
