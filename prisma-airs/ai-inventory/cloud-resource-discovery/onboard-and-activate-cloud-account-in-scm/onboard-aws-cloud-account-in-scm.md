---
description: Onboard your AWS cloud account in Strata Cloud Manager .
source_url: https://docs.paloaltonetworks.com/prisma-airs/ai-inventory/cloud-resource-discovery/onboard-and-activate-cloud-account-in-scm/onboard-aws-cloud-account-in-scm
source_modified: Fri Nov 06 05:17:23 PST 2026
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

# Onboard AWS Cloud Account in Strata Cloud Manager

<a href="https://docs.paloaltonetworks.com/content/dam/techdocs/en_US/pdf/prisma-airs/ai-inventory.pdf" class="button secondary" data-icon="file-pdf">Download PDF</a>

{% columns %}
{% column width="50%" %}
<img src="../../../.gitbook/assets/integration-gears.svg" alt="" data-size="line"> **Where Can I Use This?**

* Creating an AWS Service Account for Strata Cloud Manager Integration
{% endcolumn %}

{% column width="50%" %}
<img src="../../../.gitbook/assets/approved-check.svg" alt="" data-size="line"> **What Do I Need?**

<i class="fa-clone">:clone:</i> [AWS Cloud Account Onboarding Prerequisites](aws-onboarding-prerequisites.md)
{% endcolumn %}
{% endcolumns %}

Onboard AWS cloud account in Strata Cloud Manager. Create and download an onboarding Terraform template. When you apply this template in your cloud environment, it generates a service account with sufficient permissions. These permissions enable discovery within your cloud environment, granting access to network flow logs, asset inventory details, and other essential cloud resources.

