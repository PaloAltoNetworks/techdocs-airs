---
description: Trust a scanned skill to allow it through future scans regardless of findings, or remove trust to re-evaluate it against your configured security rules.
source_url: https://docs.paloaltonetworks.com/prisma-airs/ai-supply-chain-security/ai-supply-chain-security/ai-skill-security/trust-a-skill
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

# Trust and Remove Trusted Skills

<a href="https://docs.paloaltonetworks.com/content/dam/techdocs/en_US/pdf/prisma-airs/ai-supply-chain-security.pdf" class="button secondary" data-icon="file-pdf">Download PDF</a>

{% columns %}
{% column width="50%" %}
<img src="../../../../.gitbook/assets/integration-gears.svg" alt="" data-size="line"> **Where Can I Use This?**

* Prisma AIRS (AI Supply Chain Security)
{% endcolumn %}

{% column width="50%" %}
<img src="../../../../.gitbook/assets/approved-check.svg" alt="" data-size="line"> **What Do I Need?**

<i class="fa-clone">:clone:</i> Prisma AIRS AI Supply Chain Security License

<i class="fa-clone">:clone:</i> Prisma AIRS AI Supply Chain Security Deployment Profile
{% endcolumn %}
{% endcolumns %}

After reviewing a skill, you can choose to trust it. Trusting a skill records approval for the exact fingerprint of that skill bundle, so all subsequent scans of the same skill version pass automatically, even if blocking vulnerabilities are found. Use this for confirmed false positives or risks your organization has accepted as acceptable. Future changes to the skill produce new fingerprints and must be evaluated and re-trusted separately.

## Trust a Skill <a href="#task-trust-skill" id="task-trust-skill"></a>

You can trust a skill from the scan results page, the skill artifacts page, or from the Trusted Skills List in Configurations.

{% tabs %}
{% tab title="Artifacts Page" %}
Trust a skill from the skill artifacts page.

{% stepper %}
{% step %}
Select **AI Security** > **AI Supply Chain** > **Artifacts**.
{% endstep %}

{% step %}
Select the skill you want to trust.
{% endstep %}

{% step %}
Select **Trust this Skill**.

<figure><img src="../../../../.gitbook/assets/trust-this-skill.png" alt=""></figure>
{% endstep %}
{% endstepper %}
{% endtab %}

{% tab title="Scans Page" %}
Trust a skill from the scan results page.

{% stepper %}
{% step %}
Select **AI Security** > **AI Supply Chain** > **Artifacts**.
{% endstep %}

{% step %}
Select a scan of the skill you want to trust.
{% endstep %}

{% step %}
Select **Trust this Skill**.

<figure><img src="../../../../.gitbook/assets/trust-a-skill.png" alt=""></figure>
{% endstep %}
{% endstepper %}
{% endtab %}

{% tab title="Configurations Page" %}
Trust a skill from the Trusted Skills List in Configurations.

{% stepper %}
{% step %}
Select **AI Security** > **AI Supply Chain** > **Configurations**.
{% endstep %}

{% step %}
Select the **Security Rules** tab, then select **Trusted Skills List** in the upper right corner of the table.
{% endstep %}

{% step %}
Select **Add a new trusted skill**.

<figure><img src="../../../../.gitbook/assets/add-a-new-trusted-skill.png" alt=""></figure>
{% endstep %}

{% step %}
Search by skill name or fingerprint and select the skill to trust.
{% endstep %}

{% step %}
(`Optional`) Enter a reason for trusting the skill.
{% endstep %}

{% step %}
Confirm the trust action.
{% endstep %}
{% endstepper %}
{% endtab %}
{% endtabs %}

## Remove a Trusted Skill <a href="#task-remove-trusted-skill" id="task-remove-trusted-skill"></a>

Remove trust from a skill to re-evaluate it against your rules on the next scan. The next scan uses your current rule configuration instead of automatically allowing the skill.

{% stepper %}
{% step %}
Select **AI Security** > **AI Supply Chain** > **Configurations**.
{% endstep %}

{% step %}
Select the **Security Rules** tab, then select **Trusted Skills List** in the upper right corner of the table.
{% endstep %}

{% step %}
Search for the skill by name or fingerprint.
{% endstep %}

{% step %}
Select the remove icon next to the skill.

<figure><img src="../../../../.gitbook/assets/remove-a-trusted-skill.png" alt=""></figure>
{% endstep %}
{% endstepper %}
