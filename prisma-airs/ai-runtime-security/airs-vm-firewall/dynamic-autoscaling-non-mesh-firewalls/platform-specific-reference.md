---
description: Cloud-specific scaling mechanisms, monitoring resources, behavior details, and best practices for dynamic autoscaling of non-mesh Prisma AIRS firewalls on AWS, Azure, and GCP.
source_url: https://docs.paloaltonetworks.com/prisma-airs/ai-runtime-security/airs-vm-firewall/dynamic-autoscaling-non-mesh-firewalls/platform-specific-reference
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

# Platform-Specific Reference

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

**AWS (Auto-Deploy)**

<table>
<thead><tr><th width="255">Property</th><th width="511">Detail</th></tr></thead>
<tbody>
<tr><td>Scaling Mechanism</td><td>Auto Scaling Group (ASG) via Target Tracking Policy in Terraform</td></tr>
<tr><td>Monitoring &amp; Metrics</td><td>CloudWatch — a unique namespace is created per deployment, named after the firewall alias. A high alarm (scale-out trigger) and an auto-computed low alarm (scale-in trigger) are created for each configured metric.</td></tr>
<tr><td>Scale-Out Behavior</td><td>Computes required capacity in one step (e.g., 2 → 4 instances simultaneously). AWS does not scale incrementally — it uses Target Tracking Policy to calculate exactly how many instances are needed and provisions them all at once. This behavior is not configurable from the Strata Cloud Manager UI.</td></tr>
<tr><td>Scale-In Behavior</td><td><p>Scale-in threshold is auto-computed. Requires the metric to remain below the threshold for <strong>15 consecutive data points within 15 minutes</strong> before triggering scale-in. Scale-out checks only 3 data points, making scale-in intentionally more conservative.</p><p>For AWS, you can only configure the scale-out (target). Scale-in threshold is managed automatically by AWS target-tracking.</p></td></tr>
<tr><td>Scale-Out Cooldown</td><td>AWS target-tracking policy defaults apply automatically.</td></tr>
<tr><td>Scale-In Cooldown</td><td>AWS target-tracking policy defaults apply automatically.</td></tr>
<tr><td>Decommissioning</td><td>Decommissioning terminates and wipes off all security infrastructure (firewalls, Auto Scaling Group, security VPCs, subnets, etc.). CloudWatch metrics expire based on retention schedules. Once data publishing stops, metrics drop out of the console list after 14 days of inactivity and are completely removed after 15 months.</td></tr>
</tbody>
</table>

**Azure (Auto-Deploy)**

<table>
<thead><tr><th width="255">Property</th><th width="511">Detail</th></tr></thead>
<tbody>
<tr><td>Scaling Mechanism</td><td>Virtual Machine Scale Sets (VMSS) via Terraform</td></tr>
<tr><td>Monitoring &amp; Metrics</td><td>Application Insights — one dedicated resource per deployment, named [alias]-common-vmss-ai, aggregates custom firewall metrics.</td></tr>
<tr><td>Scale-Out Behavior</td><td>Increases one instance at a time. Scale-out threshold is user-configured.</td></tr>
<tr><td>Scale-In Behavior</td><td>The scale-in threshold is controlled by Terraform and automatically set to <strong>20% of the scale-out threshold</strong>, with a <strong>minimum value of 20</strong> (For example: scale-out 200 → scale-in 40; scale-out 80 → scale-in 20).</td></tr>
<tr><td>Scale-Out Cooldown</td><td><strong>30 minutes</strong> (product default, configured in generated Terraform). Can be adjusted via Azure Portal or Terraform — not via Strata Cloud Manager UI.</td></tr>
<tr><td>Scale-In Cooldown</td><td><strong>1 hour</strong> (product default, configured in generated Terraform). After one instance is terminated, the next scale-in can occur no sooner than 1 hour later. Can be adjusted via Azure Portal or Terraform — not via Strata Cloud Manager UI.</td></tr>
<tr><td>Decommissioning</td><td>All VMSS, scaling rules, Application Insights resources, and auto-created management subfolders are automatically deleted.</td></tr>
</tbody>
</table>

**GCP (Auto-Deploy and Manual)**

