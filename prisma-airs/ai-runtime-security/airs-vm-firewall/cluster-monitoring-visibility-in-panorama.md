---
description: The cluster monitoring data is available on the monitoring-config.xml file, which is pushed from Panorama when the device connects.
source_url: https://docs.paloaltonetworks.com/prisma-airs/ai-runtime-security/airs-vm-firewall/cluster-monitoring-visibility-in-panorama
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

# Cluster Monitoring & Visibility in Panorama

<a href="https://docs.paloaltonetworks.com/content/dam/techdocs/en_US/pdf/prisma-airs/prisma-airs-ai-runtime-security.pdf" class="button secondary" data-icon="file-pdf">Download PDF</a>

{% columns %}
{% column width="50%" %}
<img src="../../.gitbook/assets/integration-gears.svg" alt="" data-size="line"> **Where Can I Use This?**

* Prisma AIRS
{% endcolumn %}

{% column width="50%" %}
<img src="../../.gitbook/assets/approved-check.svg" alt="" data-size="line"> **What Do I Need?**

<i class="fa-clone">:clone:</i> Software NGFW Credits

<i class="fa-clone">:clone:</i> HSF subscription license
{% endcolumn %}
{% endcolumns %}

Cluster Monitoring relies on device monitoring data transmitted from each device. This data is collected by the device based on the monitoring-config.xml file, which is pushed from Panorama when the device connects. Typically, each device sends its monitoring data every 5 minutes. This process is initiated by the configd on the firewall and received by the configd on the Panorama.

You can view the Summary and Monitoring information of HSF under Firewall Clusters tab in the Panorama web interface.

{% hint style="info" icon="file-pen" %}
You must install the Clustering plugin 3.0.0 on Panorama from **Device > Plugins** to view the cluster details under the **Firewall Clusters** tab.
{% endhint %}

The Firewall Clusters tab displays **Summary View** and **Monitoring** information of the HSF clusters:

<table>
<thead><tr><th width="192">Field</th><th width="574">Description</th></tr></thead>
<tbody>
<tr><td>Cluster Name</td><td>Name of the firewall cluster.</td></tr>
<tr><td>Cluster State</td><td>Displays whether the cluster is impacted or not.</td></tr>
<tr><td>Cluster Type</td><td>Type of cluster.</td></tr>
<tr><td>Software Version</td><td>The PAN-OS version.</td></tr>
<tr><td>Device Name</td><td>Name of the node.</td></tr>
<tr><td>Node ID</td><td>Unique Identifier of the node in a cluster.</td></tr>
<tr><td>VM-HSF Clusters</td><td><p>Includes details of the VM-HSF clusters.</p><ul><li><p><strong>Node Type</strong> - Displays if the node is a P-Node or VM-HSF firewall node.</p></li><li><p><strong>Node Status</strong> - Displays the current status of the node - Online, Failed, or Unknown.</p></li><li><p><strong>Last Commit State</strong> - Status of the last commit of the node. For example, Commit succeeded with warnings.</p></li></ul></td></tr>
<tr><td>Plugins Used On The Cluster</td><td>List of plugins used on the cluster.</td></tr>
<tr><td>Template Stack</td><td>Name of the template stack associated with the cluster.</td></tr>
<tr><td>Device Group</td><td>Name of the device group associated with the cluster.</td></tr>
<tr><td>Members Affected</td><td>Number of impacted cluster members and their names.</td></tr>
<tr><td>System Log Details</td><td>Displays the details of the system events.</td></tr>
<tr><td>Specific Error</td><td>List of specific errors in the cluster. Click the link to view more details about the error under <strong>Monitor</strong> &gt; <strong>Logs</strong> &gt; <strong>System</strong> where you can <a href="../../../ngfw/administration/monitoring/view-and-manage-logs/README.md#id7baab0a1-70ae-4207-86c3-961f1d9e7fc7">view logs</a>.</td></tr>
<tr><td>CPU Count</td><td>Number of CPUs used.</td></tr>
<tr><td>Config Sync Status</td><td>Displays if the cluster configuration is in Sync or Out of Sync.</td></tr>
<tr><td>Cluster Creation Time</td><td>Displays the date and time of the cluster creation.</td></tr>
</tbody>
</table>

## Monitoring

* **Panorama** > **Firewall Clusters** > **Monitoring**

View the VM-HSF firewall cluster health information.

