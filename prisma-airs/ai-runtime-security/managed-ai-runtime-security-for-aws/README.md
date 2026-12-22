---
description: Managed Prisma AI Runtime Security (AIRS) for AWS extends standard cloud firewall capabilities by introducing a dual-data plane architecture.
source_url: https://docs.paloaltonetworks.com/prisma-airs/ai-runtime-security/managed-ai-runtime-security-for-aws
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

# Managed AI Runtime Security for AWS

<a href="https://docs.paloaltonetworks.com/content/dam/techdocs/en_US/pdf/prisma-airs/prisma-airs-ai-runtime-security.pdf" class="button secondary" data-icon="file-pdf">Download PDF</a>

{% columns %}
{% column width="50%" %}
<img src="../../.gitbook/assets/integration-gears.svg" alt="" data-size="line"> **Where Can I Use This?**

* Managed AIRS for AWS
{% endcolumn %}

{% column width="50%" %}
<img src="../../.gitbook/assets/approved-check.svg" alt="" data-size="line"> **What Do I Need?**

<i class="fa-clone">:clone:</i> Access to Strata Cloud Manager (SCM)
{% endcolumn %}
{% endcolumns %}

{% hint style="warning" icon="circle-exclamation" %}
***This feature is currently in Private Preview. It is intended for testing and evaluation purposes only and should not be used for production workloads.***

To get started with **Managed AIRS for AWS Private preview**, send an email to **dl-managed-airs-fw-preview@paloaltonetworks.com** with your [TSG ID of Strata Cloud Manager](../../../sase/prisma-sase-multitenant-platform/access-multitenant-platform/access-products.md) tenant.
{% endhint %}

Managed AI Runtime Security (AIRS) for AWS extends standard cloud firewall capabilities by introducing a dual-data plane architecture.

Managed AIRS for AWS provides deep contextual security specifically optimized for enterprise artificial intelligence pipelines, safeguarding high-throughput, low-latency environments like distributed training clusters, containerized Kubernetes pods, and large language model (LLM) infrastructures and the following advanced security vectors are activated:

* Uses AI-powered security inspection to detect and block sophisticated threats, malicious prompts, and compliance anomalies targeting model traffic.
* Delivers deep packet inspection tailored for containerized environments as well as non-AI traffic.

<figure><img src="../../.gitbook/assets/managed-airs-architecture.png" alt=""></figure>

## Key Benefits

* **Frictionless Setup and Centralized Management:** Deploy AI Runtime Security with automated provisioning and auto-scaling. Streamline visibility and control through Strata Cloud Manager, eliminating the need for complex IAM configurations.
* **Advanced AI Threat and Data Protection:** Block zero-day GenAI threats, such as toxic content and prompt injections. Maintain compliance with GDPR, HIPAA, and PCI-DSS using integrated Enterprise DLP that masks sensitive data patterns.
* **Zero Maintenance Operations:** Experience a fully managed AIRS resource with automated elastic scaling and simplified deployment, eliminating the need for manual updates or infrastructure management.

For more information, see [Deploy Managed AIRS for AWS in Strata Cloud Manage](managed-airs-for-aws-deploy-and-configure/managed-airs-for-aws-deploy-in-strata-cloud-manager-console.md).

To get started with **Managed AIRS for AWS Private preview**, send an email to **dl-managed-airs-fw-preview@paloaltonetworks.com** with your [TSG ID of Strata Cloud Manager](../../../sase/prisma-sase-multitenant-platform/access-multitenant-platform/access-products.md) tenant.
