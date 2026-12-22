---
description: HSF requires an HSF subscription license for the configuration and utilization of the HSF cluster.
source_url: https://docs.paloaltonetworks.com/prisma-airs/ai-runtime-security/airs-vm-firewall/licensing-of-a-hsf-cluster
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

# Licensing of an HSF Cluster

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
{% endcolumn %}
{% endcolumns %}

HSF requires the **free** HSF subscription license (configured in the Prisma AIRS deployment profile) for the configuration and utilization of the HSF cluster. This license is **free** and supplementary to FW-Flex credits for Prisma AIRS and other feature subscription licenses. Each Prisma AIRS instance within the cluster requires individual licensing and will be assigned a unique serial number.

During cluster deployment, the Prisma AIRS | AIRS Network Intercept deployment profile authentication code should be provided to the Panorama HSF cluster orchestration plugin. The orchestration plugin will transmit this authentication code to the cluster nodes as a bootstrap parameter.

The same license authentication code is applicable to both P-Nodes and S-Nodes. Despite the differing CPU footprints between these instance types, the licensing code will procure the necessary credits from the CSP in an amount that matches the number of CPU cores in the instance.
