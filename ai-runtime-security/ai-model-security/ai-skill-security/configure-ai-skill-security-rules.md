---
description: Configure the security rules that determine how AI Skill Security evaluates uploaded skills and whether findings produce an Allowed or Blocked verdict.
source_url: https://docs.paloaltonetworks.com/ai-runtime-security/ai-model-security/ai-skill-security/configure-ai-skill-security-rules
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

# Configure AI Skill Security Rules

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

Each AI Skill Security rule is controlled by two toggles that determine whether the rule runs during a scan and whether a finding causes the skill to be blocked. For a full description of rule settings, see [AI Skill Security Rules](ai-skill-security-rules.md). Configuration changes apply only to subsequent scans — in-flight and completed scans are not affected.

{% stepper %}
{% step %}
Log in to [Strata Cloud Manager](https://stratacloudmanager.paloaltonetworks.com/).
{% endstep %}

{% step %}
Select **AI Security** > **AI Supply Chain Security** > **Configurations**.
{% endstep %}

{% step %}
Customize your rules.

Toggle the **Enabled** and **Blocking** settings for each rule you want to modify. To update multiple rules at once, select them and apply a batch update.

<figure><img src="../../.gitbook/assets/customize-your-rules.png" alt=""></figure>
{% endstep %}
{% endstepper %}
