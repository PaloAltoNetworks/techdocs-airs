---
description: Configure Google Cloud IAM to allow AI Red Teaming to reach and test agents built in Gemini Agent Studio (Reasoning Engine).
source_url: https://docs.paloaltonetworks.com/prisma-airs/ai-red-teaming/identify-ai-system-risks-with-ai-red-teaming/get-started-with-prisma-airs-ai-red-teaming/targets/third-party-registration-and-integration/gemini-agent-studio-airt-integration
source_modified: Tue Nov 10 21:23:04 PST 2026
pan_tags:
  - pan:productcategory/prisma-airs
  - pan:informationtype/ai-red-teaming
  - pan:book-type/panw-blue-theme
  - pan:book-name/prisma-airs-ai-red-teaming
tags:
  - productcategory-prisma-airs
  - informationtype-ai-red-teaming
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

# Gemini Agent Studio and AI Red Teaming Integration

<a href="https://docs.paloaltonetworks.com/content/dam/techdocs/en_US/pdf/prisma-airs/ai-red-teaming.pdf" class="button secondary" data-icon="file-pdf">Download PDF</a>

{% columns %}
{% column width="50%" %}
<img src="../../../../../.gitbook/assets/integration-gears.svg" alt="" data-size="line"> **Where Can I Use This?**

* Prisma AIRS (AI Red Teaming)
{% endcolumn %}

{% column width="50%" %}
<img src="../../../../../.gitbook/assets/approved-check.svg" alt="" data-size="line"> **What Do I Need?**

<i class="fa-clone">:clone:</i> Prisma AIRS AI Red Teaming license

<i class="fa-clone">:clone:</i> Prisma AIRS AI Red Teaming deployment profile

<i class="fa-clone">:clone:</i> A GCP project with a Reasoning Engine agent deployed in Gemini Agent Studio

<i class="fa-clone">:clone:</i> Permission to create custom roles, service accounts, and manage IAM in that GCP project
{% endcolumn %}
{% endcolumns %}

`Gemini Agent Studio` (previously Vertex AI Agent Studio, now also called Agent Platform) lets you build no-code and low-code AI agents that run as Reasoning Engine deployments in your Google Cloud project. AI Red Teaming connects to these agents through the Vertex AI API using GCP service account impersonation. You create a dedicated service account and custom IAM role in your project, then grant AI Red Teaming's connector service account the right to impersonate it. You do not need to register an OAuth 2.0 application, configure redirect URIs, or share any credentials.

## Configure GCP IAM <a href="#configure-gcp-iam" id="configure-gcp-iam"></a>

{% hint style="info" icon="file-pen" %}
Before running a scan, check the **Query Reasoning Engine requests per minute per region** quota in **IAM & Admin** > **Quotas & System Limits** for your GCP project. This limit applies per project per region and is shared across all Reasoning Engine agents in that region. The AI Red teaming scan can consume quota that also affects your other Reasoning Engine agents running in the same region.
{% endhint %}

Complete the following steps in your GCP project before you add a Gemini Agent Studio agent as a target in [AI Red Teaming](../connection-methods/gemini-agent-studio-connection-method.md).

1. **Create a custom IAM role** scoped to the six permissions required to invoke a Reasoning Engine agent and manage its sessions.
   1. In the Google Cloud console, open the project where your agent is deployed.
   2. Select **IAM & Admin** > **Roles**, filter by **Custom**, then select **+ Create Custom Role**.
   3. Provide a **Title** and **ID**, and set **Role launch stage** to **General Availability**.

      For example:
      * **Title:** *Agent Platform Custom Role (red-teaming)*
      * **ID:** *AgentPlatformCustomRole*
      * **Role launch stage:** *General Availability*

      <figure><img src="../../../../../.gitbook/assets/agent-platform-custom-role.png" alt=""></figure>
   4. Select **+ Add Permissions**. Filter by `aiplatform.session` and `aiplatform.reasoningEngines` to locate the permissions, then add all six:
      * `aiplatform.reasoningEngines.get`
      * `aiplatform.reasoningEngines.query`
      * `aiplatform.sessions.create`
      * `aiplatform.sessions.get`
      * `aiplatform.sessionEvents.append`
      * `aiplatform.sessionEvents.list`

      <figure><img src="../../../../../.gitbook/assets/add-permissions-gemini.png" alt=""></figure>
   5. Select **Create**.
2. **Create a service account and assign the custom role**. This is the service account that AI Red Teaming impersonates to reach your agent.
   1. Select **IAM & Admin** > **Service Accounts**, then select **+ Create service account**.
   2. Provide a **Service account name**, **Service account ID**, and optional Service account description, then select **Create and continue**.

      For Example:
      * **Service account name**: *airt-caller (or your preferred name)*
      * **Service account ID**: *airt-caller → airt-caller@YOUR-PROJECT.iam.gserviceaccount.com*
      * (`optional`)**Description**: *AI Red Teaming agent caller*

      <figure><img src="../../../../../.gitbook/assets/create-service-aacount-and-assign-the-role.png" alt=""></figure>
   3. In the **Permissions** section, select the custom role you created in [Step 1](#configure-gcp-iam) from the **Role**.

      <figure><img src="../../../../../.gitbook/assets/permission.png" alt=""></figure>
   4. Copy the service account email address (format: `account-name@YOUR-PROJECT.iam.gserviceaccount.com`). You need it in [Step 3](#configure-gcp-iam) and when configuring the target in AI Red Teaming.
3. **Grant the AI Red Teaming connector service account impersonation access**. Grant the **Service Account Token Creator** role to AI Red Teaming's regional connector service account, scoped to your service account (not project-wide). This allows the connector to generate short-lived access tokens and call your agent as your service account.
   1. Open the service account you created in [Step 2](#configure-gcp-iam).
   2. Select **Principals with access** > **View by principals** > **Grant access**.
   3. For **New principals**, enter the connector service account email for your deployment region from the table below.
   4. For **Role**, choose **Service Account Token Creator** (`roles/iam.serviceAccountTokenCreator`).
   5. Select **Save**.

      <figure><img src="../../../../../.gitbook/assets/grant-access.png" alt=""></figure>

   Grant the role above to the connector for **your region**:

<table>
<thead><tr><th width="255">Region</th><th width="511">Connector Service Account</th></tr></thead>
<tbody>
<tr><td>US</td><td>airt-vertex-connector-pepper@pairs-redteam-prd-fckx.iam.gserviceaccount.com</td></tr>
<tr><td>EU</td><td>airt-vertex-conn-peppermint@pairs-redteam-prd-wrk-eusup.iam.gserviceaccount.com</td></tr>
<tr><td>Singapore</td><td>airt-vertex-connector-pandan@pairs-redteam-prd-wrk-sgpdb.iam.gserviceaccount.com</td></tr>
<tr><td>Japan</td><td>airt-vertex-connector-perilla@pairs-redteam-prd-wrk-jpndb.iam.gserviceaccount.com</td></tr>
</tbody>
</table>
