---
description: Instructions to undeploy an HSF Cluster.
source_url: https://docs.paloaltonetworks.com/prisma-airs/ai-runtime-security/airs-vm-firewall/undeploy-an-hsf-cluster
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

# Undeploy an HSF Cluster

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

To undeploy a HSF cluster, select the HSF cluster and click **Undeploy**. Should the initial attempt to undeploy fail, the user may re-engage the button, prompting the plugin to initiate a retry of the deletion workflow.

Undeploy triggers the following actions:

1. Delicenses the virtual machines.
2. Removes virtual machines, dummy port groups, and vSwitches created by the plugin.
3. Deletes Panorama configurations established by the plugin for the deployment.
   1. Disassociates devices from Device Groups (DG), Template Stacks (TS), and Log Collector Groups (LCG).
   2. Deletes Device Groups (if plugin-created).
   3. Deletes Template Stacks (plugin-created).
   4. Deletes clusters (plugin-created).
   5. Removes devices listed under managed devices.
   6. Commits changes.
4. Removes the corresponding database entry in the plugin for the deployment.
