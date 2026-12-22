---
description: Learn how to configure autoscale for AI Runtime Security Firewalls.
source_url: https://docs.paloaltonetworks.com/prisma-airs/ai-runtime-security/airs-vm-firewall/configure-autoscale-for-ai-runtime-security-firewalls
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

# Configure Autoscale for AI Runtime Security Firewalls

<a href="https://docs.paloaltonetworks.com/content/dam/techdocs/en_US/pdf/prisma-airs/prisma-airs-ai-runtime-security.pdf" class="button secondary" data-icon="file-pdf">Download PDF</a>

{% columns %}
{% column width="50%" %}
<img src="../../.gitbook/assets/integration-gears.svg" alt="" data-size="line"> **Where Can I Use This?**

* Prisma AIRS AI Runtime Security
{% endcolumn %}

{% column width="50%" %}
<img src="../../.gitbook/assets/approved-check.svg" alt="" data-size="line"> **What Do I Need?**

<i class="fa-clone">:clone:</i> [Prisma AIRS Licenses](../prisma-airs-licenses.md)

<i class="fa-clone">:clone:</i> [Activate Strata Logging Service](../activate-strata-logging-service.md)
{% endcolumn %}
{% endcolumns %}

Configuring **Autoscaling** allows your software firewalls to automatically adjust based on real-time traffic demands. This ensures your security posture remains robust during traffic surges while maintaining cost efficiency during periods of low demand.

**How it Works**

The firewall publishes specific performance metrics to your cloud provider (such as Amazon CloudWatch), which then triggers scaling events.

* **Scale-Out:** When traffic increases and thresholds are met, new firewall instances are provisioned to handle the load.
* **Scale-In:** When traffic decreases and firewalls are deactivated, the system automatically removes them from your inventory and reclaims licenses for the global pool, making them available for future scaling events.

**Scaling Models**

During deployment, you can choose between two scaling models:

<table>
<thead><tr><th width="195">Model</th><th width="571">Description</th></tr></thead>
<tbody>
<tr><td>Static</td><td>Maintains a fixed number of firewall instances regardless of traffic fluctuations.</td></tr>
<tr><td>Dynamic</td><td>Automatically adjusts the number of instances based on selected performance metrics, providing fine-grained control over your infrastructure.</td></tr>
</tbody>
</table>

{% hint style="info" icon="file-pen" %}
The firewall publishes autoscaling metrics to the respective cloud. Within Strata Cloud Manager, this implementation allows you to choose one or more autoscaling metric and the corresponding threshold to trigger *scale-in*, *scale-out* actions.
{% endhint %}

<table>
<thead><tr><th width="283">Metric</th><th width="483">Description</th></tr></thead>
<tbody>
<tr><td><p><strong>Dataplane CPU Utilization (%)</strong></p></td><td><p>Monitors dataplane CPU usage and measures the traffic load on the firewall.</p></td></tr>
<tr><td><p><strong>Dataplane Packet Buffer Utilization (%)</strong></p></td><td><p>Monitors dataplane buffer usage and measures buffer utilization. If you have a sudden burst in traffic, monitoring your buffer utilization allows you to ensure that the firewall does not deplete the dataplane buffer, which results in dropped packets.</p></td></tr>
<tr><td><p><strong>GlobalProtect Gateway Active Tunnels</strong></p></td><td><p>Monitors the number of active GlobalProtect sessions on a firewall deployed as a GlobalProtect gateway. Use this metric if you use this VM-Series firewall as a VPN gateway to secure remote users. Check the datasheet for the maximum number of active tunnels supported for your firewall model.</p></td></tr>
<tr><td><p><strong>GlobalProtect Gateway Tunnel Utilization (%)</strong></p></td><td><p>Monitors the active GlobalProtect tunnels on a gateway and measures tunnel utilization. Use this metric if you use this VM-Series firewall as a VPN gateway to secure remote users.</p></td></tr>
<tr><td><strong>panSessionConnectionsPerSecond</strong></td><td><p>Monitors the new connection establish rate per second.</p></td></tr>
<tr><td><strong><strong>panSessionThroughputKbps</strong></strong></td><td><p>Monitors the throughput in Kbps.</p></td></tr>
<tr><td><strong>panSessionThroughputPps</strong></td><td><p>Monitors the number of packets per second.</p></td></tr>
<tr><td><p><strong>Sessions Active</strong></p></td><td><p>Monitors the total number of sessions that are active on the firewall. An active session is a session that is in the flow lookup table for which packets will be inspected and forwarded, as required by policy.</p></td></tr>
<tr><td><p><strong>Session Utilization (%)</strong></p></td><td><p>Monitors the TCP, UDP, ICMP and SSL sessions that are currently active and the packet rate, new connection establish rate, and firewall throughput to determine session utilization.</p></td></tr>
<tr><td><p><strong>SSLProxyUtilization (%)</strong></p></td><td><p>Monitors the percentage of SSL forward proxy sessions with clients for SSL/TLS decryption.</p></td></tr>
</tbody>
</table>

