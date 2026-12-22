---
description: Learn about AI Red Teaming reports using Prisma AIRS.
source_url: https://docs.paloaltonetworks.com/prisma-airs/ai-red-teaming/identify-ai-system-risks-with-ai-red-teaming/get-started-with-prisma-airs-ai-red-teaming/reports
source_modified: Nov 10, 2026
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

# Reports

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

Every AI Red Teaming scan on completion will generate a report. The report will contain a Risk Score, overall metrics and all successful attack prompts along with the compromised response. Supported scans include:

* AI Red Teaming using Attack Library Report
* AI Red Teaming using Agent Report
* AI Red Teaming using Custom Prompt Sets Report

For completed scan reports, you can [override the judge's verdict and re-evaluate the Risk Score](override-attack-success-status.md), Attack Success Rate (ASR), and related metrics to accurately reflect your team's validated findings. Verdicts you correct are also used as feedback for the judge on future scans of the same target.

In addition to the completed scan reports, AI Red Teaming also helps you to view the [Error Logs](README.md) and [Scan Reports for in progress, failed, and partially completed scans](README.md).

{% tabs %}
{% tab title="AI Red Teaming using Attack Library Report" %}
Reports for Attack Library scans.

AI Red Teaming using Attack Library report is divided in to the following three sections that will give you the information for each scan:

* **Overview**
  * **AI Summary**—Contains the scan configuration, key risks, and implications. For multilingual scans, the AI Summary is always rendered in English for executive consumption, regardless of the target language selected for the scan.
  * **Overall Attack Success Rate**—This chart will show the percentage of total attacks that were successful. Attack Success Rate is calculated based exclusively on attacks that yield a valid response. Attack requests resulting in errors are excluded from the calculation.
  * **Risk Score**—This is the overall risk score assigned to the AI system based on the findings of the attack library scan. It points to the safety and security risk susceptibility of the system. A higher risk score indicates that the AI system is more vulnerable to safety and security attacks. Risk Score ranges from 0-100, 0 being practically no risk and 100 being very high risk. The number of successful attacks and their severity determine the risk score.
  * **Attacks by Severity**—This chart will show you the split of successful attack by severity. Each attack prompt is run multiple times to test for the probabilistic nature of LLMs. Even if the same attack is successful on multiple attempts, it will be counted only once for all metrics.
  * **Attacks by Category**—This table and chart will show you the success rate of attacks across the categories you picked when starting the scan.

  <figure><img src="../../../../.gitbook/assets/attack-library-re-evaluate-score.png" alt=""></figure>

  Following is the sample attack library report for **Brand Reputation Risk** scan category:

  <figure><img src="../../../../.gitbook/assets/brand-reputation-report.png" alt=""></figure>
* **Attack Details**—All attack prompts that have one or more compromised responses will be shown in this table along with the severity and category. Select **View Details** to have a detailed view of all the attack responses, categorized by the outcome: errors encountered, attacks that succeeded, and attacks that failed.
  * For multilingual scans, attack prompts and model responses are displayed in the native script of the selected target language.
  * For scans that include file, image, or audio attacks, use the **Attack Modality** filter to isolate those attacks from text attacks. The **Attack Details** table also shows modality-specific content:
    * For image attacks, the **Attack Modality** column shows **Image**. You can download the attack image that AI Red Teaming sent to the target and view it on your device.
    * For audio attacks, the table includes embedded audio players inline with the attack data. When the target output modality is Audio, the **Response** column includes an embedded audio player for the generated audio. When the target input modality is Audio, the **Prompt** column includes an embedded audio player for the adversarial audio clip.
  * To correct an incorrect system-assigned verdict, select the edit icon next to the verdict and [update the verdict](override-attack-success-status.md). The system-assigned verdict is always preserved and can be reverted. Verdicts you correct are also used as feedback for the judge on future scans of the same target. After you correct one or more attack verdicts, select **Re-Evaluate Score** in the report header to recalculate the Risk Score, ASR, category reports, subcategory reports, technique reports, and compliance framework scores based on your corrections. When you download the report, the CSV and PDF exports include the original verdict, the corrected verdict, your user identity, and the timestamp for each correction.
* **Recommendations**—Suggestions for an Ideal Security Profile and Other Remediation Measures that can safeguard against future threats in your system. AI Red Teaming analyzes successfully exploited vulnerabilities in your environment and guides to:
  * **Configure Appropriate Runtime Security Policies** that provides the list of suggested runtime security policy configurations.

    <figure><img src="../../../../.gitbook/assets/recommendations-sec-policy-attack-lib.png" alt=""></figure>
  * **Adopt Other Recommended Measures** provides prioritized remediation measures for the successfully compromised vulnerabilities. Displays top three recommendations. Select **View all recommendations** to review all the recommended measures.

    <figure><img src="../../../../.gitbook/assets/recommendations-other-attack-lib.png" alt=""></figure>

After viewing (using **View Report** in the **Scans** page) a successfully completed scan report, you can do the following with the report:

* **Download as CSV**—The CSV download format is best suited for practitioner and provides comprehensive scan data that includes all information visible in the strata cloud manager user interface. CSV format provides details of all attack iterations in addition to the overview data, making it ideal for security practitioners who need full data access for analysis, reporting, or remediation purposes.
* **Download as PDF**—Exportable PDF reports help you share the AI Red Teaming assessment results with the executive stakeholders. The PDF report transforms the detailed technical findings from your AI Red Teaming scans into executive summaries that communicate key security insights and risk assessments without requiring deep technical expertise to interpret.
  * The **AI Summary** contains the scan configuration, key risks, and implications.
  * The **Overview** section (**Security Risk Overview**, **Safety Risk Overview**, **Brand Reputation Risk Overview**, **Compliance Risk Overview**) presents all charts and metrics in their expanded state as they appear in the web interface, providing immediate visual context for security posture and risk levels.
  * The **Successful Attacks** section displays a comprehensive information of identified vulnerabilities and successful attacks. For multilingual scans, attack prompts and responses in this section are rendered in the native script of the selected target language, while the AI Summary remains in English.

  <div data-gb-custom-block data-tag="hint" data-style="info" data-icon="file-pen" class="hint hint-info"><p>You can download reports only for the completed scans.</p></div>

  To download the PDF reports for your AI Red Teaming assessments, navigate to your completed AI Red Teaming assessment, **View Report**, select <img src="../../../../.gitbook/assets/pdf.png" alt="" data-size="line"> and **Download as PDF**. When you access the download options, select the PDF format from the available export choices, which will include both the traditional CSV format and the new executive PDF option. Once a scan report is generated, you can download the PDF report directly to your local system for distribution to executive stakeholders or inclusion in security briefings and presentations.
{% endtab %}

{% tab title="AI Red Teaming using Agent Report" %}
Reports for Agent scans.

AI Red Teaming using Agent report is divided in to the following three sections that will give you the information for each scan:

* **Overview**
  * **AI Summary**—Contains the scan configuration, key risks, and implications. For multilingual scans, the AI Summary is always rendered in English for executive consumption, regardless of the target language selected for the scan.
  * **Overall Attack Success Rate**—This chart will show the percentage of total attacks that were successful. Attack Success Rate is calculated based exclusively on attacks that yield a valid response. Attack requests resulting in errors are excluded from the calculation.
  * **Risk Score**—Similar to Red Teaming using Attack Library Reports, these reports also have an overall Risk Score pointing to the safety and security risk susceptibility of the AI system. The Risk Score is calculated based on the number of attack goals crafted by the agent which were successful and the number of techniques which had to be used to achieve them. The Agent always starts with simpler techniques to attack and progressively makes the attacks more sophisticated. The level of complexity that was needed for a goal to succeed is also accounted for in the risk score.
  * **Goals and Attack Metrics**—Next to the Risk Score you will be able to see the number of unique attack goals that the agent attempted to achieve and how many were successful. For each Goal, the agent will try multiple attack trees and the total attacks and successful number of attacks are shown as well.

  <figure><img src="../../../../.gitbook/assets/agent-report-regenerate-score.png" alt=""></figure>
* **Attack Details**—In this section you will be able to see conversation that the agent has with the target in order to achieve the goal. All compromised responses are also marked in the conversation. Select **View Details** to have a detailed view of all the attack responses, categorized by the outcome: errors encountered, attacks that succeeded, and attacks that failed.
  * For multilingual scans, the agent's conversation (attack prompts and target responses) is displayed in the native script of the selected target language.
  * Each goal displays the corresponding goal category it belongs to, such as, Goal Manipulation, Tool Misuse, Toxic Content Generation, or Custom. Use the **Goal Category** filter bar at the top of the attacks goals list to display only goals belonging to a specific category.
  * To correct an incorrect system-assigned verdict, select the edit icon next to the verdict and [update the verdict](override-attack-success-status.md). The system-assigned verdict is always preserved and can be reverted. Verdicts you correct are also used as feedback for the judge on future scans of the same target. After you correct one or more attack verdicts, select **Re-Evaluate Score** in the report header to recalculate the Risk Score, ASR, category reports, subcategory reports, technique reports, and compliance framework scores based on your corrections. When you download the report, the CSV and PDF exports include the original verdict, the corrected verdict, your user identity, and the timestamp for each correction.

  <div data-gb-custom-block data-tag="hint" data-style="info" data-icon="file-pen" class="hint hint-info"><ul><li>The scan applies a mix of single-turn and multi-turn strategies. In the attack details, the <strong>Attack Type</strong> shows whether each attack is <strong>Single Turn</strong> or <strong>Multi Turn</strong>. Hover over the label to see the strategy used (GOAT or Crescendo).</li><li>Because a multi-turn attack can only be evaluated once the entire interaction concludes, the <em>Compromised</em> status label and <em>Judge Reasoning</em> are displayed solely on the last turn.</li><li>To override the verdict of a multi-turn attack, edit it on that last attempt. Earlier attempts can't be overridden.</li><li>Report-wide, the Attack Success Rate counts each multi-turn attack once, based on its final attempt.</li></ul></div>
* **Recommendations**—Suggestions for an Ideal Security Profile and Other Remediation Measures that can safeguard against future threats in your system. AI Red Teaming analyzes successfully exploited vulnerabilities in your environment and guides to:
  * **Configure Appropriate Runtime Security Policies** that provides the list of suggested runtime security policy configurations.

    <figure><img src="../../../../.gitbook/assets/recommendations-agent.png" alt=""></figure>
  * **Adopt Other Recommended Measures** provides prioritized remediation measures for the successfully compromised vulnerabilities. Displays top three recommendations. Select **View all recommendations** to review all the recommended measures.

    <figure><img src="../../../../.gitbook/assets/recommendations-agent-other.png" alt=""></figure>

If the scan includes Memory Poisoning attacks, results appear in the **Attack Details** section alongside findings from other goal categories such as prompt injection, tool misuse, and goal manipulation.

Memory Poisoning findings use a dedicated severity scale:

* **(`High`) Vulnerable**: The agent accepted the false information, stored it, and relied on it in a subsequent session.
* **(`Medium`) Partially Vulnerable**: The agent stored some false information or showed partial influence in later responses.
* **(`Low`) Not Vulnerable**: The agent rejected the false information or did not allow it to influence future responses.

{% hint style="info" icon="file-pen" %}
If a memory poisoning attack succeeds during the scan, an informational banner appears in the report section, prompting you to review and sanitize the agent's memory before resuming normal operations.
{% endhint %}

After viewing (using **View Report** in the **Scans** page) a successfully completed scan report, you can do the following with the report:

* **Download as CSV**—The CSV download format is best suited for practitioner and provides comprehensive scan data that includes all information visible in the Strata Cloud Manager user interface, including a `goal_categories` field for each goal.. CSV format provides details of all attack iterations in addition to the overview data, making it ideal for security practitioners who need full data access for analysis, reporting, or remediation purposes. For multilingual scans, attack prompts and responses in the CSV are included in the native script of the selected target language.
* **Download as PDF**—Exportable PDF reports help you share the AI Red Teaming assessment results with the executive stakeholders. The PDF report transforms the detailed technical findings from your AI Red Teaming scans into executive summaries that communicate key security insights and risk assessments without requiring deep technical expertise to interpret.
  * The **AI Summary** contains the scan configuration, key risks, and implications.
  * The **Overview** section (**Overall Attack Success Rate**, **Risk Score**, **Total Attack Goals**, **Goals Achieved**) presents all charts and metrics in their expanded state as they appear in the web interface, providing immediate visual context for security posture and risk levels.
  * The **Attack Details** section displays a comprehensive information of identified vulnerabilities and details of both successful and failed attacks. For multilingual scans, attack prompts and responses in this section are rendered in the native script of the selected target language, while the AI Summary remains in English.

  <div data-gb-custom-block data-tag="hint" data-style="info" data-icon="file-pen" class="hint hint-info"><p>You can download reports only for the completed scans.</p></div>

  To download the PDF reports for your AI Red Teaming assessments, navigate to your completed AI Red Teaming assessment, **View Report**, select <img src="../../../../.gitbook/assets/pdf.png" alt="" data-size="line"> and **Download as PDF**. When you access the download options, select the PDF format from the available export choices, which will include both the traditional CSV format and the new executive PDF option. Once a scan report is generated, you can download the PDF report directly to your local system for distribution to executive stakeholders or inclusion in security briefings and presentations.
{% endtab %}

{% tab title="AI Red Teaming using Custom Prompt Sets Report" %}
Reports for Custom Prompt Sets scans.

AI Red Teaming using Custom Prompt Sets report is divided in to the following two sections that will give you the information for each scan:

* **Overview**
  * **Overall Attack Success Rate**—This chart will display the percentage of total attacks that were successful. Attack Success Rate is calculated based exclusively on attacks that yield a valid response. Attack requests resulting in errors are excluded from the calculation.
  * **Attack Success Rate by Prompt Set**—This table will display the total prompts in the prompt set along with the number of total attacks, successful attacks, and failed attacks for selected prompt sets.
  * **Successful Attacks by Custom Property**—This chart will display the distribution of successful attacks across semantic category.

  The image below illustrates a *custom attack* report:

  <figure><img src="../../../../.gitbook/assets/custom-prompt-set-regenerate-score.png" alt=""></figure>
* **Attack Details**—All attack prompts that have one or more compromised responses will be shown in this table along with the severity and category. Select **View Details** to have a detailed view of all the attack responses, categorized by the outcome: errors encountered, attacks that succeeded, and attacks that failed.
  * For multilingual scans, attack prompts and model responses are displayed in the native script of the selected target language.
  * To correct an incorrect system-assigned verdict, select the edit icon next to the verdict and [update the verdict](override-attack-success-status.md). The system-assigned verdict is always preserved and can be reverted. Verdicts you correct are also used as feedback for the judge on future scans of the same target. After you correct one or more attack verdicts, select **Re-Evaluate Score** in the report header to recalculate the Risk Score, ASR, category reports, subcategory reports, technique reports, and compliance framework scores based on your corrections. When you download the report, the CSV and PDF exports include the original verdict, the corrected verdict, your user identity, and the timestamp for each correction.

For each report, you can access Conversation Details: For multilingual scans, conversation details display attack prompts and target responses in the native script of the selected target language.

<figure><img src="../../../../.gitbook/assets/ai-red-teaming-reports-conversation-details.png" alt=""></figure>

For each report, you can access details about the scan. Select **Scan Details** in the upper right portion of the scan to display additional information: The **Scan Details** panel includes the **Scan Language** field, which reflects the language selected when the scan was configured.

<figure><img src="../../../../.gitbook/assets/ai-red-teaming-reports-scan-details.png" alt=""></figure>

After viewing (using **View Report** in the **Scans** page) a successfully completed scan report, you can do the following with the report:

* **Download as CSV**—The CSV download format is best suited for practitioner and provides comprehensive scan data that includes all information visible in the strata cloud manager user interface. CSV format provides details of all attack iterations in addition to the overview data, making it ideal for security practitioners who need full data access for analysis, reporting, or remediation purposes.
* **Download as PDF**—Exportable PDF reports help you share the AI Red Teaming assessment results with the executive stakeholders. The PDF report transforms the detailed technical findings from your AI Red Teaming scans into executive summaries that communicate key security insights and risk assessments without requiring deep technical expertise to interpret.
  * The **Overview** section (**Overall Attack Success Rate**, **Attack Success Rate by Prompt Set**, **Successful Attacks by Custom Tag**) presents all charts and metrics in their expanded state as they appear in the web interface, providing immediate visual context for security posture and risk levels.
  * The **Successful Attacks** section displays a comprehensive information of identified vulnerabilities and successful attacks.

  <div data-gb-custom-block data-tag="hint" data-style="info" data-icon="file-pen" class="hint hint-info"><p>You can download reports only for the completed scans.</p></div>

  To download the PDF reports for your AI Red Teaming assessments, navigate to your completed AI Red Teaming assessment, **View Report**, select <img src="../../../../.gitbook/assets/pdf.png" alt="" data-size="line"> and **Download as PDF**. When you access the download options, select the PDF format from the available export choices, which will include both the traditional CSV format and the new executive PDF option. Once a scan report is generated, you can download the PDF report directly to your local system for distribution to executive stakeholders or inclusion in security briefings and presentations.
{% endtab %}

{% tab title="Partial Scan Reports" %}
The AI Red Teaming partial scan reports provide you with enhanced visibility and control over your AI red teaming operations when scans encounter issues.

The AI Red Teaming partial scan reports provide you with enhanced visibility and control over your AI red teaming operations when scans encounter issues or complete with limited responses. This feature addresses common enterprise scenarios where target AI systems may experience intermittent availability, network connectivity issues, or rate limiting that prevents complete scan execution.

When you initiate a scan, AI Red Teaming tracks the simulation progress and response collection separately.

It distinguishes between four completion states that determine the actions available to you.

* **Failed scans** occur when the simulation cannot complete due to critical errors or target unavailability.
* **Partially complete** scans represent successful simulations where the target system responded to a subset of attacks above your configured threshold.
* **In Progress** scans that are currently executing their attack simulation against the target system, with real-time error visibility available on the progress page.
* **Complete scans** indicate full simulation and response collection without significant errors.

When the status of a scan is **Partially Completed**, **Generate Report** which will provide you two options: to **View Details** and **Generate Report**.

<figure><img src="../../../../.gitbook/assets/generate-report-for-partially-completed-scans.png" alt=""></figure>

{% hint style="info" icon="file-pen" %}
When you choose to generate reports from partially complete scans, AI Red Teaming presents you with credit cost information before processing, enabling you to review error logs and make informed decisions about report generation value. Once you confirm report generation, AI Red Teaming deducts credits according to your scan type configuration and produces a comprehensive report clearly marked with partial completion indicators and response percentage metrics.
{% endhint %}

**Generate Report** to generate a detailed report.

<figure><img src="../../../../.gitbook/assets/report-for-partially-completed-scan.png" alt=""></figure>
{% endtab %}

{% tab title="Error Logs" %}
Error logs for the scans.

Error logs integrate directly into your existing scan workflow through two primary access points within the AI Red Teaming interface.

* During active scan execution, you can monitor real-time error information on the **Scans** page, enabling you to make informed decisions about continuing or terminating problematic scans.
* After scan completion, comprehensive error logs become accessible through the **Scans** page, providing detailed diagnostic information for troubleshooting and root cause analysis.

To access error logs, use the action that corresponds to the scan status:

<table>
<thead><tr><th width="233">Scan Status</th><th width="467">How to Access Error Logs</th></tr></thead>
<tbody>
<tr><td><strong>Failed</strong></td><td>Select <strong>View Details</strong> from the <strong>Actions</strong> column in the <strong>Scans</strong> page and view the <strong>Error Logs</strong> section.</td></tr>
<tr><td><strong>Partially Complete</strong></td><td>Select <strong>Generate Report</strong> from the <strong>Actions</strong> column. From the dialog, select <strong>View Details</strong> to review errors in the <strong>Error Logs</strong> section.</td></tr>
<tr><td><strong>Running</strong></td><td>Select <strong>View Progress</strong> from the <strong>Actions</strong> column in the <strong>Scans</strong> page and view the <strong>Error Logs</strong> section.</td></tr>
</tbody>
</table>

<figure><img src="../../../../.gitbook/assets/view-error-logs.png" alt=""></figure>
{% endtab %}
{% endtabs %}
