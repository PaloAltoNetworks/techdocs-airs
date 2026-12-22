---
description: Learn about Security Lifecycle Review (SLR) deployment in your cloud environment using the Strata Cloud Manager deployment workflow.
source_url: https://docs.paloaltonetworks.com/prisma-airs/ai-runtime-security/airs-vm-firewall/deploy-slr-for-aws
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

# Security Lifecycle Review for AWS

<a href="https://docs.paloaltonetworks.com/content/dam/techdocs/en_US/pdf/prisma-airs/prisma-airs-ai-runtime-security.pdf" class="button secondary" data-icon="file-pdf">Download PDF</a>

{% columns %}
{% column width="50%" %}
<img src="../../../.gitbook/assets/integration-gears.svg" alt="" data-size="line"> **Where Can I Use This?**

* Prisma AIRS AI Runtime Security Risk Assessment in AWS
{% endcolumn %}

{% column width="50%" %}
<img src="../../../.gitbook/assets/approved-check.svg" alt="" data-size="line"> **What Do I Need?**

<i class="fa-clone">:clone:</i> [Prisma AIRS Licenses](../../../activation-and-onboarding/prisma-airs-licenses.md)

<i class="fa-clone">:clone:</i> [Deployment profile for Prisma AIRS AI Runtime: Network Intercept](../create-an-ai-instance-deployment-profile-in-csp.md)

<i class="fa-clone">:clone:</i> [Prisma AIRS Setup Prerequisites and Limitations](../../airs-managed-saas-firewall/ai-runtime-firewall-prerequisites.md)

<i class="fa-clone">:clone:</i> [Onboard AWS Cloud Account in Strata Cloud Manager](../../../ai-inventory/cloud-resource-discovery/onboard-and-activate-cloud-account-in-scm/onboard-aws-cloud-account-in-scm.md)
{% endcolumn %}
{% endcolumns %}

This section helps you deploy Security Lifecycle Review (SLR) in your cloud environment using the deployment workflow in Strata Cloud Manager.

**SLR Deployment Types**

The SLR deployment Terraform offers two flexible options for AI traffic monitoring, which uses AWS infrastructure to meet diverse organizational needs. You can enable SLR in the following two deployment types:

**GWLB-Based Centralized Deployment**

* The SLR deployment Terraform deploys SLR in traffic mirroring mode in a centralized **security VPC** behind AWS Gateway Load Balancer (GWLB) with multiple endpoints.
* Amazon VPC traffic mirroring captures and sends the mirrored traffic from application ENIs to Amazon GWLB, and GWLB sends it to SLR for traffic inspection and analysis.
* Efficient for monitoring multiple applications across different VPCs simultaneously.
* Scales well for large-scale, organization-wide implementations.
* It uses AWS Traffic Mirroring capabilities across supported instance types.

**Per Application VPC Deployment**

* The SLR deployment Terraform deploys a standalone SLR per VPC in traffic mirroring mode within the **application VPC**.
* Amazon VPC traffic mirroring captures and sends the mirrored traffic from application ENIs directly to SLR.
* Efficient for monitoring multiple applications in the same VPC.
* Suitable for smaller-scale or isolated deployments.

Before deploying, complete the following setup steps:

* (`Optional`) If you have already onboarded an AWS account in Prisma AIRS AI Runtime: Network intercept:
  1. Select **AI Security** > **AI Runtime** > **AI Runtime Firewall**.
  2. In the top right corner, click on the cloud icon.
  3. Choose your AWS cloud account and select **Download Terraform** to add the `ec2:DescribeNetworkInterfaces` policy to your `iam.tf` file.
  4. Copy all files from the newly downloaded folder into your existing AWS discovery Terraform folder.
  5. Initialize, plan, and deploy the updated onboarding Terraform in your AWS environment.
* [Create an elastic network interface (ENI) for your EC2 instance](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/create-network-interface.html) and route your traffic through the GWLB endpoint to enable centralized inspection by the SLR deployment.
* Associate the **AIRS-SLR-AWS-default** snippet to a folder and attach this folder to the Strata Cloud Manager management parameters; see [Manage: Snippets](../../../../strata-cloud-manager/getting-started/core-configuration-elements/snippets.md) for details.

{% tabs %}
{% tab title="Deploy GWLB-Based SLR in AWS" %}
Deploy GWLB-based SLR when you want to monitor multiple applications across different VPCs simultaneously.

Deploy GWLB-based SLR when you want to monitor multiple applications across different VPCs.

<img src="../../../.gitbook/assets/integration-gears.svg" alt="" data-size="line"> **Where Can I Use This?**

* Prisma AIRS AI Runtime Security Risk Assessment in AWS

<img src="../../../.gitbook/assets/approved-check.svg" alt="" data-size="line"> **What Do I Need?**

