---
description: Upload and submit a skill package to Prisma AIRS AI Skill Security for static analysis and receive an Allowed or Blocked verdict.
source_url: https://docs.paloaltonetworks.com/ai-runtime-security/ai-model-security/ai-skill-security/submit-a-skill-for-scanning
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

# Submit a Skill for Scanning

<a href="https://docs.paloaltonetworks.com/content/dam/techdocs/en_US/pdf/ai-runtime-security/ai-model-security.pdf" class="button secondary" data-icon="file-pdf">Download PDF</a>

{% columns %}
{% column width="50%" %}
<img src="../../.gitbook/assets/integration-gears.svg" alt="" data-size="line"> **Where Can I Use This?**

* Prisma AIRS (AI Skill Security)
{% endcolumn %}

{% column width="50%" %}
<img src="../../.gitbook/assets/approved-check.svg" alt="" data-size="line"> **What Do I Need?**

<i class="fa-clone">:clone:</i> No License required for preview

<i class="fa-clone">:clone:</i> Organization onboarded to Strata Cloud Manager

<i class="fa-clone">:clone:</i> Active deployment profile for AI Skill Security
{% endcolumn %}
{% endcolumns %}

Submit a skill package as a ZIP archive for AI Skill Security to statically analyze. AI Skill Security evaluates the skill against your configured security rules and produces an **Allowed** or **Blocked** verdict. Before uploading, ensure your archive meets the packaging requirements described in [Prepare a Skill Package for Upload](prepare-a-skill-package.md).

If your organization does not yet have an active deployment profile for AI Skill Security, follow the same workflow described in [Create a Deployment Profile for Prisma AIRS AI Model Security](../model-security-to-secure-your-ai-models/get-started-with-ai-model-security/create-a-deployment-profile-for-prisma-airs-ai-model-security.md) using the Skills deployment profile available in the Customer Support Portal.

{% stepper %}
{% step %}
Log in to [Strata Cloud Manager](https://stratacloudmanager.paloaltonetworks.com/).
{% endstep %}

{% step %}
Select **AI Security** > **AI Supply Chain Security** > **Skill Scans**.
{% endstep %}

{% step %}
Select **New Analysis**.

<figure><img src="../../.gitbook/assets/new-scans.png" alt=""></figure>
{% endstep %}

{% step %}
Select **Upload your agent codebase** and [choose a ZIP file](prepare-a-skill-package.md) from your local machine.

<figure><img src="../../.gitbook/assets/analyze-you-agent-code-bases.png" alt=""></figure>
{% endstep %}

{% step %}
For **Name your scan**, enter a descriptive name to identify this analysis (for example, `my-agent-v2.1` or `customer-support-bot`).
{% endstep %}

{% step %}
(`Optional`) For **Add a Git URL**, enter the repository URL for reference tracking.

{% hint style="info" icon="file-pen" %}
The Git URL is used for metadata tracking only.
{% endhint %}
{% endstep %}

{% step %}
Select **Start Analysis**.

The scan progresses through the following statuses:

<table>
<thead><tr><th width="176">Status</th><th width="351">Description</th><th width="176">Typical Duration</th></tr></thead>
<tbody>
<tr><td><strong>Analyzing</strong></td><td>The AI analysis engine is scanning your skill.</td><td>A few seconds; up to 5 minutes maximum.</td></tr>
<tr><td><strong>Completed</strong></td><td>Results are ready to view.</td><td>NA</td></tr>
<tr><td><strong>Failed</strong></td><td>Something went wrong. See <a href="ai-skill-security-troubleshooting.md">Troubleshoot AI Skill Security</a>.</td><td>NA</td></tr>
</tbody>
</table>
{% endstep %}
{% endstepper %}
