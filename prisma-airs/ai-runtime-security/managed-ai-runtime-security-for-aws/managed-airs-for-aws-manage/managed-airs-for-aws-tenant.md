---
description: This section gives details on all Managed AIRS for AWS tenants.
source_url: https://docs.paloaltonetworks.com/prisma-airs/ai-runtime-security/managed-ai-runtime-security-for-aws/managed-airs-for-aws-manage/managed-airs-for-aws-tenant
source_modified: Fri Nov 20 09:12:20 PST 2026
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

# Managed AIRS for AWS Tenant

<a href="https://docs.paloaltonetworks.com/content/dam/techdocs/en_US/pdf/prisma-airs/prisma-airs-ai-runtime-security.pdf" class="button secondary" data-icon="file-pdf">Download PDF</a>

{% columns %}
{% column width="50%" %}
<img src="../../../.gitbook/assets/integration-gears.svg" alt="" data-size="line"> **Where Can I Use This?**

* Managed AIRS for AWS
{% endcolumn %}

{% column width="50%" %}
<img src="../../../.gitbook/assets/approved-check.svg" alt="" data-size="line"> **What Do I Need?**

<i class="fa-clone">:clone:</i> Managed AIRS for AWS subscription

<i class="fa-clone">:clone:</i> Palo Alto Networks Customer Support Account (CSP)

<i class="fa-clone">:clone:</i> AWS Marketplace account

<i class="fa-clone">:clone:</i> User role (either tenant or administrator)
{% endcolumn %}
{% endcolumns %}

A Managed AIRS for AWS tenant is an instantiation of Palo Alto Networks’ Cloud Next-Generation Firewall (NGFW) service associated with your (or your organization’s) AWS environment. It represents a logically isolated and dedicated boundary for deploying, managing, and monitoring the SaaS firewall (also known as Managed AIRS for AWS resource) protections natively in your AWS environment.

Managed AIRS for AWS console helps you centrally manage and govern your tenant. It enables centralized user administration, AWS account administration, firewall and policy management, and integration with both AWS and Palo Alto Networks’ security management platforms.

**Key Functions of a Tenant:**

| Functions | Description |
| - | - |
| AWS account(s) administration | A Managed AIRS for AWS tenant manages AWS account administration through a combination of direct AWS marketplace subscription, permission delegation, and allow-list enablement. Refer here for further details on Subscribed accounts, Onboarded accounts, and AllowListed accounts. |
| Users & Roles Management | A Managed AIRS for AWS tenant uses robust role-based access control (RBAC) to manage who can access and administer firewall resources, and who can manage local policies or integrate with Palo Alto Networks’ policy managers (Panorama, Strata Cloud Manager). |
| NGFW resource management | A Managed AIRS for AWS tenant streamlines and centralizes the management of Managed AIRS for AWS resources in AWS by providing a unified administrative layer for deployment, configuration, and policy enforcement |
| Metering & Billing management | A Managed AIRS for AWS tenant consolidates the metering and billing of all its Managed AIRS for AWS resources and their related usage of Cloud-Delivered Security Services (CDSS) and Centralized management (Panorama, Strata Cloud Manager, and Strata Logging Service). For this purpose, it enables you to [associate credits](https://docs.paloaltonetworks.com/managed-airs-for-aws-aws/reference/credit-distribution#task-e2v_5vg_qcc) that you procured via contract. It also allows you to subscribe from AWS Marketplace for sending PAYG and overage metering records. |

## Tenant Information in Strata Cloud Manager Console

If you have previously started from [Strata Cloud Manager](https://docs.paloaltonetworks.com/managed-airs-for-aws-aws/getting-started/getting-started-from-the-strata-cloud-manager), you can access the Strata Cloud Manager console to view your Managed AIRS for AWS tenant Information.

To determine your tenant information:

1. Log in to the Strata Cloud Manager console.
2. Go to **Configurations** and then select **Managed AIRS for AWS**.
3. Click **Managed AIRS for AWS Tenant Info.**
