---
description: Onboard your GCP cloud account in Strata Cloud Manager .
source_url: https://docs.paloaltonetworks.com/prisma-airs/ai-inventory/onboard-and-activate-cloud-account-in-scm/onboard-gcp-cloud-account-in-scm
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

# Onboard GCP Cloud Account in Strata Cloud Manager

<a href="https://docs.paloaltonetworks.com/content/dam/techdocs/en_US/pdf/prisma-airs/ai-inventory.pdf" class="button secondary" data-icon="file-pdf">Download PDF</a>

{% columns %}
{% column width="50%" %}
<img src="../../.gitbook/assets/integration-gears.svg" alt="" data-size="line"> **Where Can I Use This?**

* Creating a GCP Service Account for [Strata Cloud Manager](https://stratacloudmanager.paloaltonetworks.com/) Integration
{% endcolumn %}

{% column width="50%" %}
<img src="../../.gitbook/assets/approved-check.svg" alt="" data-size="line"> **What Do I Need?**

<i class="fa-clone">:clone:</i> [GCP Cloud Account Onboarding Prerequisites](discovery-onboarding-prerequisites-for-gcp.md)
{% endcolumn %}
{% endcolumns %}

{% hint style="info" icon="file-pen" %}
Palo Alto Networks is migrating Discovery services to a new infrastructure from the Strata Cloud Manager environment to the Multi-Cloud Security Fabric (MSF) platform. This change affects existing customers who have onboarded cloud accounts and requires action. See the section [Migrate from Discovery Services](#task-qtm_hwf_wjc).
{% endhint %}

Onboard GCP cloud account in Strata Cloud Manager. Create and download an onboarding Terraform template. When you apply this template in your cloud environment, it generates a service account with sufficient permissions. These permissions enable discovery within your cloud environment, allowing Prisma AIRS AI Runtime firewall or VM-Series firewall to access the network flow logs, asset inventory details, and other essential cloud resources.

{% stepper %}
{% step %}
Log in to [Strata Cloud Manager](https://stratacloudmanager.paloaltonetworks.com/).
{% endstep %}

{% step %}
Select **AI Security** > **AI Runtime** > **AI Runtime Firewall**. (If you are onboarding for the first time, click **Get Started**.)
{% endstep %}

{% step %}
If you have previously onboarded a cloud account; from the top right corner, click the **Cloud Account Manager** (cloud) icon.

<figure><img src="../../.gitbook/assets/cloud-account-manager.png" alt=""></figure>
{% endstep %}

{% step %}
**Select Cloud Service Provider** as GCP and select **Next**.

<figure><img src="../../.gitbook/assets/gcp-onboard-cloud-account.png" alt=""></figure>
{% endstep %}

{% step %}
Enter basic information:

* A unique **Name** to identify your onboarded cloud account (Limit the name to 32 characters).
* The **GCP Project ID**.
* **Input (Storage) Bucket Name** you created in the [Create a Cloud Storage Bucket](discovery-onboarding-prerequisites-for-gcp.md#task-lng_fd2_dcc) prerequisite step.

Select **Next**.

<figure><img src="../../.gitbook/assets/gcp-account-onboard-basic-info.png" alt=""></figure>
{% endstep %}

{% step %}
In **Application Definition**, configure how your assets will be grouped for discovery.

Enhanced application definition options provide granular boundary criteria using workload-specific methods such as tags, subnets, and namespaces that align with your application deployment patterns and business logic.

<figure><img src="../../.gitbook/assets/onboard-cloud-account-app-definition.png" alt=""></figure>

{% hint style="info" icon="file-pen" %}
1. Your selected application boundaries determine which applications appear in the [deployment workflow](../../ai-runtime-security/airs-managed-saas-firewall/deploy-ai-instances-in-public-clouds-as-a-software.md). For all workload types, Prisma AIRS AI Runtime firewall maps applications to their VPCs, and the firewall protects traffic at the VPC level. The namespace shows applications from Pods/Cluster workloads, while VPC/VNETs display applications from virtual machine workloads.
2. For container workloads, regardless of the application definition method you select (namespace, cluster, or tag), please annotate all pods if you want to add protection with the Palo Alto Networks-specific label "paloaltonetworks.com/firewall": "pan-fw". This annotation is needed to secure the pods, in addition to defining the application boundaries.

When using tag-based application boundaries, if your cloud provider allows tags with only keys (no values), you should use the application name as the tag key.
{% endhint %}

Table: Workload-specific selection guide

<table>
<thead><tr><th width="117">Workloads</th><th width="117">Application Definition Method</th><th width="469">Choose When</th></tr></thead>
<tbody>
<tr><td><p>Container Workloads</p><p>(Default boundary: namespace)</p></td><td><ul><li>Namespace</li><li>Cluster Name</li><li>Tag</li></ul></td><td><ul><li>Applications are separated by Kubernetes namespaces for logical isolation.</li><li>Applications span multiple namespaces but remain within a single cluster.</li><li>Applications require custom grouping based on business logic, regardless of infrastructure.</li></ul></td></tr>
<tr><td><p>Virtual Machines</p><p>(Default boundary: VPC/VNET)</p></td><td><ul><li>Subnet Name</li><li>VPC/VNET</li><li>Tag</li></ul></td><td><ul><li>VMs are organized by network segments that align with application boundaries.</li><li>You prefer a broader network perimeter-based application grouping (default).</li><li>Uses key-value pairs for business-context-driven application organization.</li></ul></td></tr>
<tr><td><p>Serverless Compute</p><p>(Default boundary VPC/VNET)</p></td><td><ul><li>Subnet Name</li><li>VPC/VNET</li><li>Tag</li></ul></td><td><ul><li>Functions are deployed in specific subnet boundaries within the application domain.</li><li>You want to group all functions within the same network level using VPC/VNET boundaries.</li><li>Uses key-value pairs for flexible business requirement-based grouping.</li></ul></td></tr>
</tbody>
</table>
{% endstep %}

{% step %}
select **Next**.
{% endstep %}

{% step %}
**Input Service Account Name** (Enter only lowercase letters and numbers; the name must be between 3 and 24 characters).
{% endstep %}

{% step %}
**Download Terraform**.

<figure><img src="../../.gitbook/assets/gcp-generate-service-account.png" alt=""></figure>

{% hint style="info" icon="file-pen" %}
Use one service account per project.
{% endhint %}
{% endstep %}

{% step %}
**Execute Terraform**. Unzip the downloaded Terraform zip file and follow the \`README.md\` file for instructions on deploying Prisma AIRS AI Runtime firewall Terraform in your cloud environment.

{% code overflow="wrap" %}
```
cd <unzipped-folder>/gcp //Change directory to the Terraform plan

#Deploy the Terraform
terraform init
terraform plan
terraform apply
```
{% endcode %}

{% hint style="info" icon="file-pen" %}
Provide the required [IAM Permissions](discovery-onboarding-prerequisites-for-gcp.md#task-rxh_vvt_hcc) to the user executing the Terraform template.
{% endhint %}

Once the \`terraform apply\` command completes, the following output is displayed:

{% code overflow="wrap" %}
```
Apply complete! Resources: 19 added, 0 changed, 0 destroyed.

Outputs:

service_account_email = "panw-discovery-****@PROJECT_ID.iam.gserviceaccount.com"
```
{% endcode %}

{% hint style="info" icon="file-pen" %}
After executing Terraform, deploy services to your GKE cluster. For detailed instructions, see [Deploy an application to a GKE cluster](https://cloud.google.com/kubernetes-engine/docs/deploy-app-cluster).
{% endhint %}
{% endstep %}

{% step %}
Select **Done**.

It may take about 10 seconds before you can click on the “Done” button. This brief pause ensures all background processes complete successfully. This validates the successful creation of a service account in GCP.

{% hint style="info" icon="file-pen" %}
After successfully connecting to the cloud service provider with the specified service account, the Prisma AIRS AI Runtime firewall gathers cloud VM and Kubernetes workload IP-tags from the Edge Service and tag collector, respectively. This discovery process can take up to 15 minutes before assets appear on the Strata Cloud Manager command center dashboard.
{% endhint %}
{% endstep %}

{% step %}
You can now view and [manage the onboarded cloud accounts](../manage-onboarded-cloud-accounts.md) in Strata Cloud Manager.
{% endstep %}

{% step %}
Discover your [protected and unprotected cloud assets](../cloud-resource-discovery/discover-your-cloud-resources.md).

Next, protect the network traffic flow by [deploying Prisma AIRS AI Runtime: Network in GCP](../../ai-runtime-security/airs-managed-saas-firewall/add-ai-instance-for-gcp.md) or VM-Series firewall.
{% endstep %}
{% endstepper %}

## Migrate from Discovery Services <a href="#task-qtm_hwf_wjc" id="task-qtm_hwf_wjc"></a>

When migrating consider the following:

* GCP accounts will be fully disabled following the infrastructure migration from Fawkes to MSF due to the new Service Connector on MSF infrastructure. Existing GCP accounts cannot be re-enabled — you must onboard a new GCP account using the steps below.
* CIPT continues to function on the old disabled GCP account during and after migration. To restore full CIPT functionality on the new infrastructure:

1. Onboard a new GCP account following the steps provided on the [Migrate from Discovery Services page](../cloud-resource-discovery/migrate-from-discovery-services.md).
2. Configure Cloud IP Tag service on the new GCP account.
3. Verify CIPT is operating correctly on the new account.
4. Delete the old (disabled) GCP account.
