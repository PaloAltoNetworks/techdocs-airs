---
description: Configure IAM roles and permissions for Prisma AIRS AI Red Teaming, including custom roles creation and API access setup with minimum required permissions for SDK usage.
source_url: https://docs.paloaltonetworks.com/prisma-airs/ai-red-teaming/identify-ai-system-risks-with-ai-red-teaming/get-started-with-prisma-airs-ai-red-teaming/configure-identity-and-access-management
source_modified: Nov 10, 2026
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

# Configure Identity and Access Management

<a href="https://docs.paloaltonetworks.com/content/dam/techdocs/en_US/pdf/prisma-airs/ai-red-teaming.pdf" class="button secondary" data-icon="file-pdf">Download PDF</a>

{% columns %}
{% column width="50%" %}
<img src="../../../.gitbook/assets/integration-gears.svg" alt="" data-size="line"> **Where Can I Use This?**

* Prisma AIRS (AI Red Teaming)
{% endcolumn %}

{% column width="50%" %}
<img src="../../../.gitbook/assets/approved-check.svg" alt="" data-size="line"> **What Do I Need?**

<i class="fa-clone">:clone:</i> Prisma AIRS AI Red Teaming License

<i class="fa-clone">:clone:</i> Prisma AIRS AI Red Teaming Deployment Profile
{% endcolumn %}
{% endcolumns %}

{% hint style="info" icon="file-pen" %}
If you have an active deployment profile but lack IAM permissions for AI Red Teaming, it may result in user authentication error. Hence it is important to have an active deployment profile and IAM permission to access AI Red Teaming.
{% endhint %}

{% stepper %}
{% step %}
Navigate to Strata Cloud Manager Identity and Access Management (IAM) settings, **Common Services** > **Identity & Access**.
{% endstep %}

{% step %}
Navigate to **Identity & Access** > **Access Management** and select the tenant from the tenants list. Verify the **Identity Information** for the selected tenant to ensure that the **Role** assigned is either **Superuser** for all apps and services, or a Read only role with access to AI Red Teaming.

<figure><img src="../../../.gitbook/assets/identity-information-roles.png" alt=""></figure>
{% endstep %}

{% step %}
(`Optional`) (`Administrator Only`) Create a custom role.

1. To create a new custom role and assign it to their identity, select **Roles** and then **Custom Roles**.

   <figure><img src="../../../.gitbook/assets/airt-add-custom-role.png" alt=""></figure>
2. Enable **AI Red Teaming**.

   <figure><img src="../../../.gitbook/assets/airt-custom-roles.png" alt=""></figure>
3. Select **Assign Roles** and verify if the custom role that you created appears in the **Apps & Services** list. Select **All Apps & Services** and then assign the **Role** (for example, superuser).

   <figure><img src="../../../.gitbook/assets/airt-assign-roles.png" alt=""></figure>
{% endstep %}
{% endstepper %}
