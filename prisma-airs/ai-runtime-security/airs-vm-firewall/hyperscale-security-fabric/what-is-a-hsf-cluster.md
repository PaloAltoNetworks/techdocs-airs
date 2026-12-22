---
description: HSF comprises a collection of closely integrated AIRS firewall instances, offering elasticity, scalability, high throughput, and robust firewall.
source_url: https://docs.paloaltonetworks.com/prisma-airs/ai-runtime-security/airs-vm-firewall/hyperscale-security-fabric/what-is-a-hsf-cluster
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

# What is an HSF Cluster?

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

HSF comprises a collection of closely integrated AIRS firewall instances, offering elasticity, scalability, high throughput, and robust firewall capabilities. HSF provides auto-scalable firewall instances and automated session redistribution across cluster nodes. It supports up to 10 nodes and is scalable to 200 Gbps of throughput. An HSF Cluster is orchestrated and managed through Panorama.

## Architecture of an HSF Cluster

The HSF architecture supports various interface types, including vWire, Layer2, and Layer3, and offers features such as NAT support, SSL decryption, dynamic routing, and IPSec support.

<figure><img src="../../../.gitbook/assets/hsf-architecture1.png" alt=""></figure>

P-Nodes can handle normal throughput and auto-scale S-Nodes to manage fluctuations in traffic. The P-Nodes are not an optional component and act as gateways to the cluster, while the S-Nodes are deployed in the back-end for auto-scaling during burst scenarios.

You can deploy P-Nodes and S-Node in the same or separate hosts. The cluster can be exposed as a single IP using ECMP, eliminating the need for third-party external load balancing. Each session has a primary P-Node owner and a backup P-Node (automatically handled by cluster logic), ensuring high availability and seamless failover. The back-end S-Node serves all P-Nodes for improved performance.

The P-Nodes and S-Node require multiple interfaces for management, traffic, and cluster links, while the other instances are allocated to P-Nodes.
