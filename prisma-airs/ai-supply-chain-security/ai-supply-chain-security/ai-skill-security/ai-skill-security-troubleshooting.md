---
description: Resolve common issues with AI Skill Security scans, including scan failures, delayed results, and scans with no findings.
source_url: https://docs.paloaltonetworks.com/prisma-airs/ai-supply-chain-security/ai-supply-chain-security/ai-skill-security/ai-skill-security-troubleshooting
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

# AI Skill Security Scan Troubleshooting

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

**Scan Failed**

If a scan does not complete before analysis begins, verify that the uploaded archive meets the following requirements:

* Is a valid ZIP file
* Contains exactly one skill
* Includes exactly one `SKILL.md` file at the root level of the skill folder
* Has `name` and `description` fields in the frontmatter of the `SKILL.md` file

The following examples show correct and incorrect archive layouts.

**Correct**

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

**Incorrect**

This archive does not complete because the markdown file is incorrectly named:

{% code overflow="wrap" %}
```
my-skill/
├── references/
│   └── common-workflows.md
├── scripts/
│   └── do-query.py
└── BADLYNAMEDFILE.md
```
{% endcode %}

This archive does not complete because `SKILL.md` is not at the root level of the skill folder:

{% code overflow="wrap" %}
```
my-skill/
├── references/
│   └── SKILL.md
└── scripts/
    └── do-query.py
```
{% endcode %}

**Scan Taking Longer Than Expected**

Most scans complete within seconds, but additional analysis can take up to 5 minutes. Once a skill is scanned for the first time, subsequent scans of skills with the same fingerprint are nearly instant. If a scan remains in progress significantly longer than expected, refresh the page or start a new analysis.

**No Findings Detected**

A scan without findings indicates that no enabled security or governance rules were triggered for the uploaded skill. Review skills using your existing approval processes before deployment even when no findings are detected.

**Need Help?**

If you experience issues using AI Skill Security, contact your Palo Alto Networks support representative.
