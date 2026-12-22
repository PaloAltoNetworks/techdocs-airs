---
description: AI Model Security uses Security Groups with one-to-one relationships to Model Sources (Local, Hugging Face, Azure, GCS, S3) to establish and configure security controls for models.
source_url: https://docs.paloaltonetworks.com/ai-runtime-security/ai-model-security/model-security-to-secure-your-ai-models/get-started-with-ai-model-security/default-security-groups-and-rules
source_modified: Tue Sep 01 00:57:11 PDT 2026
hidden: true
pan_tags:
  - pan:productcategory/prisma-airs
  - pan:informationtype/ai-supply-chain-security
  - pan:book-type/panw-blue-theme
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

# Default Security Groups and Rules

<a href="https://docs.paloaltonetworks.com/content/dam/techdocs/en_US/pdf/ai-runtime-security/ai-model-security.pdf" class="button secondary" data-icon="file-pdf">Download PDF</a>

{% columns %}
{% column width="50%" %}
<img src="../../../.gitbook/assets/integration-gears.svg" alt="" data-size="line"> **Where Can I Use This?**

* Prisma AIRS (Model Security)
{% endcolumn %}

{% column width="50%" %}
<img src="../../../.gitbook/assets/approved-check.svg" alt="" data-size="line"> **What Do I Need?**

<i class="fa-clone">:clone:</i> Prisma AIRS Model Security License
{% endcolumn %}
{% endcolumns %}

AI Model Security leverages Security Groups to enable you to establish and configure your Model Security controls. Security Groups have a one-to-one relationship with Model Sources and this association is permanent once set.

Each Model Source provides specialized metadata that is used in rules and security validation processes.

AI Model Security supports one default Security Group per source and these security groups are already created for you. AI Model Security includes a default Security Group for every source type. You can create additional custom security groups through the Strata Cloud Manager user interface, the Python SDK, or the CLI.

* (`Default`) Local Storage
* Hugging Face
* Amazon S3
* Google Cloud Storage
* Azure Blob Storage
* JFrog Artifactory
* GitLab Model Registry

Your Strata Cloud Manager tenant includes the following pre-configured default security groups.

| Security Group Name | Model Source |
| - | - |
| Default LOCAL | Local Storage |
| Default HUGGING\_FACE | Hugging Face |
| Default S3 | Amazon S3 |
| Default GCS | Google Cloud Storage |
| Default AZURE | Azure Blob Storage |
| Default ARTIFACTORY | JFrog Artifactory |
| Default GITLAB | GitLab Model Registry |
