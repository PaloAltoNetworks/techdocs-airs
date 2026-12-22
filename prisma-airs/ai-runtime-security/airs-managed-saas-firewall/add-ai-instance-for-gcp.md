---
description: Complete the deployment workflow in Strata Cloud Manager to generate the Prisma AIRS AI Runtime Firewall Terraform template.
source_url: https://docs.paloaltonetworks.com/prisma-airs/ai-runtime-security/airs-managed-saas-firewall/add-ai-instance-for-gcp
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

# Deploy Prisma AIRS AI Runtime Firewall in GCP

<a href="https://docs.paloaltonetworks.com/content/dam/techdocs/en_US/pdf/prisma-airs/prisma-airs-ai-runtime-security.pdf" class="button secondary" data-icon="file-pdf">Download PDF</a>

{% columns %}
{% column width="50%" %}
<img src="../../.gitbook/assets/integration-gears.svg" alt="" data-size="line"> **Where Can I Use This?**

* Prisma AIRS Firewall deployment in GCP
{% endcolumn %}

{% column width="50%" %}
<img src="../../.gitbook/assets/approved-check.svg" alt="" data-size="line"> **What Do I Need?**

<i class="fa-clone">:clone:</i> [Onboard Cloud Account in GCP](../../ai-inventory/cloud-resource-discovery/onboard-and-activate-cloud-account-in-scm/gcp-onboarding-prereq-and-steps.md)
{% endcolumn %}
{% endcolumns %}

This section guides you through deploying a Terraform template to add Prisma AIRS AI Runtime Firewall protection for GCP cloud resources.

On this page, you will configure Prisma AIRS AI Runtime Firewall in Strata Cloud Manager, download the corresponding Terraform template, and deploy it in your cloud environment. This setup will integrate the firewall in your cloud network architecture, enabling comprehensive monitoring and protection of your assets.

After onboarding the cloud account, the Strata Cloud Manager command center dashboard will show asset discovery with no firewall protection deployed. Unprotected traffic paths to and from applications, AI models, and the internet are marked in red until you add firewall protection. For more details, see [Cloud Resource Discovery](../discover-your-cloud-resources.md).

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
**Select Cloud Service Provider** as Google Cloud and select **Next**.

<figure><img src="../../.gitbook/assets/add-protection-select-cloud-provider.png" alt=""></figure>
{% endstep %}

{% step %}
In **Firewall Placement**, select one or more traffic flows to inspect.

<figure><img src="../../.gitbook/assets/add-protection-firewall-placement.png" alt=""></figure>

The following table shows the network traffic type that the Prisma AIRS AI Runtime Firewall or the VM-Series firewall can support:

<table>
<thead><tr><th width="309">Traffic Type</th><th width="206">AI Runtime Security Firewall</th><th width="188">VM-Series</th></tr></thead>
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
In **Region & Applications**:

1. **Select your cloud account to secure** from the onboarded cloud accounts list.
2. **Select a region** in which you want to protect the applications.
3. In **Selected applications**:

   <figure><img src="../../.gitbook/assets/add-protection-region-and-application.png" alt=""></figure>
4. Select the applications to secure from the available list. This list includes application workloads such as namespaces or VPCs.

   <div data-gb-custom-block data-tag="hint" data-style="info" data-icon="file-pen" class="hint hint-info"><p>The available applications are determined by the application definition criteria you configured during <a href="../../ai-inventory/cloud-resource-discovery/onboard-and-activate-cloud-account-in-scm/README.md">cloud account onboarding</a> in the “Application Definition” step.</p></div>
