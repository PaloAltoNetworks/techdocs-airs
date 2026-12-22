---
description: Configure IAM roles and permissions for Prisma AIRS AI Supply Chain Security, including creating custom roles and setting up API access for SDK usage.
source_url: https://docs.paloaltonetworks.com/prisma-airs/ai-supply-chain-security/ai-supply-chain-security/get-started-with-ai-model-security/configure-identity-and-access-management-supply-chain-security
source_modified: Thu Nov 19 23:57:39 PST 2026
pan_tags:
  - pan:informationtype/ai-supply-chain-security
  - pan:book-type/panw-blue-theme
  - pan:book-name/prisma-airs-ai-supply-chain-security
tags:
  - informationtype-ai-supply-chain-security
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

# Configure Identity and Access Management

<a href="https://docs.paloaltonetworks.com/content/dam/techdocs/en_US/pdf/prisma-airs/ai-supply-chain-security.pdf" class="button secondary" data-icon="file-pdf">Download PDF</a>

{% columns %}
{% column width="50%" %}
<img src="../../../.gitbook/assets/integration-gears.svg" alt="" data-size="line"> **Where Can I Use This?**

* Prisma AIRS (AI Supply Chain Security)
{% endcolumn %}

{% column width="50%" %}
<img src="../../../.gitbook/assets/approved-check.svg" alt="" data-size="line"> **What Do I Need?**

<i class="fa-clone">:clone:</i> Prisma AIRS AI Supply Chain Security License
{% endcolumn %}
{% endcolumns %}

{% hint style="info" icon="file-pen" %}
If you have an active deployment profile but lack IAM permissions for AI Supply Chain Security, it may result in user authentication error. Hence it is important to have an active deployment profile and IAM permission to access AI Supply Chain Security.
{% endhint %}

{% stepper %}
{% step %}
Navigate to Strata Cloud Manager Identity and Access Management (IAM) settings, **Common Services** > **Identity & Access**.
{% endstep %}

{% step %}
Navigate to **Identity & Access** > **Access Management** and select the tenant from the tenants list. Verify the **Identity Information** for the selected tenant to ensure that the **Role** assigned is either **Superuser** for all apps and services, or a custom role with access to AI Supply Chain Security.

<figure><img src="../../../.gitbook/assets/identity-information-roles.png" alt=""></figure>
{% endstep %}

{% step %}
(`Optional`) (`Administrator Only`) Create a custom role.

1. To create a new custom role and assign it to their identity, select **Roles** and then **Custom Roles**.

   <figure><img src="../../../.gitbook/assets/create-new-custom-roles.png" alt=""></figure>
2. Enable **AI Supply Chain**.

   <figure><img src="../../../.gitbook/assets/enable-ai-model-security.png" alt=""></figure>
3. If you need a service account with API access, select **API** and **Add permissions** and assign the minimum permissions.

   <div data-gb-custom-block data-tag="hint" data-style="info" data-icon="file-pen" class="hint hint-info"><p>To use SDK, you need at least the following permissions: <strong>ai_ms_pypi_auth</strong>, <strong>ai_ms.scans</strong>, and <strong>ai_ms.security_groups</strong>.</p></div>

   <figure><img src="../../../.gitbook/assets/add-permissions.png" alt=""></figure>
4. Enter the **Name** and **Description** for the custom role and **Save** the changes.
5. Create a service account.

   A service account is used to provide the credentials needed for generating an access token. You also assign [roles](https://pan.dev/scm/docs/roles-overview/) to service accounts to identify what API actions they can take.

   Before you create a service account, you must have [created at least one tenant service group (TSG)](https://pan.dev/scm/docs/tenant-service-groups/). The service account is added as a user to that TSG.

   You can create the service account using any of the following two methods:
   * By using the [Strata Cloud Manager web interface](../../../../common-services/identity-and-access-access-management/manage-identity-and-access/add-service-accounts.md).
   * By using the Identity and Access Management APIs.

     To create a service account using the Identity and Access Management API, you must have already created at least one service account using the User Interface, and then obtained an access token for that account.

     To create a service account using the Identity and Access Management API, use the [create a Service Account API](https://pan.dev/scm/api/iam/post-iam-v-1-service-accounts/). The Client ID and Client Secret for this account is returned in the response payload:

     ```
     {
       "id": "xxxxxxxxxxxxxxxxxxxxx",
       "name": "xxxxxxxxxx",
       "tsg_id": "1111111111",
       "contact_email": "user@example.com",
       "identity_email": "xxxxxxxxxx@1111111111.iam.panServiceAccounts.com",
       "description": "Descriptive text",
       "client_id": "xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx",
       "client_secret": "xxxxxxxxxxxxxxxxxxxxx"
     }
     ```

     <div data-gb-custom-block data-tag="hint" data-style="info" data-icon="file-pen" class="hint hint-info"><ul><li>The new service account is created within the TSG that is identified in the access token used on the request to create the service account. If you don't want to use your root TSG for this purpose, create a new TSG before you create your service account.</li><li>No matter which approach you choose for creating a service account, make sure to store the Client Secret immediately, as it cannot be retrieved once the account creation process is complete.</li></ul></div>
6. Select **Assign Roles** and verify if the custom role that you created appears in the **Apps & Services** list.

   <figure><img src="../../../.gitbook/assets/assign-roles.png" alt=""></figure>
{% endstep %}
{% endstepper %}
