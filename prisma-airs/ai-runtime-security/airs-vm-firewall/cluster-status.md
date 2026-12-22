---
description: View the different Cluster statuses.
source_url: https://docs.paloaltonetworks.com/prisma-airs/ai-runtime-security/airs-vm-firewall/cluster-status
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

# Cluster Status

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

The following are different Cluster Statuses:

<table>
<thead><tr><th width="168">Status</th><th width="598">Description</th></tr></thead>
<tbody>
<tr><td>Not Deployed</td><td>Appears when the configuration is committed and the deploy button is not yet triggered.</td></tr>
<tr><td>Deploying</td><td>Appears when the deploy button is triggered and the deployment is in progress.</td></tr>
<tr><td>Autoscaling (if autoscale enabled)</td><td>Appears when autoscale-in is triggered by the plugin and is continuing.</td></tr>
<tr><td>Autoscaling (if autoscale enabled)</td><td>Appears when autoscale-out is triggered by the plugin and is continuing.</td></tr>
<tr><td>Warning</td><td>Appears when the Nodes are deployed, but not all nodes are in <strong>ONLINE</strong> state.</td></tr>
<tr><td>Success</td><td>Appears when the Nodes are deployed, connected to panorama and are in <strong>ONLINE</strong> state.</td></tr>
<tr><td>Failure</td><td>Indicates a failure during the cluster deployment process.</td></tr>
<tr><td>Deleting</td><td>Appears when the Undeploy button is triggered and the deletion of VM HSF cluster in progress.</td></tr>
</tbody>
</table>
