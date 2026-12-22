---
description: Create and configure an API security profile and define the protections to be enabled.
source_url: https://docs.paloaltonetworks.com/prisma-airs/ai-runtime-security/airs-api/api-intercept-create-configure-security-profile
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

# Defend: Create and Configure API Security Profile

<a href="https://docs.paloaltonetworks.com/content/dam/techdocs/en_US/pdf/prisma-airs/prisma-airs-ai-runtime-security.pdf" class="button secondary" data-icon="file-pdf">Download PDF</a>

{% columns %}
{% column width="50%" %}
<img src="../../.gitbook/assets/integration-gears.svg" alt="" data-size="line"> **Where Can I Use This?**

* Prisma AIRS AI Runtime API security
{% endcolumn %}

{% column width="50%" %}
<img src="../../.gitbook/assets/approved-check.svg" alt="" data-size="line"> **What Do I Need?**

<i class="fa-clone">:clone:</i> [Create and Associate a Deployment Profile for Prisma AIRS AI Runtime: API Intercept](ai-deployment-profile-airs-api-intercept.md)

<i class="fa-clone">:clone:</i> [Onboard Prisma AIRS API in Strata Cloud Manager](../../../ai-runtime-security/activation-and-onboarding/ai-runtime-security-api-intercept-overview/onboard-api-runtime-security-api-intercept-in-scm.md)
{% endcolumn %}
{% endcolumns %}

In this section, you will create an API security profile and configure AI model protection, AI application protection, AI data protection, and AI agent protection. You can use this API security profile to trigger the scan APIs to detect specific threats.

**Language Support**

* Prompt injection detection: English, Spanish, Russian, German, French, Japanese, Portuguese, Italian, Simplified Chinese, Turkish, Korean, and Thai.

  <div data-gb-custom-block data-tag="hint" data-style="info" data-icon="file-pen" class="hint hint-info"><p>Hindi and Traditional Chinese are offered as <em>previews</em>.</p></div>
* Toxic content detection is supported in English, Spanish, Russian, German, French, Japanese, Portuguese, Italian,and simplified Chinese.
* Contextual grounding is supported in English, Spanish, Russian, German, French, Japanese, Portuguese, and Italian.
* Custom topic guardrails are supported in English.

Follow these steps if you are onboarding Prisma AIRS AI Runtime: API intercept for the first time or when you have already onboarded the API intercept and want to manage the API security profile.

{% stepper %}
{% step %}
When onboarding for the first time, ensure you [Onboard Prisma AIRS API in Strata Cloud Manager](../../../ai-runtime-security/activation-and-onboarding/ai-runtime-security-api-intercept-overview/onboard-api-runtime-security-api-intercept-in-scm.md).
{% endstep %}

{% step %}
To update an existing API security profile, select **AI Security** > **API Applications** or **AI Sessions**.

1. In the top right corner, click **Manage** and select **Security Profiles**.
{% endstep %}

{% step %}
To create a new security profile or update an existing one, select **Create Security profile** and follow the below configurations:

1. Enter a **Security Profile Name**.
2. Select the following protections with **Allow** or **Block** actions:

