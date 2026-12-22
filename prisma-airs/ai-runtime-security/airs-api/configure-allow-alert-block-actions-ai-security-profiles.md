---
description: AI Security Profile detectors in Prisma AIRS support Allow, Alert, and Block actions, including multi-category controls for Prompt Injection Detection, so you can block threats, monitor detections without blocking traffic, and distinguish alerted scans from blocked scans.
source_url: https://docs.paloaltonetworks.com/prisma-airs/ai-runtime-security/airs-api/configure-allow-alert-block-actions-ai-security-profiles
source_modified: Nov 20, 2026
pan_tags:
  - pan:productcategory/prisma-airs
  - pan:book-type/panw-blue-theme
tags:
  - productcategory-prisma-airs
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

# Allow, Alert, and Block Actions for AI Security Profile Detectors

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

In Prisma® AIRS™ AI Runtime Security, AI Security Profiles standardize detector behavior into three actions:

* **Allow:** Permits traffic to pass without recording a security violation. Log severity is not applicable (N/A), and the scan verdict returns as benign.
* **Alert:** Permits traffic to pass while recording a violation and generating a log at the configured severity. The scan response returns action: allow with verdict: malicious (category: malicious), enabling you to validate new policies and monitor threats in production without disrupting legitimate traffic.
* **Block:** Intercepts and stops the request, records a violation at the configured severity, and returns action: block with verdict: malicious (category: malicious).

Action availability varies depending on the detector type. While **Alert** is supported across all detectors (except **Latency**), the full set of actions (**Allow**, **Alert**, and **Block**) is available only for **Prompt Injection** (Custom mode, per sub-category), **Database Security**, **Toxic Content**, **Custom Topic Guardrails**, and **Malicious URL** (Advanced). All other detectors support **Alert** and **Block** actions only.

**Prompt Injection Detection** also supports multi-category configurability, allowing you to switch between **Standard** mode (uniform **Alert** or **Block** action across all injection vectors) and **Custom** mode (independent **Allow**, **Alert**, or **Block** actions and severities across six distinct prompt injection sub-categories).

{% hint style="info" icon="file-pen" %}
**Note:** Existing profiles continue operating without interruption. For existing profiles configured with **Allow** on detectors where **Allow** previously generated a violation (such as Sensitive Data Detection or Malicious Code Detection), Strata Cloud Manager automatically updates the label to **Alert**.
{% endhint %}

To prevent an enabled detector from being silently neutralized, Strata Cloud Manager displays an inline validation warning *"Allowing all actions effectively disables this detection. Please update your configuration."* and disables the **Create** or **Save Changes** button if every category, confidence level, or operation is set to **Allow**.

## Configure Detector Actions in an AI Security Profile <a href="#configure-detector-actions-ai-security-profile" id="configure-detector-actions-ai-security-profile"></a>

Create or update an AI Security Profile with Allow, Alert, and Block actions for its detectors.

Create or update an AI Security Profile with Allow, Alert, and Block actions for its detectors.

{% stepper %}
{% step %}
In Strata Cloud Manager, go to **AI Security** > **AI Runtime API** > **Configurations**.
{% endstep %}

{% step %}
Click **+ Create New** to create a profile, or select an existing profile and click **Edit** (or click the **Edit** pencil icon in the Actions column).
{% endstep %}

{% step %}
Enter a **Name** for the profile.
{% endstep %}

{% step %}
Under the **AI Security** tab, toggle **Enabled** on for the required detectors and configure their actions:

1. **Prompt Injection Detection:** Select **Standard** (**Alert** or **Block**) or **Custom** to reveal the six-category configuration table, where you can assign **Allow**, **Alert**, or **Block** and a log severity (**Low**, **Medium**, **High**, or **Critical**) to each sub-category.

   Selecting **Allow** automatically sets that row's **Severity** to **N/A**.

   At least one category must be set to **Alert** or **Block**. If all six categories are set to **Allow**, the UI displays the error *"Allowing all actions effectively disables this detection. Please update your configuration."* and disables the **Create** button.

   <figure><img src="../../.gitbook/assets/prompt-injection-alert-2.png" alt=""></figure>
2. **Malicious URL Detection:** Choose **Basic** (**Alert** or **Block**) or **Advanced** (set the default action to **Allow**, **Alert**, or **Block**, and click **+** under **URL Security Exceptions** to add category exceptions with a different action).

   <figure><img src="../../.gitbook/assets/malicious-url-detection.png" alt=""></figure>
3. **Sensitive Data Detection:** Choose **Basic** or **Advanced** and select **Alert** or **Block**.

   <figure><img src="../../.gitbook/assets/sensitive-data-detection.png" alt=""></figure>
4. **Database Security Detection:** Configure **Allow**, **Alert**, or **Block** individually for **Create**, **Read**, **Update**, and **Delete**.
5. **Malicious Code Detection**, **Source Code Detection**, and **AI Agent Protection:** Select **Alert** or **Block** and choose a severity (**Low**, **Medium**, **High**, or **Critical**).

   <div data-gb-custom-block data-tag="hint" data-style="info" data-icon="file-pen" class="hint hint-info"><p>The <strong>severity</strong> applies to Alert and Block actions only.</p></div>
{% endstep %}

{% step %}
Select the **Content and Brand Safety** tab and configure the required detectors:

1. **Toxic Content Detection:** Choose **Standard** or **Custom** and assign **Allow**, **Alert**, or **Block** per category/confidence level. Setting an action to **Allow** sets its severity to **N/A**.

   <figure><img src="../../.gitbook/assets/content-and-brand-safety.png" alt=""></figure>
2. **Contextual Grounding:** Select **Alert** or **Block** and choose a severity.
3. **Custom Topic Guardrails:** Select the default action (**Allow**, **Alert**, or **Block**) when no topic is matched. Click **+** under **Topic Exceptions** to add topics and assign them one of the other two actions.

   A topic cannot use the same action as the default action:
   * If the default action is **Block**, topics can only be set to **Allow** or **Alert**.
   * If the default action is **Allow**, topics can only be set to **Alert** or **Block**.

{% hint style="info" icon="file-pen" %}
**Note**: When multiple detectors or prompt injection sub-categories trigger on a single request, the most restrictive action takes precedence:

* If any detector or sub-category triggers **Block**, the overall scan result is block (malicious), and the reported severity is the highest severity among the triggered **Block** rules.
* If nothing blocks and at least one rule triggers **Alert**, the overall scan result is allow with verdict malicious, and a violation is recorded using the highest severity among the triggered **Alert** rules.
* If all triggered rules are set to **Allow**, the result is allow (benign) and no violation is recorded.
{% endhint %}
{% endstep %}

{% step %}
Verify there are no inline validation warnings (such as all rows set to **Allow**), then click **Create** or **Save Changes**.
{% endstep %}
{% endstepper %}

Upon saving, click the profile name in the **Security Profiles** table to inspect the read-only summary, which displays each enabled detector (including Prompt Injection Detection (Custom)) alongside its configured action badges (Allow, Alert, or Block) and severities.

{% hint style="info" icon="file-pen" %}
**Note:**

* Existing profiles configured with **Allow** on detectors where **Allow** previously generated a violation automatically update their label to **Alert**. When editing an existing profile, ensure no detector has all rules set to **Allow** before saving.
* If a prompt injection is detected, the detected sub-categories will be present in the scan API response.
{% endhint %}