<i class="fa-clone">:clone:</i> [Prisma AIRS Licenses](../../../activation-and-onboarding/prisma-airs-licenses.md)

<i class="fa-clone">:clone:</i> [Deployment profile for Prisma AIRS AI Runtime: Network Intercept](../create-an-ai-instance-deployment-profile-in-csp.md)

<i class="fa-clone">:clone:</i> [Prisma AIRS Setup Prerequisites and Limitations](../../airs-managed-saas-firewall/ai-runtime-firewall-prerequisites.md)

<i class="fa-clone">:clone:</i> [Onboard AWS Cloud Account in Strata Cloud Manager](../../../ai-inventory/cloud-resource-discovery/onboard-and-activate-cloud-account-in-scm/onboard-aws-cloud-account-in-scm.md)

{% stepper %}
{% step %}
Log in to Strata Cloud Manager.
{% endstep %}

{% step %}
Select **Insights** > **AI Runtime** > **AI Runtime Firewall**.
{% endstep %}

{% step %}
In the top right corner, click on the **binocular** icon.
{% endstep %}

{% step %}
Select a cloud service provider and select **Next.**

If you have previously created an SLR deployment, select **Add New SLR Deployment** on the SLR Monitoring deployment screen.

<figure><img src="../../../.gitbook/assets/slr-deploy-select-cloud.png" alt=""></figure>
{% endstep %}

{% step %}
In **Regions & Application(s)**:

1. Select the cloud **account** you want to secure.
2. Select the **Region** in which you want to protect the applications.
3. Click **Add New Application/ENIs**, and select the application’s ENIs.
4. Select **Next**.

   <figure><img src="../../../.gitbook/assets/slr-deploy-region-applications.png" alt=""></figure>
{% endstep %}

{% step %}
In **Deployment Parameters**, select Gateway Load Balancer (GWLB) based deployment.

1. Enter the configurations to create the GWLB endpoints:

   <figure><img src="../../../.gitbook/assets/slr-deployment-type-gwlb.png" alt=""></figure>
2. In **GWLB Endpoint CIDR**: Enter the subnet’s CIDR IP address for each application’s endpoint. Ensure the CIDR is part of the application VPC where you want to monitor traffic.
3. Configure the following:

<table>
<thead><tr><th width="159">IP addressing scheme</th><th width="236">Licensing</th><th width="242">Management parameters</th></tr></thead>
<tbody>
<tr><td><ul><li><strong>Number of firewalls to deploy</strong>.</li><li><strong>CIDR value for the security VPC</strong>. CIDR IP address of the firewall.</li></ul></td><td><ul><li><strong>PAN OS version</strong> for your image.</li><li><strong>Flex authentication code</strong> (Copy AUTH CODE for the <a href="../create-an-ai-instance-deployment-profile-in-csp.md">deployment profile</a> you created for Prisma AIRS AI Runtime: Network intercept in Customer Support Portal).</li><li><strong><a href="../generate-a-device-certificate.md">Device Certificate PIN ID</a></strong>.</li><li><strong>Device Certificate PIN value</strong>.</li></ul></td><td><ul><li><strong>List CIDR ranges to be allowed access to the management interface</strong>.</li><li>Enter the <strong>SSH key to be used for login</strong> (see how to <a href="https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/create-key-pairs.html">create a key pair for your Amazon EC2 instance</a>).</li><li><p>Select <strong>Manage by Strata Cloud Manager</strong> and select the <strong>Strata Cloud Manager folder</strong> to group the Prisma AIRS AI Runtime: Network intercept. (See, <a href="https://docs.paloaltonetworks.com/strata-cloud-manager/getting-started/workflows/workflows-ngfw-setup/folder-management">Workflows: Folders - Strata Cloud Manager</a>).</p><p>Select the Strata Cloud Manager folder with the default configuration snippet - "AIRS-SLR-AWS-default" you created in the prerequisite step from the SLR deployment section.</p></li></ul></td></tr>
</tbody>
</table>

<figure><img src="../../../.gitbook/assets/slr-gwlb-deployment-configurations.png" alt=""></figure>
{% endstep %}

{% step %}
Select **Next**.
{% endstep %}

{% step %}
Enter a **Terraform template name**.

Review the network architecture for GWLB-based centralized SLR deployment:

2 VPC: Application VPC and Security VPC.

* The GWLB endpoint in the application VPC monitors the mirroring traffic between the application ENIs.
* GWLB in the security VPC collects the mirrored traffic routed from the GWLB endpoint.
* SLR is deployed in the security VPC behind GWLB.
* Interfaces - eth1/1: GWLB transfers the mirrored traffic to the SLR instances through eth1/1.
{% endstep %}

