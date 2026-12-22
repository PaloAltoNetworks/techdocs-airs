---
description: Complete the deployment workflow in Strata Cloud Manager to generate the Prisma AIRS AI Runtime Firewall Terraform template.
source_url: https://docs.paloaltonetworks.com/prisma-airs/ai-runtime-security/airs-managed-saas-firewall/add-ai-instance-for-azure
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

# Deploy Prisma AIRS AI Runtime Firewall in Azure with Terraform

<a href="https://docs.paloaltonetworks.com/content/dam/techdocs/en_US/pdf/prisma-airs/prisma-airs-ai-runtime-security.pdf" class="button secondary" data-icon="file-pdf">Download PDF</a>

{% columns %}
{% column width="50%" %}
<img src="../../.gitbook/assets/integration-gears.svg" alt="" data-size="line"> **Where Can I Use This?**

* Prisma AIRS AI Runtime Firewall deployment in Azure
{% endcolumn %}

{% column width="50%" %}
<img src="../../.gitbook/assets/approved-check.svg" alt="" data-size="line"> **What Do I Need?**

<i class="fa-clone">:clone:</i> [Onboard Cloud Account in Azure](../../ai-inventory/cloud-resource-discovery/onboard-and-activate-cloud-account-in-scm/azure-onboarding-prereqs-and-steps.md)
{% endcolumn %}
{% endcolumns %}

In this section, you will configure Prisma AIRS AI Runtime Firewall in Strata Cloud Manager, download the corresponding Terraform template, and deploy it in your cloud environment. This setup will integrate the AI network intercept in your cloud network architecture, enabling comprehensive monitoring and protection of your assets.

After onboarding the cloud account, the Strata Cloud Manager command center dashboard will show asset discovery with no firewall protection deployed. Unprotected traffic paths to and from apps, models, and the internet are marked in red until you add firewall protection. For more details, see [Cloud Resource Discovery](../discover-your-cloud-resources.md).

<figure><img src="../../.gitbook/assets/discovery-no-ai-firewall.png" alt=""></figure>

