---
description: Learn about Prisma AIRS integration with Anthropic Inference Hooks
source_url: https://docs.paloaltonetworks.com/prisma-airs/ai-runtime-security/airs-api/integrate-anthropic-inference-hooks
source_modified: Fri Nov 20 09:12:20 PST 2026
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

# Integrate Anthropic Inference Hooks

<a href="https://docs.paloaltonetworks.com/content/dam/techdocs/en_US/pdf/prisma-airs/prisma-airs-ai-runtime-security.pdf" class="button secondary" data-icon="file-pdf">Download PDF</a>

{% columns %}
{% column width="50%" %}
<img src="../../.gitbook/assets/integration-gears.svg" alt="" data-size="line"> **Where Can I Use This?**

* Prisma AIRS- AI Runtime Security in AWS
{% endcolumn %}

{% column width="50%" %}
<img src="../../.gitbook/assets/approved-check.svg" alt="" data-size="line"> **What Do I Need?**

<i class="fa-clone">:clone:</i> Prisma AIRS Licenses
{% endcolumn %}
{% endcolumns %}

Prisma AI Runtime Security (AIRS) integrates with Anthropic Inference Hooks to inspect and govern every Claude prompt before it reaches the model. When a governed prompt arrives, Anthropic pauses inference, POSTs the conversation transcript to a Prisma AIRS endpoint, and enforces the `allow` or `deny` verdict AIRS returns — all before the model ever reads the message.

{% hint style="success" icon="lightbulb" %}
This feature reverses the normal call direction: Anthropic calls Prisma AIRS.
{% endhint %}

This topic covers how the integration works, how to configure it, what data flows between the systems, and operational considerations.

{% hint style="info" icon="file-pen" %}
This feature is limited to the US region only.
{% endhint %}

**Prerequisites**

Before configuring the integration:

1. The AIRS webhook endpoint must be publicly reachable on HTTPS port 443 with a publicly-trusted certificate. Anthropic does not follow redirects.
2. If your environment restricts inbound sources, allowlist `160.79.106.0/25` — the CIDR range Anthropic uses to send webhook requests.

   <div data-gb-custom-block data-tag="hint" data-style="success" data-icon="trophy" class="hint hint-success"><p>IP allowlisting narrows exposure but is not a substitute for signature verification.</p></div>
3. Ensure that a configured AIRS API key is linked to a configured AIRS scan profile.

{% hint style="success" icon="trophy" %}
Lightweight profiles (prompt injection, topic guardrails) are recommended for latency-sensitive gating; heavy profiles (DLP, malicious-code detection) add latency.
{% endhint %}

## Setup and Configuration <a href="#task-lt4_4pm_dkc" id="task-lt4_4pm_dkc"></a>

