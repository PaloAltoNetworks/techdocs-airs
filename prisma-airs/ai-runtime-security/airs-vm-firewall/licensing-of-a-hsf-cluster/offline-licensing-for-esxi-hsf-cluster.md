---
description: Use offline license profiles to activate HSF cluster nodes in air-gapped environments without internet connectivity to the Customer Support Portal.
source_url: https://docs.paloaltonetworks.com/prisma-airs/ai-runtime-security/airs-vm-firewall/licensing-of-a-hsf-cluster/offline-licensing-for-esxi-hsf-cluster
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

# Offline Licensing for an ESXi HSF Cluster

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

<i class="fa-clone">:clone:</i> Customer Support Portal deployment profile with Air Gap licensing enabled

<i class="fa-clone">:clone:</i> Panorama Air-Gap License JSON file
{% endcolumn %}
{% endcolumns %}

HSF offline licensing lets you deploy and license HSF cluster nodes in environments that have no direct internet access to the Customer Support Portal. Instead of authenticating each node online, you configure Panorama as a local offline license server using the Software Firewall License plugin. Panorama distributes licenses to cluster nodes using an Air-Gap License JSON file you download from the Customer Support Portal in advance and upload to the plugin.

Offline licensing requires separate license profiles for P-Nodes and S-Nodes. Because P-Nodes and S-Nodes typically have different vCPU footprints, separate profiles let you size credits precisely for each node type. For example, if your deployment uses 8-vCPU P-Nodes and 4-vCPU S-Nodes, you create two authentication codes in Customer Support Portal — one per node type — and configure a separate offline license profile for each. You select both profiles when configuring the HSF deployment in the Software Firewall Orchestration plugin.

{% hint style="info" icon="file-pen" %}
The offline license profile selection cannot be changed after initial deployment. To increase capacity, change subscriptions, or add features, you [update](update-hsf-offline-license-profile.md) the existing profile.
{% endhint %}
