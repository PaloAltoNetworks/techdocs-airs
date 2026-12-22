---
description: View a de-duplicated list of the skills scanned in your tenant and review the scan history of each skill.
source_url: https://docs.paloaltonetworks.com/prisma-airs/ai-supply-chain-security/ai-supply-chain-security/ai-skill-security/view-skill-artifacts
source_modified: Thu Nov 19 23:57:39 PST 2026
pan_tags:
  - pan:informationtype/ai-supply-chain-security
  - pan:book-type/panw-blue-theme
  - pan:book-name/prisma-airs-ai-supply-chain-security
tags:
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

# Viewing Skill Artifacts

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

AI Supply Chain Security automatically identifies all unique skill artifacts that you have scanned in a given tenant. The fingerprint of each skill artifact determines its uniqueness. AI Supply Chain Security computes the fingerprint using the SHA-256 hash of all the files in a skill bundle. This is useful if you want to view a de-duplicated list of skills across your entire AI ecosystem, or view the scan history of a particular skill and how it may have changed over time.

To view a skill artifact using Strata Cloud Manager, follow these steps:

{% stepper %}
{% step %}
Select **AI Security** > **AI Supply Chain** > **Artifacts**.
{% endstep %}

{% step %}
Select **Skills** in the upper right corner of the artifacts table to filter the table to only skill artifacts.

<figure><img src="../../../.gitbook/assets/supply-chain-artifacts.png" alt=""></figure>
{% endstep %}

{% step %}
Select any skill artifact to view its scan history.

You can also [trust the skill](trust-a-skill/README.md) for all future scans.

<figure><img src="../../../.gitbook/assets/scan-history.png" alt=""></figure>
{% endstep %}
{% endstepper %}
