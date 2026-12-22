---
description: Trust a scanned skill to allow it through future scans regardless of findings, or remove trust to re-evaluate it against your configured security rules.
source_url: https://docs.paloaltonetworks.com/ai-runtime-security/ai-model-security/ai-skill-security/trust-a-skill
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

# Trust and Remove Trusted Skills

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

After reviewing a skill, you can choose to trust it. Trusting a skill records approval for the exact fingerprint of that skill bundle, so all subsequent scans of the same skill version pass automatically, even if blocking vulnerabilities are found. Use this for confirmed false positives or risks your organization has accepted as acceptable. Future changes to the skill produce new fingerprints and must be evaluated and re-trusted separately.

## Trust a Skill <a href="#task-trust-skill" id="task-trust-skill"></a>

You can trust a skill from the scan results page or from the Trusted Skills List in Configurations.

{% stepper %}
{% step %}
Open the completed skill scan you want to trust.
{% endstep %}

{% step %}
Select **Trust this Skill**.

<figure><img src="../../.gitbook/assets/trust-a-skill.png" alt=""></figure>
{% endstep %}

{% step %}
Alternatively, select **AI Security** > **AI Supply Chain Security** > **Configurations**, then navigate to **Trusted Skills List**.

* Search by skill name or fingerprint and select the skill to trust.
* (`Optional`) Enter a reason for trusting the skill.
* Confirm the trust action.

<figure><img src="../../.gitbook/assets/add-a-new-trusted-skill.png" alt=""></figure>
{% endstep %}
{% endstepper %}

## Remove a Trusted Skill <a href="#task-remove-trusted-skill" id="task-remove-trusted-skill"></a>

Remove trust from a skill to re-evaluate it against your rules on the next scan. The next scan uses your current rule configuration instead of automatically allowing the skill.

{% stepper %}
{% step %}
Select **AI Security** > **AI Supply Chain Security** > **Configurations**, then navigate to **Trusted Skills List**.
{% endstep %}

{% step %}
Search for the skill by name or fingerprint.
{% endstep %}

{% step %}
Select the remove icon next to the skill.

<figure><img src="../../.gitbook/assets/remove-a-trusted-skill.png" alt=""></figure>
{% endstep %}
{% endstepper %}
