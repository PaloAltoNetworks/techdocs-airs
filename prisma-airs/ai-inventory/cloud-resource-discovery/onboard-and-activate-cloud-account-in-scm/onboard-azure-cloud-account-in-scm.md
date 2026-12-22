---
description: Onboard your Azure cloud account in Strata Cloud Manager .
source_url: https://docs.paloaltonetworks.com/prisma-airs/ai-inventory/cloud-resource-discovery/onboard-and-activate-cloud-account-in-scm/onboard-azure-cloud-account-in-scm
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

# Onboard Azure Cloud Account in Strata Cloud Manager

<a href="https://docs.paloaltonetworks.com/content/dam/techdocs/en_US/pdf/prisma-airs/ai-inventory.pdf" class="button secondary" data-icon="file-pdf">Download PDF</a>

{% columns %}
{% column width="50%" %}
<img src="../../../.gitbook/assets/integration-gears.svg" alt="" data-size="line"> **Where Can I Use This?**

* Creating an Azure Service Account for Strata Cloud ManagerIntegration
{% endcolumn %}

{% column width="50%" %}
<img src="../../../.gitbook/assets/approved-check.svg" alt="" data-size="line"> **What Do I Need?**

<i class="fa-clone">:clone:</i> [Azure Cloud Account Onboarding Prerequisites](azure-onboarding-prerequisites.md)
{% endcolumn %}
{% endcolumns %}

Onboard Azure cloud account in Strata Cloud Manager. Create and download an onboarding Terraform template. When you apply this template in your cloud environment, it generates a service account with sufficient permissions. These permissions enable discovery within your cloud environment, granting access to network flow logs, asset inventory details, and other essential cloud resources.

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
Select **Add Cloud Account**.
{% endstep %}

{% step %}
**Select Cloud Service Provider** as Azure and select **Next**.

<figure><img src="../../../.gitbook/assets/onboard-cloud-account-select-azure.png" alt=""></figure>
{% endstep %}

{% step %}
Enter basic information:

* A unique **Name** to identify your onboarded cloud account. (Limit the name to 32 characters).
* Azure **Tenant ID**.
* Azure **Subscription ID**.