{% hint style="info" icon="file-pen" %}
If you are using AI Agent Discovery, you need to onboard a new Terraform template. When you apply this template in your cloud environment, it generates a service account with sufficient permissions. These permissions enable AI Agent Discovery within your cloud environment, granting access to network flow logs, asset inventory details, and other essential cloud resources. See the section [Download New Terraform for AI Agent Discovery](#task-lqp_jj2_hhc).
{% endhint %}

{% stepper %}
{% step %}
Log in to [Strata Cloud Manager](https://stratacloudmanager.paloaltonetworks.com/).
{% endstep %}

{% step %}
Select **AI Security** > **AI Runtime** > **AI Runtime Firewall**. (If you are onboarding for the first time, click **Get Started**.)
{% endstep %}

{% step %}
If you have previously onboarded a cloud account; from the top right corner, click **Cloud Account Manager** (cloud icon).

<figure><img src="../../../.gitbook/assets/cloud-account-manager.png" alt=""></figure>
{% endstep %}

{% step %}
**Select Cloud Service Provider** as AWS and select **Next**.

<figure><img src="../../../.gitbook/assets/aws-onboard-select-cloud-account.png" alt=""></figure>
{% endstep %}

{% step %}
Enter basic information:

<figure><img src="../../../.gitbook/assets/aws-onboard-basic-info.png" alt=""></figure>

* A unique **Name** to identify your onboarded cloud account. (Limit the name to 32 characters).
* Select **Next.**
{% endstep %}

{% step %}
Specify the permissions to apply to this AWS account. For a list of the specific permissions enabled, see [AWS Required Permissions](aws-required-permissions.md).

* **Discovery**—this option is pre-selected and cannot be disabled. This allows Prisma AIRS to identify and monitor assets in your AWS environment.
* **Fully orchestrated security VPC**—provides the necessary permissions for Prisma AIRS to read and write in your security VPC account.
* **Fully automated traffic redirection application VPCs**—provides the necessary permissions for Prisma AIRS to read and write in your application VPC account. **Fully automated traffic redirection application VPCs** requires that you enable **Fully orchestrated security VPC**.
* **IP-Tag Harvesting**—grants the necessary permissions to collect IP address-to-tag information to enforce tag-based security policy that adapts to IP address changes in your AWS environment.

<figure><img src="../../../.gitbook/assets/airs-onboard-permissions.png" alt=""></figure>
{% endstep %}

{% step %}
In **Application Definition**, configure how your assets will be grouped for discovery.

{% hint style="info" icon="file-pen" %}
1. Your selected application boundaries determine which applications appear in the [deployment workflow](../../../ai-runtime-security/airs-managed-saas-firewall/deploy-ai-instances-in-public-clouds-as-a-software.md). For all workload types, Prisma AIRS AI Runtime firewall maps applications to their VPCs, and the firewall protects traffic at the VPC level. The namespace shows applications from Pods/Cluster workloads, while VPC/VNETs display applications from virtual machine workloads.
2. For container workloads, regardless of the application definition method you select (namespace, cluster, or tag), please annotate all pods if you want to add protection with the Palo Alto Networks-specific label "paloaltonetworks.com/firewall": "pan-fw". This annotation is needed to secure the pods, in addition to defining the application boundaries.
{% endhint %}

1. Enhanced application definition options provide granular boundary criteria using workload-specific methods such as tags, subnets, and namespaces that align with your application deployment patterns and business logic.

   <div data-gb-custom-block data-tag="hint" data-style="success" data-icon="lightbulb" class="hint hint-success"><p>When using tag-based application boundaries, if your cloud provider allows tags with only keys (no values), you should use the application name as the tag key.</p></div>

<table>
<thead><tr><th width="117">Workloads</th><th width="117">Application Definition Method</th><th width="469">Choose When</th></tr></thead>
<tbody>
<tr><td><p>Container Workloads</p><p>(Default boundary: namespace)</p></td><td><ul><li>Namespace</li><li>Cluster Name</li><li>Tag</li></ul></td><td><ul><li>Applications are separated by Kubernetes namespaces for logical isolation.</li><li>Applications span multiple namespaces but remain within a single cluster.</li><li>Applications require custom grouping based on business logic, regardless of infrastructure.</li></ul></td></tr>
<tr><td><p>Virtual Machines</p><p>(Default boundary: VPC/VNET)</p></td><td><ul><li>Subnet Name</li><li>VPC/VNET</li><li>Tag</li></ul></td><td><ul><li>VMs are organized by network segments that align with application boundaries.</li><li>You prefer a broader network perimeter-based application grouping (default).</li><li>Uses key-value pairs for business-context-driven application organization.</li></ul></td></tr>
<tr><td><p>Serverless Compute</p><p>(Default boundary VPC/VNET)</p></td><td><ul><li>Subnet Name</li><li>VPC/VNET</li><li>Tag</li></ul></td><td><ul><li>Functions are deployed in specific subnet boundaries within the application domain.</li><li>You want to group all functions within the same network level using VPC/VNET boundaries.</li><li>Uses key-value pairs for flexible business requirement-based grouping.</li></ul></td></tr>
</tbody>
</table>

2. Enter the name (limit the name to 32 characters) of the **S3 Bucket** to use for log storage.

   <div data-gb-custom-block data-tag="hint" data-style="info" data-icon="file-pen" class="hint hint-info"><p>To get the S3 bucket name, log in to <a href="https://aws.amazon.com/console/">AWS Management Console</a>. Navigate to S3 bucket and copy your bucket name.</p></div>
{% endstep %}

{% step %}
Click **Next**.

<figure><img src="../../../.gitbook/assets/onboard-cloud-account-app-definition.png" alt=""></figure>
{% endstep %}

{% step %}
**Input Role Name** (Use only alphanumeric characters and hyphens, avoid using a hyphen at the beginning or end, and limit the name to 19 characters).
{% endstep %}

{% step %}
**Download Terraform**.

<figure><img src="../../../.gitbook/assets/aws-onboard-create-service-account.png" alt=""></figure>
{% endstep %}

{% step %}
**Execute Terraform.** Save and unzip the downloaded Terraform zip file: \`aws-onboard-terraform.zip\`. Navigate to \`panw-discovery-10xxxx684868-onboarding/aws\` and follow the \`README.md\` instructions to apply the Terraform in AWS to create the resources and add the role assignments.

{% code overflow="wrap" %}
```
#Deploy the Terraform
terraform init
terraform plan
terraform apply
```
{% endcode %}

Output:

{% code overflow="wrap" %}
```
Apply complete! Resources: 1 added, 0 changed, 0 destroyed.

Outputs:
cross_account_role_arn = "arn:aws:iam::10xxxx684868:role/airs-prod-role-2"
```
{% endcode %}
{% endstep %}

{% step %}
Copy the role ARN from the Terraform apply output in the previous step and paste it in the **Role ARN** field.

{% hint style="info" icon="file-pen" %}
Alternatively, you can also fetch the role ARN in the AWS Management Console. Navigate to **IAM > Access Management > Roles**, select the role name you entered in step 6 and copy the ARN from the summary page.
{% endhint %}
{% endstep %}

{% step %}
Select **Done**.
{% endstep %}

{% step %}
Add the following policy to enable Strata Cloud Manager to discover your Kubernetes clusters' assets:

1. Sign in to the Amazon EKS Console.
2. Open the EKS Console and click on your EKS cluster.
3. In the **Access** tab, select the **IAM access entries** section. Click **Create access entry**.
4. Find the **IAM principal ARN** role that was created as part of the onboarding process when you executed the onboarding Terraform.
5. Add **AmazonEKSAdminViewPolicy** under **Policy name**.
6. Click **Create** and finish the creation process.
{% endstep %}

{% step %}
You can now view and [manage the onboarded cloud accounts](../manage-onboarded-cloud-accounts.md) in Strata Cloud Manager.
{% endstep %}

{% step %}
Discover your [protected and unprotected cloud assets](../discover-your-cloud-resources.md).

This validates the successful creation of a service account in AWS.

{% hint style="info" icon="file-pen" %}
Initial data should populate on Strata Cloud Manager in about 30 minutes and the flow logs may have a delay of about an hour to show up on the Strata Cloud Manager dashboard.
{% endhint %}

Next, protect the network traffic flow by deploying Prisma AIRS AI Runtime firewall or VM-Series firewall in AWS.
{% endstep %}
{% endstepper %}

## Download New Terraform for AI Agent Discovery <a href="#task-lqp_jj2_hhc" id="task-lqp_jj2_hhc"></a>

This section describes how to download an onboarding Terraform template when using AI Agent Discovery. When you apply this template in your cloud environment, it generates a service account with sufficient permissions. These permissions enable AI Agent Discovery within your cloud environment, granting access to network flow logs, asset inventory details, and other essential cloud resources.

When you onboard an AWS cloud account, consider the following:

* For new accounts, onboard a cloud account if one is not present in the tenant.
* For existing accounts in an *enabled* state, you need to re-apply the Terraform to provide AI Agent Discovery access for existing onboarded accounts. This process updates the inline discovery permissions. To re-apply the onboarding Terraform, see step 12 (Download Terraform) above:

  <figure><img src="../../../.gitbook/assets/ai-agent-discovery-generate-service-account-download-terrform.png" alt=""></figure>
* For existing accounts in a *disabled* state (that is, cloud accounts that are disabled), attempts to re-enable the account results in failed validation. To resolve this issue, download the onboarding Terraform before enabling the account again.
