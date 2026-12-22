---
description: The HSF cluster comprises P-Nodes and S-Node. Each of these nodes constitutes an independent AI runtime VM instance.
source_url: https://docs.paloaltonetworks.com/prisma-airs/ai-runtime-security/airs-vm-firewall/hyperscale-security-fabric/components-of-a-hsf-cluster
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

# Components of an HSF Cluster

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

The HSF cluster comprises of P-Nodes and S-Node. Each of these nodes constitutes an independent AI runtime VM instance. Interconnectivity between the nodes is facilitated by cluster control and data links. Traffic ingress and egress from the cluster are exclusively routed through the external interfaces within the P-Nodes nodes, which subsequently distribute traffic to other nodes for processing.

<figure><img src="../../../.gitbook/assets/hsf-arch2.png" alt=""></figure>

## P-Nodes

You can configure up to 1-4 P-Nodes (minimum 2 is recommended for resiliency) instances to meet your throughput requirements. Node IDs 1-4 are allocated to them. Your peer router or switch distributes traffic across these instances using ECMP or link aggregation. P-Nodes offer full firewall functionality and can load balance sessions to S-Nodes based on session load and availability. In some scenarios, they can also forward traffic to other P-Nodes within the cluster.

{% hint style="info" icon="file-pen" %}
P-Nodes are statically provisioned and do not support dynamic autoscaling. However, you can manually add or remove instances from the cluster and vertically scale them by adding more CPU and memory resources to existing instances. For optimal performance and consistency, ensure that all P-Nodes have the same resource footprint.
{% endhint %}

## S-Nodes

The S-Nodes are optional components in your network architecture that provide elastic, scalable firewall capacity. You can deploy these instances as part of a cluster, where they interact exclusively with P-Nodes and other S-Nodes within the same cluster. In addition to performing security inspection, the P-Nodes are responsible for load balancing incoming sessions across the S-Nodes, distributing traffic based on load and other criteria. You have the flexibility to dynamically scale the number of S-Nodes in the cluster, with initial support for up to 6 instances in the first phase. Additionally, you can manually scale up individual AI Runtime Security firewall instances vertically to meet increasing demands. It is important to note that there is no fixed mapping between S-Nodes and specific P-Nodes. Any gateway instance can communicate with any firewall instance within the cluster. These S-Nodes run the same Pan-OS image as the P-Nodes but are bootstrapped with different parameters to define their specific role and functionality within the cluster. You will find that each instance in the cluster is equipped with separate interfaces for management, cluster control, and cluster data, facilitating efficient communication and data exchange between cluster members. The S-Nodes along with other cluster components, utilize the VM-Flex license model for obtaining CPU core-based licenses and subscriptions, ensuring proper licensing for your deployment.

The following are the other components needed for an HSF setup:

<table data-header-hidden>
<thead><tr><th width="230"></th><th width="536"></th></tr></thead>
<tbody>
<tr><td><strong>Servers</strong></td><td><p>Servers are needed to deploy HSF nodes. You can:</p><ol><li><p>Deploy HSF nodes on a single host (PoC use-case).</p></li><li><p>Spread across multiple hosts (PaloAlto Networks recommends prod deployment for resilience).</p></li></ol></td></tr>
<tr><td><strong>Hypervisor</strong></td><td><p>ESXi or KVM.</p></td></tr>
<tr><td><strong>TOR switch</strong></td><td><p>A TOR router connects to hosts. The TOR router should be capable of routing and should support ECMP. This TOR router will route the traffic between the workloads and the HSF nodes.</p><p>If ECMP is not available, you can configure static routes as an alternative.</p></td></tr>
<tr><td><strong>NIC cards</strong></td><td><p>Hosts should have supported NIC cards, e.g. Intel x810 or Mellanox ConnectX-6, with at least 4 ports.</p><p>Each P-Node has a minimum of 4 interfaces:</p><ul><li>Data Link (1+): Handles external throughput into the cluster. Scale this based on the specific traffic demands of the individual P-Node.</li><li>Management (1): 1 or 10 Gbps. A dedicated interface for out-of-band or administrative access to the host.</li><li>Cluster Interconnect Link (1): A 10Gbps interface dedicated to internal node-to-node communication and synchronization.</li><li>Traffic Interconnect Link (1): A high-capacity link scaled to accommodate the aggregate traffic of the entire cluster.</li></ul></td></tr>
<tr><td><strong>Interfaces</strong></td><td>Interfaces connect the TOR router to the Host.</td></tr>
<tr><td><strong>SFP’s</strong></td><td>10G/25G SFP’s are supported.</td></tr>
<tr><td><strong>Networking cables</strong></td><td>Fiber cables.</td></tr>
</tbody>
</table>
