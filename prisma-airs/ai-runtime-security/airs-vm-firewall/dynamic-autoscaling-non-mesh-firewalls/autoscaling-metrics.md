---
description: Configure one or more firewall metrics as autoscaling triggers for non-mesh Prisma AIRS firewalls. You set the scale-out threshold; the platform auto-computes the scale-in threshold.
source_url: https://docs.paloaltonetworks.com/prisma-airs/ai-runtime-security/airs-vm-firewall/dynamic-autoscaling-non-mesh-firewalls/autoscaling-metrics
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

# Autoscaling Metrics and Configuration Parameters

<a href="https://docs.paloaltonetworks.com/content/dam/techdocs/en_US/pdf/prisma-airs/prisma-airs-ai-runtime-security.pdf" class="button secondary" data-icon="file-pdf">Download PDF</a>

{% columns %}
{% column width="50%" %}
<img src="../../../.gitbook/assets/integration-gears.svg" alt="" data-size="line"> **Where Can I Use This?**

* Prisma AIRS
* AWS
* Azure
* GCP
{% endcolumn %}

{% column width="50%" %}
<img src="../../../.gitbook/assets/approved-check.svg" alt="" data-size="line"> **What Do I Need?**

<i class="fa-clone">:clone:</i> Prisma AIRS license

<i class="fa-clone">:clone:</i> Access to Strata Cloud Manager
{% endcolumn %}
{% endcolumns %}

Configure one or more of the following firewall metrics as autoscaling triggers. You set the scale-out threshold; the platform **auto-computes** the scale-in threshold.

<table>
<thead><tr><th width="255">Metrics</th><th width="511">Description</th></tr></thead>
<tbody>
<tr><td>CPU Utilization</td><td>Dataplane CPU utilization percentage</td></tr>
<tr><td>Session Utilization</td><td>Session table utilization percentage</td></tr>
<tr><td>Session Throughput</td><td>Total session throughput in kilobits per second</td></tr>
<tr><td>Active Sessions</td><td>Total number of active sessions</td></tr>
<tr><td>Connections Per Second</td><td>New connections established per second</td></tr>
<tr><td>Packet Buffer Utilization</td><td>Dataplane packet buffer utilization percentage</td></tr>
<tr><td>SSL Proxy Utilization</td><td>SSL decryption session utilization percentage</td></tr>
<tr><td>GlobalProtect Active Tunnels</td><td>GlobalProtect gateway active tunnel count</td></tr>
<tr><td>GlobalProtect Tunnel Utilization</td><td>GlobalProtect gateway tunnel utilization percentage</td></tr>
</tbody>
</table>

By default, above metrics are emitted by each firewall instance to the cloud monitoring service at the configured Update Interval. Only the metrics you explicitly configure in Strata Cloud Manager are used to trigger scaling actions.

## Configuration Parameters

<table>
<thead><tr><th width="255">Parameter</th><th width="511">Description</th></tr></thead>
<tbody>
<tr><td>Min Instances</td><td>Minimum number of firewall instances to maintain at all times (scale-in floor).</td></tr>
<tr><td>Max Instances</td><td>Maximum number of instances the autoscaler may launch (scale-out ceiling).</td></tr>
<tr><td>Update Interval</td><td>How often (in minutes) each firewall publishes metrics to the cloud monitoring service.</td></tr>
<tr><td>Metric Threshold</td><td>The scale-out trigger value per metric. The scale-in threshold is auto-computed by the platform — you do not need to configure it.</td></tr>
</tbody>
</table>

For more information on parameters, see Step 10 in [Deploy Prisma AIRS AI Runtime Security in AWS](../../airs-managed-saas-firewall/add-ai-instance-for-aws.md).
