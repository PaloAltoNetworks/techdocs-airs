---
description: Seamlessly migrate VM-Series firewalls to AI Runtime Firewall (AIRS VM) using a single image, enabling licensing-driven mode transitions without.
source_url: https://docs.paloaltonetworks.com/prisma-airs/ai-runtime-security/airs-vm-firewall/migrate-vm-series-to-prisma-airs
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

# Migrate VM-Series to AI Runtime Firewall (AIRS VM)

<a href="https://docs.paloaltonetworks.com/content/dam/techdocs/en_US/pdf/prisma-airs/prisma-airs-ai-runtime-security.pdf" class="button secondary" data-icon="file-pdf">Download PDF</a>

{% columns %}
{% column width="50%" %}
<img src="../../../.gitbook/assets/integration-gears.svg" alt="" data-size="line"> **Where Can I Use This?**

* AI Runtime Firewall (AIRS VM)
* VM-Series
{% endcolumn %}

{% column width="50%" %}
<img src="../../../.gitbook/assets/approved-check.svg" alt="" data-size="line"> **What Do I Need?**

<i class="fa-clone">:clone:</i> VM-Series Firewall licensed by Software NGFW Credits

<i class="fa-clone">:clone:</i> PAN-OS 11.2.13 or later or 12.1.7 or later (for single image)

<i class="fa-clone">:clone:</i> Panorama management server running at the same or a higher PAN-OS version.

<i class="fa-clone">:clone:</i> Strata Cloud Manager
{% endcolumn %}
{% endcolumns %}

You can migrate between VM-Series firewalls and AI Runtime Firewall (AIRS VM) by modifying the associated deployment profile. This workflow is applicable for a standalone management, Panorama, or Strata Cloud Manager.

{% hint style="info" icon="file-pen" %}
Deploying a single image without an associated license, will bring up the firewall in VM-Series mode, by default.
{% endhint %}

By migrating your existing VM-Series firewalls to AI Runtime Firewall (AIRS VM), you can avail the benefits of the following additional features:

| Feature | VM-Series | AIRS |
| - | - | - |
| [AI Security Policies](../../../../network-security/security-policy/administration/security-profiles/ai-security-profile.md) | No | Yes |
| [Container Security](../microperimeter/cni-chaining-concept-overview.md) | No | Yes |
| [Hyper Scale Fabric](../hyperscale-security-fabric/README.md) | No | Yes |
| [Micro-Perimeter](../microperimeter/README.md) | No | Yes |
| [Traffic Objects](../../../../network-security/security-policy/administration/objects/traffic-object/README.md) | No | Yes |

{% hint style="info" icon="file-pen" %}
**Before starting the migration:**

* Before initiating, ensure all firewalls intended for migration are [upgraded to the single image](../universal-image-for-prisma-airs.md) (PAN-OS 11.2.13 or later or 12.1.7 or later) and your Panorama instance runs the same or a higher version than the devices it manages.
* Migrating VM-Series to AI Runtime Firewall (AIRS VM) would consume more credits and the system checks for available credits and re-calculates it. If the credits are insufficient, then the migration is blocked.
* If your deployment profile contains more than 200 firewalls, the migration cannot be performed from the CSP. Please [contact support](https://support.paloaltonetworks.com/Support/Index) to carry out this migration.
* End-to-end migration can take up to 30 mins.
{% endhint %}
