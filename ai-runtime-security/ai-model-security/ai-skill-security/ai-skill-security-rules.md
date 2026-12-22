---
description: Learn about the built-in security rules that evaluate uploaded skills for security and governance risks, and how enabling and blocking settings control scan verdicts.
source_url: https://docs.paloaltonetworks.com/ai-runtime-security/ai-model-security/ai-skill-security/ai-skill-security-rules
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

# AI Skill Security Rules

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

Each uploaded skill is evaluated against a set of built-in security rules designed to identify behaviors that may introduce security or operational risk. A single **Default Security Group** contains all built-in security and governance rules evaluated during every scan.

<table>
<thead><tr><th width="255">Rule</th><th width="511">Description</th></tr></thead>
<tbody>
<tr><td><strong>Prompt Integrity Check</strong></td><td>Detects embedded instructions intended to manipulate or override expected agent behavior.</td></tr>
<tr><td><strong>Arbitrary Code Execution Check</strong></td><td>Detects executable code or patterns capable of performing actions beyond the skill's documented purpose.</td></tr>
<tr><td><strong>Secrets Disclosure Check</strong></td><td>Detects unauthorized access to credentials, API keys, tokens, and other sensitive information.</td></tr>
<tr><td><strong>Data Exfiltration Check</strong></td><td>Detects outbound communication or data transfers that may expose sensitive information.</td></tr>
<tr><td><strong>Obfuscated Behavior Check</strong></td><td>Detects actions performed without appropriate visibility, logging, or user awareness.</td></tr>
<tr><td><strong>Behavior Integrity Check</strong></td><td>Detects modifications to agent configuration, instructions, or persistent state.</td></tr>
<tr><td><strong>Excessive Permissions Check</strong></td><td>Detects autonomous behaviors or capabilities that exceed expected operational boundaries.</td></tr>
</tbody>
</table>

Each rule is controlled by two toggles:

* **Enabled** — When this toggle is off, the rule is not evaluated.
* **Blocking** — When this toggle is on, a finding from the rule's detectors produces a **Blocked** verdict. When it is off, the finding is still recorded but does not affect the verdict (alert only). The Blocking toggle is unavailable while Enabled is off.

<table>
<thead><tr><th width="192">Enabled</th><th width="191">Blocking</th><th width="383">Behavior</th></tr></thead>
<tbody>
<tr><td>On</td><td>On</td><td>Block — a finding fails the scan verdict.</td></tr>
<tr><td>On</td><td>Off</td><td>Alert only — finding recorded, not counted towards scan outcome.</td></tr>
<tr><td>Off</td><td>NA</td><td>Disabled — not evaluated.</td></tr>
</tbody>
</table>

Configuration changes apply only to subsequent scans. In-flight and completed scans are not affected. To modify rule settings, see [Configure AI Skill Security Rules](configure-ai-skill-security-rules.md).
