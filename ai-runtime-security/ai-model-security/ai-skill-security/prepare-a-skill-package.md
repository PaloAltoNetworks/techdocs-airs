---
description: Learn the file requirements and best practices for packaging an AI skill before uploading it to Prisma AIRS AI Skill Security for scanning.
source_url: https://docs.paloaltonetworks.com/ai-runtime-security/ai-model-security/ai-skill-security/prepare-a-skill-package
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

# Prepare a Skill Package for Upload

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

Upload skills as a ZIP archive that meets the following requirements.

| Requirement | Limit |
| - | - |
| **Format** | ZIP archive |
| **Maximum compressed size** | 100 MB |
| **Maximum uncompressed size** | 500 MB |
| **Number of skills per archive** | 1 |

Your package must include a [SKILL.md](https://agentskills.io/home) file with appropriate front matter that complies with the [skill specification](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/overview#skill-structure). Skills typically also include:

* Supporting scripts
* Prompt files
* Configuration files
* Example outputs or other reference assets

Avoid including the following items, which increase upload time and reduce scan performance:

* Virtual environments
* Build artifacts
* Version control metadata
* Dependency caches
* Large files unrelated to the skill

Use the following example command to create a ZIP archive while excluding unnecessary components:

{% code overflow="wrap" %}
```
zip -r my-skill.zip . \
-x ".git/*" "__pycache__/*" "*.pyc" ".venv/*" "venv/*" "node_modules/*"
```
{% endcode %}
