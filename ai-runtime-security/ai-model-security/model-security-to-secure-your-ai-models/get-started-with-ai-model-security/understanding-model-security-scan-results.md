---
description: Learn to interpret Prisma AIRS security scan results via SDK or web interface. Red shields indicate blocked models, green shields show allowed models.
source_url: https://docs.paloaltonetworks.com/ai-runtime-security/ai-model-security/model-security-to-secure-your-ai-models/get-started-with-ai-model-security/understanding-model-security-scan-results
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

# Understanding Model Security Scan Results

<a href="https://docs.paloaltonetworks.com/content/dam/techdocs/en_US/pdf/ai-runtime-security/ai-model-security.pdf" class="button secondary" data-icon="file-pdf">Download PDF</a>

{% columns %}
{% column width="50%" %}
<img src="../../../.gitbook/assets/integration-gears.svg" alt="" data-size="line"> **Where Can I Use This?**

* Prisma AIRS (Model Security)
{% endcolumn %}

{% column width="50%" %}
<img src="../../../.gitbook/assets/approved-check.svg" alt="" data-size="line"> **What Do I Need?**

<i class="fa-clone">:clone:</i> Prisma AIRS Model Security License
{% endcolumn %}
{% endcolumns %}

Once a scan finishes, you can retrieve the results through either the SDK or the Strata Cloud Manager web interface. The primary check involves determining whether your scanned model is permitted or restricted.

Execute the following command to retrieve the scan result using the SDK:

{% code overflow="wrap" %}
```
scan_result.eval_outcome
```
{% endcode %}

To view the scan results in the Strata Cloud Manager, navigate to **AI Security** > **AI Model Security** > **Scans** and locate your recently scanned model.

<figure><img src="../../../.gitbook/assets/scan-result-sample.png" alt=""></figure>

A red shield <img src="../../../.gitbook/assets/blocked.png" alt="" data-size="line"> indicates the model was blocked, while a green shield <img src="../../../.gitbook/assets/allowed.png" alt="" data-size="line"> shows the model is allowed.

Select the **Scan Request ID** to open a detailed flyover with comprehensive scan information:

<figure><img src="../../../.gitbook/assets/scan-result-blocked-sample.png" alt=""></figure>

This example shows a result of a scan that is blocked due to failure in compliance to the rules: the use of non-approved file formats and detection of code execution in `unsafe_model.pkl` that runs during model loading, indicating a potential deserialization attack.

To view the complete JSON response that your SDK would receive, select **JSON**:

<figure><img src="../../../.gitbook/assets/sample-scan-result-json.png" alt=""></figure>
