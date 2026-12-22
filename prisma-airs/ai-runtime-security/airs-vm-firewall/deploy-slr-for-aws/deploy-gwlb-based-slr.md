---
description: Deploy GWLB-based SLR when you want to monitor multiple applications across different VPCs simultaneously.
source_url: https://docs.paloaltonetworks.com/prisma-airs/ai-runtime-security/airs-vm-firewall/deploy-slr-for-aws/deploy-gwlb-based-slr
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

# Deploy GWLB-Based SLR in AWS

<a href="https://docs.paloaltonetworks.com/content/dam/techdocs/en_US/pdf/prisma-airs/prisma-airs-ai-runtime-security.pdf" class="button secondary" data-icon="file-pdf">Download PDF</a>

Deploy GWLB-based SLR when you want to monitor multiple applications across different VPCs.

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
<thead><tr><th width="176">IP addressing scheme</th><th width="260">Licensing</th><th width="267">Management parameters</th></tr></thead>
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