<table>
<thead><tr><th width="255">Property</th><th width="511">Detail</th></tr></thead>
<tbody>
<tr><td>Scaling Mechanism</td><td>Managed Instance Groups (MIG) via Cloud Monitoring metrics. MIG is named [alias]-firewall-autoscale-common.</td></tr>
<tr><td>Monitoring &amp; Metrics</td><td>Google Cloud Monitoring — metrics are emitted by each firewall instance and aggregated across the group.</td></tr>
<tr><td>Scale-Out Behavior</td><td>The autoscaler adds instances to maintain average group metrics at or below the configured target utilization. Depending on traffic load, it may provision multiple instances simultaneously. Metrics from newly created instances are ignored during their initial 8-minute boot phase.</td></tr>
<tr><td>Scale-In Behavior</td><td>Average load must remain below the target for approximately 10 minutes (GCP autoscaler stabilization period) before scale-in triggers. Once triggered, scale-in controls defined in the generated Terraform limit removal to a maximum of <strong>1 instance per rolling 30-minute window</strong></td></tr>
<tr><td>Scale-Out Cooldown</td><td>New instances undergo an <strong>8-minute initialization period</strong> (<code>cooldown_period = 480s</code> in Terraform), during which their metrics are excluded from autoscaling calculations.</td></tr>
<tr><td>Scale-In Cooldown</td><td>Restricted to removing <strong>at most 1 instance per rolling 30-minute window</strong> via Terraform scale-in controls. This setting is managed via Terraform and is not configurable on Strata Cloud Manager UI.</td></tr>
<tr><td>Decommissioning</td><td>Automated removal wipes off all security infrastructure (firewalls, MIG, security VPCs - trust, untrust, management). <strong>Manual:</strong> Run <code>terraform destroy</code> from your GCP security project environment to remove all security infrastructure (firewalls, MIG, security VPCs).</td></tr>
</tbody>
</table>

## Best practices for autoscaling-enabled manual deployments

Deployments that belong to different clouds must have separate cloud-wise folders:

<figure><img src="../../../.gitbook/assets/airs-autoscale-folder-management-cloud-folders.png" alt=""></figure>

You must have a separate folder per manual deployment to prevent folder configurations belonging to previous deployments (namespace/instrumentation key, update interval, etc.) from getting overridden by new deployment configuration. It is not recommended to have multiple deployments within the same folder for a cloud type. However, if a user still wants to do so, they will observe that the POST autoscale API `config/device/v1/autoscale` fails with an error: *“Object already exists”* on the configuration review page because the previous configuration is already applied to the folder.

**Error Details:**

{% code overflow="wrap" %}
```
{
  "_errors": [
    {
      "code": "PRISMA_ACCESS_API_I00013",
      "message": "Object already exists - /config/devices/entry[@name='localhost.localdomain']/container/entry[@name='username_manual']/devices/entry[@name='localhost.localdomain']/deviceconfig/virtualization",
      "details": null
    }
  ],
  "_request_id": "9159994e-750e-4eb7-b456-7a7e040a2aff"
}
```
{% endcode %}

<figure><img src="../../../.gitbook/assets/airs-autoscale-gcp-manual-object-already-exists-error.png" alt=""></figure>

Following are the steps to override the folder configuration:

In your Strata Cloud Manager console go to **Configuration** > **NGFW & Prisma Access** > **Select the folder in the configuration scope (the one you want to override)** > **Network & devices** > **Device Setup**.

<figure><img src="../../../.gitbook/assets/airs-autoscale-scm-network-device-device-setup-nav.png" alt=""></figure>

1. Edit the configuration in the **VM-Series plugin** section.

   <figure><img src="../../../.gitbook/assets/airs-autoscale-vm-series-plugin-gcp-read.png" alt=""></figure>
2. Update the settings.

   <figure><img src="../../../.gitbook/assets/airs-autoscale-configure-vm-series-plugin-gcp.png" alt=""></figure>
3. Perform a folder push to apply your updated settings to the folder.

   <div data-gb-custom-block data-tag="hint" data-style="info" data-icon="file-pen" class="hint hint-info"><p>Previous deployments in the same folder will also be overridden with the latest configuration, so we recommend maintaining a separate, unique folder per deployment.</p></div>

   <figure><img src="../../../.gitbook/assets/airs-autoscale-push-config-cloud-task-logs.png" alt=""></figure>

Here is an example of unique folder per cloud and per deployment:

<figure><img src="../../../.gitbook/assets/airs-autoscale-folder-tree-per-cloud-deployment.png" alt=""></figure>