5. Set the **Public IP address** on the External Load Balancer (ELB) for each application by selecting:
   * **Auto generate**: Automatically assigns an ephemeral (temporary) IP address to your application.
   * **Input manually**: Create and assign a static IP address to your application.

     For more details, see the Google Cloud documentation for [configuring static external IP addresses](https://cloud.google.com/compute/docs/ip-addresses/configure-static-external-ip-address).

   Each application is mapped to one public ELB IP address.
6. Configure **Traffic Inspection** to protect your clusters at namespace-level only:

   Traffic steering inspection is available only when you select namespaces from the applications list. Select the namespace and configure how to handle traffic from specific network segments (Limit to 10 CIDRs per cluster that can be inspected or bypassed at

   any time):
   * **Inspect certain CIDRs**: Only inspect traffic from specified subnet ranges.
   * **Bypass certain CIDRs**: Exclude traffic from specified subnet ranges from inspection.

     <div data-gb-custom-block data-tag="hint" data-style="success" data-icon="lightbulb" class="hint hint-success"><p>For container applications, all traffic to and from the applications is protected by default. Use traffic inspection options only when you need granular control over which network segments are inspected or bypassed.</p><p>When protecting traffic from namespaces using traffic inspection, select only the namespace and not its parent VPC to avoid deployment failures. The same GWLB endpoint can't be used for both VPC and namespace-level protection in the same zone.</p></div>

   <div data-gb-custom-block data-tag="hint" data-style="success" data-icon="lightbulb" class="hint hint-success"><p>When configuring traffic steering using Strata Cloud Manager, you annotate the pod in the following order:</p><ul><li><code>kubectl annotate &lt;namespace-to-be-annotated&gt; paloaltonetworks.com/firewall=pan-fw</code> (for VPC level security)</li><li><code>kubectl annotate pods --all paloaltonetworks.com/subnetfirewall=ns-secure/bypassfirewall</code> (for namespace-level security)</li></ul></div>

   <figure><img src="../../.gitbook/assets/gcp-deploy-traffic-steering.png" alt=""></figure>

   To configure Traffic Steering with Panorama, you need to:
   * Modify the Container Network Interface (CNI) to read a Palo Alto Networks customer resource. After reading the annotation, the CNI programs the routing on the app pods based on the option of **FIREWALL INSPECT/BYPASS**.

     <figure><img src="../../.gitbook/assets/airs-panorama-traffic-steering-cni-updates.png" alt=""></figure>
   * Update the custom resource file (**Helm folder > Templates > Create CustomerResource.YAML**). In the custom resource file, you can use **FIREWALL** to inspect limited CIDRs and **BYPASS** to avoid certain CIDRs. The **appname/bypassfirewall** keyword is used for both inspect and bypass traffic operations.

     <figure><img src="../../.gitbook/assets/airs-panorama-traffic-steering-cr-updates.png" alt=""></figure>
7. Select the **Undiscovered VPC(s)** tab to discover or add a new VPC.
8. Select **Add VPC**.

   Configure the following:
   * **VPC Name** to secure.
   * **VPC CIDRs** IP range values.
   * `Optional` **K8s pod CIDRs** IP range values.
   * `Optional` **K8s service CIDRs** IP range values.
   * **Cluster Id**.
   * CIDR ranges to be inspected in the **Inspect certain CIDRs** field.
   * CIDR ranges to be bypassed in the **Bypass certain CIDRs** field.
   * Select **Submit**.

   <figure><img src="../../.gitbook/assets/add-protection-add-vpc.png" alt=""></figure>
9. Select **Next**.
{% endstep %}

{% step %}
In **Protection Settings**:

1. In the **Deployment parameters**, select **AI Runtime Security** or **VM-Series** firewall type based on the type of traffic you decided to protect in the **Firewall Placement** step.
2. Enter the **Service account attached to security VM**.
3. Enable **Auto-Deploy Security**; by default, this option is disabled.
4. Enter **Number of firewalls to deploy**.
5. **Select zones to deploy firewalls** from the available zones.
6. **Choose the instance type for the security VM**. (See [Machine families resource and comparison guide](https://cloud.google.com/compute/docs/machine-resource) for details).
7. In **Firewall Scaling**, select **Static** or **Dynamic** to configure autoscaling.

   <div data-gb-custom-block data-tag="hint" data-style="success" data-icon="lightbulb" class="hint hint-success"><p>With autoscaling, you can choose between <em>static</em>or <em>dynamic</em>scaling models during deployment. Dynamic scaling allows you to select from several metrics to base your autoscaling decisions on, giving you fine-grained control over how your security infrastructure adapts to changing conditions. This approach ensures that your security posture remains robust during traffic surges while optimizing license consumption during periods of lower demand. After traffic decreases and firewalls are deactivated, the system automatically removes the firewalls from inventory and returns licenses to your pool for future scaling events.</p></div>

   Selecting **Dynamic** firewall scaling allows you to configure additional metrics:
   * Specify the **Number of Firewalls to Deploy** by entering a range (minimum to maximum).
   * Enter the **Cloudwatch Namespace**.
   * Set the **Update Interval**; 1-60 minutes.
   * Use the drop-down menu to select **Auto-Scaling Metrics**; specify the input percentage.
   * Click **Apply**.

   After completing the **Firewall Information** section you can configure **IP Addressing**, **Licensing** and **Management Parameters**.
{% endstep %}

{% step %}
Configure the following:

<figure><img src="../../.gitbook/assets/add-protection-firewall-configuration.png" alt=""></figure>

<table>
<thead><tr><th width="176">IP addressing scheme</th><th width="260">Licensing</th><th width="267">Management parameters</th></tr></thead>
<tbody>
<tr><td><ul><li><p><strong>CIDR value for untrust VPC</strong>.</p></li><li><strong>CIDR value for trust VPC</strong>.</li><li><strong>CIDR value for management VPC</strong>.</li></ul></td><td><p>Enter the following values:</p><ul><li><p><strong>PAN OS version</strong> for your image from the available list.</p></li><li><strong>Flex authentication code</strong> (Copy AUTH CODE for the <a href="../airs-vm-firewall/create-an-ai-instance-deployment-profile-in-csp.md">deployment profile</a> you created for Prisma AIRS AI Runtime Firewall in Customer Support Portal).</li><li><strong><a href="../airs-vm-firewall/generate-a-device-certificate.md">Device Certificate PIN ID</a></strong>.</li><li><strong>Device Certificate PIN value</strong>.</li></ul></td><td><p>In <strong>Management parameters</strong>, enter the following:</p><ul><li><strong>List CIDR ranges to be allowed access to the management interface</strong>.</li><li>The <strong>SSH key to be used for login</strong> (see how to <a href="https://cloud.google.com/compute/docs/connect/create-ssh-keys">Create SSH keys</a>).</li><li><strong>Manage by Strata Cloud Manager</strong> and then select the <strong>Strata Cloud Manager folder</strong> to group the Prisma AIRS AI Runtime Firewall (see <a href="https://docs.paloaltonetworks.com/strata-cloud-manager/getting-started/workflows/workflows-ngfw-setup/folder-management">Workflows: Folders - Strata Cloud Manager</a>).</li><li><strong>Manage by Panorama</strong>: For firewall management through Panorama, see <a href="../airs-vm-firewall/deploy-panorama-managed-airs-firewall.md">configuring your firewall to be managed by Panorama</a>.</li></ul></td></tr>
</tbody>
</table>
{% endstep %}

{% step %}
Select **Next**.
{% endstep %}

{% step %}
In the **Review Architecture** screen:

<figure><img src="../../.gitbook/assets/review-protection-architecture.png" alt=""></figure>

* Enter a unique **Terraform template name**. (Use only lowercase letters, numbers, and hyphens. (Don't use a hyphen at the beginning or end, and limit the name to under 19 characters).
* **Create terraform template**.
* **Save and Download Terraform Template**.
* Close the deployment workflow to exit.
{% endstep %}

{% step %}
Unzip the downloaded file and open `<unzipped-folder>` with 2 directories: \`architecture\` and \`modules\`. Deploy the Terraform templates in your cloud environment following the \`README.md\` file in the \`architecture\` folder.
{% endstep %}

{% step %}
Initialize and apply the Terraform for the **security\_project**.

The \`security\_project\` contains the Terraform plan to deploy a Prisma AIRS AI Runtime Firewall in your architecture. The Terraform plan creates the required resources to deploy Prisma AIRS: AI Runtime Firewall with inline prevention mode, including the managed instance groups, load balancers, and health checks.

{% code overflow="wrap" %}
```
cd architecture //Change directory to architecture/security_project

cd security_project
terraform init
terraform plan
terraform apply
```
{% endcode %}

The security Terraform generates the following output. Ensure to record the IP addresses within the **`lbs_external_ips`** & **`lbs_internal_ips`** outputs.

{% code overflow="wrap" %}
```
  Apply complete! Resources: 36 added, 0 changed, 0 destroyed.

  Outputs:

  lbs_external_ips = {
    "external-lb" = {
      "airs001-all-ports" = "34.xx.xxx.xx"
    }
  }
  lbs_internal_ips = {
    "internal-lb" = "10.0.2.xxx"
  }
  pubsub_subscription_id = {
    "fw-autoscale-common" = "projects/$PROJECT_ID/subscriptions/airs001-fw-autoscale-common-mig"
  }
  pubsub_topic_id = {
    "fw-autoscale-common" = "projects/$PROJECT_ID/topics/airs001-fw-autoscale-common-mig"
  }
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

The application\_security Terraform generates the following output:

{% code overflow="wrap" %}
```
Apply complete! Resources: 12 added, 0 changed, 0 destroyed.
```
{% endcode %}
{% endstep %}

{% step %}
Configure [Strata Cloud Manager](../airs-vm-firewall/scm-config-protect-vms-k8s/README.md) or [Panorama](../airs-vm-firewall/panorama-config-protect-vms-k8s-post-deployment/README.md) to secure VM workloads and Kubernetes clusters and deploy pods. Configure interfaces, zones, NAT policy, routers, and security policy rules.
{% endstep %}

{% step %}
Select **Workflows** > **NGFW Setup** > **Device Management**. The Prisma AIRS AI Runtime Firewall appears under **Cloud Managed Devices**.
{% endstep %}

{% step %}
Switch to the **Cloud Managed Devices** tab to view and manage the connected state, the configuration sync state, and the deployed Prisma AIRS licenses.

<figure><img src="../../.gitbook/assets/aifw-device-management.png" alt=""></figure>

It takes a while before the **Device Status** shows as connected.

Next, view the [threat logs and AI security logs](../airs-vm-firewall/detect-and-alert-on-malicious-traffic/README.md) for traffic inspection details.
{% endstep %}
{% endstepper %}
