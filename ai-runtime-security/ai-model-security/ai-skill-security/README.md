---
description: Learn how Prisma AIRS AI Skill Security identifies security and governance risks in AI skills before they are used in your enterprise.
source_url: https://docs.paloaltonetworks.com/ai-runtime-security/ai-model-security/ai-skill-security
source_modified: Sep 1, 2026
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

# AI Skill Security (Preview)

<a href="https://docs.paloaltonetworks.com/content/dam/techdocs/en_US/pdf/ai-runtime-security/ai-model-security.pdf" class="button secondary" data-icon="file-pdf">Download PDF</a>

{% columns %}
{% column width="50%" %}
<img src="../../.gitbook/assets/integration-gears.svg" alt="" data-size="line"> **Where Can I Use This?**

* Prisma AIRS (AI Skill Security)
{% endcolumn %}

{% column width="50%" %}
<img src="../../.gitbook/assets/approved-check.svg" alt="" data-size="line"> **What Do I Need?**

<i class="fa-clone">:clone:</i> No License required for preview
{% endcolumn %}
{% endcolumns %}

Prisma AIRS AI Skill Security helps you identify security and governance risks in AI skills before they are used within your enterprise. A skill is a reusable package that extends the capabilities of an AI agent. Skills must include a `SKILL.md` definition and can include supporting scripts, prompts, configuration files, and other resources. Because skills may execute code, access enterprise resources, or interact with external services, you should review them before trusting them for use.

AI Skill Security statically analyzes each uploaded skill package, identifies potential risks, evaluates those findings against your organizational policy, and produces an **Allowed** or **Blocked** verdict.

AI Skill Security performs four primary steps during every scan:

1. Upload the skill package.
2. Analyze the contents of the skill and all referenced files.
3. Evaluate findings against the configured security rules.
4. Produce an **Allowed** or **Blocked** verdict along with detailed findings.

Each completed scan includes:

* A fingerprint uniquely identifying the uploaded skill bundle
* Overall scan verdict
* Rule outcomes
* Vulnerabilities detected
* File locations associated with each finding
* Descriptions explaining the associated risk
