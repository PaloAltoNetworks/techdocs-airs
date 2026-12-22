---
description: Cloud Tracer is an automated network path analysis tool that bridges network operations and security by simulating hop-by-hop traffic flows across AWS and Azure environments. Without sending live probe traffic, it evaluates route tables, NAT configurations, cloud-native security groups, and firewall policies.
source_url: https://docs.paloaltonetworks.com/prisma-airs/ai-runtime-security/airs-vm-firewall/cloud-tracer/configure-cloud-tracer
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

# Diagnose Multi-Cloud Network Connectivity and Security Policy Issues

<a href="https://docs.paloaltonetworks.com/content/dam/techdocs/en_US/pdf/prisma-airs/prisma-airs-ai-runtime-security.pdf" class="button secondary" data-icon="file-pdf">Download PDF</a>

{% columns %}
{% column width="50%" %}
<img src="../../../.gitbook/assets/integration-gears.svg" alt="" data-size="line"> **Where Can I Use This?**

Prisma AIRS AI Runtime Firewall or VM-Series Firewall
{% endcolumn %}

{% column width="50%" %}
<img src="../../../.gitbook/assets/approved-check.svg" alt="" data-size="line"> **What Do I Need?**

<i class="fa-clone">:clone:</i> Strata Cloud Manager Pro

<i class="fa-clone">:clone:</i> PAN-OS 12.1 or later

<i class="fa-clone">:clone:</i> MSF License
{% endcolumn %}
{% endcolumns %}

Cloud Tracer provides end-to-end routing and security path analysis across your cloud (AWS, Azure) infrastructure. It simulates and visualizes traffic flows without sending active probe packets, helping you pinpoint routing misconfigurations, missing security group rules, or blocked firewall policies.

Cloud Tracer supports two primary directional tracing workflows:

* **App to App (East-West):** Traces traffic flows between internal workload endpoints across VPCs/VNets, accounts, regions, or multi-cloud environments (AWS, Azure).
* **App to Internet (North-South Egress) — AWS only:** Traces outbound egress flows initiated by internal workloads heading to public internet destinations.

Cloud Tracer automatically evaluates newly deployed firewalls during automated deployment workflows. It validates that traffic routing through Gateway Load Balancers (GWLB), Transit Gateways (TGW), and Policy-Based Routing (PBR) properly reaches the firewall, and verifies that firewall policy enforcement (Allow/Drop) functions as expected across East-West and North-South egress topologies.

**Supported Egress Topologies (AWS)**

For **App to Internet** egress traces, Cloud Tracer automatically evaluates three standard architectural patterns:

<table>
<thead><tr><th width="154">Egress Topology</th><th width="306">Path Sequence</th><th width="306">Hop Behavior &amp; Boundary</th></tr></thead>
<tbody>
<tr><td><strong>All Protected</strong></td><td>App VPC → VPC Endpoint (GWLBE) → Security VPC → Internet Gateway (IGW) → Internet</td><td>Evaluates the VPC Endpoint, GWLB, and firewall policies up to the IGW. The path terminates at the non-clickable <strong>Internet</strong> node, representing the public internet edge.</td></tr>
<tr><td><strong>Outbound Only</strong></td><td>App VPC → Transit Gateway (TGW) → Security VPC → Firewall → Internet Gateway (IGW) → Internet</td><td>Evaluates Transit Gateway route tables, attachments, Security VPC routing, and firewall policy rules through the IGW to the <strong>Internet</strong> node.</td></tr>
<tr><td><strong>All Protected + Gateway</strong></td><td>App VPC → VPC Endpoint (GWLBE) → GWLB → Security VPC → AWS NAT Gateway → Internet Gateway (IGW) → Internet</td><td>Evaluates GWLB Endpoints, firewall security policies in the Security VPC, AWS NAT Gateway interfaces (SNAT), and IGW routes out to the <strong>Internet</strong> node.</td></tr>
</tbody>
</table>

For **App to Internet** egress traces, Cloud Tracer automatically evaluates three standard architectural patterns:

{% hint style="info" icon="file-pen" %}
* App to Internet tracing is currently supported for **AWS infrastructure only**. Azure and GCP egress tracing are not supported.
* **Destination Address Requirement:** When **App to Internet** is selected, the destination address must be a **public IP address** or valid internet target. Entering a private RFC 1918 IP address (for example: 10.x.x.x, 172.16.x.x, 192.168.x.x) results in a 400 Bad Request validation error ("conflicts with the destination IP").
{% endhint %}