{% stepper %}
{% step %}
Log in to [Strata Cloud Manager](http://stratacloudmanager.paloaltonetworks.com/).
{% endstep %}

{% step %}
Select **AI Security** > **AI Runtime Firewall**.
{% endstep %}

{% step %}
Select **Add Protections** ("+" icon).
{% endstep %}

{% step %}
**Select Cloud Service Provider** as **Azure** and select **Next**.

<figure><img src="../../.gitbook/assets/azure-select-onboad-cloud-account.png" alt=""></figure>
{% endstep %}

{% step %}
In **Firewall Placement**, select one or more traffic flows to inspect.

<figure><img src="../../.gitbook/assets/add-protection-firewall-placement.png" alt=""></figure>

The following table shows the network traffic type that the Prisma AIRS AI Runtime Firewall or the VM-Series firewall can support:

<table>
<thead><tr><th width="309">Traffic Type</th><th width="206">Prisma AIRS AI Runtime Firewall</th><th width="188">VM-Series</th></tr></thead>
<tbody>
<tr><td>AI Traffic - Traffic between your applications and AI Models</td><td>✅</td><td></td></tr>
<tr><td>Non-AI Traffic and namespaces (example, kube-system)</td><td>✅</td><td></td></tr>
<tr><td>Cluster Traffic</td><td>✅</td><td></td></tr>
<tr><td>Non-AI and non-cluster traffic</td><td>✅</td><td>✅</td></tr>
</tbody>
</table>

{% hint style="info" icon="file-pen" %}
When you select any namespace, the VM-Series firewall option becomes unavailable because only Prisma AIRS AI Runtime Firewall can secure these namespaces.
{% endhint %}
{% endstep %}

{% step %}
Select **Next**.
{% endstep %}

{% step %}
In **Region & application(s)**:

* **Select your cloud account to secure** from the onboarded cloud accounts list.
* **Select a region** in which you want to protect the applications.
* In **Selected applications**, select the applications to secure from the available list.

This list includes application workloads such as namespaces or vNets. If you select the kube-system namespace, the VM-Series firewall option will be grayed out, as only Prisma AIRS AI Runtime Firewall can protect these namespaces.

{% hint style="info" icon="file-pen" %}
The available applications are determined by the application definition criteria you configured during [cloud account onboarding](../../ai-inventory/cloud-resource-discovery/onboard-and-activate-cloud-account-in-scm/README.md) in the “Application Definition” step.

When you configure your container workloads to be identified by the "Cluster Name" method, you must enable **"Bring your own Azure virtual network"** for your Kubernetes service. This ensures the clusters are discoverable in this list.
{% endhint %}

<figure><img src="../../.gitbook/assets/azure-deployment-region-and-application.png" alt=""></figure>
{% endstep %}

{% step %}
Configure **Traffic Inspection** (to protect your clusters at namespace-level only):

Traffic steering inspection is available only when you select namespaces from the applications list. Select the namespace and configure how to handle traffic from specific network segments (Limit to 10 CIDRs per cluster that can be inspected or bypassed at any time):

* **Inspect certain CIDRs**: Only inspect traffic from specified subnet ranges.
* **Bypass certain CIDRs**: Exclude traffic from specified subnet ranges from inspection.

  <div data-gb-custom-block data-tag="hint" data-style="success" data-icon="lightbulb" class="hint hint-success"><p>For container applications, all traffic to and from the applications is protected by default. Use traffic inspection options only when you need granular control over which network segments are inspected or bypassed.</p><p>When protecting traffic from namespaces using traffic inspection, select only the namespace and not its parent VPC to avoid deployment failures. The same GWLB endpoint cannot be used for both VPC and namespace-level protection in the same zone.</p></div>

<figure><img src="../../.gitbook/assets/azure-deploy-traffic-steering.png" alt=""></figure>

To configure Traffic Steering with Panorama, you need to:

* Modify the Container Network Interface (CNI) to read a Palo Alto Networks customer resource. After reading the annotation, the CNI programs the routing on the app pods based on the option of **FIREWALL INSPECT/BYPASS**.

  <figure><img src="../../.gitbook/assets/airs-panorama-traffic-steering-cni-updates.png" alt=""></figure>
* Update the custom resource file (**Helm folder > Templates > Create CustomerResource.YAML**). In the custom resource file, you can use **FIREWALL** to inspect limited CIDRs and **BYPASS** to avoid certain CIDRs. The **appname/bypassfirewall** keyword is used for both inspect and bypass traffic operations.

  <figure><img src="../../.gitbook/assets/airs-panorama-traffic-steering-cr-updates.png" alt=""></figure>
{% endstep %}

{% step %}
Select the **Added vNet** tab if you want to secure a vNet. Enter the following values:

* Enter the **vNet Name**. Get the vNet name from [Azure portal](https://portal.azure.com/?WT.mc_id=A261C142F) → **Virtual Networks** page.
* Enter the **vNet CIDR**. To view the vNet CIDR, go to the [Azure portal](https://portal.azure.com/?WT.mc_id=A261C142F) → **Virtual networks** and Select your virtual network. Under **Settings**, click on the **Address space** to view the CIDR block.
* In **Resource group name**, enter the [Azure Resource Group Name](https://learn.microsoft.com/en-us/azure/azure-resource-manager/management/manage-resource-groups-portal).
* **Cluster Id**.
* CIDR ranges to be inspected in the **Inspect certain CIDRs** field.
* CIDR ranges to be bypassed in the **Bypass certain CIDRs** field.
* Select **Submit**.
{% endstep %}

{% step %}
In **Protection Settings**:

1. In the **Deployment parameters**, select **AI Runtime Security** or **VM-Series** firewall type based on the type of traffic you decided to protect in the **Firewall Placement** step.
2. Enter the **number of firewalls to deploy**.
3. **Select zones to deploy firewalls** from the available zones.
4. **Choose the instance type for the security VM** (See [D-family size series - Azure Virtual Machines](https://learn.microsoft.com/en-us/azure/virtual-machines/sizes/general-purpose/d-family?tabs=dpsv6%2Cdpdsv6%2Cdasv6%2Cdalsv6%2Cdv5%2Cddv5%2Cdasv5%2Cdpsv5%2Cdplsv5%2Cdlsv5%2Cdv4%2Cdav4%2Cddv4%2Cdv3%2Cdv2) for details).
5. Enter the Azure [Resource group name](https://learn.microsoft.com/en-us/azure/azure-resource-manager/management/manage-resource-groups-portal).
6. In **Firewall Scaling**, select **Static** or **Dynamic** to configure autoscaling.

   <div data-gb-custom-block data-tag="hint" data-style="success" data-icon="lightbulb" class="hint hint-success"><p>With autoscaling, you can choose between <em>static</em>or <em>dynamic</em>scaling models during deployment. Dynamic scaling allows you to select from several metrics to base your autoscaling decisions on, giving you fine-grained control over how your security infrastructure adapts to changing conditions. This approach ensures that your security posture remains robust during traffic surges while optimizing license consumption during periods of lower demand. After traffic decreases and firewalls are deactivated, the system automatically removes the firewalls from inventory and returns licenses to your pool for future scaling events.</p></div>

   <figure><img src="../../.gitbook/assets/fw-scaling-autoscale-dynamic.png" alt=""></figure>

   Selecting **Dynamic** firewall scaling allows you to configure additional metrics:

   <figure><img src="../../.gitbook/assets/fw-scaling-autoscale-dynamic-options.png" alt=""></figure>

   * Specify the **Number of Firewalls to Deploy** by entering a range (minimum to maximum).
   * Set the **Update Interval**; 1-60 minutes.
   * Use the drop-down menu to select **Autoscaling Metrics**.

     <figure><img src="../../.gitbook/assets/fw-scaling-autoscale-dynamic-options-zones-deploy-details.png" alt=""></figure>

     <div data-gb-custom-block data-tag="hint" data-style="success" data-icon="lightbulb" class="hint hint-success"><p>The firewall publishes autoscaling metrics to the respective cloud. Within Strata Cloud Manager, this implementation allows you to choose one or more autoscaling metric and the corresponding threshold to trigger <em>scale-in</em>, <em>scale-out</em> actions.</p></div>

   The table below describes autoscaling metrics:

<table>
<thead><tr><th width="260">Metric</th><th width="443">Description</th></tr></thead>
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

* Click **Apply**.

After completing the **Firewall Information** section you can configure **IP Addressing**, **Licensing** and **Management Parameters**.
{% endstep %}

{% step %}
Configure the following:

<figure><img src="../../.gitbook/assets/azure-deploy-protection-settings.png" alt=""></figure>

<table>
<thead><tr><th width="141">IP addressing scheme</th><th width="281">Licensing</th><th width="281">Management parameters</th></tr></thead>
<tbody>
<tr><td><p>Enter the <strong>CIDR of Security vNet</strong>.</p></td><td><p>Enter the following values:</p><ul><li><p><strong>PAN OS version</strong> for your image from the available list.</p></li><li><strong>Flex authentication code</strong> (Copy AUTH CODE for the <a href="../airs-vm-firewall/create-an-ai-instance-deployment-profile-in-csp.md">deployment profile</a> you created for Prisma AIRS AI Runtime Firewall in Customer Support Portal).</li><li><strong><a href="../airs-vm-firewall/generate-a-device-certificate.md">Device Certificate PIN ID</a></strong>.</li><li><strong>Device Certificate PIN value</strong>.</li></ul></td><td><p>In <strong>Management parameters</strong>, enter the following:</p><ul><li><strong>List CIDR ranges to be allowed access to the management interface</strong>.</li><li>The <strong>SSH key to be used for login</strong> (see how to <a href="https://cloud.google.com/compute/docs/connect/create-ssh-keys">Create SSH keys</a>).</li><li><strong>Manage by Strata Cloud Manager</strong>, then select the <strong>Strata Cloud Manager folder</strong> to group the Prisma AIRS AI Runtime Firewall (see <a href="https://docs.paloaltonetworks.com/strata-cloud-manager/getting-started/workflows/workflows-ngfw-setup/folder-management">Workflows: Folders - Strata Cloud Manager</a>).</li><li><strong>Manage by Panorama</strong>: For firewall management through Panorama, see <a href="../airs-vm-firewall/deploy-panorama-managed-airs-firewall.md">configuring your firewall to be managed by Panorama</a>.</li></ul></td></tr>
</tbody>
</table>
{% endstep %}

{% step %}
Select **Next**.
{% endstep %}

{% step %}
In the **Review Architecture** screen:

<figure><img src="../../.gitbook/assets/azure-deploy-review-arch.png" alt=""></figure>

* Enter a unique **Terraform template name**. (Use only lowercase letters, numbers, and hyphens. (Don't use a hyphen at the beginning or end, and limit the name to under 19 characters).
* Review the topology for your AI network architecture.
* Click **Create terraform template**.
* Click **Download terraform template**.
* Close the deployment workflow to exit.
{% endstep %}

{% step %}
Run the following commands in the Azure CLI to accept the Prisma AIRS AI Runtime Firewall subscription:

{% code overflow="wrap" %}
```
az vm image accept-terms --urn publisher:offer:sku:version

az vm image accept-terms --urn paloaltonetworks:airs-flex:airs-byol:version
```
{% endcode %}

Get the version from the \`vmseries\_version\` value in the Terraform file: \`\<azure-deployment-terraform-path>/architecture/security\_project/terraform.tfvars\`
{% endstep %}

{% step %}
Unzip the downloaded file and open `<unzipped-folder>` with 2 directories: \`architecture\` and \`modules\`. Deploy the Terraform templates in your cloud environment following the \`README.md\` file in the \`architecture\` folder.
{% endstep %}

{% step %}
Initialize and apply the Terraform for the security\_project.

The security\_project contains the Terraform plan to deploy the Prisma AIRS AI Runtime Firewall in your architecture.

{% code overflow="wrap" %}
```
cd architecture

cd security_project
terraform init
terraform plan
terraform apply
```
{% endcode %}

{% hint style="info" icon="file-pen" %}
Note: After applying the Terraform, note the IP addresses from **lbs\_external\_ips** and **lbs\_internal\_ips** outputs. You will need these later while configuring Strata Cloud Manager.
{% endhint %}

The \`security\_project\` Terraform also creates an IP-tag collector service, enabling you to retrieve IP-tag information from clusters. These tags are used to populate dynamic address groups (DAGs) for automated security enforcement. See [Harvest IP-Tags from Public and Hybrid Kubernetes Clusters to Enforce Security Policy Rules](../airs-vm-firewall/use-case-harvesting-ip-tags-k8s-clusters.md) for details on IP-tag collection.
{% endstep %}

{% step %}
Run the application Terraform to peer the application VNets with the security VNet.

{% code overflow="wrap" %}
```
cd ../application_project
terraform init
terraform plan
terraform apply
```
{% endcode %}

<figure><img src="../../.gitbook/assets/airs-azure-deployment-terraform-architecture.png" alt=""></figure>

The security\_project Terraform templates create the resources in the gray box.

The application\_project Terraform templates create the peering connections.
{% endstep %}

{% step %}
{% hint style="info" icon="file-pen" %}
The Azure deployment Terraform creates a route table. Use it to direct your outbound traffic to the firewall.
{% endhint %}

Associate the route table created by the deployment Terraform with the subnet of your application to protect your resources and direct outbound traffic through the firewall.

1. In the [Azure portal](https://portal.azure.com/), search for and select **Virtual networks**.
2. Select the virtual network that contains your application subnet.
3. In the virtual network menu bar, choose **Subnets**.
4. On the Subnets page, select the subnet where your application resources are deployed.
5. In the **Route table,** choose the route table created by the deployment Terraform. This route table is typically named with a prefix related to your Prisma AIRS AI Runtime Firewall deployment.
6. **Save**.

{% hint style="info" icon="file-pen" %}
By associating this specific route table, you ensure that all outbound traffic from your application subnet is directed through the Prisma AIRS AI Runtime Firewall.

<figure><img src="../../.gitbook/assets/azure-associate-route-table-to-subnet.png" alt=""></figure>
{% endhint %}
{% endstep %}

{% step %}
Configure [Strata Cloud Manager](../airs-vm-firewall/scm-config-protect-vms-k8s/README.md) or [Panorama](../airs-vm-firewall/panorama-config-protect-vms-k8s-post-deployment/README.md) to secure VM workloads and Kubernetes clusters and deploy pods. Configure interfaces, zones, NAT policy, routers, and security policy rules.
{% endstep %}

{% step %}
Select **Workflows** > **NGFW Setup** > **Device Management**. The Prisma AIRS AI Runtime Firewall appears under **Cloud Managed Devices**.
{% endstep %}

{% step %}
Switch to the **Cloud Managed Devices** tab to view and manage the connected state, the configuration sync state, and the deployed Prisma AIRS AI Runtime Firewall licenses.

<figure><img src="../../.gitbook/assets/aifw-device-management.png" alt=""></figure>

It takes a while before the **Device Status** shows as connected.

Next, view the [threat logs and AI security logs](../airs-vm-firewall/detect-and-alert-on-malicious-traffic/README.md) for traffic inspection details.
{% endstep %}
{% endstepper %}
