---
description: Complete the deployment workflow in Strata Cloud Manager to generate the Prisma AIRS AI Runtime Firewall Terraform template.
source_url: https://docs.paloaltonetworks.com/prisma-airs/ai-runtime-security/airs-managed-saas-firewall/add-ai-instance-for-aws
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

# Deploy Prisma AIRS AI Runtime Security in AWS

<a href="https://docs.paloaltonetworks.com/content/dam/techdocs/en_US/pdf/prisma-airs/prisma-airs-ai-runtime-security.pdf" class="button secondary" data-icon="file-pdf">Download PDF</a>

{% columns %}
{% column width="50%" %}
<img src="../../.gitbook/assets/integration-gears.svg" alt="" data-size="line"> **Where Can I Use This?**

Prisma AIRS AI Runtime Firewall deployment in AWS
{% endcolumn %}

{% column width="50%" %}
<img src="../../.gitbook/assets/approved-check.svg" alt="" data-size="line"> **What Do I Need?**

<i class="fa-clone">:clone:</i> [Onboard Cloud Account in AWS](../../ai-inventory/cloud-resource-discovery/onboard-and-activate-cloud-account-in-scm/aws-onboarding-prereqs-and-steps.md)
{% endcolumn %}
{% endcolumns %}

Learn how to deploy the Terraform template to enable Prisma AIRS Firewall protection on AWS cloud resources.

In this page, you will configure the Prisma AIRS AI Runtime Firewall in Strata Cloud Manager, download the corresponding Terraform template, and deploy it in your cloud environment. This setup will integrate the network intercept in your cloud network architecture, enabling comprehensive monitoring and protection of your assets.

After onboarding the cloud account, the Strata Cloud Manager command center dashboard will show asset discovery with no firewall protection deployed. Unprotected traffic paths to and from apps, models, and the internet are marked in red until you add firewall protection. For more details, see [Cloud Resource Discovery](../discover-your-cloud-resources.md).

<figure><img src="../../.gitbook/assets/discovery-no-ai-firewall.png" alt=""></figure>

{% hint style="success" icon="lightbulb" %}
To use Autoscaling for previous deployments (or, for methods that do not rely on Terraform), see the section *Configure Autoscaling for Brownfield Deployments* later on this page.
{% endhint %}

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
**Select Cloud Service Provider** as AWS and choose **Next.**

<figure><img src="../../.gitbook/assets/aws-deploy-select-aws-cloudprovider.png" alt=""></figure>
{% endstep %}

{% step %}
In **Firewall Placement**, select:

1. Select the **Traffic Streams to Inspect**:
   * **AI queries and responses**: application to application traffic
   * **Inbound traffic to cloud applications**: user to application traffic
   * **Outbound traffic from cloud applications**: application to the internet traffic
   * **Inter VPC/VNet communication**: application to application traffic
   * **Select All Traffic**: select this option to inspect all traffic streams.
2. Select your AWS **Account** and the **Region**.
3. Choose your deployment method.
   * **Download Terraform templates and execute on my own**:
   * **Auto-Execute**: this option removes the need to manually deploy your firewalls and configure traffic redirection. Utilizing the multicloud security fabric, Prisma AIRS inserts new software firewall instances

<figure><img src="../../.gitbook/assets/aws-firewall-placement.png" alt=""></figure>
{% endstep %}

{% step %}
In **Regions & Application(s)**:

<figure><img src="../../.gitbook/assets/aws-deploy-region-apps.png" alt=""></figure>

* **Select your cloud account to secure**.
* **Select a region** in which you want to protect the applications.
* In **Selected applications**, select the applications to secure from the available list.

  <div data-gb-custom-block data-tag="hint" data-style="info" data-icon="file-pen" class="hint hint-info"><p>The available applications are determined by the application definition criteria you configured during <a href="../../ai-inventory/cloud-resource-discovery/onboard-and-activate-cloud-account-in-scm/README.md">cloud account onboarding</a> in the “Application Definition” step.</p></div>
