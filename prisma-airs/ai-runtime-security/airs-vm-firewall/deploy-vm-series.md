---
description: This page guides you through deploying a Terraform template to add VM-Series firewall protection for your cloud resources.
source_url: https://docs.paloaltonetworks.com/prisma-airs/ai-runtime-security/airs-vm-firewall/deploy-vm-series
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

# Deploy a VM-Series Firewall from Strata Cloud Manager

<a href="https://docs.paloaltonetworks.com/content/dam/techdocs/en_US/pdf/prisma-airs/prisma-airs-ai-runtime-security.pdf" class="button secondary" data-icon="file-pdf">Download PDF</a>

{% columns %}
{% column width="50%" %}
<img src="../../.gitbook/assets/integration-gears.svg" alt="" data-size="line"> **Where Can I Use This?**

* Deploy VM-Series Firewall in your Cloud Environment
{% endcolumn %}

{% column width="50%" %}
<img src="../../.gitbook/assets/approved-check.svg" alt="" data-size="line"> **What Do I Need?**

<i class="fa-clone">:clone:</i> [VM-Series License](../../../vm-series/activation-and-onboarding/vm-series-firewall-licensing/README.md)

<i class="fa-clone">:clone:</i> [VM-Series plugin](../../../vm-series/getting-started/vm-series-plugin.md)

