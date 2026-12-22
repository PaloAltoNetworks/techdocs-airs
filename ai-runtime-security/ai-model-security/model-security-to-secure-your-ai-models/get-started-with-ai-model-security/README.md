---
description: Learn about the AI Model Security workflow and the step-by-step procedure to scan AI models.
source_url: https://docs.paloaltonetworks.com/ai-runtime-security/ai-model-security/model-security-to-secure-your-ai-models/get-started-with-ai-model-security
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

# Get Started with AI Model Security

<a href="https://docs.paloaltonetworks.com/content/dam/techdocs/en_US/pdf/ai-runtime-security/ai-model-security.pdf" class="button secondary" data-icon="file-pdf">Download PDF</a>

{% columns %}
{% column width="50%" %}
<img src="../../../.gitbook/assets/integration-gears.svg" alt="" data-size="line"> **Where Can I Use This?**

* Prisma AIRS (AI Model Security)
{% endcolumn %}

{% column width="50%" %}
<img src="../../../.gitbook/assets/approved-check.svg" alt="" data-size="line"> **What Do I Need?**

<i class="fa-clone">:clone:</i> Prisma AIRS AI Model Security License
{% endcolumn %}
{% endcolumns %}

**AI Model Security Workflow**

AI Model Security operates on a two-tier hierarchical structure where each security group encompasses one or more security rules.

<figure><img src="../../../.gitbook/assets/model-security-workflow-diagram.png" alt=""></figure>

1. **Source Type Binding**: Model Security Groups are initially created and associated with a specific source type (such as, S3 buckets).
2. **Rule Configuration**: Populate these groups with relevant rules. AI Model Security provides intelligent suggestions and validation based on the selected source type, including default rule collections tailored to each source.

   For instance, a "Verify Author" rule wouldn't be available for S3-based groups since S3 doesn't maintain author metadata.

   Rules operate in either blocking or non-blocking modes, streamlining the previous severity-based threshold system from AI Model Security.
3. **Scanning Process**: During model evaluation, the scan request specifies the applicable model security group to establish context. The system then processes two rule categories:
   * **Metadata Rules**: Validate model metadata from the source platform
   * **Artifact Rules**: Conduct comprehensive analysis of model files
4. **Result Processing**: Each rule produces a binary PASS or FAIL outcome. The final scan verdict aggregates all rule results and determines whether to apply blocking enforcement (for critical issues) or non-Blocking responses (for logging and alerts).

   The AI Model Security delivers structured flexibility—the same model can undergo evaluation against multiple Model Security Groups (such as separate development and production configurations), each with distinct Source Types and rule sets, enabling context-appropriate security rules.

<figure><img src="../../../.gitbook/assets/model-security-workflow.png" alt=""></figure>