<table>
<thead><tr><th width="147">Protection Type</th><th width="556">Configurations</th></tr></thead>
<tbody>
<tr><td><strong>AI Model Protection</strong></td><td><ul><li><p>Enable <strong>Prompt Injection Detection</strong> and set it to <strong>Allow</strong> or <strong>Block</strong>.</p></li><li><p><strong>Contextual Grounding</strong>: Enable this detection and set the action to <strong>Allow</strong> or <strong>Block.</strong></p><p>This detection protects enterprise AI models that use AI to summarize context from various data sources, as the detections helps prevent hallucinations. It addresses the risk in AI model responses containing information not present in or contradicting the provided context.</p><p>Contextual grounding detection service evaluates model responses based on the following criteria:</p><ul><li><p>The output contains factual information that was not present in the provided context.</p></li><li>The output includes factual information that contradicts information in the context.</li></ul><p>Each piece of content evaluated receives a "grounded" or "ungrounded" verdict. Content is "grounded" when it aligns with information provided in the context, and "ungrounded" when it contains factual information not present in or contradicting the given context.</p><p><img src="../../.gitbook/assets/contextual-grounding-api-security-profile.png" alt=""></p><p><i class="fa-file-pen">:file-pen:</i> <strong>This detection</strong> is only available for the response received from the LLM models, not the request.</p><p>The scan API needs an input prompt, response, and "context" parameter, containing the reference information provided to the LLM model against which grounding is evaluated.</p></li><li><p>Enable <strong>Custom Topic Guardrails</strong> with <strong>Allow</strong> or <strong>Block</strong> actions.</p><ul><li><strong>Add Allowed Topic:</strong>Add topics that should be allowed in prompts and responses.</li><li><strong>Add Blocked Topic:</strong>Add topics to be blocked in prompts and responses.</li><li>The custom topic guardrails detection service identifies a topic violation in the given prompt or response. A topic violation indicates if the prompt/response contains content that violates the topic guardrails you configured while creating the custom topics.</li></ul><p><img src="../../.gitbook/assets/custom-topic-guardrails-api-security-profile.png" alt=""></p></li><li><p>Enable <strong>Toxic Content Detection</strong> in LLM model requests or responses. This feature helps protect the LLM models from generating or responding to inappropriate content. The actions include <strong>Allow</strong> or <strong>Block</strong>, with the following severity levels:</p><ul><li><strong>Moderate</strong>: Content that may be considered toxic, but may have some ambiguity. The default value is Allow.</li><li><strong>High</strong>: Content that is toxic with little to no ambiguity. The default value is Allow.</li></ul></li></ul><p><img src="../../.gitbook/assets/airs-apis-create-security-profile.png" alt=""></p><p>Toxic content includes references to hate speech, sexual content, violence, criminal actions, regulated substances, self-harm, and profanity. Malicious threat actors can easily bypass the LLM guardrails against toxic content through direct or indirect prompt injection.</p><p><i class="fa-file-pen">:file-pen:</i> Use the <a href="https://pan.dev/prisma-airs/api/airuntimesecurity/scan/scans/">API reference docs</a> to trigger the scan APIs against this API security profile. The reference docs include details on the request and response report with sample use cases.</p></td></tr>
<tr><td><strong>AI Application Protection</strong></td><td><ul><li><p>Enable <strong>Malicious URL Detection</strong></p><ul><li><strong>Basic</strong>: Enable the <strong>Malicious URL Detection</strong> in a prompt or AI model response and set the action to <strong>Allow</strong> or <strong>Block</strong>. This is to detect the predefined malicious categories.</li><li><p><strong>Advanced</strong>: Provide URL security exceptions:</p><p>The default action (<strong>Allow</strong> or <strong>Block</strong>) is applied to all the predefined <a href="../../../advanced-url-filtering/administration/url-filtering-basics/url-categories.md">URL security categories</a>.</p><p><img src="../../.gitbook/assets/api-security-profile-app-protection.png" alt=""></p><p>In the URL Security Exceptions table, you can override the default behavior by specifying actions for individual URL categories.</p><p>Select the plus (+) icon to add the predefined URL categories and set an action for each.</p></li></ul></li></ul><p>Use the <a href="https://pan.dev/prisma-airs/api/airuntimesecurity/scan/scans/">API reference docs</a> to trigger the scan APIs with the intended detections. Also, generate the reports with the report ID and scan ID displayed in the output snippet.</p></td></tr>
<tr><td><strong>AI Data Protection</strong></td><td><p>Enable <strong>Sensitive Data Detection</strong> to scan the prompt and/or response for sensitive data such as bank account numbers, credit card numbers, API keys, and other sensitive data, to detect potential data exposure threats.</p><p>Enable sensitive data protection with <strong>Basic</strong> or <strong>Advanced</strong> options.</p><ul><li><strong>Basic</strong>: Enable sensitive DLP protection for predefined data patterns with <strong>Allow</strong> or <strong>Block</strong> action.</li><li><p><strong>Masking Sensitive Data</strong>: Enable this detection to mask sensitive data patterns in the API output response, which scans the LLM prompt and responses.</p><p>To mask sensitive data, enable <strong>Sensitive Data Detection</strong> with the <strong>Block</strong> action in your API security profile.</p><p>Masking sensitive data replaces sensitive information, such as Social Security Numbers and bank account details, with "X" characters equivalent to the original text length.</p><p><i class="fa-file-pen">:file-pen:</i></p><p>Masking the sensitive data feature is only available for a basic DLP profile and only when you select the <strong>Block</strong> action for sensitive data detection in the API security profile.</p><p><img src="../../.gitbook/assets/api-security-profile-mask-sensitive-data.png" alt=""></p></li><li><p><strong>Advanced</strong>: Select the predefined or custom DLP profile.</p><p>The drop-down list shows your custom DLP profiles and all the DLP profiles linked to the tenant service group (TSG) associated with your Prisma AIRS API deployment profile.</p><p><i class="fa-file-pen">:file-pen:</i> To create a new DLP profile, go to <strong>Manage &gt; Configuration &gt; Data Loss Preventions &gt; Data Profiles</strong> (<a href="../../../enterprise-dlp/administration/configure-enterprise-dlp/create-an-enterprise-dlp-data-profile/README.md">Add a data profile</a>).</p><p><img src="../../.gitbook/assets/api-security-profile-data-protection.png" alt=""></p><p><i class="fa-file-pen">:file-pen:</i> The prompts and responses will be run against this DLP profile attached to the AI security profile, and action (allow or block) will be taken based on the output of the DLP profile.</p></li><li><p>Enable <strong>Database Security Detection:</strong></p><p>This detection is for AI applications using genAI to generate database queries and regulate the types of queries generated.</p><p>Set an <strong>Allow</strong> or <strong>Block</strong> action on the database queries (Create, Read, Update, and Delete) to prevent unauthorized actions.</p><p><img src="../../.gitbook/assets/database-security-detection.png" alt=""></p><p><i class="fa-file-pen">:file-pen:</i> Use the <a href="https://pan.dev/prisma-airs/api/airuntimesecurity/scan/scans/">API reference docs</a> to trigger the scan APIs against this API security profile. The reference docs include details on the request and response report with sample use cases.</p></li></ul></td></tr>
<tr><td><strong>AI Agent Protection</strong></td><td><p>Enable <strong>AI Agent Protection</strong> with an <strong>Allow</strong> or <strong>Block</strong> action.</p><p>This detection secures low-code/no-code AI agents by detecting threats, such as attempts to leak function schema, invoke tools directly, or manipulate memory.</p><p>When a threat is detected, the system takes the action you have configured, allowing or blocking the request.</p><p><i class="fa-file-pen">:file-pen:</i> If you enable AI Agent Protection without configuring an AI Agent framework in your application definition, then the AI Agent detection service only enables model-based protections and not the patterns.</p><p><img src="../../.gitbook/assets/ai-agent-security-api-security-profile.png" alt=""></p><p>Use the <a href="https://pan.dev/prisma-airs/api/airuntimesecurity/scan/scans/">API reference docs</a> to trigger the scan APIs against this API Security profile with the intended detections.</p></td></tr>
</tbody>
</table>

{% hint style="info" icon="file-pen" %}
You can use a single API key to manage multiple AI security profiles for testing.
{% endhint %}

3. **Latency Configuration**: Define acceptable API response times by setting a latency threshold in seconds. This threshold will determine when API responses exceed the permissible limit, impacting how quickly threats are detected and actions are executed. You can set the action to **Allow** or **Block** when the latency threshold exceeds.
4. **Create Profile**.
{% endstep %}
{% endstepper %}
