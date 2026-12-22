---
description: Use Cloud Tracer to diagnose multi-cloud network connectivity and security policy issues with real-time, hop-by-hop path visibility.
source_url: https://docs.paloaltonetworks.com/prisma-airs/ai-runtime-security/airs-vm-firewall/cloud-tracer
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

# Trace and Diagnose MSF Traffic with Cloud Tracer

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

Cloud Tracer gives you real-time visibility into how traffic moves within a single cloud, across regions, or spanning multiple clouds. Trace the exact hop-by-hop path between any two endpoints with detailed visualizations directly in Strata Cloud Manager. Instantly spot where connectivity breaks—whether it is a misconfigured route, a firewall drop, or a security policy violation.

With this release, Cloud Tracer supports:

* Azure and cross-cloud AWS-to-Azure tracing
* Full inline Palo Alto Networks firewall policy evaluation at the firewall hop
* Broader security policy coverage including security groups, network access control lists (NACLs), and network security groups (NSGs) evaluated at every applicable hop along the path

Cloud Tracer always shows the full end-to-end path as long as a route exists. Even if a security policy denies traffic at a hop, the trace continues to show every hop that would have been traversed.

{% hint style="success" icon="lightbulb" %}
The trace may fail when a route is missing; a full, end-to-end trace occurs as long as the route exists.
{% endhint %}

The hop where traffic was denied is clearly marked with a drop indicator and the specific reason—whether it is a firewall policy name, a NACL rule number, or an NSG rule—so you know not just that traffic was blocked, but exactly where and why.

{% stepper %}
{% step %}
Log in to [Strata Cloud Manager](https://stratacloudmanager.paloaltonetworks.com/).
{% endstep %}

{% step %}
Navigate to **Insights** > **Cloud Network Security** > **Cloud Tracer**.

What you see depends on whether any traces have been run before on this tenant:

* If no traces have been run, you land on a zero-state page with a prompt to get started.
* If traces have been run before, you land directly on the **Trace History** page.
{% endstep %}

{% step %}
Start a new trace.

There are two ways to start a new trace:

* Click **Run New Trace** in the top right of the **Trace History** page.

  <figure><img src="../../../.gitbook/assets/prisma-airs-cloud-tracer-run-new-trace.png" alt=""></figure>
* From within an existing trace result, click **Show Parameters**, update the fields as needed, and click **Run Trace**.

  <figure><img src="../../../.gitbook/assets/prisma-airs-cloud-tracer-trace-details.png" alt=""></figure>
{% endstep %}

{% step %}
Fill in the trace parameters and click **Run Trace**:

Provide the following information:

* **Source** details: cloud provider, region, VPC/VNet, IP address, source port and protocol.
* **Destination** details: cloud provider, region, VPC/VNet, IP address and destination port.
* **Protocol and ports**
* **Trace Name**

<figure><img src="../../../.gitbook/assets/airs-ai-runtime-cloud-tracer-trace-parameters.png" alt=""></figure>

The trace is submitted and runs in the background. You can close the window and return to **Trace History** at any time to check the result.

<figure><img src="../../../.gitbook/assets/prisma-airs-cloud-tracer-trace-history.png" alt=""></figure>
{% endstep %}

{% step %}
Review the trace result.

When you open a trace result, the summary at the top shows the overall status, how many paths were traced, and how long it took. The main view is a hop-by-hop visual diagram.

<figure><img src="../../../.gitbook/assets/airs-ai-runtime-cloud-tracer-trace-parameters-populated.png" alt=""></figure>

Click any hop to open its details panel. Each hop includes a `transition description`—a plain-English explanation of exactly how the packet traversed that hop, including which interface was selected, which IP was used, which subnet it was forwarded to, and the matched rule that drove the decision.

You will often see multiple paths in a trace. This reflects the inherent redundancy of real cloud topologies—traffic can flow through multiple availability zones, multiple firewall instances behind a load balancer, or multiple ECMP routes in a transit gateway. Cloud Tracer traces all of these simultaneously so you see the complete picture.
{% endstep %}

{% step %}
Manage traces from the **Trace History** page.

The **Trace History** page shows all previously run traces. For each trace, you can see the trace name, run status, source and destination region, IPs, cloud provider, ports, and the last run timestamp.

* Filter traces by typing in the filter box—it searches across all fields.
* Click a trace name to open the results of its last run.
* From within a trace result, click **Show Parameters** to reveal the inputs used, then re-run with the same parameters or modify any field and click **Run Trace**.
* Delete a trace from this page.
{% endstep %}
{% endstepper %}
