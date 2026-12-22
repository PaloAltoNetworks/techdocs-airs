---
description: Enabling AI security policies can add latency to AI traffic. The latency impact depends on the security features enabled, including App-ID, decryption, and AI security policies.
source_url: https://docs.paloaltonetworks.com/prisma-airs/ai-runtime-security/airs-vm-firewall/ai-security-policy-latency-impact
source_modified: Fri Nov 20 09:12:20 PST 2026
pan_tags:
  - pan:productcategory/prisma-airs
  - pan:informationtype/ai-runtime-security
  - pan:book-type/panw-blue-theme
tags:
  - productcategory-prisma-airs
  - informationtype-ai-runtime-security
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

# AI Security Policy Latency Impact

<a href="https://docs.paloaltonetworks.com/content/dam/techdocs/en_US/pdf/prisma-airs/prisma-airs-ai-runtime-security.pdf" class="button secondary" data-icon="file-pdf">Download PDF</a>

{% columns %}
{% column width="50%" %}
<img src="../../.gitbook/assets/integration-gears.svg" alt="" data-size="line"> **Where Can I Use This?**

* Prisma AIRS AI Runtime: Network intercept
{% endcolumn %}

{% column width="50%" %}
<img src="../../.gitbook/assets/approved-check.svg" alt="" data-size="line"> **What Do I Need?**

<i class="fa-clone">:clone:</i> [Prisma AIRS Licenses](../prisma-airs-licenses.md)
{% endcolumn %}
{% endcolumns %}

Enabling AI security policies can add latency to AI traffic. The latency impact depends on the security features enabled, including App-ID, decryption, and AI security policies.

In testing with PAN-OS 12.2.2 and the Claude 4.5 Haiku model, enabling an AI security policy with prompt injection, Toxic Content, and DLP inspection added approximately 700 ms of average latency compared with an App-ID and decryption-only baseline.

Benchmarking utilized 10,000 benign English text prompts averaging 92 characters (\~23 tokens and a \~277-byte HTTP request body) across five functional categories: text generation, summarization, Q&A, classification, and conversational interactions. Responses averaged \~2.2 KB.

Use these results as a reference when evaluating the performance impact of AI inspection in your environment.
