---
description: The AI Red Teaming partial scan reports provide you with enhanced visibility and control over your AI red teaming operations when scans encounter issues.
source_url: https://docs.paloaltonetworks.com/prisma-airs/ai-red-teaming/identify-ai-system-risks-with-ai-red-teaming/get-started-with-prisma-airs-ai-red-teaming/reports/reports-partial-scan-reports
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

# Partial Scan Reports

<a href="https://docs.paloaltonetworks.com/content/dam/techdocs/en_US/pdf/prisma-airs/ai-red-teaming.pdf" class="button secondary" data-icon="file-pdf">Download PDF</a>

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