For instructions, see [get subscription and tenant IDs in the Azure portal](https://learn.microsoft.com/en-us/azure/azure-portal/get-subscription-tenant-id).

{% hint style="info" icon="file-pen" %}
To discover Kubernetes-related clusters when the container workloads are identified by the "Cluster Name" application definition method, enable "Bring your own Azure virtual network."

Follow these steps in the Azure portal:

1. Select **Kubernetes services** > **\[Your Cluster\]** > **Settings** > **Networking**.
2. Under **Network configuration**, select **Azure CNI Overlay** as the Network plugin.
3. Enable **Bring your own Azure virtual network**.
{% endhint %}

<figure><img src="../../../.gitbook/assets/azure-onboard-cloud-account-basic-info.png" alt=""></figure>
{% endstep %}

{% step %}
Click **Next**.
{% endstep %}

{% step %}
Specify the permissions to apply to this Azure account. For a list of the specific permissions enabled, see [Azure Required Permissions](azure-required-permissions.md).

* **Discovery**—this option is pre-selected and cannot be disabled. This allows Prisma AIRS to identify and monitor assets in your Azure environment.
* **Fully orchestrated security VNet**—provides the necessary permissions for Prisma AIRS to read and write in your security VNet account.
* **Fully automated traffic redirection application VNets**—provides the necessary permissions for Prisma AIRS to read and write in your application VNet account. **Fully automated traffic redirection application VNets** requires that you enable **Fully orchestrated security VNet**.
* **IP-Tag Harvesting**—grants the necessary permissions to collect IP address-to-tag information to enforce tag-based security policy that adapts to IP address changes in your Azure environment.

<figure><img src="../../../.gitbook/assets/airs-onboard-permissions-azure.png" alt=""></figure>
{% endstep %}

{% step %}
In **Application Definition**, configure how your assets will be grouped for discovery.

Enhanced application definition options provide granular boundary criteria using workload-specific methods such as tags, subnets, and namespaces that align with your application deployment patterns and business logic.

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
{% endstep %}

{% step %}
In **Application Definition**, configure how your assets will be grouped for discovery.

Enhanced application definition options provide granular boundary criteria using workload-specific methods such as tags, subnets, and namespaces that align with your application deployment patterns and business logic.

<figure><img src="../../../.gitbook/assets/onboard-cloud-account-app-definition-azure.png" alt=""></figure>
{% endstep %}

{% step %}
**Input Storage Account Name** (Enter only lowercase letters and numbers; the name must be between 3 and 24 characters).

{% hint style="info" icon="file-pen" %}
This is the storage account name that you created in the [Azure Cloud Account Onboarding Prerequisites](azure-onboarding-prerequisites.md) step.
{% endhint %}

<figure><img src="../../../.gitbook/assets/azure-onboard-service-account.png" alt=""></figure>
{% endstep %}

{% step %}
**Download Terraform**.
{% endstep %}

{% step %}
**Execute Terraform**. Save and unzip the downloaded Terraform zip file.
{% endstep %}

{% step %}
Open the `panw-discovery-<tsgid>-onboarding/azr` folder and follow the `README.md` instructions to apply the Terraform in Azure to create the resources and add the role assignments.

{% code overflow="wrap" %}
```
#Login to the Azure tenant from CLI and replace the "Tenant_Id" with your tenant_id value
az login -t <Tenant_Id>

#Replace the value with your subscription_id that is being onboarded
az account set -s <Subscription_id>

#Deploy the Terraform
terraform init
terraform plan
terraform apply
```
{% endcode %}
{% endstep %}

{% step %}
Log in to [Azure Portal](https://portal.azure.com). Make sure you see the logs in **Azure Storage Account** > **Data Storage** > **Containers** > **Insight flow logs** and verify the date and hour.
{% endstep %}

{% step %}
Select **Done**.

This validates the successful creation of a service account in Azure.
{% endstep %}

{% step %}
You can now view and [manage the onboarded cloud accounts](../manage-onboarded-cloud-accounts.md) in Strata Cloud Manager.
{% endstep %}

{% step %}
Discover your [protected and unprotected cloud assets](../discover-your-cloud-resources.md).

{% hint style="info" icon="file-pen" %}
Initial data should populate on Strata Cloud Manager in about 15 minutes and the flow logs may have a delay of about 3 hrs to show up on the Strata Cloud Manager dashboard.
{% endhint %}

Next, protect the network traffic flow by deploying Prisma AIRS AI Runtime firewall or VM-Series firewall in Azure.
{% endstep %}
{% endstepper %}

## Download New Terraform for AI Agent Discovery <a href="#task-lqp_jj2_hhc" id="task-lqp_jj2_hhc"></a>

This section describes how to download an onboarding Terraform template when using AI Agent Discovery. When you apply this template in your cloud environment, it generates a service account with sufficient permissions. These permissions enable AI Agent Discovery within your cloud environment, granting access to network flow logs, asset inventory details, and other essential cloud resources.

When you onboard an Azure cloud account, consider the following:

* For new accounts, onboard a cloud account if one is not present in the tenant.
* For existing accounts in an *enabled* state, you need to re-apply the Terraform to provide AI Agent Discovery access for existing onboarded accounts. This process updates the inline discovery permissions. To re-apply the onboarding Terraform, see step 12 (Download Terraform) above:

  <figure><img src="../../../.gitbook/assets/ai-agent-discovery-generate-service-account-download-terrform.png" alt=""></figure>
* For existing accounts in a *disabled* state (that is, cloud accounts that are disabled), attempts to re-enable the account results in failed validation. To resolve this issue, download the onboarding Terraform before enabling the account again.

## Configure Multi-Account Onboarding <a href="#task-evx_1bd_xjc" id="task-evx_1bd_xjc"></a>

Strata Cloud Manager supports tenant-level onboarding for Azure tenants, enabling you to bring your entire tenant under Strata Cloud Manager management in one streamlined workflow—eliminating the need to onboard each subscription individually.

{% stepper %}
{% step %}
Log in to [Strata Cloud Manager](https://stratacloudmanager.paloaltonetworks.com/).
{% endstep %}

{% step %}
Select **AI Security** > **AI Runtime** > **AI Runtime Firewall**. (If you are onboarding for the first time, click **Get Started**.)
{% endstep %}

{% step %}
If you have previously onboarded a cloud account; from the top right corner, click the **Cloud Account Manager** (cloud) icon.

<figure><img src="../../../.gitbook/assets/cloud-account-manager.png" alt=""></figure>
{% endstep %}

{% step %}
Select **Add Cloud Account**.
{% endstep %}

{% step %}
**Select Cloud Service Provider** as Azure and select **Next**.

<figure><img src="../../../.gitbook/assets/onboard-cloud-account-select-azure.png" alt=""></figure>
{% endstep %}

{% step %}
To onboard a **Tenant** in the **Onboard Cloud Account** page, select **Tenant** and enter the **Tenant ID**.

<figure><img src="../../../.gitbook/assets/airs-multi-account-onboarding-azure.png" alt=""></figure>

You access the **Tenant ID** in the Azure Portal; **Portal settings > Directories + subscriptions**:

<figure><img src="../../../.gitbook/assets/airs-multi-account-onboarding-azure-tenant-id-portal-setting-page.png" alt=""></figure>
{% endstep %}

{% step %}
Authenticate with Microsoft Azure Portal; click **Connect**.

<figure><img src="../../../.gitbook/assets/airs-multi-account-onboarding-azure-tenant-id.png" alt=""></figure>

The authentication process is a three part process: copy your code, login to the Azure portal, and grant permissions.

<figure><img src="../../../.gitbook/assets/airs-multi-account-onboarding-azure-tenant-authenticate.png" alt=""></figure>

1. Copy your code.
2. Open the Azure portal and enter the code to allow access, then click **Next**:

   <figure><img src="../../../.gitbook/assets/airs-multi-account-onboarding-azure-tenant-authenticate-enter-code.png" alt=""></figure>
3. Pick an account:

   <figure><img src="../../../.gitbook/assets/airs-multi-account-onboarding-azure-tenant-authenticate-select-account.png" alt=""></figure>

   You’ll be prompted to verify the account; click **Continue**.
4. After successfully granting permissions the Onboard Cloud Account page reappears. Click **Next**.
5. Next, **Review Discovered Subscriptions**; select the appropriate one and click **Next**:

   <figure><img src="../../../.gitbook/assets/airs-multi-account-onboarding-azure-tenant-review-discovered-subscriptions.png" alt=""></figure>
6. Grant permissions to ensure that you can use relevant functions for the onboarded tenant; click **Next**:

   <figure><img src="../../../.gitbook/assets/airs-multi-account-onboarding-azure-tenant-permissions.png" alt=""></figure>
7. Continue onboarding the account by configuring Application Definition elements, then click **Next**:

   <figure><img src="../../../.gitbook/assets/airs-multi-account-onboarding-azure-tenant-application-definition.png" alt=""></figure>
8. Set the alias name for this onboarding. Enter a name to identify the onboarded cloud account. You can **Download Terraform** to help with the creation of a service principal. Click **Done**.

   <div data-gb-custom-block data-tag="hint" data-style="success" data-icon="trophy" class="hint hint-success"><p>Palo Alto Networks recommends that you do not specify a storage account name.</p></div>

   <figure><img src="../../../.gitbook/assets/airs-multi-account-onboarding-azure-tenant-generate-service-principal.png" alt=""></figure>
{% endstep %}
{% endstepper %}