<table>
<thead><tr><th width="214">Field</th><th width="552">Description</th></tr></thead>
<tbody>
<tr><td>Managed Software Cluster</td><td><p>Select a firewall cluster.</p></td></tr>
<tr><td>Impacted</td><td><p>List of impacted firewall clusters.</p><ul><li><p><strong>VM-Clusters</strong> - The number of impacted VM-HSF firewall clusters.</p></li><li><strong>Clusters List</strong> - Displays the list of clusters that are impacted.</li></ul><p>Click to view detailed information about the clusters in the <strong>Interconnect Status</strong> and <strong>Cluster Utilization</strong> dashboards.</p></td></tr>
<tr><td>OK</td><td><p>List of firewall clusters that are not impacted.</p><ul><li><p><strong>VM-Clusters</strong> - The number of VM-HSF firewall clusters that are not impacted.</p></li><li><strong>Clusters List</strong> - Displays the list of clusters that are not impacted.</li></ul><p>Click to view detailed information about the clusters in the <strong>Interconnect Status</strong> and <strong>Cluster Utilization</strong> dashboards.</p></td></tr>
<tr><td>Interconnect Status</td><td><p>View the cluster interconnect details for a selected time frame. Select <strong>Last 5 Mins</strong> to view the following</p><p>details.</p><ul><li><strong>Cluster Name</strong> - Name of the firewall cluster.</li><li><strong>Cluster Type</strong> - The type of cluster.</li><li><strong>Cluster State</strong> - Displays whether the cluster is impacted or not.</li><li><strong>Current Cluster Detail</strong> - Click the current cluster state link to view more details about the impacted cluster.</li><li><p><strong>VM-HSF Clusters</strong></p><ul><li><p><strong>VM-Name</strong> - Name of the cluster.</p></li><li><strong>Node ID</strong> - Unique Identifier of the node in a cluster.</li><li><strong>Node Type</strong> - Displays if the node is a VM-Gateway node or VM-HSF firewall node.</li><li><strong>Node Status</strong> - Displays if the node is Online or Unknown.</li><li><strong>Last Commit State</strong> - Status of the last commit of the node. For example, Commit succeeded with warnings.</li></ul></li><li><strong>Cluster Creation Time</strong> - The time of cluster creation.</li><li><strong>Current Cluster Detail</strong> - Click the current cluster state link to view more details about the impacted cluster.</li><li><strong>Cluster Interconnect State</strong> - Displays whether the cluster is impacted or not.</li><li><strong>Current Cluster Detail</strong> - Click the current interconnect status link to view more details about the impacted cluster.</li><li><strong>Traffic Interconnect</strong> - Status of traffic interconnectivity.</li><li><strong>External Connection</strong> - Status of external connectivity.</li><li><strong>Impacted Links</strong> - Number of impacted links.</li><li><strong>Management Connectivity</strong> - Number of management connections.</li><li><strong>Impacted Members</strong> - List of impacted cluster members.</li><li><strong>Time Stamp Uptime</strong> - Uptime time stamp.</li><li><p><strong>Time Stamp Downtime</strong> - Downtime time stamp. Selecting any other time frame displays the following</p><p>information only.</p><ul><li><strong>Cluster Name</strong>- Name of the cluster.</li><li><strong>Cluster Type</strong> - Type of cluster.</li><li><strong>Cluster Creation Time -</strong>Displays the date and time of the cluster creation.</li><li><strong>Current Cluster State -</strong>Displays the status of the cluster - OK or Impacted (when one of the node is not inline).</li><li><strong>Cluster Interconnect State -</strong>Displays whether the cluster is impacted or not.</li><li><p><strong>Traffic Interconnect -</strong>Status of traffic interconnectivity.</p></li><li><strong>External Connection -</strong>Status of external connectivity.</li></ul></li></ul></td></tr>
<tr><td>Cluster Utilization</td><td><p>View the firewall cluster throughout, memory, and data utilization.</p><ul><li><strong>Cluster Name</strong> - Name of the firewall cluster.</li><li><strong>Cluster Details</strong> - Click the cluster name link to view the throughput, memory, and data utilization details of the selected cluster.</li><li><strong>Cluster Type</strong> - The type of cluster. Only VM-HSF firewall cluster types are supported.</li><li><strong>Cluster State</strong> - Displays the health of the cluster.</li><li><strong>Cluster Throughput</strong> - Firewall cluster throughput in Gbps.</li><li><strong>CPS</strong> - Number of connections per second.</li><li><strong>Session Count</strong> - Number of sessions.</li><li><p><strong>VM-HSF Clusters</strong></p><ul><li><strong>Session Utilization %</strong> - Displays the session utilization percentage.</li><li><strong>AVG FW DP CPU %</strong> - Displays the DP-CPU utilization in the S-Node.</li><li><strong>AVG GW DP CPU %</strong> - Displays the FW-CPU utilization in the P-Node.</li><li><strong>Average Data Plane (%) Within Health Threshold</strong> - The average dataplane threshold in percentage.</li><li><strong>MP CPU %</strong> - Management plane CPU utilization in percentage.</li><li><strong>MPMem %</strong> - Management plane memory utilization in percentage.</li><li><strong>Logging Rate (Log/Sec)</strong> - Rate at which the logs are being generated on the cluster.</li></ul></li></ul></td></tr>
</tbody>
</table>
