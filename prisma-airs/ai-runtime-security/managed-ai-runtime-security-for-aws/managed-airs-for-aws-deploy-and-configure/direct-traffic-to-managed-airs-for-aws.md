---
description: Update route tables to direct traffic to the Managed AIRS for AWS.
source_url: https://docs.paloaltonetworks.com/prisma-airs/ai-runtime-security/managed-ai-runtime-security-for-aws/managed-airs-for-aws-deploy-and-configure/direct-traffic-to-managed-airs-for-aws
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

# Direct Traffic to Managed AIRS for AWS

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

After your have deployed your Managed AIRS for AWS and created endpoints, you must update your route tables to send traffic to your firewall. Which route tables you update and how they are updated depends on your specific deployment.

The following are examples of packet flows in different deployment modes and include examples of updated routes for those packet flows.

* [Managed AIRS for AWS Centralized Deployments](https://docs.paloaltonetworks.com/managed-airs-for-aws-aws/deployment/managed-airs-for-aws-centralized-deployments)
* [Managed AIRS for AWS Distributed Deployments](https://docs.paloaltonetworks.com/managed-airs-for-aws-aws/deployment/managed-airs-for-aws-distributed-deployments)