{% step %}
Click **Generate Terraform Template.**
{% endstep %}

{% step %}
Click **Download Terraform Template** and save the zip file. This saves and downloads the SLR deployment Terraform.

<figure><img src="../../../.gitbook/assets/slr-gwlb-deploy-review-screen.png" alt=""></figure>
{% endstep %}

{% step %}
Click **Done**.
{% endstep %}

{% step %}
Unzip the downloaded file.

Open `<unzipped-folder>`, which contains two directories: `architecture` and \`modules\`. Deploy the Terraform templates in your cloud environment following the \`README.md\` file in the \`architecture\` folder.
{% endstep %}

{% step %}
Initialize and apply the Terraform for the security\_project.

Deploying Terraform for the security project creates the GWLB endpoints in your selected application VPC. The security Terraform deploys an Auto Scaling Group (ASG) in a security VPC with an SLR, the SLR receives the mirrored traffic from application ENIs.

The **security\_project** contains the Terraform plan to deploy an SLR in traffic mirroring mode in a centralized **security VPC** behind AWS Gateway Load Balancer (GWLB) with multiple endpoints.

{% code overflow="wrap" %}
```
cd architecture

cd security_project
terraform init
terraform plan
terraform apply
```
{% endcode %}

The output is similar to the below snippet and displays the SLR public IP address.

{% code overflow="wrap" %}
```
Output:
Apply complete! Resources: 6 added, 0 changed, 1 destroyed.
Outputs:

