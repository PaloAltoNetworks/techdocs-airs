---
description: Learn which features are support in which regions for Prisma AIRS.
source_url: https://docs.paloaltonetworks.com/prisma-airs/ai-runtime-security/airs-api/prisma-airs-supported-regions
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

# Prisma AIRS API Intercept Supported Regions

<a href="https://docs.paloaltonetworks.com/content/dam/techdocs/en_US/pdf/prisma-airs/prisma-airs-ai-runtime-security.pdf" class="button secondary" data-icon="file-pdf">Download PDF</a>

{% columns %}
{% column width="50%" %}
<img src="../../.gitbook/assets/integration-gears.svg" alt="" data-size="line"> **Where Can I Use This?**

* Prisma AIRS API Intercept
{% endcolumn %}

{% column width="50%" %}
<img src="../../.gitbook/assets/approved-check.svg" alt="" data-size="line"> **What Do I Need?**

<i class="fa-clone">:clone:</i> [Prisma AIRS Licenses](../../activation-and-onboarding/prisma-airs-licenses.md)
{% endcolumn %}
{% endcolumns %}

Review the following table to learn which features are supported in which regions Prisma AIRS AI Runtime Firewall and API Intercept.

{% hint style="success" icon="lightbulb" %}
When creating a deployment profile, you can select your preferred region. This choice determines the underlying region for data processing and storage.
{% endhint %}

<table>
<thead><tr><th>Feature</th><th>Americas</th><th>EU-Germany</th><th>India</th><th>Singapore</th><th>Japan Currently supported in AI Runtime API.</th><th>Netherlands</th><th>UK</th><th>FedRAMP Moderate</th></tr></thead>
<tbody>
<tr><td><p><strong>Strata Cloud Manager</strong></p></td><td><p>✔</p></td><td><p>✔</p></td><td><p>✔</p></td><td><p>✔</p></td><td><p>✔</p></td><td><p>✔</p></td><td><p>✔</p></td><td><p>✔</p></td></tr>
<tr><td><p><strong>Strata Logging Service</strong></p></td><td><p>✔</p></td><td><p>✔</p></td><td><p>✔</p></td><td><p>✔</p></td><td><p>✔</p></td><td><p>✔</p></td><td><p>—</p></td><td><p>✔</p></td></tr>
<tr><td><p><strong>Hub</strong></p></td><td><p>Global</p></td><td><p>Global</p></td><td><p>Global</p></td><td><p>Global</p></td><td><p>Global</p></td><td><p>Global</p></td><td><p>Global</p></td><td><p>Global</p></td></tr>
<tr><td><p><strong>DLP</strong></p></td><td><p>✔</p></td><td><p>✔</p></td><td><p>✔</p></td><td><p>✔</p></td><td><p>✔</p></td><td><p>✔</p></td><td><p>✔</p></td><td><p>✔</p></td></tr>
<tr><td><p><strong>Malicious Code Detection</strong></p></td><td><p>✔</p></td><td><p>✔</p></td><td><p>✔</p></td><td><p>✔</p></td><td><p>✔</p></td><td><p>✔</p></td><td><p>✔</p></td><td><p>✔</p></td></tr>
<tr><td><p><strong>URL Filtering</strong></p></td><td><p>✔</p></td><td><p>✔</p><p><i class="fa-file-pen">:file-pen:</i> Out-of-region support; extracted URLs sent to Netherlands for URL category detection.</p></td><td><p>✔</p><p><i class="fa-file-pen">:file-pen:</i> Out-of-region support; extracted URLs sent to Singapore for URL category detection.</p></td><td><p>✔</p></td><td><p>✔</p><p><i class="fa-file-pen">:file-pen:</i> Out-of-region support; extracted URLs sent to Singapore for URL category detection.</p></td><td><p>✔</p></td><td><p>✔</p></td><td><p>✔</p><p><i class="fa-file-pen">:file-pen:</i> Out-of-boundary support; extracted URLs are sent outside the FedRAMP Moderate boundary for URL category detection.</p></td></tr>
<tr><td><p><strong>Prompt Injection</strong></p></td><td><p>✔</p></td><td><p>✔</p></td><td><p>✔</p></td><td><p>✔</p></td><td><p>✔</p></td><td><p>✔</p></td><td><p>✔</p></td><td><p>✔</p></td></tr>
<tr><td><p><strong>Harmful Content (Toxic)</strong></p></td><td><p>✔</p></td><td><p>✔</p></td><td><p>✔</p></td><td><p>✔</p></td><td><p>✔</p></td><td><p>✔</p></td><td><p>✔</p></td><td><p>✔</p></td></tr>
<tr><td><p><strong>Contextual Grounding</strong></p></td><td><p>✔</p><p><i class="fa-file-pen">:file-pen:</i> Only supported on API Intercept.</p></td><td><p>✔</p><p><i class="fa-file-pen">:file-pen:</i> For API Intercept, out of region supported via Netherlands.</p></td><td><p>✔</p><p><i class="fa-file-pen">:file-pen:</i> For API Intercept, out of region supported via Singapore.</p></td><td><p>✔</p><p><i class="fa-file-pen">:file-pen:</i> Only supported on API Intercept.</p></td><td><p>✔</p><p><i class="fa-file-pen">:file-pen:</i> Only supported on API Intercept.</p></td><td><p>✔</p><p><i class="fa-file-pen">:file-pen:</i> Only supported on API Intercept.</p></td><td><p>✔</p><p><i class="fa-file-pen">:file-pen:</i> Only supported on API Intercept.</p></td><td><p>✔</p><p><i class="fa-file-pen">:file-pen:</i> Only supported on API Intercept.</p></td></tr>
<tr><td><p><strong>Database Security</strong></p></td><td><p>✔</p></td><td><p>✔</p></td><td><p>✔</p></td><td><p>✔</p></td><td><p>✔</p></td><td><p>✔</p></td><td><p>✔</p></td><td><p>✔</p></td></tr>
<tr><td><p><strong>Topic Guardrails</strong></p></td><td><p>✔</p><p><i class="fa-file-pen">:file-pen:</i> Only supported on API Intercept.</p></td><td><p>✔</p><p><i class="fa-file-pen">:file-pen:</i> Only supported on API Intercept.</p></td><td><p>✔</p><p><i class="fa-file-pen">:file-pen:</i> Only supported on API Intercept.</p></td><td><p>✔</p><p><i class="fa-file-pen">:file-pen:</i> Only supported on API Intercept.</p></td><td><p>✔</p><p><i class="fa-file-pen">:file-pen:</i> Only supported on API Intercept.</p></td><td><p>✔</p><p><i class="fa-file-pen">:file-pen:</i> Only supported on API Intercept.</p></td><td><p>✔</p><p><i class="fa-file-pen">:file-pen:</i> Only supported on API Intercept.</p></td><td><p>✔</p><p><i class="fa-file-pen">:file-pen:</i> Only supported on API Intercept.</p></td></tr>
</tbody>
</table>
