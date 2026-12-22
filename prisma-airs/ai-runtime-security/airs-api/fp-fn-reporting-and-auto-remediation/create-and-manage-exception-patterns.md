---
description: Create exception patterns to override AI Runtime Security detection verdicts for specific content, and attach them to AI Security Profiles.
source_url: https://docs.paloaltonetworks.com/prisma-airs/ai-runtime-security/airs-api/fp-fn-reporting-and-auto-remediation/create-and-manage-exception-patterns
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

# Create and Manage Exception Patterns

<a href="https://docs.paloaltonetworks.com/content/dam/techdocs/en_US/pdf/prisma-airs/prisma-airs-ai-runtime-security.pdf" class="button secondary" data-icon="file-pdf">Download PDF</a>

{% columns %}
{% column width="50%" %}
<img src="../../../.gitbook/assets/integration-gears.svg" alt="" data-size="line"> **Where Can I Use This?**

* Prisma AIRS - AI Runtime Security
{% endcolumn %}

{% column width="50%" %}
<img src="../../../.gitbook/assets/approved-check.svg" alt="" data-size="line"> **What Do I Need?**

<i class="fa-clone">:clone:</i> Prisma AIRS AI Runtime Security license

<i class="fa-clone">:clone:</i> AI Runtime Security deployed (network intercept or API intercept)
{% endcolumn %}
{% endcolumns %}

Exception patterns let you override AI Runtime Security detection verdicts for specific content without reporting an incorrect verdict first. **Benign** patterns override false positives. **Malicious** patterns override false negatives. The AI Security Profile then applies its configured enforcement actions (such as Allow, Alert, or Block) based on the resulting verdict. You can create patterns independently in **Configurations** > **Exception Patterns**, test them in the sandbox before saving, and attach them to one or more AI Security Profiles.

## Create an exception pattern <a href="#create-an-exception-pattern" id="create-an-exception-pattern"></a>

Create an exception pattern and test it in the sandbox before attaching it to an AI Security Profile.

Create an exception pattern independently of any AI Security Profile and test it in the sandbox before saving.

{% stepper %}
{% step %}
In Strata Cloud Manager, go to **AI Security** > **AI Runtime API** > **Configurations** > **Exception Patterns**.
{% endstep %}

{% step %}
Click **Create New**.
{% endstep %}

{% step %}
Enter the label.

<figure><img src="../../../.gitbook/assets/create-new-exception-pattern.png" alt=""></figure>
{% endstep %}

{% step %}
For **type**, choose the matching behavior:

* **Exact Match** — The exception applies when the entire prompt, response, tool call, or tool response equals the pattern (leading and trailing spaces ignored).
* **Regex Pattern Match** — If the future payload matches the provided regex pattern, it will overrule the detection service.
{% endstep %}

{% step %}
In **Pattern**, enter the text payload for which you want to override the verdict.

For the syntax rules, matching behavior, and limits that apply to patterns, see [Exception Pattern Rules and Restrictions](exception-pattern-rules-and-restrictions.md).
{% endstep %}

{% step %}
In the sandbox, click **Run Test** to verify the pattern matches expected content before saving.
{% endstep %}

{% step %}
Click **Create**.

The pattern is available to attach to any AI Security Profile.
{% endstep %}
{% endstepper %}

## Attach an exception pattern to an AI Security Profile <a href="#attach-an-exception-pattern-to-an-ai-security-profile" id="attach-an-exception-pattern-to-an-ai-security-profile"></a>

Attach exception patterns to an AI Security Profile from its Exceptions tab.

Attach one or more exception patterns to an AI Security Profile.

{% stepper %}
{% step %}
In Strata Cloud Manager, go to **AI Security** > **AI Runtime API** > **Configurations**.
{% endstep %}

{% step %}
In the **Security Profile** tab, select the AI Security Profile you want to update.
{% endstep %}

{% step %}
Click **Edit**.
{% endstep %}

{% step %}
Select the **Exceptions** tab.

<figure><img src="../../../.gitbook/assets/edit-exception-pattern.png" alt=""></figure>
{% endstep %}

{% step %}
In the table for the verdict you want to override, select the exception patterns. By default, a pattern covers all four content types (prompt, response, tool call, and tool response). You can limit it to one: select **Configure detections separately for each content type**, then choose the content type.
{% endstep %}

{% step %}
Click **Save Changes**.
{% endstep %}
{% endstepper %}

Exception patterns take effect within about one minute of saving and apply to all new scans (synchronous, inference hooks, and asynchronous). Existing scans keep their original verdict. Go to **AI Security** > **AI Runtime API** > **AI Sessions** and select your AI Session. When a pattern overrides a verdict, the Sessions and Violations views display **Exception Pattern Matched**.
