---
description: Prerequisites for onboarding a GCP cloud account in Strata Cloud Manager .
source_url: https://docs.paloaltonetworks.com/prisma-airs/ai-inventory/cloud-resource-discovery/onboard-and-activate-cloud-account-in-scm/discovery-onboarding-prerequisites-for-gcp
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

# GCP Cloud Account Onboarding Prerequisites

<a href="https://docs.paloaltonetworks.com/content/dam/techdocs/en_US/pdf/prisma-airs/ai-inventory.pdf" class="button secondary" data-icon="file-pdf">Download PDF</a>

This section outlines the prerequisites for onboarding a GCP cloud account in Strata Cloud Manager.

{% columns %}
{% column width="50%" %}
<img src="../../../.gitbook/assets/integration-gears.svg" alt="" data-size="line"> **Where Can I Use This?**

* Prisma AIRS AI Runtime Security in GCP
{% endcolumn %}

{% column width="50%" %}
<img src="../../../.gitbook/assets/approved-check.svg" alt="" data-size="line"> **What Do I Need?**

<i class="fa-clone">:clone:</i> [Prisma AIRS Licenses](../../prisma-airs-licenses.md)

<i class="fa-clone">:clone:</i> [gcloud](https://console.cloud.google.com/)
{% endcolumn %}
{% endcolumns %}

On this page, you will:

* [Enable the VPC Flow Logs](#task-h3j_fvj_gcc)
* [Enable Data Access Audit Logs](#task-s1d_2dh_qcc) for AI Models
* [Create a Cloud Storage Bucket](#task-lng_fd2_dcc)
* Set up a Log Router to direct log entries
* Create a sink and sink destinations
* Update the required [IAM Permissions](#task-rxh_vvt_hcc) assigned to the user
* [Create a GCP Service Identity](#task-dtr_j2b_12c)

## Enable the VPC Flow Logs <a href="#task-h3j_fvj_gcc" id="task-h3j_fvj_gcc"></a>

Enable VPC flow logs to capture information about network traffic sent and received by your VM instances in GCP. This data is essential for Prisma AIRS AI Runtime firewall to monitor network behavior, discover cloud assets, and detect potential threats.

{% stepper %}
{% step %}
Go to [Google Cloud Console](https://console.cloud.google.com/) and select the project you want to onboard for discovery.
{% endstep %}

{% step %}
Open [VPC Networks](https://console.cloud.google.com/networking/networks).
{% endstep %}

{% step %}
Select the VPC with the workloads (VMs/Containers) to protect.

<figure><img src="../../../.gitbook/assets/gcp-vpc-networks.png" alt=""></figure>

{% hint style="info" icon="file-pen" %}
Strata Cloud Manager will discover only the running VM workloads and containers in the VPC.
{% endhint %}
{% endstep %}

{% step %}
Click the **SUBNETS** tab and select all the subnets where your workloads are present.
{% endstep %}

{% step %}
Click on the **FLOW LOGS**.
{% endstep %}

{% step %}
Select **Configure**.

<figure><img src="../../../.gitbook/assets/gcp-configure-flow-logs.png" alt=""></figure>
{% endstep %}

{% step %}
In **Configure VPC Flow Logs**, set the **Aggregation Interval** to 5 Sec, enable the **Metadata annotations**, and use a **Sample rate** of 100%.

<figure><img src="../../../.gitbook/assets/gcp-configure-vpc-flow-logs.png" alt=""></figure>
{% endstep %}

{% step %}
**SAVE**.
{% endstep %}

{% step %}
To view the logs, click **FLOW LOGS** and select **View flow logs of selected subnets**.
{% endstep %}
{% endstepper %}

## Enable Data Access Audit Logs <a href="#task-s1d_2dh_qcc" id="task-s1d_2dh_qcc"></a>

Before creating the Cloud Storage bucket, you must enable Data Access Audit Logs. In the IAM settings for the project where your AI models are deployed, ensure that logging is turned on specifically for unprotected AI model traffic. This step ensures visibility into how the AI models are being accessed, which is critical for audit and security monitoring.

{% stepper %}
{% step %}
Go to the [Google Cloud Console](https://console.cloud.google.com/) and select your project.
{% endstep %}

{% step %}
In the search bar at the top, type **Audit Logs** and select it.
{% endstep %}

{% step %}
Search for and click **Vertex AI API** from the list of available audit logs.
{% endstep %}

{% step %}
Enable the **Data Read** log under **PERMISSION TYPE**.
{% endstep %}

{% step %}
**SAVE**.

<figure><img src="../../../.gitbook/assets/gcp-enable-data-access-audit-log-vertex-api.png" alt=""></figure>
{% endstep %}
{% endstepper %}

## Create a Cloud Storage Bucket <a href="#task-lng_fd2_dcc" id="task-lng_fd2_dcc"></a>

Use a Cloud Storage bucket as a secure, centralized location to store VPC Flow Logs and audit logs. This repository supports traffic analysis and enables consistent monitoring across your GCP environment.

* [Enable Data Access Audit Logs](#task-s1d_2dh_qcc)

{% stepper %}
{% step %}
Go to [Cloud Storage](https://console.cloud.google.com/storage?hl=en) and click **CREATE**:

<figure><img src="../../../.gitbook/assets/create-cloud-storage-bucket.png" alt=""></figure>

1. Enter a globally unique name for the bucket and click **CONTINUE**.
2. Choose **Multi-region** for high availability and click **CONTINUE**.

   <div data-gb-custom-block data-tag="hint" data-style="info" data-icon="file-pen" class="hint hint-info"><p>The Multi-region selection will incur higher costs than other options.</p></div>
3. Choose the **Standard** option for the storage class and click **CONTINUE**.
4. For access control, select the **Uniform** configuration and click **CONTINUE**.

   <div data-gb-custom-block data-tag="hint" data-style="info" data-icon="file-pen" class="hint hint-info"><p>Making this bucket publicly accessible is optional.</p></div>
5. Use default settings for data protection.
6. Click **CREATE**.
{% endstep %}

{% step %}
In the [Google Cloud Console](https://console.cloud.google.com/) search for **Log Router**:

1. Select **Create sink**.
2. Enter a **Sink name** and optionally enter a **Sink description**.
3. Click **Next**.
4. In the **Sink destination**, choose **Cloud Storage Bucket** for the sink service.
5. Enter the **Cloud Storage bucket** name.
6. In the next section, provide a filter that matches all the:
   1. VPC flow logs generated by the workloads.
   2. Audit logs for GCP Vertex-AI models API calls.

   Below is a recommended filter:

   ```
   (logName =~ "logs/cloudaudit.googleapis.com%2Fdata_access" AND protoPayload.methodName:("google.cloud.aiplatform.")) OR ((logName="projects/<GCP_PROJECT_ID>/logs/compute.googleapis.com%2Fvpc_flows") AND (resource.labels.subnetwork_name="<SUBNET_1>" OR resource.labels.subnetwork_name="<SUBNET_2>"))
   ```

   * \<GCP Project ID>: Replace it with your GCP project ID.
   * \<SUBNET\_1>, \<SUBNET\_2>: Replace these with the values for your subnets.

   Consider using regular expressions if you have a high number of subnets you need to protect.
7. Click **Preview logs** and run the query to verify the filter settings and ensure the logs are correctly routed.
8. Click **Create sink**.

   <div data-gb-custom-block data-tag="hint" data-style="info" data-icon="file-pen" class="hint hint-info"><p>Logs can take up to an hour to populate in the bucket, which may result in a lag in asset discovery and log correlation in Strata Cloud Manager during initial onboarding.</p></div>

<figure><img src="../../../.gitbook/assets/sink-log-filter-query.png" alt=""></figure>
{% endstep %}

{% step %}
(`Optional`) If the GCP AI models accessed by your workloads are in a different GCP project, forward those logs to your bucket from that other project.

1. In the other GCP project, repeat the log router setup using the same bucket and filter:

   ```
   (logName =~ "logs/cloudaudit.googleapis.com%2Fdata_access" AND protoPayload.methodName:("google.cloud.aiplatform."))
   ```
2. Click the 3 dots \`...\` and select **View sink details**.

   <figure><img src="../../../.gitbook/assets/log-router-sink-details.png" alt=""></figure>

   <figure><img src="../../../.gitbook/assets/sink-details-writer-identity.png" alt=""></figure>
3. Copy the sink **Writer identity** email from the sink details.
4. Navigate to the bucket you created and select the **PERMISSIONS** tab.
5. Click **GRANT ACCESS**.
6. In **New principals**, enter the **Writer identity email** ID you copied from the sink details above.
7. Assign the **Storage Object Creator** role.
8. Click **Save**.
{% endstep %}
{% endstepper %}

## IAM Permissions <a href="#task-rxh_vvt_hcc" id="task-rxh_vvt_hcc"></a>

{% stepper %}
{% step %}
Assign the following [permissions](https://cloud.google.com/iam/docs/creating-custom-roles) to the user deploying Terraform in the cloud environment:

{% code overflow="wrap" %}
```
cloudasset.assets.listResource
cloudasset.assets.listAccessPolicy
cloudasset.feeds.get
cloudasset.feeds.list
compute.machineTypes.list
compute.networks.list
compute.subnetworks.list
container.clusters.list
pubsub.subscriptions.consume
pubsub.topics.attachSubscription
storage.buckets.list
aiplatform.models.list
```
{% endcode %}
{% endstep %}
{% endstepper %}

## Create a GCP Service Identity <a href="#task-dtr_j2b_12c" id="task-dtr_j2b_12c"></a>

{% stepper %}
{% step %}
Execute the following command in the gcloud CLI to create the necessary service identity for your project. This step is required to successfully deploy the Prisma AIRS AI Runtime firewall Terraform template.

{% code overflow="wrap" %}
```
gcloud beta services identity create --service=cloudasset.googleapis.com --project=<your_gcp_project_id>
```
{% endcode %}
{% endstep %}
{% endstepper %}
