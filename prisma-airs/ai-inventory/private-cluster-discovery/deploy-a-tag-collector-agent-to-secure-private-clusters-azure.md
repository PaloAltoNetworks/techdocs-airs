---
description: Learn to deploy a tag collector agent to secure private clusters with the Prisma AIRS AI Runtime Firewall.
source_url: https://docs.paloaltonetworks.com/prisma-airs/ai-inventory/private-cluster-discovery/deploy-a-tag-collector-agent-to-secure-private-clusters-azure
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

# Deploy a Tag Collector Agent on Azure to Secure Private Clusters

<a href="https://docs.paloaltonetworks.com/content/dam/techdocs/en_US/pdf/prisma-airs/ai-inventory.pdf" class="button secondary" data-icon="file-pdf">Download PDF</a>

{% columns %}
{% column width="50%" %}
<img src="../../.gitbook/assets/integration-gears.svg" alt="" data-size="line"> **Where Can I Use This?**

* Prisma AIRS AI Runtime Firewall
* Azure
{% endcolumn %}

{% column width="50%" %}
<img src="../../.gitbook/assets/approved-check.svg" alt="" data-size="line"> **What Do I Need?**

<i class="fa-clone">:clone:</i> [Onboard Cloud Account in Azure](../cloud-resource-discovery/onboard-and-activate-cloud-account-in-scm/azure-onboarding-prereqs-and-steps.md)
{% endcolumn %}
{% endcolumns %}

To secure your private Kubernetes clusters in your Azure environment, you must deploy a Tag Collector Agent to collect IP-tag information. Complete the following procedure to deploy a Tag Collector Agent on Azure.

Verify that you've completed the following prerequisites before deploying a tag collector.

* An onboarded Azure account with the field **Are the cluster workloads private?** set to **Yes**. If you have already onboarded the Azure account, you must complete the onboarding workflow again with the above field set to **Yes** and execute the terraform again.
* Administrative access to all cloud accounts involved in the deployment
* Appropriate Azure roles and permissions for cross-account resource sharing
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
Select Azure as your cloud service provider and click **Next**.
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
Select one or more cloud accounts that have private workloads from the **Accounts to pull IP/Tags from** drop-down.
{% endstep %}

{% step %}
Enable or disable the **Management IP Address.**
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
Select an VM instance to house the tag collector agent from the **VM Size** drop-down.
{% endstep %}

{% step %}
Enter your **Authcode** and click **Next**.
{% endstep %}

{% step %}
Enter a descriptive **Terraform Template Name** and download the terraform template .zip file.
{% endstep %}

{% step %}
**Execute Terraform**. Save and unzip the downloaded Terraform zip file. Navigate to \`panw-discovery-10xxxx684868-onboarding/aws\` and follow the \`README.md\` instructions to apply the Terraform in AWS to create the resources and add the role assignments.

<figure><img src="../../.gitbook/assets/tag-collector-agent-azure.png" alt=""></figure>
{% endstep %}
{% endstepper %}

## Execute the Tag Collecter Agent Terraform <a href="#task-ay2_cm5_fhc" id="task-ay2_cm5_fhc"></a>

After downloading and extracting the tag collector agent terraform template, you must deploy it in your Azure environment. The tag collector **architecture** folder has two subdirectories—`tc_project` and `tc_peer_project`. You must manually add private cluster details to the tc\_project terraform.tfvars file

{% code overflow="wrap" %}
```
cd architecture

tc_project
tc_peer_project
```
{% endcode %}

{% stepper %}
{% step %}
Modify the tc\_project terraform.tfvars file for peering the private clusters.

You need to add your private cluster ID, name, resource group name,. The private cluster ID must include the path in the following format:

{% code overflow="wrap" %}
```
/subscriptions/<sub-id>/resourceGroups/rg-name/providers/Microsoft.Network/virtualNetworks/<private-cluster>
```
{% endcode %}

{% code overflow="wrap" %}
```
tc_resource_subscription_id = "<test-resource-sub-id>"
resource_group_name         = "test-template-Resource-Group-1"

location    = "eastus"
name_prefix = "test-template-"
tags = {
  ManagedBy                        = "terraform"
  Product                          = "Palo Alto Networks AI Runtime Security"
  "paloaltonetworks.com-managedby" = "cloud"
  "paloaltonetworks.com-mode"      = "Tag Collector Agent"
  "paloaltonetworks.com-occupied"  = "6ZO1m-zvR"
  "paloaltonetworks.com-trust"     = "6ZO1m-zvR"
}

create_resource_group = false
vnets = {
  application-vnet = {
    create_virtual_network = false
    id                     = "<private-cluster-path-and-id>"
    name                   = "<private-cluster-name>"
    resource_group_name    = "<private-cluster-resource-group-name>"
    tc_resource_group_name = "test-template-Resource-Group-1"
    tc_vnet_id             = "/subscriptions/<sub-id>/resourceGroups/test-template-Resource-Group-1/providers/Microsoft.Network/virtualNetworks/test-template-tag-collector-vnet"
    tc_vnet_name           = "test-template-tag-collector-vnet"
  }
}
```
{% endcode %}
{% endstep %}

{% step %}
Add the application VNet details for each private cluster to the terraform.tfvars file.

{% code overflow="wrap" %}
```
application-vnet = {
    id                     = "/subscriptions/<sub-id>/resourceGroups/<rg-name>/providers/Microsoft.Network/virtualNetworks/<app-vnet-name>"
    name                   = "<app-vnet-name>"
    resource_group_name    = "<app-vnet-resource-group-name>"
```
{% endcode %}
{% endstep %}

{% step %}
Update the `private_cluster_dns_tc_peering` block for each private cluster. Add cluster1 (increment the number for each cluster), the resource group name, and private DNS name for each cluster The following example shows the addition of one private cluster.

{% code overflow="wrap" %}
```
private_cluster_dns_tc_peering = {
  clusters_group_1 = {
    clusters = {
       cluster1 = {
          resource_group_name = "<private-cluster1-rg-name>"
          private_dns_name  = "<private-dns-name>"
        }
        cluster2 = {
          resource_group_name = "<private-cluster2-rg-name>"
          private_dns_name  = "<private-dns-name>"
        }
    }
    tag_collector_vnet_id = "/subscriptions/<sub-id>/resourceGroups/test-template-Resource-Group-1/providers/Microsoft.Network/virtualNetworks/test-template-tag-collector-vnet"
  }
}
```
{% endcode %}
{% endstep %}

{% step %}
Initialize and apply the Terraform for the Tag Collector agent.
{% endstep %}
{% endstepper %}
