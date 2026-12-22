---
description: Prerequisites for deploying Prisma AIRS AI Runtime Firewall in public clouds.
source_url: https://docs.paloaltonetworks.com/prisma-airs/ai-runtime-security/airs-managed-saas-firewall/ai-runtime-firewall-prerequisites
source_modified: Nov 20, 2026
pan_tags:
  - pan:productcategory/prisma-airs
  - pan:informationtype/ai-runtime-security
  - pan:book-type/panw-blue-theme
tags:
  - productcategory-prisma-airs
  - informationtype-ai-runtime-security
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

# Prisma AIRS AI Runtime Firewall Prerequisites

<a href="https://docs.paloaltonetworks.com/content/dam/techdocs/en_US/pdf/prisma-airs/prisma-airs-ai-runtime-security.pdf" class="button secondary" data-icon="file-pdf">Download PDF</a>

{% columns %}
{% column width="50%" %}
<img src="../../.gitbook/assets/integration-gears.svg" alt="" data-size="line"> **Where Can I Use This?**

* Prisma AIRS AI Runtime Security
{% endcolumn %}

{% column width="50%" %}
<img src="../../.gitbook/assets/approved-check.svg" alt="" data-size="line"> **What Do I Need?**

<i class="fa-clone">:clone:</i> [Prisma AIRS Licenses](../prisma-airs-licenses.md)
{% endcolumn %}
{% endcolumns %}

Before deploying Prisma® AIRS™ AI Runtime Firewall in a public cloud environment, complete the following steps:

* [Prisma AIRS Licenses](../prisma-airs-licenses.md).
* Review the [AI Models on Public Clouds Support Table](../../getting-started/ai-models-public-clouds-support.md).
* [Terraform](https://developer.hashicorp.com/terraform/install) version > 1.3 and < 2.
* `Optional` [Helm](https://helm.sh/docs/intro/install/) if you want to protect Kubernetes clusters.
* Enable Cloud Management for Prisma AIRS AI Runtime: Network intercept using Strata Cloud Manager.

  <div data-gb-custom-block data-tag="hint" data-style="info" data-icon="file-pen" class="hint hint-info"><p>Contact Palo Alto Networks support or your account team and provide the following information: tenant service group (TSG) ID, tenant name, and region.</p></div>
