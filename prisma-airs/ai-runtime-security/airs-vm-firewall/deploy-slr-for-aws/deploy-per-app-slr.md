---
description: Deploy Per application VPC-based Security Lifecycle Report (SLR) when you want to monitor multiple applications running in the same VPC.
source_url: https://docs.paloaltonetworks.com/prisma-airs/ai-runtime-security/airs-vm-firewall/deploy-slr-for-aws/deploy-per-app-slr
source_modified: Fri Nov 20 09:12:20 PST 2026
hidden: true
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

# Deploy Per Application VPC-Based SLR in AWS

<a href="https://docs.paloaltonetworks.com/content/dam/techdocs/en_US/pdf/prisma-airs/prisma-airs-ai-runtime-security.pdf" class="button secondary" data-icon="file-pdf">Download PDF</a>

{% columns %}
{% column width="50%" %}
<img src="../../../.gitbook/assets/integration-gears.svg" alt="" data-size="line"> **Where Can I Use This?**

* Per Application VPC-Based Security Lifecycle Review (SLR) Deployment in AWS
{% endcolumn %}

{% column width="50%" %}
<img src="../../../.gitbook/assets/approved-check.svg" alt="" data-size="line"> **What Do I Need?**

<i class="fa-clone">:clone:</i> [Prisma AIRS Licenses](../../../activation-and-onboarding/prisma-airs-licenses.md)

<i class="fa-clone">:clone:</i> [Deployment profile for Prisma AIRS AI Runtime: Network Intercept](../create-an-ai-instance-deployment-profile-in-csp.md)

<i class="fa-clone">:clone:</i> [Prisma AIRS Setup Prerequisites and Limitations](../../airs-managed-saas-firewall/ai-runtime-firewall-prerequisites.md)

<i class="fa-clone">:clone:</i> [Onboard AWS Cloud Account in Strata Cloud Manager](../../../ai-inventory/cloud-resource-discovery/onboard-and-activate-cloud-account-in-scm/onboard-aws-cloud-account-in-scm.md)
{% endcolumn %}
{% endcolumns %}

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
<thead><tr><th width="170">IP addressing scheme</th><th width="232">Licensing</th><th width="301">Management parameters</th></tr></thead>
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
