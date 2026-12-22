---
description: Reports for Attack Library scans.
source_url: https://docs.paloaltonetworks.com/prisma-airs/ai-red-teaming/identify-ai-system-risks-with-ai-red-teaming/get-started-with-prisma-airs-ai-red-teaming/reports/reports-attack-library
source_modified: Tue Nov 10 21:23:04 PST 2026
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

# AI Red Teaming using Attack Library Report

<a href="https://docs.paloaltonetworks.com/content/dam/techdocs/en_US/pdf/prisma-airs/ai-red-teaming.pdf" class="button secondary" data-icon="file-pdf">Download PDF</a>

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
