---
description: Configure the security rules that determine how AI Skill Security evaluates uploaded skills and whether findings produce an Allowed or Blocked verdict.
source_url: https://docs.paloaltonetworks.com/prisma-airs/ai-supply-chain-security/ai-supply-chain-security/ai-skill-security/configure-ai-skill-security-rules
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

# Configure AI Skill Security Rules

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

A set of skill security rules are configurable in every supply chain security group by default. Different supply chain security groups can contain different skill rule configurations for different environments or security postures. Each AI Skill Security rule is controlled by two toggles that determine whether the rule runs during a scan and whether a finding causes the skill to be blocked. For a full description of rule settings, see [AI Skill Security Rules](ai-skill-security-rules.md). Configuration changes apply only to subsequent scans — in-flight and completed scans are not affected.

{% hint style="info" icon="file-pen" %}
Dynamic rule evaluations can take up to 45 minutes to complete. In these situations, the overall scan verdict is determined only by the static rule evaluation results, even if dynamic rules are set to **Blocking**. To wait for the dynamic scan results, poll the status of the individual dynamic rules. Their evaluation status updates when the dynamic analysis is complete. Subsequent scans of the same skill return dynamic analysis results much faster, and for those scans the dynamic rules can block the overall scan verdict.
{% endhint %}

{% stepper %}
{% step %}
Log in to [Strata Cloud Manager](https://stratacloudmanager.paloaltonetworks.com/).
{% endstep %}

{% step %}
Select **AI Security** > **AI Supply Chain** > **Configurations**.
{% endstep %}

{% step %}
Select a supply chain security group or create a new one.

In the supply chain security group, click the pencil icon to edit, then select the **Skill Rules** tab. Toggle the **Enabled** and **Blocking** settings for each rule you want to modify. To update multiple rules at once, select them and apply a batch update.

<figure><img src="../../../.gitbook/assets/customize-your-rules.png" alt=""></figure>
{% endstep %}
{% endstepper %}