{% stepper %}
{% step %}
Log in to [Strata Cloud Manager](https://stratacloudmanager.paloaltonetworks.com/) and navigate to **AI Security** > **AI Runtime** > **API Applications**.

<figure><img src="../../.gitbook/assets/prisma-airs-anthropic-hooks.png" alt=""></figure>

{% hint style="success" icon="lightbulb" %}
You can configure inference hooks using options for API Applications, AI Sessions, or API Violations.
{% endhint %}
{% endstep %}

{% step %}
Click **Manage** in the upper-right of the **AI Applications** page.

<figure><img src="../../.gitbook/assets/prisma-airs-anthropic-hooks-manage.png" alt=""></figure>
{% endstep %}

{% step %}
Select **Applications**.

<figure><img src="../../.gitbook/assets/prisma-airs-anthropic-hooks-manage-apps.png" alt=""></figure>
{% endstep %}

{% step %}
Click **Add New Application/API Key**.

<figure><img src="../../.gitbook/assets/prisma-airs-anthropic-hooks-add-api-key.png" alt=""></figure>

{% hint style="success" icon="lightbulb" %}
Use **Edit** to configure an existing deployment profile.
{% endhint %}
{% endstep %}

{% step %}
In the **Onboard API Account** dialog, select the profile to begin API onboarding and click **Next**.

<figure><img src="../../.gitbook/assets/prisma-airs-anthropic-hooks-onboard-api-account-select-profile.png" alt=""></figure>
{% endstep %}

{% step %}
In the **Add Application (Agent)** screen, specify the following details and click **Next**.

1. Enter an **Application Name**.
2. Select a **Cloud Provider** from the drop-down.
3. Select the **Environment**.
4. Select the **AI Agent Framework**.
5. Enter a **Webhook Secret**.
6. Enable the **Security Profile** toggle and use the drop-down to link an existing security profile or choose which profile to use in your app code.

   <figure><img src="../../.gitbook/assets/prisma-airs-anthropic-hooks-onboard-api-account-onboard-add-application.png" alt=""></figure>
{% endstep %}

{% step %}
In the **Input API Details** page, configure the API key and click **Generate API Key**.

1. Enter an **API Key Name**.
2. Select the key **Rotation** interval from the drop-down.
3. Click **Generate API Key**.

   <figure><img src="../../.gitbook/assets/prisma-airs-anthropic-hooks-onboard-api-account-input-api-details.png" alt=""></figure>

   The **Implement API Key** screen appears with the generated API key:

   <figure><img src="../../.gitbook/assets/prisma-airs-anthropic-hooks-add-api-key-done.png" alt=""></figure>
{% endstep %}

{% step %}
Click **Done**.

Next, configure Anthropic Inference Hooks in the Anthropic console.
{% endstep %}

{% step %}
In the Anthropic console, go to **Organization settings** > **Inference hooks** and configure the following:

1. Set the **endpoint URL** to the AIRS webhook URL provided in the Prisma AIRS console: `https://service.api.aisecurity.paloaltonetworks.com/inference-hooks/scan/sync/request`
2. Add a **custom header** carrying your AIRS API key:
   * Header name: `x-pan-token`
   * Header value: your AIRS API key

   <div data-gb-custom-block data-tag="hint" data-style="info" data-icon="file-pen" class="hint hint-info"><p>Anthropic reserves <code>webhook-*</code>, <code>X-Anthropic-*</code>, and <code>Content-*</code> prefixes, and requires hyphens (not underscores) in header names. <code>x-pan-token</code> complies with these rules.</p></div>
{% endstep %}

{% step %}
Return to the Prisma AIRS console and update the application configured in the previous steps to enter the signing secret displayed by Anthropic after saving the Inference Hooks configuration.

{% hint style="info" icon="file-pen" %}
The signing secret is shown only once. During approximately the first minute after a secret is set or rotated, Anthropic may send requests that are unsigned or signed with the previous secret. Prisma AIRS tolerates this propagation window to avoid blocking prompts across the organization during activation.
{% endhint %}
{% endstep %}

{% step %}
Test and activate the integration:

1. In the Anthropic console, click **Test connection**. Anthropic sends a synthetic **config-test** frame. Prisma AIRS returns **allow** for these frames without logging.
2. Once the test succeeds, enable **Enforce verdicts** in the Anthropic console. Enforcement propagates within approximately one minute.
{% endstep %}
{% endstepper %}

## Runtime Flow <a href="#task-vt2_ysm_dkc" id="task-vt2_ysm_dkc"></a>

For each governed prompt, Anthropic:

1. Pauses inference.
2. POSTs a signed **PromptFrame** to the AIRS webhook endpoint.
3. Waits for a **Verdict** response within the configured verdict timeout (1–10,000 ms).
4. Enforces the verdict: **allow** continues inference; **deny** blocks it and shows the `deny_reason` to the user.

**Known Limitations**

* **Text content only.** Images, files, and binary attachments are not scanned. `tool_use` and `tool_result` blocks are carried but not inspected.
* **Prompt event only.** Response-side enforcement is not yet supported.
* **US region only.**
* **`surface.application` is advisory.** This field is client-asserted and cannot be used as a security control.
