---
source_url: https://docs.paloaltonetworks.com/prisma-airs/ai-runtime-security/airs-vm-firewall/migrate-vm-series-to-prisma-airs/migrating-vm-series-to-ai-runtime-firewall-airs-vm/migration-on-panorama-managed-firewalls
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
    visible: true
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

# Migration on Panorama Managed Firewalls

<a href="https://docs.paloaltonetworks.com/content/dam/techdocs/en_US/pdf/prisma-airs/prisma-airs-ai-runtime-security.pdf" class="button secondary" data-icon="file-pdf">Download PDF</a>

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
