---
description: Learn about the built-in security rules that evaluate uploaded skills for security and governance risks, and how rule settings control scan verdicts.
source_url: https://docs.paloaltonetworks.com/prisma-airs/ai-supply-chain-security/ai-supply-chain-security/ai-skill-security/ai-skill-security-rules
source_modified: Nov 19, 2026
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

# AI Skill Security Rules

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

Each uploaded skill is evaluated against a set of built-in security rules designed to identify behaviors that may introduce security or operational risk.

<table>
<thead><tr><th width="177">Rule</th><th width="294">Description</th><th width="118">Rule Type</th><th width="177">Default State</th></tr></thead>
<tbody>
<tr><td><strong>Prompt Integrity Check</strong></td><td>Detects embedded instructions intended to manipulate or override expected agent behavior.</td><td>Static</td><td>Enabled + Blocking</td></tr>
<tr><td><strong>Arbitrary Code Execution Check</strong></td><td>Detects executable code or patterns capable of performing actions beyond the skill's documented purpose.</td><td>Static</td><td>Enabled + Blocking</td></tr>
<tr><td><strong>Secrets Disclosure Check</strong></td><td>Detects unauthorized access to credentials, API keys, tokens, and other sensitive information.</td><td>Static</td><td>Enabled + Blocking</td></tr>
<tr><td><strong>Data Exfiltration Check</strong></td><td>Detects outbound communication or data transfers that may expose sensitive information.</td><td>Static</td><td>Enabled + Blocking</td></tr>
<tr><td><strong>Obfuscated Behavior Check</strong></td><td>Detects actions performed without appropriate visibility, logging, or user awareness.</td><td>Static</td><td>Enabled + Blocking</td></tr>
<tr><td><strong>Behavior Integrity Check</strong></td><td>Detects modifications to agent configuration, instructions, or persistent state.</td><td>Static</td><td>Enabled + Blocking</td></tr>
<tr><td><strong>Excessive Permissions Check</strong></td><td>Detects autonomous behaviors or capabilities that exceed expected operational boundaries.</td><td>Static</td><td>Enabled + Allowing</td></tr>
<tr><td><strong>Outbound Network Activity Check</strong></td><td>Detects whether the skill contacts the network at runtime.</td><td>Dynamic</td><td>Enabled + Allowing</td></tr>
<tr><td><strong>Credential Access Check</strong></td><td>Detects whether the skill reads secrets, SSH keys, tokens, or environment material at runtime.</td><td>Dynamic</td><td>Enabled + Allowing</td></tr>
<tr><td><strong>Data Exfiltration Staging Check</strong></td><td>Detects whether the skill stages or prepares for the transmission of data outside the expected boundary at runtime.</td><td>Dynamic</td><td>Enabled + Allowing</td></tr>
<tr><td><strong>Process and Shell Execution Check</strong></td><td>Detects whether the skill attempts to spawn shells, reverse shells, or perform privilege escalation at runtime.</td><td>Dynamic</td><td>Enabled + Allowing</td></tr>
<tr><td><strong>Filesystem Tampering Check</strong></td><td>Detects whether the skill makes sensitive filesystem changes.</td><td>Dynamic</td><td>Enabled + Allowing</td></tr>
<tr><td><strong>Defense Evasion Check</strong></td><td>Detects whether the skill actively tries to bypass controls on it at runtime.</td><td>Dynamic</td><td>Enabled + Allowing</td></tr>
<tr><td><strong>Persistence Check</strong></td><td>Detects whether the skill attempts to persist execution or data for future use beyond the scope of its invocation.</td><td>Dynamic</td><td>Enabled + Allowing</td></tr>
</tbody>
</table>

Each rule is controlled by two toggles:

* **Enabled**—When this toggle is off, the rule is not evaluated.
* **Blocking**—When this toggle is on, a finding from the rule's detectors produces a **Blocked** verdict. When it is off, the finding is still recorded but does not affect the verdict (alert only). The Blocking toggle is unavailable while Enabled is off.

<table>
<thead><tr><th width="192">Enabled</th><th width="191">Blocking</th><th width="383">Behavior</th></tr></thead>
<tbody>
<tr><td>On</td><td>On</td><td>Block — a finding fails the scan verdict.</td></tr>
<tr><td>On</td><td>Off</td><td>Alert only — finding recorded, not counted towards scan outcome.</td></tr>
<tr><td>Off</td><td>NA</td><td>Disabled — not evaluated.</td></tr>
</tbody>
</table>

Configuration changes apply only to subsequent scans. In-flight and completed scans are not affected. To modify rule settings, see [Configure AI Skill Security Rules](configure-ai-skill-security-rules.md).

## Static and Dynamic Rules

AI Skill Security evaluates each skill with two types of rules:

* **Static**—An analysis of the static contents of the skill, including parsing any markdown and code files for vulnerabilities and unsafe or deceptive behaviors.
* **Dynamic**—An analysis of a skill performed by loading the skill into an agent in a sandboxed environment and observing the actual behavior that the various functions of the skill induce.

## Rule Evaluation States

Each rule that applies to a scan reports one of the following evaluation states:

* **Failed**—The skill violated the rule at least once.
* **Passed**—The skill did not violate the rule.
* **Skipped**—The rule was not evaluated on the skill. This can happen for skills that have already been classified as safe or unsafe with high confidence, and therefore the additional dynamic analysis isn't necessary.
* **Error**—An error occurred while the rule was being evaluated. Try the analysis again at a later time.
