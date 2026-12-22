---
description: Learn to deploy a tag collector agent to secure provate clusters with the Prisma AIRS AI Runtime Firewall.
source_url: https://docs.paloaltonetworks.com/prisma-airs/ai-inventory/private-cluster-discovery/deploy-a-tag-collector-agent-to-secure-private-clusters
source_modified: Fri Nov 06 05:17:23 PST 2026
hidden: true
pan_tags:
  - pan:productcategory/prisma-airs
  - pan:informationtype/ai-inventory
  - pan:book-type/panw-blue-theme
tags:
  - productcategory-prisma-airs
  - informationtype-ai-inventory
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

# Deploy a Tag Collector Agent on AWS to Secure Private Clusters

<a href="https://docs.paloaltonetworks.com/content/dam/techdocs/en_US/pdf/prisma-airs/ai-inventory.pdf" class="button secondary" data-icon="file-pdf">Download PDF</a>

{% columns %}
{% column width="50%" %}
<img src="../../.gitbook/assets/integration-gears.svg" alt="" data-size="line"> **Where Can I Use This?**

* Prisma AIRS AI Runtime Firewall
* AWS
{% endcolumn %}

{% column width="50%" %}
<img src="../../.gitbook/assets/approved-check.svg" alt="" data-size="line"> **What Do I Need?**

<i class="fa-clone">:clone:</i> [Onboard Cloud Account in AWS](../cloud-resource-discovery/onboard-and-activate-cloud-account-in-scm/aws-onboarding-prereqs-and-steps.md)
{% endcolumn %}
{% endcolumns %}

To secure your private Kubernetes clusters in your AWS environment, you must deploy a Tag Collector Agent to collect IP-tag information. Complete the following procedure to deploy a Tag Collector Agent on AWS.

Verify that you've completed the following prerequisites before deploying a tag collector.

* An onboarded AWS account with the field **Are the cluster workloads private?** set to **Yes**. If you have already onboarded the AWS account, you must complete the onboarding workflow again with the above field set to **Yes** and execute the terraform again.
* Administrative access to all cloud accounts involved in the deployment
* Appropriate IAM roles and permissions for cross-account resource sharing
* The tag collector requires network access to private cluster endpoints

{% stepper %}
{% step %}
Log in to Strata Cloud Manager.
{% endstep %}

{% step %}
Select **AI Security** > **AI Runtime Firewall**.
{% endstep %}

{% step %}
Click the plus icon in the upper right corner and select **Add Agent Deployment**.
{% endstep %}

{% step %}
Select AWS as your cloud service provider and click **Next**.
{% endstep %}

{% step %}
Enter a descriptive **Name of the Agent Deployment**.
{% endstep %}

{% step %}
Select the **Cloud Account** and **Cloud Region**.
{% endstep %}

{% step %}
Click **Next**.
{% endstep %}

{% step %}
Enter the CIDR of the VPC where the Prisma AIRS will deploy the tag collector agent.
{% endstep %}

{% step %}
If you need to access the tag collector VM, enter the CIDR range(s) from which the VM will be accessed.
{% endstep %}

{% step %}
Enter one or more CIDR ranges to be **Allowed Management Access**.
{% endstep %}

{% step %}
Select the **Zone**.
{% endstep %}

{% step %}
Configure the transit gateway (TGW) settings. You can attach the tag collector to an existing TGW or deploy a new TGW. Prisma AIRS deploys the new TGW in the account you selected above.

**New TGW**

1. Enter the **Autonomous System Number** from your AWS account.
2. Select an AWS account with which to associate the new TGW.
3. Select one or more cloud accounts that have private workloads from the **Accounts to pull IP/Tags from** drop-down.

**Existing TGW**

1. Select the **TGW Cloud Account**.
2. Select the **TGW ID**.
3. Select one or more cloud accounts that have private workloads from the **Accounts to pull IP/Tags from** drop-down.
{% endstep %}

{% step %}
Enable or disable the Management IP Address.
{% endstep %}

{% step %}
Select a new or existing **Resource Access Manager** (RAM). If you select **Existing**, select an existing RAM from the drop-down.
{% endstep %}

{% step %}
Enter your **SSH Key**.
{% endstep %}

{% step %}
Enter the **Device ID** and **Device PIN Value**.
{% endstep %}

{% step %}
Select an Strata Cloud Manager folder with which to associate the tag collector.
{% endstep %}

{% step %}
Select the PAN-OS **Software Version** for the tag collector.
{% endstep %}

{% step %}
Select an EC2 instance to house the tag collector agent from the **VM Size** drop-down.
{% endstep %}

{% step %}
Enter your **Authcode** and click **Next**.
{% endstep %}

{% step %}
Enter a descriptive **Terraform Template Name** and download the terraform template .zip file.

<figure><img src="../../.gitbook/assets/tag-collector-agent-aws.png" alt=""></figure>
{% endstep %}
{% endstepper %}

## Execute the Tag Collecter Agent Terraform <a href="#task-ay2_cm5_fhc" id="task-ay2_cm5_fhc"></a>

After downloading and extracting the tag collector agent terraform template, you must deploy it in your AWS environment. The tag collector **architecture** folder has three subdirectories—`tc_iam_project`, `tc_project`, and `tgw_project`.

The terraform templates must be deployed in the order shown below.

{% code overflow="wrap" %}
```
cd architecture
tgw_project
tc_project
tc_iam_project
```
{% endcode %}

If you selected **New** when setting your tag collector **Deployment Parameters**, Prisma AIRS deploys a new TGW. After you've deployed the `tgw_project` Terraform template, you must add the TGW ID in the `tc_projects.`

**tc\_project**

{% code overflow="wrap" %}
```
tgw = {
  asn = "64512"
  attachments = {
    tc_attachment = {
      name        = "tc_vpc_tgw_attachment"
      route_table = "from_tc_vpc"
      vpc_subnet  = "tc_vpc-tc_vpc_tgw_attach_"
    }
  }
  create                    = false
  create_ram_resource_share = false
  id                        = "<new-tgw-unique-identifier>"
  name                      = "test-template-tgw"
  owner                     = true
  ram_resource_share_name   = null
  route_tables = {
    from_tc_vpc = {
      create = true
      name   = "airs_tc_vpc_tgw_attachment"
    }
  }
  shared_principals = {}
}
```
{% endcode %}

For new and existing TGW deployments, after deploying all three Terraform templates, you need to set up TGW attachments and route tables allowing the tag collector to communicate the your private cluster.

{% stepper %}
{% step %}
Create a TGW attachment and route table your private cluster. Add routes to the route table for the tag collector CIDR.
{% endstep %}

{% step %}
Create a TGW route table for the tag collector TGW attachment. Add routes to the route table for the private cluster CIDR.
{% endstep %}

{% step %}
Configure the tag collector security group and subnets to allow traffic from the private cluster management CIDR.
{% endstep %}

{% step %}
Configure the private cluster security group and subnets to allow traffic from the tag collector management CIDR.
{% endstep %}
{% endstepper %}
