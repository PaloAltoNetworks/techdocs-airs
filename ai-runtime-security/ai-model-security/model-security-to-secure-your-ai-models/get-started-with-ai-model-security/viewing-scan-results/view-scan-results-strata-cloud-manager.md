---
description: Scan provide immediate results with options to retrieve detailed findings later using scan ID, view scan history, and access enhanced analysis through the Strata Cloud Manager.
source_url: https://docs.paloaltonetworks.com/ai-runtime-security/ai-model-security/model-security-to-secure-your-ai-models/get-started-with-ai-model-security/viewing-scan-results/view-scan-results-strata-cloud-manager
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

# Strata Cloud Manager

<a href="https://docs.paloaltonetworks.com/content/dam/techdocs/en_US/pdf/ai-runtime-security/ai-model-security.pdf" class="button secondary" data-icon="file-pdf">Download PDF</a>

Although the CLI delivers complete results, the AI Model Security web interface provides additional tools for analyzing scan findings.

1. Log in to [Strata Cloud Manager](https://stratacloudmanager.paloaltonetworks.com/).
2. Navigate to the **AI Security** > **AI Model Security** > **Scans**.

   <figure><img src="../../../../.gitbook/assets/scan-main-page.png" alt=""></figure>
3. Locate your scan by ID or filter the scan list. Review detailed findings for each rule evaluation. Export results or share them with your team.

   Following is an example scan result that is **Allowed**. After locating the specific scan, select **Overview** to review the evaluation details.

   <figure><img src="../../../../.gitbook/assets/scan-outcome-allowed.png" alt=""></figure>

   Following is an example scan result that is **Blocked**. After locating the specific scan, select **Overview** to review the evaluation details.

   <figure><img src="../../../../.gitbook/assets/scan-outcome-blocked.png" alt=""></figure>

   Select **Files** to review the complete file structure of the model that was scanned, including file-level violation detail.

   <figure><img src="../../../../.gitbook/assets/scan-file-level-violation-details.png" alt=""></figure>

   Select **JSON** of the specific Scan, to review the details of the scan, its violations (if any), and rule evaluations and get instructions for retrieving that JSON locally.

   <figure><img src="../../../../.gitbook/assets/scan-outcome-blocked-json.png" alt=""></figure>

The Strata Cloud Manager displays rule violations visually, identifies the specific files or model components that caused findings, and offers remediation guidance.
