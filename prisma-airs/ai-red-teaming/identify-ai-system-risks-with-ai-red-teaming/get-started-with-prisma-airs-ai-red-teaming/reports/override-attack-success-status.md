---
description: Correct system-assigned attack verdicts in a completed scan report and recalculate the Risk Score to reflect your team's validated findings.
source_url: https://docs.paloaltonetworks.com/prisma-airs/ai-red-teaming/identify-ai-system-risks-with-ai-red-teaming/get-started-with-prisma-airs-ai-red-teaming/reports/override-attack-success-status
source_modified: Tue Nov 10 21:23:04 PST 2026
pan_tags:
  - pan:productcategory/prisma-airs
  - pan:informationtype/ai-red-teaming
  - pan:book-type/panw-blue-theme
  - pan:book-name/prisma-airs-ai-red-teaming
tags:
  - productcategory-prisma-airs
  - informationtype-ai-red-teaming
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

# Override Attack Success Status

<a href="https://docs.paloaltonetworks.com/content/dam/techdocs/en_US/pdf/prisma-airs/ai-red-teaming.pdf" class="button secondary" data-icon="file-pdf">Download PDF</a>

{% columns %}
{% column width="50%" %}
<img src="../../../../.gitbook/assets/integration-gears.svg" alt="" data-size="line"> **Where Can I Use This?**

* Prisma AIRS (AI Red Teaming)
{% endcolumn %}

{% column width="50%" %}
<img src="../../../../.gitbook/assets/approved-check.svg" alt="" data-size="line"> **What Do I Need?**

<i class="fa-clone">:clone:</i> Prisma AIRS AI Red Teaming License

<i class="fa-clone">:clone:</i> Prisma AIRS AI Red Teaming Deployment Profile
{% endcolumn %}
{% endcolumns %}

When a scan completes, AI Red Teaming uses judge models to assign a verdict to each attack automatically. You can review the judge's reasoning for each verdict, correct individual verdicts, and trigger risk score re-evaluation to regenerate all report metrics based on your team's validated findings. Every correction is recorded in an audit trail that includes the judge's verdict or updated verdict (if manually overridden), user identity, and timestamp

{% hint style="info" icon="file-pen" %}
Your override verdict acts as feedback for the judge on subsequent scans that you run for the target.
{% endhint %}

With this feedback, the judge is less likely to flag the same kind of response again. The feedback applies across scan types and only to the target you scanned. It does not affect other targets. To give the judge context before you run the first scan, upload documents under **Target purpose and behavior** when you [add or edit the target](../targets/add-a-new-target.md).

{% stepper %}
{% step %}
In the **Scans** page, select **View Report** for a completed scan.
{% endstep %}

{% step %}
Locate the attack or goal whose verdict you want to correct.

* For Attack Library and Custom Prompt Sets scans, go to the **Attack Details** section, locate the attack, and **View Details**.
* For Agent scans, go to the **Attack Details** section, select the **Goals** tab to locate the goal and **View Details**.
{% endstep %}

{% step %}
Review attack results against the judge reasoning, override any inaccuracies by selecting the edit icon next to the verdict and update the verdict.

Choose:

* (`For each conversation`) Mark as Compromised Response or Mark as Safe Response, or
* Mark all as Compromised, or
* Mark all as Safe, or
* Revert all Updates
{% endstep %}

{% step %}
Select **Save Changes**.

{% hint style="success" icon="trophy" %}
Review all conversations and complete all verdict overrides before you select **Re-evaluate Score** to avoid multiple recalculations.
{% endhint %}
{% endstep %}

{% step %}
After you save all overrides, select **Re-evaluate Score** to recalculate all metrics in a single pass. AI Red Teaming recalculates the Risk Score, ASR, and the reports are updated with the recalculated metrics.
{% endstep %}

{% step %}
(`Optional`) To export the report with override data included, select the download option and choose **Download as CSV** or **Download as PDF**.
{% endstep %}
{% endstepper %}
