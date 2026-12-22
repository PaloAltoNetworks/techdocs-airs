---
description: Learn about AI Skill Security scan results, including overall verdicts, rule outcomes, and vulnerability findings.
source_url: https://docs.paloaltonetworks.com/prisma-airs/ai-supply-chain-security/ai-supply-chain-security/ai-skill-security/review-skill-scan-results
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

# AI Skill Security Scan Results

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

A scan produces one of two overall verdicts:

* **Allowed**—The skill passed all configured blocking security and governance rules and is recommended for use based on the current policy configuration.
* **Blocked**—One or more configured blocking rules identified findings that you should review before trusting or using the skill.

<figure><img src="../../../.gitbook/assets/skill-security-scan-result.png" alt=""></figure>

## Rule Outcomes

The **Rule Outcomes** tab provides a detailed breakdown of how each security and governance rule evaluated the uploaded skill. For each rule, you can view:

* **Rule Status**—Indicates whether the rule passed or generated one or more findings.
* **Matching Vulnerabilities**—Displays the number of vulnerabilities associated with the selected rule.
* **Rule Details**—Provides a description of what the rule detects and the types of behaviors it is designed to identify.
* **Related Vulnerabilities**—Lists the findings associated with the selected rule, including the affected file or component.
* **Recommendations**—Provides guidance for reviewing and remediating the identified behavior before trusting or deploying the skill.

## Vulnerabilities

The **Vulnerabilities** tab lists every finding identified during the scan. Selecting a vulnerability displays detailed information. For each vulnerability, you can view:

* **Finding Summary**—A high-level overview describing the detected behavior and why it was identified.
* **Vulnerability Type**—The category of behavior detected, such as data exfiltration or silent operation.
* **Description**—Additional context explaining the behavior and the potential security risk.
* **Affected Component**—The file or resource within the uploaded skill package where the finding was detected.
* **Supporting Details**—Additional information to help you understand the finding and determine whether further investigation or remediation is needed.
