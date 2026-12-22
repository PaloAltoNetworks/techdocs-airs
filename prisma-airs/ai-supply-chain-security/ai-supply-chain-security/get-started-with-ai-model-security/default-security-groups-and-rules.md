---
description: Learn about AI Supply Chain Security Groups, which have one-to-one relationships with Model Sources and establish security controls for model scans.
source_url: https://docs.paloaltonetworks.com/prisma-airs/ai-supply-chain-security/ai-supply-chain-security/get-started-with-ai-model-security/default-security-groups-and-rules
source_modified: Thu Nov 19 23:57:39 PST 2026
pan_tags:
  - pan:productcategory/prisma-airs
  - pan:informationtype/ai-supply-chain-security
  - pan:book-type/panw-blue-theme
  - pan:book-name/prisma-airs-ai-supply-chain-security
tags:
  - productcategory-prisma-airs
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

# Default Supply Chain Security Groups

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

AI Model Security uses Supply Chain Security Groups to set up and configure your security controls for every artifact you scan, including models and agent skills. Each Supply Chain Security Group holds configurations defined on a per-source-type basis, and each source has its own rules for one artifact type. Each Model Source provides specialized metadata that rules and security checks use. A model security group applies to one Model Source, and a Supply Chain Security Group can hold model security groups for several sources, in addition to one skill security group.

AI Supply Chain Security creates a Default Supply Chain Security Group for you. It contains a model security group for every source type and a skill security group. You can rename the default group, or you can create more custom Supply Chain Security Groups through the Strata Cloud Manager user interface, the Python SDK, or the CLI.

* Local Storage
* Hugging Face
* Amazon S3
* Google Cloud Storage
* Azure Blob Storage
* JFrog Artifactory
* GitLab Model Registry

A new Strata Cloud Manager tenant's Default Supply Chain Security Group includes model security groups for the source types above, plus a skill security group.
