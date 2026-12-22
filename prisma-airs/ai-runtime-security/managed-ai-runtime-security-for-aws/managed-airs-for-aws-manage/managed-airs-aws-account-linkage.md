---
description: Learn about how to link your AWS account.
source_url: https://docs.paloaltonetworks.com/prisma-airs/ai-runtime-security/managed-ai-runtime-security-for-aws/managed-airs-for-aws-manage/managed-airs-aws-account-linkage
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

# AWS Account(s) Linkage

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

A Managed AIRS for AWS tenant is the central management entity that connects Palo Alto Networks' Next-Generation Firewall (NGFW) service with your AWS environment. This linkage involves different types of AWS accounts—subscribed, onboarded, and allowlisted—each serving a specific purpose in managing access, billing, and service control.

The Managed AI Runtime security tenant is an instantiation of the Cloud NGFW service platform, refer to [AWS Account(s) linkage of Cloud](../../../../cloud-ngfw-aws/administration/manage/aws-account-linkage.md) NGFW platform for more details

## Types of AWS Account Linkages <a href="#task-olg_wrm_jgc" id="task-olg_wrm_jgc"></a>

| Functions | Description |
| - | - |
| Allowlisted Accounts | AWS accounts that have **explicit access permissions granted** to create VPC endpoints for a specific Cloud NGFW resource. These accounts may or may not be previously or **subscribed**. |
| Subscribed Accounts | AWS accounts that have completed the **Managed AIRS for AWS subscription via AWS Marketplace**. These accounts are **billing-enabled**, allowing Managed AIRS for AWS to send metering records to the AWS Marketplace metering service via the billing link established with these account(s). |
| Onboarded Accounts | AWS accounts that are explicitly **delegated to Palo Alto Networks** using an **IAM role**. This allows the Cloud NGFW service to access AWS resources in the AWS account for storing logs in CloudWatch log groups or Kinesis Firehose, for accessing decryption certificates in AWS Secrets Manager, for harvesting resource tags, and optionally creating and deleting NGFW endpoints. |
