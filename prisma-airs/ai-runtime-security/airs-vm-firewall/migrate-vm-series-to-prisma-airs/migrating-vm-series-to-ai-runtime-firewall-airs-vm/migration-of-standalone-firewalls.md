---
description: Migrate standalone VM-Series firewalls to Prisma AIRS AI Runtime Firewall using Software NGFW Credits.
source_url: https://docs.paloaltonetworks.com/prisma-airs/ai-runtime-security/airs-vm-firewall/migrate-vm-series-to-prisma-airs/migrating-vm-series-to-ai-runtime-firewall-airs-vm/migration-of-standalone-firewalls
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

# Migration of Standalone Firewalls

<a href="https://docs.paloaltonetworks.com/content/dam/techdocs/en_US/pdf/prisma-airs/prisma-airs-ai-runtime-security.pdf" class="button secondary" data-icon="file-pdf">Download PDF</a>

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