To diagnose cloud network connectivity outages, validate security policy compliance, and automate remediation workflows across your multi-cloud environment, follow these steps to configure and manage traces using Cloud Tracer:

{% stepper %}
{% step %}
Log in to **Strata Cloud Manager** and go to **Insights** > **Cloud Network Security** > **Cloud Tracer**.
{% endstep %}

{% step %}
Click **Run New Trace**.
{% endstep %}

{% step %}
In the **Trace Parameters** dialog, select the required **Traffic Analysis** option:

<figure><img src="../../../.gitbook/assets/app-to-app.png" alt=""></figure>

<figure><img src="../../../.gitbook/assets/prisma-airs-cloud-tracer-trace-history-list.png" alt=""></figure>

* Select **App to App (East-West)** for internal cloud-to-cloud or VPC-to-VPC traffic.
* Select **App to Internet (North-South)** for outbound egress traffic to public internet endpoints.
{% endstep %}

{% step %}
Configure the **Source** and **Destination** details based on your selected trace direction:

**For App to App traces:**

* **Source:** Select Source Cloud Provider (AWS / Azure), Account, Region, VPC/VNet, and Workload/IP address.
* **Destination:** Select Destination Cloud Provider, Account, Region, VPC/VNet, and Target IP address.
* **Protocol & Port:** Specify the target protocol and destination port.

**For App to Internet traces:**

* **Source:** Select Source Cloud Provider (AWS), Account, Region, VPC, Subnet, and Workload.
* **Destination Public IP:** Enter the target public IP address.
* **Protocol & Port:** Select protocol and destination port.
{% endstep %}

{% step %}
Click **Run Trace**.

Cloud Tracer evaluates the path step-by-step and displays a visual path topology:

**Graphical Path:** Review the generated visual map showing each hop from the source workload through Transit Gateways, GWLBs, Firewalls, and NAT Gateways to the destination node (or IGW node).

**Hop Inspection:** Click any hop node in the path to open the detail panel:

<figure><img src="../../../.gitbook/assets/prisma-airs-cloud-tracer-app-to-app-trace-parameters.png" alt=""></figure>

* **Workload Hops:** View ENI/NIC details, attached AWS Security Groups / Azure NSGs, and subnet associations.
* **Gateway Hops:** Inspect TGW attachments, NAT Gateway interface configurations, and VPC route table entries.
* **Firewall Hops:** Review software version, HA status, matching Security Policy rules (Allow/Drop status), Policy-Based Routing (PBR), and NAT evaluations.

**Non-Clickable Internet Node:** For egress traces, the **Internet** node serves as the terminal visualization node after the Internet Gateway (IGW). It is non-clickable because the target destination lies outside the managed cloud fabric. The IGW node preceding it remains fully clickable to view gateway route configurations.
{% endstep %}
{% endstepper %}

## Manage Saved Traces and Trace History <a href="#task-manage-saved-traces" id="task-manage-saved-traces"></a>

Cloud Tracer stores historical trace executions and query parameters for re-testing and compliance auditing.

{% stepper %}
{% step %}
In your Strata Cloud Manager console, go to **Insights** > **Cloud Network Security** > **Cloud Tracer**.

In the **Trace History** page, for egress traces, the destination column reflects the public target IP, while cloud provider/region fields display as N/A.
{% endstep %}

{% step %}
Click any trace entry to reload the full interactive map and saved trace state.
{% endstep %}

{% step %}
To re-run a trace after modifying a Security Group rule, Transit Gateway route, or firewall policy, reopen the corresponding saved query and click **Run Trace** to verify that traffic flow has been restored.

You can save up to 1,000 trace queries with customized names.
{% endstep %}
{% endstepper %}

## Validate Auto-Deployed Firewall Topologies <a href="#task-validate-autodeployed-firewalls" id="task-validate-autodeployed-firewalls"></a>

When your firewalls are auto-deployed in AWS (for example, via GWLB, Security VPC, or Transit Gateway attachments), run a trace for the target source workload and destination endpoint.

{% stepper %}
{% step %}
Click the **Firewall** hop within the generated visual topology path.
{% endstep %}

{% step %}
Verify the following in the Firewall hop detail panel:

* Matching rule evaluation (Allow or Drop status)
* Policy-Based Routing and interface attachment
* Active operational state across the firewall cluster
{% endstep %}

{% step %}
When firewall policies or security group rules are modified during deployment, re-run saved traces from **Trace History** to verify restored connectivity and rule enforcement.
{% endstep %}
{% endstepper %}
