---
description: Prompt Injection Detection in Prisma AIRS lets you set independent actions and severities for six prompt injection sub-categories in an AI Security Profile.
source_url: https://docs.paloaltonetworks.com/prisma-airs/ai-runtime-security/airs-api/prompt-injection-multi-category-configurability
source_modified: Nov 20, 2026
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

# Prompt Injection Multi-Category Configurability

<a href="https://docs.paloaltonetworks.com/content/dam/techdocs/en_US/pdf/prisma-airs/prisma-airs-ai-runtime-security.pdf" class="button secondary" data-icon="file-pdf">Download PDF</a>

{% columns %}
{% column width="50%" %}
<img src="../../.gitbook/assets/integration-gears.svg" alt="" data-size="line"> **Where Can I Use This?**

* Prisma AIRS, AI Runtime Security (API intercept)
{% endcolumn %}

{% column width="50%" %}
<img src="../../.gitbook/assets/approved-check.svg" alt="" data-size="line"> **What Do I Need?**

<i class="fa-clone">:clone:</i> Prisma AIRS license

<i class="fa-clone">:clone:</i> AI Runtime Security API intercept deployment
{% endcolumn %}
{% endcolumns %}

## Overview

In Prisma® AIRS™ AI Runtime Security, multi-category configurability lets you control how each type of prompt injection attack is handled within AI Security Profiles. Instead of applying a uniform policy across all prompt injection vectors, you can tailor security actions (Allow, Alert, or Block) and assign specific alert severities (Low, Medium, High, Critical) across six distinct attack sub-categories.

* **Allow**: Permits traffic to pass without recording a security violation.
* **Alert**: Permits traffic to pass while recording a violation and generating a log at the configured severity, enabling teams to monitor attack patterns without disrupting legitimate traffic.
* **Block**: Terminates the request and logs a violation.

When enabling **Prompt Injection Detection** within an AI Security Profile, you can select between two configuration modes:

* **Standard**: Applies a uniform action (Alert or Block) and severity across all prompt injection attack sub-categories.
* **Custom**: Enables category-level granularity, allowing you to define discrete actions (Allow, Alert, or Block) and severity ratings independently for each sub-category.

## Configure Prompt Injection Multi-Category <a href="#configure-prompt-injection-multi-category" id="configure-prompt-injection-multi-category"></a>

Configure independent actions and severities for each prompt injection sub-category in an AI Security Profile.

Configure granular actions and alert severities for individual prompt injection attack categories in an AI Security Profile.

{% stepper %}
{% step %}
In Strata Cloud Manager, go to **AI Security** > **AI Runtime API** > **Configurations**.
{% endstep %}

{% step %}
Click **Create New** (or select an existing profile and click the **Edit** pencil icon).
{% endstep %}

{% step %}
Under **AI Security**, toggle **Prompt Injection Detection** to **Enabled**.

<figure><img src="../../.gitbook/assets/prompt-injection-standard.png" alt=""></figure>
{% endstep %}

{% step %}
Select **Custom** to reveal the category configuration table.

<figure><img src="../../.gitbook/assets/prompt-injection-alert.png" alt=""></figure>
{% endstep %}

{% step %}
For each attack sub-category, configure:

1. **Action**: Choose one of the following:
   * **Allow**: Permit traffic without logging a violation.
   * **Alert**: Permit traffic to pass while recording a violation and generating an alert.
   * **Block**: Intercept and terminate the request.
2. **Severity**: Set the log severity (Low, Medium, High, or Critical). The severity applies to Alert and Block actions only.

   <div data-gb-custom-block data-tag="hint" data-style="info" data-icon="file-pen" class="hint hint-info"><p>If multiple categories are detected in a single request, the most restrictive action takes precedence (Block &gt; Alert &gt; Allow), and the reported severity corresponds to the highest severity among the triggered categories for that action.</p></div>
{% endstep %}

{% step %}
Click **Create** or **Save Changes**.
{% endstep %}
{% endstepper %}

Upon saving, the AI Security Profile overview reflects custom enforcement status displaying the detector as Prompt Injection Detection (Custom) and lists the exact action and severity mapping applied per sub-category.

{% hint style="info" icon="file-pen" %}
If a prompt injection is detected, the detected sub-categories will be present in the scan API response.
{% endhint %}