* In **GWLB Endpoint CIDR & Zone Pair**, enter the zone and CIDR IP range.
* Select all applicable **zones** from the available list to secure traffic for each application. (This should be the zone in which you want to create the GWLB endpoint).
* For each cluster, enter the **CIDR IP address** of the available (unused) subnet within your application VPC.

  The GWLB endpoints will be created in this CIDR IP address. (Go to the AWS management console, select your application VPC name, and record the IPV4 CIDR address range. Ensure to include the CIDR for the GWLB endpoint to be created only within this IPV4 CIDR range within your subnet
{% endstep %}

{% step %}
Configure **Traffic Inspection** (to protect your clusters at namespace-level only):

{% hint style="success" icon="lightbulb" %}
You can choose applications to protect, or, alternately select **Undiscovered VPCs**.
{% endhint %}

Traffic steering inspection is available only when you select namespaces from the applications list. Select the namespace and configure how to handle traffic from specific network segments (Limit to 10 CIDRs per cluster that can be inspected or bypassed at any time):

* **Inspect certain CIDRs**: Only inspect traffic from specified subnet ranges.
* **Bypass certain CIDRs**: Exclude traffic from specified subnet ranges from inspection.

  <div data-gb-custom-block data-tag="hint" data-style="success" data-icon="lightbulb" class="hint hint-success"><p>For container applications, all traffic to and from the applications is protected by default. Use traffic inspection options only when you need granular control over which network segments are inspected or bypassed.</p><p>When protecting traffic from namespaces using traffic inspection, select only the namespace and not its parent VPC to avoid deployment failures. The same GWLB endpoint cannot be used for both VPC and namespace-level protection in the same zone.</p></div>

<figure><img src="../../.gitbook/assets/aws-deploy-traffic-steering.png" alt=""></figure>

To configure Traffic Steering with Panorama, you need to:

* Modify the Container Network Interface (CNI) to read a Palo Alto Networks customer resource. After reading the annotation, the CNI programs the routing on the app pods based on the option of **FIREWALL INSPECT/BYPASS**.

  <figure><img src="../../.gitbook/assets/airs-panorama-traffic-steering-cni-updates.png" alt=""></figure>
* Update the custom resource file (**Helm folder > Templates > Create CustomerResource.YAML**). In the custom resource file, you can use **FIREWALL** to inspect limited CIDRs and **BYPASS** to avoid certain CIDRs. The **appname/bypassfirewall** keyword is used for both inspect and bypass traffic operations.

  <figure><img src="../../.gitbook/assets/airs-panorama-traffic-steering-cr-updates.png" alt=""></figure>
{% endstep %}

{% step %}
Select the **Undiscovered VPC(s)** tab and click **Add VPC**.

Specify the following options:

* <img src="../../.gitbook/assets/airs-network-intercept-deployment-add-vpc.png" alt="" data-size="line">
* Specify the **VPC ID**.
* Click **Submit**.

{% hint style="info" icon="file-pen" %}
The minimum number of vCPUs required is 4.
{% endhint %}
{% endstep %}

{% step %}
Select **Next**.
{% endstep %}

{% step %}
In **Parameters:**

<figure><img src="../../.gitbook/assets/aws-deployment-profile-cloudprovider.png" alt=""></figure>

1. In the **Deployment type**, select **AI Runtime Security** or **VM-Series** firewall type based on the type of traffic you decided to protect in the **Firewall Placement** step.
2. Enable **Auto-Deploy Security**; by default, this option is disabled.
3. Enter the **number of firewalls to deploy**.
4. **Select zones to deploy firewalls** from the available zones.

   <div data-gb-custom-block data-tag="hint" data-style="info" data-icon="file-pen" class="hint hint-info"><p>Ensure the firewall zones cover all selected application zones you selected for each application under <strong>Selected applications</strong>. For example, in the AWS region us-west-1, if App1 uses ZoneA and ZoneE, and App2 uses ZoneB and ZoneD, the firewall must include ZoneA, ZoneB, ZoneD, and ZoneE. This ensures that when Terraform creates the GWLB service, all corresponding zones are covered.</p></div>
5. **Choose the instance type for the security VM** (See [Amazon EC2 instance types](https://aws.amazon.com/ec2/instance-types/) for the supported instance types).
6. In the **Firewall Scaling**, select **Static** or **Dynamic** to configure autoscaling.

   <div data-gb-custom-block data-tag="hint" data-style="success" data-icon="lightbulb" class="hint hint-success"><p>With autoscaling, you can choose between <em>static</em>or <em>dynamic</em>scaling models during deployment. Dynamic scaling allows you to select from several metrics to base your autoscaling decisions on, giving you fine-grained control over how your security infrastructure adapts to changing conditions. This approach ensures that your security posture remains robust during traffic surges while optimizing license consumption during periods of lower demand. After traffic decreases and firewalls are deactivated, the system automatically removes the firewalls from inventory and returns licenses to your pool for future scaling events.</p></div>

   <figure><img src="../../.gitbook/assets/fw-scaling-autoscale-dynamic.png" alt=""></figure>

   Selecting **Dynamic** firewall scaling allows you to configure additional metrics:

   <div data-gb-custom-block data-tag="hint" data-style="success" data-icon="lightbulb" class="hint hint-success"><p>Select <strong>Static</strong> Firewall Scaling and specify information for the firewall.</p></div>

   <figure><img src="../../.gitbook/assets/fw-scaling-autoscale-dynamic-options.png" alt=""></figure>

   * Specify the **Number of Firewalls to Deploy** by entering a range (minimum to maximum).
   * Enter the **Cloudwatch Namespace**.
   * Set the **Update Interval**; 1-60 minutes.
   * Use the drop-down menu to configure **Autoscaling Metrics**:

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

<figure><img src="../../.gitbook/assets/aws-deploy-protection-settings.png" alt=""></figure>

<table>
<thead><tr><th width="317">IP addressing scheme</th><th width="176">Licensing</th><th width="210">Management parameters</th></tr></thead>
<tbody>
<tr><td><p>Configure the following fields:</p><ul><li><strong>CIDR for security VPC</strong>: Enter the CIDR IP address of an unused VPC. (Go to <a href="https://aws.amazon.com/console/">AWS Management Console</a> &gt; VPC, select your VPC, and get the CIDR for your VPC).</li><li>In <strong>Create transit gateway</strong>, select:</li><li><ul><li><strong>No</strong>: If you choose <strong>No</strong>, then in the <strong>Select transit gateway</strong> field, select the existing <strong>TGW ID</strong> from the available list. (Go to <a href="https://aws.amazon.com/console/">AWS Management Console</a> &gt; VPC dashboard &gt; Transit Gateways to get the TGW ID).</li><li><strong>Yes</strong>: Optionally enter the Autonomous system number (ASN) for the new Transit Gateway; see <a href="https://docs.aws.amazon.com/vpc/latest/tgw/create-tgw.html">create a transit gateway</a> for steps.</li></ul><p><i class="fa-file-pen">:file-pen:</i></p><ul><li><p>Create the TGW attachment and map the reference route (see <a href="https://docs.aws.amazon.com/vpc/latest/tgw/create-tgw.html">Create a transit gateway using Amazon VPC Transit Gateways</a>).</p></li><li>Update the VPC route table by mapping the TGW attachment. This directs network traffic through the Transit Gateway, facilitating connectivity between Prisma AIRS AI Runtime Firewall and other VPCs.</li><li>For details, see the <a href="https://docs.aws.amazon.com/vpc/latest/tgw/create-tgw.html">Create a Transit Gateway using Amazon VPC Transit Gateways</a>.</li></ul></li><li>Enable <strong>Cross-Zone load balancing</strong> to distribute incoming traffic evenly across targets in multiple availability zones.</li></ul></td><td><p>Enter the following values:</p><ul><li><p><strong>PAN OS version</strong> for your image from the available list.</p></li><li><strong>Flex authentication code</strong> (Copy AUTH CODE for the <a href="../airs-vm-firewall/create-an-ai-instance-deployment-profile-in-csp.md">deployment profile</a> you created for AI Runtime Security Firewall in Customer Support Portal).</li><li><a href="../airs-vm-firewall/generate-a-device-certificate.md"><strong>Device Certificate PIN ID</strong></a><strong>.</strong></li><li><strong>Device Certificate PIN value</strong>.</li></ul></td><td><p>In <strong>Management parameters</strong>, enter the following:</p><ul><li><p>Enable <strong>Deploy NAT Gateway</strong> to configure egress traffic to exit from the security VPC through security VPC IGW through a NAT gateway (Enable this option to create a NAT gateway).</p></li><li><p><strong>Enable Overlay Routing</strong>: Overlay routing, when integrated with your Prisma AIRS AI Runtime Firewall and the AWS Gateway Load Balancer (GWLB), lets you use a two-zone policy to inspect egress traffic from your AWS environment. This allows packets to leave the Prisma AIRS firewall through a different interface than the one they entered through.</p><p>For a summary of different configurations for handling egress traffic, see the <strong>Egress Traffic Handling Scenarios on AWS</strong> table.</p><p><i class="fa-file-pen">:file-pen:</i> This feature is only supported on PAN-OS version <strong>11.2.8 or later</strong>.</p></li><li><strong>List CIDR ranges to be allowed access to the management interface</strong>.</li><li>The <strong>SSH key to be used for login</strong> (see how to <a href="https://cloud.google.com/compute/docs/connect/create-ssh-keys">Create SSH keys</a>).</li><li><strong>Manage by Strata Cloud Manager</strong> and then select the <strong>Strata Cloud Manager folder</strong> to group the Prisma AIRS AI Runtime Firewall (see <a href="https://docs.paloaltonetworks.com/strata-cloud-manager/getting-started/workflows/workflows-ngfw-setup/folder-management">Workflows: Folders - Strata Cloud Manager</a>).</li><li><strong>Manage by Panorama</strong>: For firewall management through Panorama, see <a href="../airs-vm-firewall/deploy-panorama-managed-airs-firewall.md">configuring your firewall to be managed by Panorama</a>.</li></ul></td></tr>
</tbody>
</table>

Table: Egress Traffic Handling Scenarios on AWS

This table summarizes the different configurations for handling egress traffic with Prisma AIRS on AWS, comparing the use of overlay routing and NAT gateway.

<table>
<thead><tr><th width="176"></th><th width="281">Overlay Routing Enabled</th><th width="246">Overlay Routing Disabled</th></tr></thead>
<tbody>
<tr><td><p>Deploy NAT Gateway Disabled</p></td><td><ul><li><p>Dual-arm architecture (eth1/1 &amp; eth1/2).</p></li><li><p>eth1/2 has a public IP.</p></li><li><p>Direct egress through eth1/2 to the Internal Gateway (IGW).</p></li><li><p>Eliminates NAT gateway costs.</p></li></ul></td><td><ul><li><p>Single-arm architecture (only eth1/1).</p></li></ul></td></tr>
<tr><td><p>Deploy NAT Gateway Enabled</p></td><td><ul><li><p>Dual-arm architecture (eth1/1 &amp; eth1/2).</p></li><li><p>eth1/2 is private (no public IP).</p></li><li><p>Egress through eth1/2 to the NAT Gateway deployed in the security VPC.</p></li><li><p>Avoids public IP costs.</p></li></ul></td><td><ul><li><p>Single-arm architecture (only eth1/1).</p></li><li>All traffic goes through the NAT gateway in the security VPC.</li></ul></td></tr>
</tbody>
</table>
{% endstep %}

{% step %}
Select **Next**.
{% endstep %}

{% step %}
In **Review architecture:**

<figure><img src="../../.gitbook/assets/aws-deploy-review-architecture.png" alt=""></figure>

* Enter a unique **Terraform template name**. (Use only lowercase letters, numbers, and hyphens. (Don't use a hyphen at the beginning or end, and limit the name to under 19 characters).
* Review the topology for your AI network architecture.
* Click **Create terraform template.**
* Click **Download terraform template.**
* Close the deployment workflow to exit.

{% hint style="info" icon="file-pen" %}
Before you deploy the Terraform template, authenticate with the AWS Console. Go to the [AWS Marketplace](https://aws.amazon.com/marketplace/pp?sku=b261y39exndwe1ltro1tqpeog) and subscribe. Subscribe to the same image you will use for the AI network intercept and the tag collector.
{% endhint %}
{% endstep %}

{% step %}
Unzip the downloaded file and open `<unzipped-folder>` with 2 directories: \`architecture\` and \`modules\`. Deploy the Terraform templates in your cloud environment following the \`README.md\` file in the \`architecture\` folder.
{% endstep %}

{% step %}
Initialize and apply the Terraform for the security\_project.

The security\_project contains the Terraform plan to create the AI Runtime Security Firewall architecture.

{% code overflow="wrap" %}
```
cd architecture

cd security_project
terraform init
terraform plan
terraform apply
```
{% endcode %}

The \`security\_project\` Terraform also creates an IP-tag collector service, enabling you to retrieve IP-tag information from clusters. These tags populate dynamic address groups (DAGs) for automated security enforcement (see [Harvest IP-Tags from Public and Hybrid Kubernetes Clusters to Enforce Security Policy Rules](../airs-vm-firewall/use-case-harvesting-ip-tags-k8s-clusters.md) for details).
{% endstep %}

{% step %}
Run the application Terraform to peer the application VPCs.

{% code overflow="wrap" %}
```
cd ../application_project
terraform init
terraform plan
terraform apply
```
{% endcode %}

{% hint style="info" icon="file-pen" %}
Applying the Terraform for the `application_project` creates the GWLB endpoints in your AWS account.
{% endhint %}
{% endstep %}

{% step %}
Configure [Strata Cloud Manager](../airs-vm-firewall/scm-config-protect-vms-k8s/README.md) or [Panorama](../airs-vm-firewall/panorama-config-protect-vms-k8s-post-deployment/README.md) to secure VM workloads and Kubernetes clusters and deploy pods. Configure interfaces, zones, NAT policy, routers, and security policy rules.
{% endstep %}

{% step %}
Select **Workflows** > **NGFW Setup** > **Device Management**. The Prisma AIRS Firewall appears under **Cloud Managed Devices**.
{% endstep %}

{% step %}
Switch to the **Cloud Managed Devices** tab to view and manage the connected state, the configuration sync state, and the deployed Prisma AIRS AI Runtime Firewall licenses.

<figure><img src="../../.gitbook/assets/aifw-device-management.png" alt=""></figure>

It takes a while before the **Device Status** shows as connected.

Next, view the [threat logs and AI security logs](../airs-vm-firewall/detect-and-alert-on-malicious-traffic/README.md) for traffic inspection details.
{% endstep %}
{% endstepper %}