App_inspected_dns_name = []
Gwlb_service = {
"Security_gwlb" = "com.amazonaws.vpce.us-east-1.vpce-svc-xxxxxxxxxxxxxxxx"
}
```
{% endcode %}
{% endstep %}

{% step %}
Run the application Terraform to peer the application VPCs. The application Terraform enables packet mirroring at the application workload and exports traffic to SLR.

{% code overflow="wrap" %}
```
cd ../application_project
terraform init
terraform plan
terraform apply
```
{% endcode %}

The output lists the GWLB endpoints and the traffic mirror sessions.

Next, [View and Manage SLR Reports](../slr-reports-view-manage.md) for threat analysis and risk mitigation.
{% endstep %}
{% endstepper %}
{% endtab %}

{% tab title="Deploy Per Application VPC-Based SLR in AWS" %}
Deploy Per application VPC-based Security Lifecycle Report (SLR) when you want to monitor multiple applications running in the same VPC.

<img src="../../../.gitbook/assets/integration-gears.svg" alt="" data-size="line"> **Where Can I Use This?**

* Per Application VPC-Based Security Lifecycle Review (SLR) Deployment in AWS

<img src="../../../.gitbook/assets/approved-check.svg" alt="" data-size="line"> **What Do I Need?**

<i class="fa-clone">:clone:</i> [Prisma AIRS Licenses](../../../activation-and-onboarding/prisma-airs-licenses.md)

<i class="fa-clone">:clone:</i> [Deployment profile for Prisma AIRS AI Runtime: Network Intercept](../create-an-ai-instance-deployment-profile-in-csp.md)

<i class="fa-clone">:clone:</i> [Prisma AIRS Setup Prerequisites and Limitations](../../airs-managed-saas-firewall/ai-runtime-firewall-prerequisites.md)

<i class="fa-clone">:clone:</i> [Onboard AWS Cloud Account in Strata Cloud Manager](../../../ai-inventory/cloud-resource-discovery/onboard-and-activate-cloud-account-in-scm/onboard-aws-cloud-account-in-scm.md)

Deploy Per application VPC-based Security Lifecycle Review (SLR) to monitor multiple applications running in the same VPC.

{% stepper %}
{% step %}
Log in to Strata Cloud Manager.
{% endstep %}

{% step %}
Select **Insights** > **Prisma AIRS** > **Prisma AIRS AI Runtime: Network intercept**.
{% endstep %}

{% step %}
In the top-right corner, click on the **binocular** icon.
{% endstep %}

{% step %}
Select a cloud service provider and select **Next**.

If you have previously created an SLR deployment, select **Add New SLR Deployment** on the SLR Monitoring deployment screen.

<figure><img src="../../../.gitbook/assets/slr-deploy-select-cloud.png" alt=""></figure>
{% endstep %}

{% step %}
In **Regions & Application(s)**:

1. **Select your cloud account to secure** from the onboarded cloud accounts list.
2. **Select a region** in which you want to protect the applications.
3. Click **Add New Application/ENIs**, and select the application ENIs from the available list.
4. Select **Next**.

   <figure><img src="../../../.gitbook/assets/slr-deploy-region-applications.png" alt=""></figure>
{% endstep %}

{% step %}
In **Deployment Parameters**, select **Per Application VPC**.

Input the CIDR for each selected application:

* Enter the CIDR IP address for the management port.
* Enter the CIDR IP address for the Untrust VPC subnet.
* In **Zone**, select the zone where your application resides in the specified VPC ID (these are the available zones in the region you selected earlier).

  You can choose multiple applications within the same VPC.

<figure><img src="../../../.gitbook/assets/slr-per-app-deployment-tpye.png" alt=""></figure>
{% endstep %}

{% step %}
Configure the following:

<figure><img src="../../../.gitbook/assets/slr-per-app-deployment-configs.png" alt=""></figure>

<table>
<thead><tr><th width="154">IP addressing scheme</th><th width="210">Licensing</th><th width="273">Management parameters</th></tr></thead>
<tbody>
<tr><td><ul><li><p><strong>Number of firewalls to deploy</strong></p></li></ul></td><td><p>Enter the following values:</p><ul><li><p><strong>PAN OS version</strong> for your image.</p></li><li><strong>Flex authentication code</strong> (Copy AUTH CODE for the <a href="../create-an-ai-instance-deployment-profile-in-csp.md">deployment profile</a> you created for Prisma AIRS AI Runtime: Network intercept in Customer Support Portal).</li><li><strong><a href="../generate-a-device-certificate.md">Device Certificate PIN ID</a></strong>.</li><li><strong>Device Certificate PIN value</strong>.</li></ul></td><td><p>In <strong>Management parameters</strong>, enter the following:</p><ul><li><strong>List CIDR ranges to be allowed access to the management interface</strong>.</li><li>The <strong>SSH key to be used for login</strong> (see how to <a href="https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/create-key-pairs.html">create a key pair for your Amazon EC2 instance</a>).</li><li><p><strong>Manage by Strata Cloud Manager</strong> and then select the <strong>Strata Cloud Manager folder</strong> to group the Prisma AIRS AI Runtime: Network intercept. (See, <a href="https://docs.paloaltonetworks.com/strata-cloud-manager/getting-started/workflows/workflows-ngfw-setup/folder-management">Workflows: Folders - Strata Cloud Manager</a>).</p><p>Select the Strata Cloud Manager folder with the default configuration snippet - "AIRS-SLR-AWS-default" you created in the prerequisite step from the SLR deployment section.</p></li></ul></td></tr>
</tbody>
</table>
{% endstep %}

{% step %}
Select **Next**.
{% endstep %}

{% step %}
Enter a **Terraform template name**.
{% endstep %}

{% step %}
Click **Generate Terraform Template**.
{% endstep %}

{% step %}
Click **Download Terraform Template** and save the zip file.

<figure><img src="../../../.gitbook/assets/slr-perapp-deploy-review-screen.png" alt=""></figure>
{% endstep %}

{% step %}
Click **Done**.
{% endstep %}

{% step %}
Initialize and apply the Terraform for the \`security\_project\` to deploy a standalone SLR per VPC in traffic mirroring mode within the **application VPC**.

The security Terraform for the security project creates the Gateway Load Balancer (GWLB) endpoints in your selected application VPC. It also deploys an Auto Scaling Group (ASG) with an SLR in a security VPC. The SLR receives the mirrored traffic from the application ENIs.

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
To ensure the Per App SLR management interface can connect to the internet through the Internet Gateway(IGW) to function properly in your security VPC, you must manually add the IGW to its route table.Configure IGW for SLR firewall management subnet:

* Create an Internet Gateway (IGW) in your application VPC if you have not done so already.

  For detailed instructions, see the AWS documentation: [Create and attach an internet gateway](https://docs.aws.amazon.com/vpc/latest/userguide/VPC_Internet_Gateway.html#Add_IGW_Attach_Gateway).
* In the AWS Console, go to **EC2** > **Instances** and search for the SLR (AI firewall) instance.
* Go to the **Networking** tab and click on the Subnet ID associated with the management port of the SLR firewall.
* In the subnet details, select the **Route table** tab.
* Edit the route table and add a new route:
  * Destination: 0.0.0.0/0
  * Target: Select the IGW you created earlier
* **Save** the changes to update the route table.

<figure><img src="../../../.gitbook/assets/slr-per-app-vpc-add-igw.png" alt=""></figure>
{% endhint %}
{% endstep %}

{% step %}
Go to the \`application\_project\` directory, and run the application Terraform to peer the application VPCs.

This sets up traffic mirroring sessions to direct traffic to the SLR firewall for monitoring.

{% code overflow="wrap" %}
```
cd ../application_project
terraform init
terraform plan
terraform apply
```
{% endcode %}

Next, [View and Manage SLR Reports](../slr-reports-view-manage.md) for threat analysis and risk mitigation.
{% endstep %}
{% endstepper %}
{% endtab %}
{% endtabs %}