## Configure Autoscaling in Strata Cloud Manager <a href="#task-hch_2z5_w3c" id="task-hch_2z5_w3c"></a>

For new deployments using the Strata Cloud Manager workflow, follow these steps to enable autoscaling:

{% stepper %}
{% step %}
**Access the Workflow:** Log into Strata Cloud Manager and navigate to **AI Security > AI Runtime Firewall**.
{% endstep %}

{% step %}
**Add Firewall:** Click the **Add Firewall (+)** icon and select your Cloud Service Provider (AWS, Azure, or GCP).
{% endstep %}

{% step %}
**Define Parameters:** Proceed through the workflow until you reach the **Parameters** section.
{% endstep %}

{% step %}
**Set Scaling Type:** In the **Firewall Scaling** subsection, select **Dynamic**.
{% endstep %}

{% step %}
**Configure Dynamic Metrics:**

* **Instance Range:** Specify the minimum and maximum number of firewalls to deploy.
* **CloudWatch Namespace:** Enter the custom namespace for metric reporting.
* **Update Interval:** Set the frequency (1–60 minutes) for autoscaling checks.
* **Select Metrics:** Choose the metrics (e.g., Dataplane CPU Utilization, Session Throughput) and thresholds that will trigger scale-in or scale-out actions.
{% endstep %}

{% step %}
**Apply and Deploy:** Click **Apply** and complete the Terraform template generation to finalize the setup.
{% endstep %}
{% endstepper %}

## Managing Brownfield Deployments via API <a href="#task-qnz_j1v_w3c" id="task-qnz_j1v_w3c"></a>

If you have an existing (brownfield) deployment that does not rely on the current Terraform workflow, you can configure autoscaling using the **Strata Cloud Manager API**.

Before you proceed, ensure the firewall is successfully onboarded and attached to Strata Cloud Manager, and that you have a valid OAuth 2.0 access token for API authentication.

{% stepper %}
{% step %}
**Update Candidate Configuration (POST):** Use the API to define your CloudWatch or Azure Advanced metrics for a specific folder.

* **Endpoint:** `https://api.strata.paloaltonetworks.com/config/device/v1/autoscale`.
* **Payload:** Include your cloud-specific settings (namespace, timeout/update intervals) in the JSON body.
{% endstep %}

{% step %}
**Verify Settings (GET)**: Before making changes live, use a GET request to confirm that Strata Cloud Manager has registered the updates correctly in the candidate configuration.
{% endstep %}

{% step %}
**Push Configuration:** API updates only change the *candidate* configuration. You must log into the Strata Cloud Manager interface, select **Configuration** > **Folders and Snippets**, and click **Push Config** to make the changes operational on your firewalls.
{% endstep %}
{% endstepper %}

## Important Licensing Considerations <a href="#task-ukn_bbv_w3c" id="task-ukn_bbv_w3c"></a>

For autoscaling to properly manage licenses in brownfield AWS deployments, Strata Cloud Manager must be able to monitor the associated resources.

* Requirement **:** You must apply a specific metadata tag to your AWS Auto Scaling Group (ASG) or individual EC2 instances.
* Tag Key/Value: `paloaltonetworks.com-monitored : enable`.

This tag allows the system to automatically release licenses back to your available pool whenever an instance is terminated during a scale-in event.
