---
description: Automatically detect and visualize Cloud NGFW for Azure resources in Strata Cloud Manager for a unified topological view of your cloud infrastructure and network dependencies.
source_url: https://docs.paloaltonetworks.com/prisma-airs/ai-inventory/cloud-resource-discovery/discover-cloud-ngfw-for-azure
source_modified: Fri Nov 06 05:17:23 PST 2026
pan_tags:
  - pan:productcategory/prisma-airs
  - pan:book-type/panw-blue-theme
tags:
  - productcategory-prisma-airs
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

# Discovery of Cloud NGFW for Azure on Strata Cloud Manager

<a href="https://docs.paloaltonetworks.com/content/dam/techdocs/en_US/pdf/prisma-airs/ai-inventory.pdf" class="button secondary" data-icon="file-pdf">Download PDF</a>

{% columns %}
{% column width="50%" %}
<img src="../../.gitbook/assets/integration-gears.svg" alt="" data-size="line"> **Where Can I Use This?**

* Cloud NGFW for Azure (Managed by Strata Cloud Manager)
{% endcolumn %}

{% column width="50%" %}
<img src="../../.gitbook/assets/approved-check.svg" alt="" data-size="line"> **What Do I Need?**

<i class="fa-clone">:clone:</i> Azure cloud accounts onboarded onto Strata Cloud Manager with discovery enabled

<i class="fa-clone">:clone:</i> Required cross-account permissions granted for Azure visibility
{% endcolumn %}
{% endcolumns %}

Strata Cloud Manager provides a unified, topological view of your cloud infrastructure and maps network dependencies for Cloud NGFW for Azure. The discovery service enables automated detection and visualization of both existing and newly deployed Azure firewall resources.

{% hint style="info" icon="file-pen" %}
Network changes in Azure can take approximately 10 minutes to reflect in the Strata Cloud Manager discovery view.
{% endhint %}

## Prerequisites

Before you can discover Cloud NGFW for Azure deployments in Strata Cloud Manager, ensure the following requirements are met:

* **Account onboarding**: Onboard your Azure application accounts onto Strata Cloud Manager and ensure the discovery feature is enabled. For more information, see [Onboard Cloud NGFW from Strata Cloud Manager](onboard-and-activate-cloud-account-in-scm/onboard-aws-cloud-account-in-scm.md).
* **Permissions**: Grant the required cross-account permissions to enable visibility into Azure resources. For more information, see Azure Required Permissions. For more information, see [Onboard Cloud NGFW from Strata Cloud Manager](onboard-and-activate-cloud-account-in-scm/onboard-aws-cloud-account-in-scm.md) and [Azure Required Permissions](onboard-and-activate-cloud-account-in-scm/azure-required-permissions.md).

## Discovery and Visualization

The discovery service identifies Cloud NGFW resources in Azure using their unique Resource IDs, enabling accurate mapping across both standard VNet and virtual WAN (vWAN) architectures:

* **Network topology map**: Strata Cloud Manager represents Cloud NGFW as an inline hop on a topological map, showing its exact position within the network traffic flow.
* **Asset inventory**: Strata Cloud Manager automatically detects and displays all Palo Alto Networks-managed firewalls, including those managed by Panorama, Strata Cloud Manager, or local rulestacks.
* **Operational health**: Strata Cloud Manager displays real-time health metrics showing whether instances are healthy or unhealthy. In Azure, a cluster is considered healthy if it has at least one instance in a chosen zone, as it supports cross-zone load balancing.
* **Application-centric view**: You can see the complete traffic path from an application's source to its destination, whether that destination is another cloud application or the public internet.

{% hint style="info" icon="file-pen" %}
Panorama-managed and local rulestack-managed Cloud NGFW for Azure resources are discovered in Strata Cloud Manager, but their serial number and type display as N/A. Only Strata Cloud Manager-managed firewalls show serial number and resource name details.
{% endhint %}

## Supported Deployment Topologies

The discovery service validates two Cloud NGFW for Azure deployment models.

**Centralized VNet peering**

The discovery service examines User Defined Routes (UDRs). For application-to-application traffic to be categorized as protected, the UDR's next hop must target the private IP address of the hub VNet where the Cloud NGFW resource is hosted.

**Azure Virtual WAN (vWAN)**

The discovery service evaluates routing intent inside the Azure Virtual WAN. For application-to-application traffic paths, the routing intent's next hop for private traffic must point explicitly to the Cloud NGFW Network Virtual Appliance (NVA) link.

## Strata Cloud Manager Dashboard Visibility

After you onboard your Cloud NGFW for Azure account and enable discovery in Strata Cloud Manager, discovered resources and their details appear across two primary sections.

**Application-centric view**

In the Strata Cloud Manager console, go to the **Applications** dashboard. The application-centric view provides a tabular list of discovered application assets, including each deployment's protection status (Protected or Unprotected), application type, and cloud provider.

<figure><img src="../../.gitbook/assets/cngfw-azure-discovery-appview.png" alt=""></figure>

**Connectivity view**

Select **Insights** > **Discover & Assets**. The connectivity view provides:

<figure><img src="../../.gitbook/assets/cngfw-azure-discovery-scm-collectview.png" alt=""></figure>

* **Asset mapping**: A visual topology showing application VNets connected through their respective connectivity elements—such as vWAN hubs or VNet peerings—to the firewall cluster.
* **Resource metadata**: Selecting a discovered Cloud NGFW asset shows its Azure Resource ID, subscription path, the total number of applications it protects, and its active deployment mode.
* **Granular traffic status**: Protection profiles broken down by traffic vector—App-to-Internet, Users-to-App, and App-to-Models.
* **Logs and metrics**: When fully managed by Strata Cloud Manager through a global rulestack, the dashboard shows traffic volume metrics (in bytes) and active threat data.
