---
description: Reports for Custom Prompt Sets scans.
source_url: https://docs.paloaltonetworks.com/prisma-airs/ai-red-teaming/identify-ai-system-risks-with-ai-red-teaming/get-started-with-prisma-airs-ai-red-teaming/reports/reports-custom-prompt-sets
source_modified: Nov 10, 2026
hidden: true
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

# AI Red Teaming using Custom Prompt Sets Report

<a href="https://docs.paloaltonetworks.com/content/dam/techdocs/en_US/pdf/prisma-airs/ai-red-teaming.pdf" class="button secondary" data-icon="file-pdf">Download PDF</a>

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
