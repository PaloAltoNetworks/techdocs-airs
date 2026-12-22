---
description: Panorama serves as the central management and orchestration platform for your Hyperscale Security Fabric (HSF) deployment.
source_url: https://docs.paloaltonetworks.com/prisma-airs/ai-runtime-security/airs-vm-firewall/hyperscale-security-fabric/role-of-panorama-in-hsf-cluster-orchestration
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

# Role of Panorama in HSF Cluster Orchestration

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

Panorama serves as the central management and orchestration platform for your Hyperscale Security Fabric (HSF) deployment, providing comprehensive control over the entire firewall cluster through a dedicated plugin. When you deploy HSF in ESXi environments, you use the Panorama plugin to connect to multiple vCenter instances and orchestrate the deployment of both P-Nodes and S-Nodes across your infrastructure. The plugin enables you to select compute resources, map interfaces to port groups, and configure auto-scaling parameters for your cluster components.

Through Panorama, you can add, delete, or manage your HSF cluster as a single logical entity while maintaining visibility into individual cluster members. The platform automatically handles the distribution of configuration updates to all cluster members and provides centralized monitoring capabilities that display real-time metrics for CPU usage, memory consumption, session capacity, and throughput across your deployment. You can configure auto-scaling policies that allow Panorama to dynamically provision additional Prisma AIRS instances when utilization thresholds are exceeded, ensuring your cluster automatically responds to traffic demands without manual intervention.

Panorama also coordinates rolling upgrades across your HSF cluster, maintaining service continuity while sequentially updating individual firewall instances.
