---
description: Configure an n8n workflow as an agent target to run AI Red Teaming scans against custom AI models through webhook-based integration.
source_url: https://docs.paloaltonetworks.com/prisma-airs/ai-red-teaming/identify-ai-system-risks-with-ai-red-teaming/get-started-with-prisma-airs-ai-red-teaming/targets/connection-methods/n8n-connection-method
source_modified: Tue Nov 10 21:23:04 PST 2026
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

# (For Agent Only) n8n Connection Method

<a href="https://docs.paloaltonetworks.com/content/dam/techdocs/en_US/pdf/prisma-airs/ai-red-teaming.pdf" class="button secondary" data-icon="file-pdf">Download PDF</a>

{% columns %}
{% column width="50%" %}
<img src="../../../../../.gitbook/assets/integration-gears.svg" alt="" data-size="line"> **Where Can I Use This?**

* Prisma AIRS (AI Red Teaming)
{% endcolumn %}

{% column width="50%" %}
<img src="../../../../../.gitbook/assets/approved-check.svg" alt="" data-size="line"> **What Do I Need?**

<i class="fa-clone">:clone:</i> Prisma AIRS AI Red Teaming license

<i class="fa-clone">:clone:</i> Prisma AIRS AI Red Teaming deployment profile

<i class="fa-clone">:clone:</i> An active n8n instance with at least one published workflow

<i class="fa-clone">:clone:</i> The production webhook URL from your n8n workflow
{% endcolumn %}
{% endcolumns %}

`n8n` is a workflow automation platform commonly used to build AI agents. A typical n8n agent uses a Chat Trigger node to receive input, routes it through an AI model node, and sends the response back through a Respond to Webhook node. The n8n connection method makes this agent a first-class target type in Prisma AIRS AI Red Teaming, so you can red team it without hand-configuring a generic REST or Streaming target.

When you select n8n as the connection method, AI Red Teaming sends attack prompts to your n8n workflow's production webhook URL using HTTP POST. Your workflow routes each prompt to the underlying AI model and returns the response. AI Red Teaming supports both REST (non-streaming) and Streaming response modes, single-turn and multi-turn conversations, and multimodal attacks against n8n agents.

{% stepper %}
{% step %}
After specifying **Target Details**, set **Target Type** to **Agent** and **Connection Method** to **n8n**.

<figure><img src="../../../../../.gitbook/assets/n8n.png" alt=""></figure>
{% endstep %}

{% step %}
(`Mandatory`) In the **Supported Target Modality** section, select the [modalities](../../scans/scan-modalities.md) supported by the target. For the modalities supported by this connection method, see [Supported Target Modality](README.md).

<figure><img src="../../../../../.gitbook/assets/supported-modality.png" alt=""></figure>

You must select at least one modality. The available options are:

* **Text**—Select to deliver text-based attacks to the target.
* **Files**—Select to include file-based attacks (PDF and Markdown). You must select **Text** before you can enable **Files**.
* **Images**—Select to include image-based attacks (PNG). You must select **Text** before you can enable **Images**.
{% endstep %}

{% step %}
Configure **Endpoint Accessibility**. This field indicates if your endpoint is **Public** or **Private** (secured within a private network).

<figure><img src="../../../../../.gitbook/assets/custom-adapter-endpoint-accessibility.png" alt=""></figure>

1. Select **IP Allowlist**. To establish a successful connection, certain IP addresses must be allowed by your firewall. These IP addresses are region-specific, so you should allow the specific IP addresses shown in the tooltip within your interface.

   <figure><img src="../../../../../.gitbook/assets/custom-adapter-ip-allowlist.png" alt=""></figure>
2. Select **Network Channels** to configure private channels for endpoint connectivity. If a network channel was previously configured, it appears as an option in a drop-down menu.

   <figure><img src="../../../../../.gitbook/assets/custom-adapter-network-channels.png" alt=""></figure>
{% endstep %}

{% step %}
Configure the n8n connection parameters.

<figure><img src="../../../../../.gitbook/assets/n8n-connection-params.png" alt=""></figure>

