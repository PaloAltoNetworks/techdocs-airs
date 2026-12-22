---
description: Learn the procedures for conducting a rolling upgrade on the HSF cluster.
source_url: https://docs.paloaltonetworks.com/prisma-airs/ai-runtime-security/airs-vm-firewall/rolling-upgrade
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

# Rolling Upgrade

<a href="https://docs.paloaltonetworks.com/content/dam/techdocs/en_US/pdf/prisma-airs/prisma-airs-ai-runtime-security.pdf" class="button secondary" data-icon="file-pdf">Download PDF</a>

{% columns %}
{% column width="50%" %}
<img src="../../.gitbook/assets/integration-gears.svg" alt="" data-size="line"> **Where Can I Use This?**

* Prisma AIRS
{% endcolumn %}

{% column width="50%" %}
<img src="../../.gitbook/assets/approved-check.svg" alt="" data-size="line"> **What Do I Need?**

<i class="fa-clone">:clone:</i> Software NGFW Credits

<i class="fa-clone">:clone:</i> HSF subscription license
{% endcolumn %}
{% endcolumns %}

To execute a rolling upgrade:

1. Ensure that the new image OVA file has been uploaded to the content library on vCenter.
2. Modify the firewall image within the plugin configuration, commit the changes, and then initiate an update.
3. The plugin will download the new firewall image, which can be found under Device Deployment > Software.
4. Upload this image to all nodes within the HSF cluster.

Image installation proceeds one node at a time, commencing with the P-Nodes. Following the successful installation of an image on a node, the node will reboot, and the plugin will await the node's return to an Online state before proceeding to the subsequent node. Should any failure occur or if an upgraded node fails to reach an Online state.

<table data-header-hidden>
<thead><tr><th width="180"></th><th width="586"></th></tr></thead>
<tbody>
<tr><td>If rollback is enabled</td><td>All successfully upgraded nodes will revert to the previous image, and the update workflow will be aborted.</td></tr>
<tr><td>If rollback is disabled</td><td>The remaining nodes will not be upgraded to the newer PAN-OS image, and the update workflow will be aborted.</td></tr>
</tbody>
</table>

{% hint style="info" icon="file-pen" %}
In the event of an upgrade failure caused by an intermittent issue, a recover operation can be utilized to reattempt a previously incomplete plugin update.
{% endhint %}