<i class="fa-clone">:clone:</i> Panorama **Software Version** \`11.2.5\` and above

<i class="fa-clone">:clone:</i> Panorama plugin for your cloud

<i class="fa-clone">:clone:</i> [Deployment Profile for VM-Series firewall](../../../vm-series/activation-and-onboarding/software-ngfw/create-a-deployment-profile-vm-series.md)

<i class="fa-clone">:clone:</i> [Onboard and Activate a Cloud Account in Strata Cloud Manager](../../ai-inventory/cloud-resource-discovery/onboard-and-activate-cloud-account-in-scm/README.md) (The cloud account you onboard must include VPC workloads)
{% endcolumn %}
{% endcolumns %}

In this section, you will configure a VM-Series firewall in Strata Cloud Manager, download the corresponding Terraform template, and deploy it in your cloud environment. This setup will integrate the VM-Series firewall into your cloud network architecture, enabling comprehensive monitoring and protection of your assets.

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
**Select Cloud Service Provider** and select **Next**.

<figure><img src="../../.gitbook/assets/add-protection-select-cloud-provider.png" alt=""></figure>
{% endstep %}

{% step %}
In **Firewall Placement**, select the network traffic type that the VM-Series firewall can inspect, as shown in the following table:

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
In **Region & Application(s):**

1. **Select your cloud account to secure** from the onboarded cloud accounts list.
2. **Select a region** in which you want to protect the applications.
3. In **Selected applications**:
4. Select the applications to secure from the available list. This list includes application workloads such as namespaces or VPCs.

   <div data-gb-custom-block data-tag="hint" data-style="info" data-icon="file-pen" class="hint hint-info"><p>The available applications are determined by the application definition criteria you configured during <a href="../../ai-inventory/cloud-resource-discovery/onboard-and-activate-cloud-account-in-scm/README.md">cloud account onboarding</a> in the “Application Definition” step.</p></div>
5. Set the **Public IP address** on the External Load Balancer (ELB) for each application by selecting:
   * **Auto generate**: Automatically assigns an ephemeral (temporary) IP address to your application.
   * **Input manually**: Create and assign a static IP address to your application.

     For more details, see the Google Cloud documentation for [configuring static external IP addresses](https://cloud.google.com/compute/docs/ip-addresses/configure-static-external-ip-address).

   Each application is mapped to one public ELB IP address.
6. Configure **Traffic Inspection** (to protect your clusters at namespace-level only):

   Traffic inspection is available only when you select namespaces from the applications list. Select the namespace and configure how to handle traffic from specific network segments (Limit to 10 CIDRs per

   cluster that can be inspected or bypassed at any time):
   * **Inspect certain CIDRs**: Only inspect traffic from specified subnet ranges.
   * **Bypass certain CIDRs**: Exclude traffic from specified subnet ranges from inspection.

     <div data-gb-custom-block data-tag="hint" data-style="success" data-icon="lightbulb" class="hint hint-success"><p>For container applications, all traffic to and from the applications is protected by default. Use traffic inspection options only when you need granular control over which network segments are inspected or bypassed.</p><p>When protecting traffic from namespaces using traffic inspection, select only the namespace and not its parent VPC to avoid deployment failures. The same GWLB endpoint can't be used for both VPC and namespace-level protection in the same zone.</p></div>

   <figure><img src="../../.gitbook/assets/gcp-deploy-traffic-steering.png" alt=""></figure>
7. Select the **Undiscovered VPC(s)** tab for GCP and AWS, or the **Added vNet** tab for Azure.
{% endstep %}

{% step %}
In **Protection Settings**:

1. In the **Deployment parameters**, select **VM-Series** firewall type.

   The VM-Series firewall secures traffic from non-containerized workloads, such as VPCs, non-containerized Serverless and Lambda functions, and EC2s. Choose the VM-Series instance to analyze network traffic from AI workloads and containerized applications.
2. Enter the **Service account attached to security VM**.
3. Enter **Number of firewalls to deploy**.
4. **Select zones to deploy firewalls** from the available zones.
5. **Choose the instance type for the security VM**.
{% endstep %}

{% step %}
Configure the following:

<figure><img src="../../.gitbook/assets/vm-series-deploy-workflow.png" alt=""></figure>

<table>
<thead><tr><th width="176">IP addressing scheme</th><th width="260">Licensing</th><th width="267">Strata Cloud Manager management parameters</th></tr></thead>
<tbody>
<tr><td><ul><li><p><strong>CIDR value for untrust VPC</strong>.</p></li><li><strong>CIDR value for trust VPC</strong>.</li><li><strong>CIDR value for management VPC</strong>.</li></ul></td><td><p>Enter the following values:</p><ul><li><p><strong>PAN OS version</strong> for your image from the available list.</p></li><li><strong>Flex authentication code</strong> (Copy AUTH CODE for the deployment profile you created for VM-Series firewall in Customer Support Portal).</li><li><a href="generate-a-device-certificate.md">Device Certificate PIN ID</a>.</li><li><strong>Device Certificate PIN value</strong>.</li></ul></td><td><p>In <strong>Management parameters</strong>, enter the following:</p><ul><li><strong>List CIDR ranges to be allowed access to the management interface</strong>.</li><li>The <strong>SSH key to be used for login</strong> (see how to <a href="https://cloud.google.com/compute/docs/connect/create-ssh-keys">Create SSH keys</a>).</li><li><strong>Manage by Strata Cloud Manager</strong> and then select the <strong>Strata Cloud Manager folder</strong> to group the VM-Series firewalls (see <a href="https://docs.paloaltonetworks.com/strata-cloud-manager/getting-started/workflows/workflows-ngfw-setup/folder-management">Workflows: Folders - Strata Cloud Manager</a>).</li><li><strong>Manage by Panorama</strong>: For firewall management through Panorama, see <a href="deploy-panorama-managed-airs-firewall.md">configuring your firewall to be managed by Panorama</a>.</li></ul></td></tr>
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

The \`security\_project\` contains the Terraform plan to deploy a VM-Series in your architecture. The Terraform plan creates the required resources to deploy VM-Series firewall with inline prevention mode, including the managed instance groups, load balancers, and health checks.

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

The \`security\_project\` Terraform also creates an IP-tag collector service, enabling you to retrieve IP-tag information from clusters. These tags populate dynamic address groups (DAGs) for automated security enforcement.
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
Configure [Strata Cloud Manager](scm-config-protect-vms-k8s/README.md) or [Panorama](panorama-config-protect-vms-k8s-post-deployment/README.md) to secure VM workloads and Kubernetes clusters and deploy pods. Configure interfaces, zones, NAT policy, routers, and security policy rules.
{% endstep %}

{% step %}
Select **Workflows** > **NGFW Setup** > **Device Management**. The VM-Series appears under **Cloud Managed Devices**.
{% endstep %}

{% step %}
Switch to the **Cloud Managed Devices** tab to view and manage the connected state, the configuration sync state, and the deployed VM-Series licenses.

<figure><img src="../../.gitbook/assets/aifw-device-management.png" alt=""></figure>

It takes a while before the **Device Status** shows as connected.

Next, view the [threat logs and AI security logs](detect-and-alert-on-malicious-traffic/README.md) for traffic inspection details.
{% endstep %}
{% endstepper %}
