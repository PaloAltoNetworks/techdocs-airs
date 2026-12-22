---
description: This page helps you to configure your Prisma AIRS AI Runtime Firewall deployment for Panorama support.
source_url: https://docs.paloaltonetworks.com/prisma-airs/ai-runtime-security/airs-vm-firewall/deploy-panorama-managed-airs-firewall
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

# Deploy Prisma AIRS AI Runtime Firewall for Panorama Managed Firewall

<a href="https://docs.paloaltonetworks.com/content/dam/techdocs/en_US/pdf/prisma-airs/prisma-airs-ai-runtime-security.pdf" class="button secondary" data-icon="file-pdf">Download PDF</a>

{% columns %}
{% column width="50%" %}
<img src="../../.gitbook/assets/integration-gears.svg" alt="" data-size="line"> **Where Can I Use This?**

* Prisma AIRS managed by Panorama
{% endcolumn %}

{% column width="50%" %}
<img src="../../.gitbook/assets/approved-check.svg" alt="" data-size="line"> **What Do I Need?**

<i class="fa-clone">:clone:</i> [Panorama Managed AI Runtime Security Onboarding Prerequisites](ai-runtime-security-panorama-onboarding-prerequisities.md)
{% endcolumn %}
{% endcolumns %}

Open the Prisma AIRS Firewall deployment workflow in Strata Cloud Manager. Select the **Manage by Panorama** option, which generates the deployment Terraform with Panorama configurations. When you apply the deployment Terraform in your cloud environment, Panorama will manage your deployed Prisma AIRS AI Runtime Firewall. You can view the security threat logs on Panorama (**Monitor > Logs > Threat)** with 'ai-security' subtype.

To manually deploy and bootstrap, see [Manually Deploy and Bootstrap Prisma AIRS AI Runtime Firewall](../airs-managed-saas-firewall/manual-bootstrap-ai-firewall.md).

{% stepper %}
{% step %}
Log in to [Strata Cloud Manager](http://stratacloudmanager.paloaltonetworks.com/).
{% endstep %}

{% step %}
Select **AI Security** > **AI Runtime Firewall**.
{% endstep %}

{% step %}
Click **Add Protections** ("+" icon).
{% endstep %}

{% step %}
Configure your deployment settings (see [Deploy Prisma AIRS AI Runtime Firewall](../airs-managed-saas-firewall/deploy-ai-instances-in-public-clouds-as-a-software.md) for cloud-specific configurations).
{% endstep %}

{% step %}
In **Protection Settings**:
{% endstep %}

{% step %}
Select **Manage by Panorama** option (You can configure the deployment configuration for both Panorama [standalone](https://docs.paloaltonetworks.com/panorama/11-1/panorama-admin/manage-log-collection/log-collection-deployments/deploy-panorama-virtual-appliances-in-legacy-mode-with-local-log-collection) and [Panorama High Availability](../../../panorama/administration/configure-panorama-for-high-availability/README.md) (HA).

<figure><img src="../../.gitbook/assets/airs-deployment-panorama-managed.png" alt=""></figure>

Enter the following configurations:

* **Active Panorama IP address**. (Copy the Panorama active/passive IP addresses by selecting **PANORAMA** > **High Availability** in the Panorama web interface.
* `Optional` **Passive Panorama IP address.**
* **Panorama VM auth code** ([Generate the VM Auth Key on Panorama](../../../vm-series/getting-started/bootstrap-the-vm-series-firewall/generate-the-vm-auth-key-on-panorama.md)).
* [Device Group](../../../panorama/administration/manage-firewalls/manage-device-groups/add-a-device-group.md) name.
* [Template Stack](../../../panorama/administration/manage-firewalls/manage-templates-and-template-stacks/configure-a-template-stack.md) name.
{% endstep %}

{% step %}
Select **Next**.
{% endstep %}

{% step %}
In the **Review Architecture** screen:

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

The security\_project contains the Terraform plan to create a Prisma AIRS AI Runtime Firewall architecture. This Terraform plan creates the required resources to deploy network intercept inline prevention, including the managed instance groups, load balancers, and health checks.

{% code overflow="wrap" %}
```
cd architecture //Change directory to architecture/security_project

cd security_project
terraform init
terraform plan
terraform apply
```
{% endcode %}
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
[Panorama Post-Deployment Configuration for VM Workloads and Kubernetes Clusters](panorama-config-protect-vms-k8s-post-deployment/README.md). Configure interfaces, zones, NAT policy, routers, and security policy rules.
{% endstep %}

{% step %}
`Optional` Enable Prisma AIRS AI Runtime Firewall to connect with Panorama. See the section below.

{% hint style="info" icon="file-pen" %}
The Panorama deployment doesn't need IP-tags configuration. Panorama uses the existing [Panorama Plugin for Kubernetes](../../../plugins/vm-series-and-panorama-plugins-release-notes/panorama-plugin-for-kubernetes/README.md) to pull the IP-tags and notify Device Groups to push the IP-tags to the managed firewalls.
{% endhint %}
{% endstep %}
{% endstepper %}

## Enable Prisma AIRS AI Runtime Firewall Connectivity to Panorama <a href="#task-nhq_l3d_l2c" id="task-nhq_l3d_l2c"></a>

Follow these steps if your Panorama can’t connect to a Panorama managed Prisma AIRS AI Runtime Firewall.

If you have a security group on the Panorama, add the Prisma AIRS AI Runtime Firewall in Panorama security group's IP address. This allows Panorama to communicate with the Prisma AIRS AI Runtime Firewall on the public IP address.

{% hint style="info" icon="file-pen" %}
This section shows an example of adding the IP address of an AI network intercept to Panorama in the AWS environment. Follow the similar steps for your cloud environment.
{% endhint %}

Before you begin, ensure you deploy Prisma AIRS AI Runtime Firewall for Panorama support in your cloud environment.

{% stepper %}
{% step %}
Sign in to the [AWS Management Console](https://aws.amazon.com/console/).
{% endstep %}

{% step %}
Select **EC2** > **Instances.**
{% endstep %}

{% step %}
Search for the AI network intercept you deployed using the deployment Terraform in the above section.
{% endstep %}

{% step %}
Copy the Public IPv4 address for this network intercept.
{% endstep %}

{% step %}
Search for the Panorama instances (active/passive) deployed in AWS. Click on the **Instance ID** on one of the Panoramas.
{% endstep %}

{% step %}
Select the **Security** tab and click on the **Security groups** link.
{% endstep %}

{% step %}
Select the **Inbound rules** tab and click **Edit inbound rules.**
{% endstep %}

{% step %}
Click **Add rule**.
{% endstep %}

{% step %}
Select **All traffic** and add the public IP address of Prisma AIRS AI Runtime Firewall you copied above.
{% endstep %}

{% step %}
**Save rules**.
{% endstep %}
{% endstepper %}
