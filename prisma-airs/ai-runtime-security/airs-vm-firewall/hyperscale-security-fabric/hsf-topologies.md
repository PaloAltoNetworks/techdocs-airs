---
description: Common HSF topologies.
source_url: https://docs.paloaltonetworks.com/prisma-airs/ai-runtime-security/airs-vm-firewall/hyperscale-security-fabric/hsf-topologies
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

# HSF Topologies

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

The following are common HSF topologies:

{% hint style="info" icon="file-pen" %}
These are not the only topologies; you may choose your own sizing to get in-between

throughputs.
{% endhint %}

<table>
<thead><tr><th width="120">Hardware (Minimum)</th><th width="84">Servers</th><th width="129">Links</th><th width="77">P-Node</th><th width="77">S-Node</th><th width="89">VCPU</th><th width="93">Memory</th><th width="97">Hard disk</th></tr></thead>
<tbody>
<tr><td><strong>5 Gbps</strong></td><td>1</td><td><p><strong>Total: 10 10G links</strong></p><p>Management link + 4 links per P-Node</p></td><td>2</td><td>0</td><td><p><strong>Total: 10 vCPU</strong></p><p>5 vCPU per P-Node</p></td><td><p><strong>Total: 32G</strong></p><p>16G per P-Node</p></td><td><p><strong>Total: 120G</strong></p><p>60G per P-Node</p></td></tr>
<tr><td><strong>10 Gbps</strong></td><td>1</td><td><p><strong>Total: 10 10G links</strong></p><p>Management link + 4 links per node</p></td><td>2</td><td>0 (can auto-scale)</td><td><p><strong>Total: 20 vCPU</strong></p><p>10 vCPU per P-Node</p></td><td><p><strong>Total: 32G</strong></p><p>16G per P-Node</p></td><td><p><strong>Total: 120G</strong></p><p>60G per P-Node</p></td></tr>
<tr><td><p><strong>+Auto-scale</strong></p><p><strong><em>(5 - 10 Gbps use-case)</em></strong></p></td><td>+1</td><td><p><strong>Total links:</strong></p><p>Management link + 2 links per S-Node</p></td><td>N/A</td><td>Up to 6</td><td>4 vCPU per S-Node</td><td>8G per S-Node</td><td>60G per S-Node</td></tr>
<tr><td><p><strong>130 Gbps</strong></p><p><em>(Auto-scale up to 2 extra S-Nodes using the S-Node profiles provided)</em></p></td><td>5</td><td><p>Management link + 4 links per P-Node</p><p>Management link + 2 links per S-Node</p></td><td>2</td><td>4</td><td><p><strong>Total: 22 vCPU (P-Nodes), 128 vCPU (S-Nodes)</strong></p><p>11 vCPU per P-Node</p><p>32 vCPU per S-Node</p></td><td><p><strong>Total:</strong></p><p><strong>256G (P-Node), 256G (S-Node)</strong></p><p>128G per P-Node</p><p>64G per S-Node</p></td><td><p><strong>Total: 360G</strong></p><p>60G per P-Node</p><p>60G per S-Node</p></td></tr>
<tr><td><strong>200 Gbps</strong></td><td>5</td><td><p>Management link + 4 links per P-Node</p><p>Management link + 2 links per S-Node</p></td><td>3</td><td>6</td><td><p><strong>Total: 24 vCPU (P-Nodes), 192 (S-Nodes)</strong></p><p>8 vCPU per P-Node</p><p>32 vCPU per S-Node</p></td><td><p><strong>Total:</strong></p><p><strong>384G (P-Nodes), 384G (S-Nodes)</strong></p><p>128G per P-Node</p><p>64G per S-Node</p></td><td><p><strong>Total: 540G</strong></p><p>60G per P-Node</p><p>60G per S-Node</p></td></tr>
</tbody>
</table>
