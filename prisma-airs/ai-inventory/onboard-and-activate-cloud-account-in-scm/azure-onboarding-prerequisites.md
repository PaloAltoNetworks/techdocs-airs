---
description: Prerequisites for onboarding an Azure cloud account in Strata Cloud Manager .
source_url: https://docs.paloaltonetworks.com/prisma-airs/ai-inventory/onboard-and-activate-cloud-account-in-scm/azure-onboarding-prerequisites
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

# Azure Cloud Account Onboarding Prerequisites

<a href="https://docs.paloaltonetworks.com/content/dam/techdocs/en_US/pdf/prisma-airs/ai-inventory.pdf" class="button secondary" data-icon="file-pdf">Download PDF</a>

{% columns %}
{% column width="50%" %}
<img src="../../.gitbook/assets/integration-gears.svg" alt="" data-size="line"> **Where Can I Use This?**

* Prisma AIRS AI Runtime in Azure
{% endcolumn %}

{% column width="50%" %}
<img src="../../.gitbook/assets/approved-check.svg" alt="" data-size="line"> **What Do I Need?**

<i class="fa-clone">:clone:</i> [Prisma AIRS Licenses](../prisma-airs-licenses.md)

<i class="fa-clone">:clone:</i> [Azure CLI](https://learn.microsoft.com/en-us/cli/azure/install-azure-cli)
{% endcolumn %}
{% endcolumns %}

This section outlines the prerequisites for onboarding an Azure cloud account in Strata Cloud Manager.

On this page, you will:

* [Create Azure Storage Account](#task-pyy_pcw_vcc)
* [Enable Virtual Network Flow Logs for vNet](#task-d5r_2dw_vcc)
* [Enable Audit Logs for Azure OpenAI Traffic](#task-atz_kdw_vcc)
* [Grant Access to Storage Account from IP Addresses](#task-mrc_pdw_vcc)
* [Assign Azure Roles](#task-mpj_12w_vcc) if you want to onboard more than one Azure subscription on the same tenant.

{% hint style="info" icon="file-pen" %}
Palo Alto Networks is migrating Discovery services to a new infrastructure from the Strata Cloud Manager environment to the Multi-Cloud Security Fabric (MSF) platform. This change affects existing customers who have onboarded cloud accounts and requires action. See the section [Migrate from Discovery Services](#task-zmz_htf_wjc).
{% endhint %}

## Create Azure Storage Account <a href="#task-pyy_pcw_vcc" id="task-pyy_pcw_vcc"></a>

{% stepper %}
{% step %}
Sign in to your [Azure portal](https://portal.azure.com/?WT.mc_id=A261C142F).
{% endstep %}

{% step %}
In the left panel, click on **Create a resource**.
{% endstep %}

{% step %}
Search for the **Storage account** and select it.
{% endstep %}

{% step %}
Click **Create**.
{% endstep %}

{% step %}
Select your **Subscription** and **Resource Group** (or create a new one).
{% endstep %}

{% step %}
Enter a unique **Storage account name**.
{% endstep %}

{% step %}
Choose the **Region** for your storage account.
{% endstep %}

{% step %}
Select the **Performance** (Standard or Premium) and **Replication** options.
{% endstep %}

{% step %}
Under **Networking** tab:

* Under **Network access,** select **Enable public access from selected virtual networks and IP addresses.**

**For perimeter firewall IP addresses in specific regions**

| Country | Region | IP Address | Total IPs |
| - | - | - | - |
| US | us-central1 | 34.135.174.89 | 15 |
| US | us-central1 | 34.173.206.52 | 15 |
| US | us-central1 | 34.172.74.250 | 15 |
| US | us-central1 | 34.66.246.164 | 15 |
| US | us-central1 | 35.225.238.124 | 15 |
| US | us-central1 | 35.223.231.169 | 15 |
| US | us-central1 | 34.58.60.130 | 15 |
| US | us-central1 | 35.238.28.62 | 15 |
| US | us-central1 | 34.67.76.48 | 15 |
| US | us-central1 | 104.154.217.19 | 15 |
| US | us-central1 | 35.202.179.253 | 15 |
| US | us-central1 | 34.123.101.142 | 15 |
| US | us-central1 | 35.223.77.154 | 15 |
| US | us-central1 | 34.136.4.143 | 15 |
| US | us-central1 | 34.136.232.4 | 15 |
| UK | europe-west2 | 35.197.230.50 | 3 |
| UK | europe-west2 | 34.142.88.154 | 3 |
| UK | europe-west2 | 34.153.135.44 | 3 |
| IN | asias-south1 | 34.47.134.16 | 3 |
| IN | asias-south1 | 34.47.232.163 | 3 |
| IN | asias-south1 | 35.200.177.181 | 3 |
| SG | asia-southeast1 | 34.142.217.106 | 2 |
| SG | asia-southeast1 | 34.124.247.210 | 2 |
| CA | northamerica-northeast1 | 34.118.182.133 | 3 |
| CA | northamerica-northeast1 | 34.19.130.171 | 3 |
| CA | northamerica-northeast1 | 34.19.130.16 | 3 |
| DE | europe-west10 | 34.32.8.22 | 3 |
| DE | europe-west10 | 34.32.127.161 | 3 |
| DE | europe-west10 | 34.32.63.252 | 3 |
| AU | australia-southeast1 | 34.87.236.168 | 3 |
| AU | australia-southeast1 | 35.244.93.204 | 3 |
| AU | australia-southeast1 | 34.40.145.131 | 3 |

For additional configuration options, see [Create an Azure storage account](https://learn.microsoft.com/en-us/azure/storage/common/storage-account-create?tabs=azure-portal).
{% endstep %}

{% step %}
Click **Review + create**.
{% endstep %}

{% step %}
Click **Create** to deploy a Storage account.
{% endstep %}
{% endstepper %}

## Enable Virtual Network Flow Logs for vNet <a href="#task-d5r_2dw_vcc" id="task-d5r_2dw_vcc"></a>

{% stepper %}
{% step %}
Sign in to the [Azure portal](https://portal.azure.com/?WT.mc_id=A261C142F).
{% endstep %}

{% step %}
To enable [Network Watcher](https://learn.microsoft.com/en-us/azure/network-watcher/network-watcher-create?tabs=portal), go to the **Azure Portal**, search for **Network Watcher**, select your region, and click **Enable**.
{% endstep %}

{% step %}
In the **Network Watcher** pane, select **Flow Logs** from the left panel.
{% endstep %}

{% step %}
Click on **+ Add flow log**.
{% endstep %}

{% step %}
Select your **Subscription** from the dropdown menu.
{% endstep %}

{% step %}
Under **Flow log type**, choose **Virtual network.**
{% endstep %}

{% step %}
Select or create a Storage Account where you want to store the logs.
{% endstep %}

{% step %}
Enter **30** in the **Retention (days)** field. (This is the maximum number of days that we display the logs in the Strata Cloud Manager discovery dashboard).
{% endstep %}

{% step %}
Click **Review + Create** to review your settings, then click **Create** to apply the configuration.
{% endstep %}
{% endstepper %}

## Enable Audit Logs for Azure OpenAI Traffic <a href="#task-atz_kdw_vcc" id="task-atz_kdw_vcc"></a>

{% stepper %}
{% step %}
Go to the [Azure portal](https://portal.azure.com/) and open your OpenAI resource.
{% endstep %}

{% step %}
In the navigation pane, select **Diagnostic settings** > **Add diagnostic setting**.
{% endstep %}

{% step %}
Enter **Diagnostic setting name.**
{% endstep %}

{% step %}
In the list of log categories, select **Request and Response Logs**.
{% endstep %}

{% step %}
Select to enable **Archive to a storage account.**
{% endstep %}

{% step %}
Select the applicable Azure **Subscription**.
{% endstep %}

{% step %}
Select the **Storage account** to store the logs.
{% endstep %}

{% step %}
**Save** your settings.

{% hint style="info" icon="file-pen" %}
Flow logs and audit logs must be older than 3 hours to be scanned, as Azure continuously overwrites the log file in the storage account. To prevent loss of logs, we only scan files three hours after their creation time, since discovery won't rescan files that have already been processed.
{% endhint %}
{% endstep %}
{% endstepper %}

## Grant Access to Storage Account from IP Addresses <a href="#task-mrc_pdw_vcc" id="task-mrc_pdw_vcc"></a>

{% stepper %}
{% step %}
Go to **Storage Accounts** in the [Azure portal](https://portal.azure.com/).
{% endstep %}

{% step %}
Select your **Storage Account**.
{% endstep %}

{% step %}
Under **Security + networking,** click on **Networking** in the left panel.
{% endstep %}

{% step %}
Under **Firewalls and virtual networks**, select **Enabled from selected virtual networks and IP addresses**.
{% endstep %}

{% step %}
Under **Firewall**, add the following IP addresses in the storage account:

{% code overflow="wrap" %}
```
34.71.64.3
34.28.60.186
```
{% endcode %}
{% endstep %}

{% step %}
Click **Save** to apply the changes.
{% endstep %}
{% endstepper %}

## Assign Azure Roles <a href="#task-mpj_12w_vcc" id="task-mpj_12w_vcc"></a>

To onboard more than one Azure subscription on the same tenant, assign the following roles on the application that your onboarding Terraform has installed in your Azure tenant.

{% stepper %}
{% step %}
Go to the [Azure Portal](https://portal.azure.com) and select your subscriptions.
{% endstep %}

{% step %}
In the left panel, select **Access Control (IAM)**.
{% endstep %}

{% step %}
Click on the **Role assignments** tab.
{% endstep %}

{% step %}
Click + Add -> Add role assignment.
{% endstep %}

{% step %}
Select the roles for each of the required roles:

* **Azure Kubernetes Service Cluster User Role**
* **Storage Blob Data Reader**
* **Reader**
{% endstep %}

{% step %}
Click **Next**.
{% endstep %}

{% step %}
Click **Select members**, search for the app using the app object ID or the app name.

The application name is suffixed by "panw".
{% endstep %}

{% step %}
Select the application, and then click **Select**.
{% endstep %}

{% step %}
Click **Next.**
{% endstep %}

{% step %}
Click **Review + assign** to complete the process.
{% endstep %}
{% endstepper %}

## Migrate from Discovery Services <a href="#task-zmz_htf_wjc" id="task-zmz_htf_wjc"></a>

Palo Alto Networks is migrating Discovery services to a new infrastructure. When migrating consider the following:

* Add the following new perimeter firewall public IP addresses to your Azure storage account allow list. Failure to update the allow list will result in the cloud account being disabled following migration.
* After the infrastructure migration, existing Azure accounts will be automatically disabled. To re-enable your account, add the new perimeter firewall public IPs to your allow list, then re-enable the account in the portal. These IP addresses are included below.
* Consider that the Cloud IP Tag (CIPT) continues to function during and after migration even if the Azure account is temporarily disabled. Once re-enabled after updating the IP allow list, CIPT resumes normal polling.

{% hint style="info" icon="file-pen" %}
The CIPT enable-account API call is a no-op if CIPT is already enabled.
{% endhint %}

{% hint style="success" icon="trophy" %}
Migration instructions are provided on the [Migrate from Discovery Services](../cloud-resource-discovery/migrate-from-discovery-services.md) page.
{% endhint %}