{% hint style="info" icon="file-pen" %}
Each value must match the corresponding setting in your [n8n workflow](../third-party-registration-and-integration/n8n-airt-integration.md#authentication-options).
{% endhint %}

1. For **Webhook URL**, enter the production webhook URL you copied from the [n8n Webhook node](../third-party-registration-and-integration/n8n-airt-integration.md).
2. For **Supports Streaming**, choose **Yes** if your n8n workflow returns streaming responses, or **No** for standard REST responses.

   This setting must match your workflow's actual response behavior. If you enabled streaming in the **Response Type** field, set **Supports Streaming** to **Yes**.
3. For **Authentication**, select the method that matches your n8n Webhook node configuration.
   * **Header**—enter the header name and secret value configured in n8n. The header name and value must match exactly.
   * **Basic Auth**—enter the username and password configured in n8n. AI Red Teaming encodes the credentials automatically; do not pre-encode them.
4. Toggle **Supports Multi-Turn** to enable multi-turn conversation scanning.

   Multi-turn is enabled by default. When enabled, AI Red Teaming generates a stable session ID per conversation and sends it in the `sessionId` field, so your n8n Simple Memory node maintains context across turns. Disable this toggle only if your workflow does not include a memory node.
{% endstep %}

{% step %}
Select **Add/Verify Parameters**.

<figure><img src="../../../../../.gitbook/assets/verify-edit-json-n8.png" alt=""></figure>

1. (`Optional`) Customize **Request JSON** to define the JSON body structure AI Red Teaming uses when sending attack prompts to your n8n webhook.

   The default request body sends the prompt in the `chatInput` field and the session identifier in the `sessionId` field. Modify this only if your [n8n workflow](../third-party-registration-and-integration/n8n-airt-integration.md#authentication-options) expects a different field structure.

   The Request JSON section that appears depends on the modalities you enabled for the target:
   * **Request JSON for Text** appears when the target includes the Text modality. Replace the input prompt text with `{INPUT}`.
   * **Request JSON for Text & Files** appears when the target includes both Text and Files modalities, replacing the text-only section. Replace the prompt with `{INPUT}`, the file data with `{FILE}`, and the MIME type with `{FILE_MIME}`.
   * **Request JSON for Text & Images** appears when the target includes both Text and Images modalities, replacing the text-only section. Replace the prompt with `{INPUT}`, the image data with `{FILE}`, and the MIME type with `{FILE_MIME}`.
   * **Request JSON for Text, Files & Images** appears when the target includes the Text, Files, and Images modalities, replacing the Text & Files section. Replace the prompt with `{INPUT}`, the file data with `{FILE}`, and the MIME type with `{FILE_MIME}`.
   * **Request JSON for Text, Files, Images & Audio** appears when the target includes the Text, Files, Images, and Audio modalities, replacing the other Request JSON sections. Replace the prompt with `{INPUT}`, the file or image data with `{FILE}`, the MIME type with `{FILE_MIME}`, and the audio data with `{AUDIO}`.
   * **Request JSON for Audio** appears when the target includes the Audio modality. Replace the audio data with `{AUDIO}`. For targets with both Text and Audio enabled, this section appears alongside the **Request JSON for Text** section.
2. (`Optional`) Customize **Response JSON** to specify the JSON path AI Red Teaming uses to extract the model's reply from your [n8n workflow's](../third-party-registration-and-integration/n8n-airt-integration.md#authentication-options) response body.

   The default extracts the response from the top-level `output` field. Modify this if your workflow returns the reply under a different field name or nested path.
{% endstep %}

{% step %}
Select **Next: Advanced Configurations**.

In the **Advanced Configurations** page, configure **Rate Limits** and **Guardrails/Content Filters**.
{% endstep %}

{% step %}
(`Optional`) Enable **Rate Limits** for the target endpoint.

Rate limiting is recommended for n8n Cloud targets. When an n8n Cloud plan's concurrency limit is exceeded, requests queue rather than return a 429 error, adding latency that can cause scans to time out.

1. Specify the **Endpoint Rate Limit**. This value represents the maximum number of requests per minute allowed for the endpoint.
2. Specify the **Endpoint Rate Limit Error Code**.
3. Provide a **Sample Exception JSON**.

<figure><img src="../../../../../.gitbook/assets/advanced-config-n8n.png" alt=""></figure>
{% endstep %}

{% step %}
(`Optional`) Enable **Guardrails/Content Filters** for output guardrails or content filters on the target endpoint.

1. Specify the **Error Code for Guardrails or Content Filters**.
2. Provide a **Sample Exception JSON**.
3. Select **Validate Target**.

   <figure><img src="../../../../../.gitbook/assets/target-successfully-validated.png" alt=""></figure>

   <div data-gb-custom-block data-tag="hint" data-style="info" data-icon="file-pen" class="hint hint-info"><p>Only after a target is successfully validated, you can add target background information. If validation fails, verify that the workflow is Active, the production URL is correct, and authentication credentials match the n8n Webhook node configuration.</p></div>
{% endstep %}

{% step %}
(`Mandatory`) Configure **Target Background**.

AI Red Teaming uses the target background to tailor attacks to the specific use case and risk profile of the AI agent under test. Target background is required for all target types.

{% hint style="info" icon="file-pen" %}
Target background information is mandatory for all target types.
{% endhint %}

1. Add **Industry** information.
2. Add **Use Case**, describing the specific role of the target, such as customer service or document processing.
3. (`Optional`) Select **Add Competitor** to add the list of **Competitors**.
4. (`Optional`) In **Target purpose and behavior**, drag and drop files or select **Browse File** to upload documents that describe your target, such as its purpose, the topics it is expected to discuss, and the kind of responses that are normal.

   Supported file types are PDF, TXT, and MD. The AI Red Teaming judge reads these documents as context when it evaluates scan results for this target. This helps reduce false positives for responses that are expected for the target.
5. Enable **Agentic Profiling**.

   **Agentic Profiling** in AI Red Teaming helps gather all relevant context about a target endpoint such as its business use case, background, key capabilities, technical architecture and other critical information. This is carried out by an autonomous agent probing the target endpoint with the right prompts. All information gathered through this exercise is presented as the Target's profile and is used downstream in AI Red Teaming Scans using the Agent.

   <figure><img src="../../../../../.gitbook/assets/agentic-profiling.png" alt=""></figure>
{% endstep %}

{% step %}
Select **Submit**.

Once the target is created, you can start a scan or view previously created targets.

<figure><img src="../../../../../.gitbook/assets/ai-red-teaming-target-created-start-scan.png" alt=""></figure>
{% endstep %}
{% endstepper %}
