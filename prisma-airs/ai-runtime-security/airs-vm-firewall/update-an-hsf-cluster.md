---
description: Instructions for Updating an HSF Cluster.
source_url: https://docs.paloaltonetworks.com/prisma-airs/ai-runtime-security/airs-vm-firewall/update-an-hsf-cluster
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

# HSF Cluster Updates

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

You can update the HSF cluster to do any of the following:

* Change in memory and vCPU of existing P-Nodes and S-Nodes.
* Add or Delete P-Nodes and S-Nodes
* Change in interface config of existing P-Nodes and S-Nodes
* Change in autoscale config
* Change in the firewall image in case of Rolling upgrade

To update an HSF cluster:

* Change the config of the required cluster and commit.
* Select the HSF cluster and click **Update**.

Should update failures occur due to intermittent issues such as vCenter connectivity or insufficient vCenter resources, please resolve the issue within vCenter and then utilize the **Recover** workflow for the deployment to resume or retry any unperformed updates.
