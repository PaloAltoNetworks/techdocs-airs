---
description: Separate mesh traffic into a dedicated Transit VPC to keep AWS multi-AZ firewall deployments highly available during AZ failover.
source_url: https://docs.paloaltonetworks.com/prisma-airs/ai-runtime-security/airs-vm-firewall/transit-vpc-architecture-aws
source_modified: Fri Nov 20 09:12:20 PST 2026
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
    visible: true
  actions:
    visible: true
  anchors:
    visible: true
---

# Transit VPC Architecture (AWS)

<a href="https://docs.paloaltonetworks.com/content/dam/techdocs/en_US/pdf/prisma-airs/prisma-airs-ai-runtime-security.pdf" class="button secondary" data-icon="file-pdf">Download PDF</a>

{% columns %}
{% column width="50%" %}
<img src="../../.gitbook/assets/integration-gears.svg" alt="" data-size="line"> **Where Can I Use This?**

Prisma AIRS - AI Runtime Security
{% endcolumn %}

{% column width="50%" %}
<img src="../../.gitbook/assets/approved-check.svg" alt="" data-size="line"> **What Do I Need?**

<i class="fa-clone">:clone:</i> Prisma AIRS license

<i class="fa-clone">:clone:</i> Access to Strata Cloud Manager

<i class="fa-clone">:clone:</i> A cloud account (AWS) connected to Strata Cloud Manager
{% endcolumn %}
{% endcolumns %}

## Overview

The **Transit VPC Architecture** update enhances High Availability (HA) and fault tolerance for multi-Availability Zone (AZ) deployments running East-West inter-region or cross-VPC mesh traffic. By decoupling mesh network traffic into a dedicated Transit VPC, this feature resolves cross-AZ routing limitations and ensures seamless AZ failover.

<figure><img src="../../.gitbook/assets/airs-transit-vpc-architecture.png" alt=""></figure>

The mesh interfaces are separated from the main Security VPC into a dedicated Transit VPC. Transit Gateway (TGW) Appliance Mode is leveraged to maintain symmetric traffic inspection within each AZ. This eliminates the single preferred endpoint dependency, allowing traffic to route through any available AZ seamlessly in case of an outage. The architecture is fully compatible with legacy single-VPC firewalls and cross-cloud environments.

## Configure Transit VPC CIDR

When you deploy firewall infrastructure in the Strata Cloud Manager portal, you see the following VPC CIDR deployment options:

<figure><img src="../../.gitbook/assets/airs-transit-vpc-cloud-mesh-firewall-deployment.png" alt=""></figure>

* **Cloud Mesh:** Enable the toggle switch to activate cross-region mesh connectivity.
* **Transit VPC CIDR:** Enter a non-overlapping CIDR block (for example, 10.108.0.0/16) specifically assigned to the Transit VPC.
* **Security VPC CIDR:** Specify the primary CIDR block (for example, 10.106.0.0/16) for management, public, and private/trust interfaces.

{% hint style="info" icon="file-pen" %}
* Ensure that both the **Security VPC CIDR** and **Transit VPC CIDR** do not overlap with existing spoke VPCs or corporate networks.
* Prisma AIRS creates the Transit Gateway attachment associated with the Transit VPC and enables **Appliance Mode** on it by default. You don't need to enable it.
* Prisma AIRS doesn't support a managed migration or upgrade from the legacy Security VPC architecture to the Transit VPC Architecture. To move an existing deployment to the Transit VPC Architecture, tear down the deployment and redeploy it.
{% endhint %}

## Supported Deployment Models

<table>
<thead><tr><th width="192">Scenario</th><th width="191">Supported Topology</th><th width="383">Customer Impact</th></tr></thead>
<tbody>
<tr><td><strong>New Deployments</strong></td><td>Transit VPC Architecture</td><td>Full AZ redundancy and fault tolerance enabled by default.</td></tr>
<tr><td><strong>Legacy AWS Deployments</strong></td><td>Legacy Security VPC</td><td>Remains fully supported; no mandatory migration required. Moving to the Transit VPC Architecture requires teardown and redeployment.</td></tr>
<tr><td><strong>Hybrid Mesh Interop</strong></td><td>Transit VPC ↔ Legacy VPC</td><td>Supported. Enables incremental upgrades without downtime.</td></tr>
<tr><td><strong>Cross-Cloud (AWS to Azure or GCP)</strong></td><td>AWS Transit VPC ↔ Azure VNet or GCP VPC</td><td>Supported. Maintains full inter-cloud security inspection.</td></tr>
</tbody>
</table>
