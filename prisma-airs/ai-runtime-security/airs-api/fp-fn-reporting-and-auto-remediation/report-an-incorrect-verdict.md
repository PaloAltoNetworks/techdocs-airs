---
description: Report a false positive or false negative verdict from the Violations or Sessions view.
source_url: https://docs.paloaltonetworks.com/prisma-airs/ai-runtime-security/airs-api/fp-fn-reporting-and-auto-remediation/report-an-incorrect-verdict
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

# Report an Incorrect Verdict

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

When AI Runtime Security returns a wrong verdict, you can report it as a false positive (FP) — where the detector flagged benign content as a threat — or a false negative (FN) — where the detector missed a real threat. Reporting a verdict doesn't change existing scan results. To also correct future verdicts, choose **Report & Create an Exception Pattern** to add an exception pattern to the AI Security Profile that triggered the detection.

Reporting is evaluated per individual detection service. You can submit reports only for detection services that are currently enabled in the associated AI Security Profile (disabled services do not return verdicts and cannot be reported).

## Report from the Violations view <a href="#report-from-violations-view" id="report-from-violations-view"></a>

Report a false positive or false negative verdict for a detection service from the Violations view.

You can report:

* A false positive (FP) for an enabled detection service that returned a Malicious verdict.
* A false negative (FN) for an enabled detection service that returned a Benign verdict.

{% stepper %}
{% step %}
In Strata Cloud Manager, select **AI Security** > **AI Runtime API** > **API Violations**.
{% endstep %}

{% step %}
Next to the detection service, select a reporting action:

* **Report Only**: Submits feedback on the verdict without modifying future behavior. A description is optional. Click **Submit**.

  <figure><img src="../../../.gitbook/assets/report-false-verdict.png" alt=""></figure>
* **Report & Create an Exception Pattern**: Submits feedback and opens the workflow to create an exception pattern that overrides future verdicts.

  <figure><img src="../../../.gitbook/assets/report-false-verdict-secondoption.png" alt=""></figure>
{% endstep %}

{% step %}
When selecting **Report & Create an Exception Pattern**:

1. **Description**: Explain why the verdict is incorrect. Optional, but recommended to help others tell patterns apart.
2. **Type**: Select **Exact Match** or **Regex Pattern Match**.
3. **Pattern**: Review and adjust the mandatory Pattern field to ensure it accurately matches the intended content.
4. **Run Test**: Click **Run Test** to validate the pattern against the payload. The match result must turn green before you can proceed; the Submit button remains disabled until a successful test match is confirmed.
{% endstep %}

{% step %}
Click **Submit & Create Exception Pattern** to save the exception pattern to the associated AI Security Profile.
{% endstep %}
{% endstepper %}

## Report from the Sessions view <a href="#report-from-sessions-view" id="report-from-sessions-view"></a>

Report a false positive or false negative verdict for a detection service from the Sessions view.

The report type is determined automatically based on the service verdict:

* A False Positive (FP) is automatically assigned when reporting a service that returned a Malicious verdict.
* A False Negative (FN) is automatically assigned when reporting a service that returned a Benign verdict.

{% stepper %}
{% step %}
In Strata Cloud Manager, select **AI Security** > **AI Runtime API** > **AI Sessions**.
{% endstep %}

{% step %}
Select and click the session you want to review to open the details flyout.
{% endstep %}

{% step %}
Locate the specific detection service you want to report and click the flag icon.
{% endstep %}

{% step %}
Select your reporting action:

* **Report Only**: Click **Submit** to submit feedback on the verdict without creating an override rule. This action does not alter any scan results.
* **Report & Create an Exception Pattern**: Submits feedback and creates an exception rule associated with the current AI Security Profile to override future scan verdicts. (Existing scan results remain unchanged.)
{% endstep %}

{% step %}
When selecting **Report & Create an Exception Pattern**:

1. **Payload storage consent (FN only)**: For false negative reports, confirm consent to store the payload. By default, benign payloads are retained for only 14 days; granting consent keeps the payload available so you can review or update the rule later.
2. **Type**: Select **Exact Match** or **Regex Pattern Match**.
3. **Pattern**: Verify the pre-filled pattern and edit it if needed. Required.
4. **Run Test**: Click **Run Test** to validate the pattern against the payload. The pattern must match. Submit stays disabled until it does.
5. **Description**: Explain why the verdict is incorrect. Optional, but recommended to help others tell patterns apart.
{% endstep %}

{% step %}
Click **Submit & Create Exception Pattern** to create the exception rule and attach it to the current AI Security Profile.
{% endstep %}
{% endstepper %}
