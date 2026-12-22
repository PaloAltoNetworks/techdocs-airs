---
description: Learn the file requirements and best practices for packaging an AI skill before uploading it to Prisma AIRS AI Skill Security for scanning.
source_url: https://docs.paloaltonetworks.com/prisma-airs/ai-supply-chain-security/ai-supply-chain-security/ai-skill-security/prepare-a-skill-package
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

# Prepare a Skill Package for Upload

<a href="https://docs.paloaltonetworks.com/content/dam/techdocs/en_US/pdf/prisma-airs/ai-supply-chain-security.pdf" class="button secondary" data-icon="file-pdf">Download PDF</a>

{% columns %}
{% column width="50%" %}
<img src="../../../.gitbook/assets/integration-gears.svg" alt="" data-size="line"> **Where Can I Use This?**

* Prisma AIRS (AI Supply Chain Security)
{% endcolumn %}

{% column width="50%" %}
<img src="../../../.gitbook/assets/approved-check.svg" alt="" data-size="line"> **What Do I Need?**

<i class="fa-clone">:clone:</i> Prisma AIRS AI Supply Chain Security License

<i class="fa-clone">:clone:</i> Prisma AIRS AI Supply Chain Security Deployment Profile
{% endcolumn %}
{% endcolumns %}

An archive can contain a single skill or a batch of up to 100 skills. The archive structure determines how the scanner discovers and processes skills.

Upload skills as a ZIP archive that meets the following requirements.

| Requirement | Limit |
| - | - |
| **Format** | ZIP archive |
| **Maximum compressed size** | 100 MB |
| **Maximum uncompressed size** | 500 MB |
| **Number of skills per archive** | 100 |

## Single Skill Archive

Place `SKILL.md` at the root of the ZIP archive. Supporting files can be organized in subdirectories within the skill folder.

{% code overflow="wrap" %}
```
my-skill/
├── references/
│   └── common-workflows.md
├── scripts/
│   └── do-query.py
└── SKILL.md
```
{% endcode %}

{% code overflow="wrap" %}
```
my-skill/
└── SKILL.md
```
{% endcode %}

## Batch Archive

Place each skill in its own directory at the root level of the ZIP archive. The `SKILL.md` file must be at the root of each skill directory. All skill directories must be at the same level. Nested directory structures are not supported. Directories without a valid `SKILL.md` are skipped and not scanned.

{% code overflow="wrap" %}
```
my-batch.zip/
├── my-skill-1/
│   ├── references/
│   │   └── common-workflows.md
│   ├── scripts/
│   │   └── do-query.py
│   └── SKILL.md
└── my-skill-2/
    └── SKILL.md
```
{% endcode %}

## Skill Package Contents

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
