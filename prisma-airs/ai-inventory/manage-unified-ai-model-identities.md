---
description: Securely register, version, and track the evolution of your scanned AI models within Model Security by utilizing reliable, content-based artifact.
source_url: https://docs.paloaltonetworks.com/prisma-airs/ai-inventory/manage-unified-ai-model-identities
source_modified: Fri Nov 06 05:17:23 PST 2026
pan_tags:
  - pan:productcategory/prisma-airs
  - pan:informationtype/ai-inventory
  - pan:book-type/panw-blue-theme
tags:
  - productcategory-prisma-airs
  - informationtype-ai-inventory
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

# AI Model Identity Management

<a href="https://docs.paloaltonetworks.com/content/dam/techdocs/en_US/pdf/prisma-airs/ai-inventory.pdf" class="button secondary" data-icon="file-pdf">Download PDF</a>

{% columns %}
{% column width="50%" %}
<img src="../.gitbook/assets/integration-gears.svg" alt="" data-size="line"> **Where Can I Use This?**

* Prisma AIRS — AI Model Security
{% endcolumn %}

{% column width="50%" %}
<img src="../.gitbook/assets/approved-check.svg" alt="" data-size="line"> **What Do I Need?**

<i class="fa-clone">:clone:</i> Prisma AIRS AI Model Security license
{% endcolumn %}
{% endcolumns %}

The Model Security identity enhancement establishes a centralized model registry for the AI models you scan, moving away from fragile, location-based tracking that relies on URI file paths. Instead, you can now utilize [artifact fingerprinting](../../ai-runtime-security/ai-model-security/model-security-to-secure-your-ai-models/manage-ai-model-versions-using-content-based-fingerprinting.md) to establish a definitive, content-based identity for every model. By providing a structured data model with robust artifact management and customizable display names, this feature allows you to register models securely and maintain a persistent identity that reflects your business needs rather than your storage topology.

You can apply this framework to seamlessly track the evolution of your AI models as they change over time. Through automated version tracking, every new scan or update of an existing model automatically increments its version number, ensuring you retain a complete historical record of model changes and their associated artifacts. Whether you are an MLOps engineer migrating models across environments or a security professional auditing scan results, you can trace the exact model version and its specific component artifacts. Because the system uses content-based fingerprinting rather than temporary storage locations, your model's identity remains completely intact even if you move artifacts from an S3 bucket to a local deployment path.

Adopting this robust identity approach ensures you maintain continuous visibility and strict audit trails for your scanned AI assets. You gain the ability to assign business-relevant display names to your models, replacing obscure file paths with recognizable identities throughout your UI and API responses. Ultimately, this enhanced registration and versioning capability eliminates the loss of audit trails when models move between environments, providing you with automated lifecycle visibility and a highly reliable security posture for your AI deployments.
