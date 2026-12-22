---
description: Learn about deploying Managed AIRS for AWS resources and configuring security policies in free-trial mode using the Strata Cloud Manager console.
source_url: https://docs.paloaltonetworks.com/prisma-airs/ai-runtime-security/managed-ai-runtime-security-for-aws/managed-airs-for-aws-deploy-and-configure/managed-airs-for-aws-deploy-in-strata-cloud-manager-console
source_modified: Nov 20, 2026
pan_tags:
  - pan:productcategory/prisma-airs
  - pan:book-type/panw-blue-theme
tags:
  - productcategory-prisma-airs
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

# Deploy Managed AIRS for AWS in Strata Cloud Manage

<a href="https://docs.paloaltonetworks.com/content/dam/techdocs/en_US/pdf/prisma-airs/prisma-airs-ai-runtime-security.pdf" class="button secondary" data-icon="file-pdf">Download PDF</a>

{% columns %}
{% column width="50%" %}
<img src="../../../.gitbook/assets/integration-gears.svg" alt="" data-size="line"> **Where Can I Use This?**

* Managed AIRS for AWS
{% endcolumn %}

{% column width="50%" %}
<img src="../../../.gitbook/assets/approved-check.svg" alt="" data-size="line"> **What Do I Need?**

<i class="fa-clone">:clone:</i> Access to Strata Cloud Manager (SCM)
{% endcolumn %}
{% endcolumns %}

## Prerequisites

Before attempting to attach AI security templates or enforce model safety profiles on an AWS-hosted firewall asset, verify that the deployment meets these requirements:

* **Strata Cloud Manager**: You have access to Palo Alto Networks Strata Cloud Manager (SCM). If you do not have a Strata Cloud Manager, you can [activate a new Strata Cloud Manager Essentials (steps 1-8)](../../../../strata-cloud-manager/activation-and-onboarding/activate-strata-cloud-manager/activate-strata-cloud-manager-essentials.md) to use with Managed AIRS for AWS. In either case, the integration automatically enables Strata Cloud Manager Pro features for Managed AIRS for AWS.
* **Strata Cloud Manager Roles**: You have the following two options in your [Strata Cloud Manager user role](../../../../common-services/identity-and-access-access-management/manage-identity-and-access/about-roles-and-permissions.md):
  * **Apps & Services**: Select either **All Apps & Services** or **Prisma Access & NGFW Configuration**.
  * **Role**: Select at least one of the following roles: **Superuser**, **Network Administrator**, or **Security Administrator**.
* The firewall must be managed via Strata Cloud Manager and associated with a valid Tenant Support Group (TSG).
* **AWS Account:** You have an AWS account with the necessary permissions to subscribe to AWS Marketplace services and create VPCs, security groups, and IAM roles.

## Deploy Managed AIRS for AWS resource in Strata Cloud Manager Console

Use the following steps to deploy your Managed AIRS for AWS, integrate them with your AWS network routing, and activate your marketplace billing subscription:

1. Log in to your **Strata Cloud Manager** console.
2. Go to the left-hand navigation menu and select **Configuration**.
3. Click **Cloud NGFW & Managed AIRS**.

   <figure><img src="../../../.gitbook/assets/home-screen-mairs.png" alt=""></figure>
4. In the main workspace dashboard, click **Create Firewall**.
5. On the **Choose Firewall Type** screen, select the **Managed AI Runtime Security (Preview)** as the firewall type.
6. Under **Enter General Info**, fill out the configuration parameters:

   <figure><img src="../../../.gitbook/assets/general-info-mairs.png" alt=""></figure>

   * **Firewall Name:** Input a unique, identifiable name for your firewall resource.
   * **Region:** Select the target AWS Region hosting your AI infrastructure.
   * **Availability Zone IDs:** Check one or more Availability Zones hosting the target AI workloads that require real-time security.
7. Under **Choose Firewall Tier**, select either **Standard** or **Premium** based on your resource requirements.
8. *(Optional)* Under **Configure Endpoints**, enter any additional authorized AWS Account IDs (separated by commas) where you want to deploy firewall endpoints.
9. Review your inputs and click **Create**.

   <figure><img src="../../../.gitbook/assets/mairs-create-firewall.png" alt=""></figure>

   The notification screen will display “***Creating Firewall...*** “ and take up to 10 minutes to provision instances across your selected Availability Zones.
