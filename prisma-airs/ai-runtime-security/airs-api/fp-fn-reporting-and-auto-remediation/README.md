---
description: Correct wrong AI Runtime Security verdicts with exception patterns to reduce false positives and false negatives without waiting for a model update.
source_url: https://docs.paloaltonetworks.com/prisma-airs/ai-runtime-security/airs-api/fp-fn-reporting-and-auto-remediation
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

# False Positive/False Negative (FP/FN) Reporting and Auto Remediation

<a href="https://docs.paloaltonetworks.com/content/dam/techdocs/en_US/pdf/prisma-airs/prisma-airs-ai-runtime-security.pdf" class="button secondary" data-icon="file-pdf">Download PDF</a>

{% columns %}
{% column width="50%" %}
<img src="../../../.gitbook/assets/integration-gears.svg" alt="" data-size="line"> **Where Can I Use This?**

* Prisma AIRS - AI Runtime Security
{% endcolumn %}

{% column width="50%" %}
<img src="../../../.gitbook/assets/approved-check.svg" alt="" data-size="line"> **What Do I Need?**

<i class="fa-clone">:clone:</i> [Prisma AIRS Licenses](../../../activation-and-onboarding/prisma-airs-licenses.md)

<i class="fa-clone">:clone:</i> AI Runtime Security deployed (network intercept or API intercept)
{% endcolumn %}
{% endcolumns %}

When a Prisma® AIRS™ detector returns a wrong verdict, you can correct it yourself without waiting for a model retrain. A false positive (FP) flags benign traffic as a threat. A false negative (FN) misses a real threat. FP/FN reporting lets you submit incorrect verdicts from the [Sessions and Violations](report-an-incorrect-verdict.md) views in Strata Cloud Manager. When you choose **Report & Create an Exception Pattern**, AI Runtime Security creates an exception pattern in the affected AI Security Profile.

[Exception patterns](create-and-manage-exception-patterns.md) are exact-match and regex pattern match rules that apply to new scans. Exception patterns override the detector's classification verdict by marking matched content as either **Benign** (created from FP reports to clear false alarms) or **Malicious** (created from FN reports to flag missed threats). The AI Security Profile then applies its configured profile action (such as Allow, Alert, or Block) based on the resulting verdict:

<table>
<thead><tr><th width="128">Pattern type</th><th width="255">Detectors</th><th width="383">Matches when</th></tr></thead>
<tbody>
<tr><td>Benign (from FP)</td><td>Prompt injection, toxic content, topic guardrails, malicious code, database security, command injection, source code, agent security</td><td>The prompt, response, tool call, or tool response equals the pattern (leading and trailing spaces ignored).</td></tr>
<tr><td>Benign (from FP)</td><td>Data Leak Detection</td><td>The payload contains the pattern and every data leak detection finding falls within the matched text.</td></tr>
<tr><td>Benign (from FP)</td><td>URL Filtering</td><td><p><strong>Host or Path Match:</strong> The URL host or path matches the pattern (for example, <code>example.com</code> matches <code>https://example.com/docs</code>, but does not match <code>example.com.evil.io</code>).</p><p><strong>Full Sentence Match:</strong> When an entire sentence is specified as the pattern, any URLs contained within that matching sentence are excluded from extraction and will not trigger a detection.</p></td></tr>
<tr><td>Malicious (from FN)</td><td>All detectors</td><td>The payload contains the pattern anywhere</td></tr>
</tbody>
</table>

You can create and test exception patterns independently in **Configurations** > **Exception Patterns** before attaching them to a specific AI Security Profile's **Exceptions** tab. Patterns apply to all scan types (synchronous, inference hooks, and asynchronous). When a pattern overrides a verdict, the Sessions and Violations views display Exception Pattern Matched.

For more information, see the following:

* [Report an Incorrect Verdict](report-an-incorrect-verdict.md)
* [Create and Manage Exception Patterns](create-and-manage-exception-patterns.md)
* [Exception Pattern Rules and Restrictions](exception-pattern-rules-and-restrictions.md)
