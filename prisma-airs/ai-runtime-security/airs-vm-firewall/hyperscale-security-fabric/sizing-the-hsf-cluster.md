---
description: Scaling in throughput and session capacity through HSF.
source_url: https://docs.paloaltonetworks.com/prisma-airs/ai-runtime-security/airs-vm-firewall/hyperscale-security-fabric/sizing-the-hsf-cluster
source_modified: Nov 20, 2026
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

# Sizing the HSF Cluster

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

HSF firewalls achieve scalability in throughput and session capacity through the addition of virtual CPUs (vCPUs) to the cluster. To avoid the requirement for maintenance windows (as adding vCPUs to active firewalls necessitates a firewall restart), auto-scaling is accomplished by deploying S-Nodes, which effectively adds more vCPUs to the cluster. The inbuilt load balancer of HSF, situated in the P-Nodes, ensures that the firewall capacity is utilized as uniformly as possible across the cluster. Upon initial cluster deployment, a decision must be made regarding the configuration: whether to deploy a limited number of high-capacity firewalls or a larger quantity of lower-capacity firewalls. The optimal configuration depends on your specific requirements.

The following are the examples illustrating the advantages of both approaches:

* Deploy limited number of high-capacity firewalls:
  * More scalability in the long term (HSF Cluster size has a max of 10 firewalls)
  * Fewer NICs needed
* Deploy larger quantity of lower-capacity firewalls:
  * More efficient usage of credits for firewall scale
  * Smaller failure boundary (e.g. 1 firewall failing loses less capacity compared to 2 firewalls failing)
  * Deploy multiple firewalls using a single socket (firewalls cannot cross NUMA boundaries)

To size your HSF cluster:

1. Select the **Hyperscale Security Fabric** tab.
2. Enter the minimum throughput (your desired baseline throughput without auto-scaling).
3. Enter the minimum number of firewalls (your baseline resilience with no auto-scaling).
4. `(Optional)` Enter your scaling throughput (how much you want to scale, auto or over time, to accommodate network changes).
5. `(Optional)` Enter your additional scale firewalls (number of scale firewalls required to achieve the extra scaling throughput).

{% hint style="info" icon="file-pen" %}
P-Nodes require double the memory of S-Nodes because the additional memory is allocated to the resilience session table. For example, if 10,000 policy rules require Tier 2 Memory, you would deploy S-Nodes with 9–18 GB of memory and P-Nodes with 2x (9–18 GB) memory.
{% endhint %}
