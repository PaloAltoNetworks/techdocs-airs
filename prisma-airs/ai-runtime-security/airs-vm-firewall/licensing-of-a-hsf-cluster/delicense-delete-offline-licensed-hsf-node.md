---
description: Delicense offline-licensed HSF nodes before deleting them to release their allocated status and make the licenses available for reassignment.
source_url: https://docs.paloaltonetworks.com/prisma-airs/ai-runtime-security/airs-vm-firewall/licensing-of-a-hsf-cluster/delicense-delete-offline-licensed-hsf-node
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

# Delicense and Delete the Offline-Licensed HSF Node

<a href="https://docs.paloaltonetworks.com/content/dam/techdocs/en_US/pdf/prisma-airs/prisma-airs-ai-runtime-security.pdf" class="button secondary" data-icon="file-pdf">Download PDF</a>

{% columns %}
{% column width="50%" %}
<img src="../../../.gitbook/assets/integration-gears.svg" alt="" data-size="line"> **Where Can I Use This?**

* Prisma AIRS
{% endcolumn %}

{% column width="50%" %}
<img src="../../../.gitbook/assets/approved-check.svg" alt="" data-size="line"> **What Do I Need?**

<i class="fa-clone">:clone:</i> Software NGFW Credits

<i class="fa-clone">:clone:</i> HSF subscription license

<i class="fa-clone">:clone:</i> Software Firewall License plugin installed on Panorama

<i class="fa-clone">:clone:</i> Software Firewall Orchestration plugin installed on Panorama
{% endcolumn %}
{% endcolumns %}

Before you delete an offline-licensed HSF node, you must ensure that the required HSF cluster is undeployed through the Software Firewall Orchestration plugin. Delicensing changes the node's status from **Allocated** to **Available**, making the license available for assignment to another node.

{% hint style="info" icon="file-pen" %}
* Delicensing does not release the associated credits. The credits remain reserved until you deactivate the license in the Customer Support Portal and upload a new Air-Gap License JSON file to Panorama.
* If an HSF cluster is deployed and the nodes are not connected to Panorama, the allocated serial numbers are not successfully released following a cluster undeployment. Devices continue to be displayed as allocated despite being removed from the HSF. While no active deployments exist and prior deployments have been terminated, subsequent deployment attempts fail due to the unavailability of required credits.

  Use the following op command to manually delicense a device serial number:

  ```
  request plugins sw_fw_license offline-license delicense-device
  serial-number <serial>
  ```
{% endhint %}

## Undeploy an HSF Cluster

To undeploy the cluster, initiate the [undeployment workflow](../undeploy-an-hsf-cluster.md) within the Software Firewall Orchestration plugin.

## Delete a Node

To delete a node, remove the node from the cluster in the Software Firewall Orchestration plugin and commit the change.

To remove an individual HSF cluster node, adjust the firewall count within the Software Firewall Orchestration plugin and initiate the update deployment workflow.

## Reclaim Credits in Customer Support Portal

(`Optional`) If you want to reclaim credits in Customer Support Portal for use in other deployments, perform the following steps:

1. In the Customer Support Portal, locate the license entry for the deleted node and deactivate it.
2. Download the updated Panorama Air-Gap License JSON file.
3. In Panorama, select **Panorama** > **Plugins** > **SW FW License** > **Offline License**.
4. Select the offline license profile and click **Edit**.
5. Upload the new JSON file and click **OK**.
6. Commit the change to Panorama.

<figure><img src="../../../.gitbook/assets/hsf-reclaim-credits1.png" alt=""></figure>

<figure><img src="../../../.gitbook/assets/hsf-deactivate-firewall.png" alt=""></figure>
