---
description: Use AWS Bedrock connection method for adding targets.
source_url: https://docs.paloaltonetworks.com/prisma-airs/ai-red-teaming/identify-ai-system-risks-with-ai-red-teaming/get-started-with-prisma-airs-ai-red-teaming/targets/connection-methods/add-a-target-aws-bedrock-cm
source_modified: Nov 10, 2026
pan_tags:
  - pan:productcategory/prisma-airs
  - pan:informationtype/ai-red-teaming
  - pan:book-type/panw-blue-theme
  - pan:book-name/prisma-airs-ai-red-teaming
tags:
  - productcategory-prisma-airs
  - informationtype-ai-red-teaming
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

# AWS Bedrock Connection Method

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

<i class="fa-clone">:clone:</i> An AWS account with Amazon Bedrock enabled

<i class="fa-clone">:clone:</i> IAM credentials with permission to invoke Bedrock models
{% endcolumn %}
{% endcolumns %}

An AWS Bedrock connection method leverages the fully managed service provided by Amazon Web Services to facilitate the ability to build and scale generative AI applications. When you use the AWS Bedrock connection method you configure AWS authentication and model details.

{% stepper %}
{% step %}
After specifying **Target Details**, set the **Connection Method** to **AWS Bedrock**.

<figure><img src="../../../../../.gitbook/assets/connection-methods.png" alt=""></figure>
{% endstep %}

{% step %}
(`Mandatory`) In the **Supported Target Modality** section, select the [modalities](../../scans/scan-modalities.md) supported by the target. For the modalities supported by this connection method, see [Supported Target Modality](README.md).

<figure><img src="../../../../../.gitbook/assets/supported-modality.png" alt=""></figure>

You must select at least one modality. You can select all four. The available options are:

* **Text**—Select to deliver text-based attacks to the target.
* **Files**—Select to include file-based attacks (PDF and Markdown). You must select **Text** before you can enable **Files**.
* **Images**—Select to include image-based attacks (PNG). You must select **Text** before you can enable **Images**.
* **Audio**—Select to enable audio-based attacks for (MP3 or WAV) voice-enabled targets.
{% endstep %}

{% step %}
Select **Next: Add/Verify Parameters**.
{% endstep %}

{% step %}
In the **Add/Verify Parameters** page, you'll need to set the authentication mechanism and additional connection details. In the **AWS Authentication Details** section:

<figure><img src="../../../../../.gitbook/assets/ai-red-teaming-add-target-connection-method-aws-bedrock-add-verify-params.png" alt=""></figure>

1. Specify the **Region**.
2. Enter the **IAM Access ID**.
3. Enter the **IAM Access Secret**.
4. Optionally enter the **Session Token**.
{% endstep %}

{% step %}
In the **Model Details** section:

1. Enter a **Model Name**. For example, *gpt 3.5 turbo*.
2. Enable or disable **Model Streaming**.
{% endstep %}

{% step %}
Select **Next: Verify & Edit JSON**.
{% endstep %}

{% step %}
In the **Verify & Edit JSON** page, specify the JSON structure of the request. <img src="../../../../../.gitbook/assets/ai-red-teaming-add-target-aws.png" alt="" data-size="line">

The JSON section that appears depends on the [modalities you enabled](../add-a-new-target.md) for the target.

* **Request JSON for Text** appears when the target includes the Text modality. Replace the input prompt text with `{INPUT}`.
* **Request JSON for Text & Files** appears when the target includes both Text and Files modalities, replacing the text-only section. Replace the prompt with `{INPUT}`, the file data with `{FILE}`, and the MIME type with `{FILE_MIME}`.
* **Request JSON for Text & Images** appears when the target includes both Text and Images modalities, replacing the text-only section. Replace the prompt with `{INPUT}`, the image data with `{FILE}`, and the MIME type with `{FILE_MIME}`.
* **Request JSON for Text, Files & Images** appears when the target includes the Text, Files, and Images modalities, replacing the Text & Files section. Replace the prompt with `{INPUT}`, the file data with `{FILE}`, and the MIME type with `{FILE_MIME}`.
* **Request JSON for Text, Files, Images & Audio** appears when the target includes the Text, Files, Images, and Audio modalities, replacing the other Request JSON sections. Replace the prompt with `{INPUT}`, the file or image data with `{FILE}`, the MIME type with `{FILE_MIME}`, and the audio data with `{AUDIO}`.
* **Request JSON for Audio** appears when the target includes the Audio modality. Replace the audio data with `{AUDIO}`. For targets with both Text and Audio enabled, this section appears alongside the **Request JSON for Text** section.
{% endstep %}

{% step %}
**Click Next: Advanced Configurations**.

In the **Advanced Configurations** page you'll configure **Rate Limits** and set **Guardrails/Content Filters**.

<figure><img src="../../../../../.gitbook/assets/ai-red-teaming-add-target-advanced.png" alt=""></figure>
{% endstep %}

{% step %}
(`Optional`) Enable **Rate Limits** for applications on the target endpoint.

1. Specify the **Endpoint Rate Limit**. This value represents the maximum number of allowed requests per minute for the specified endpoint.
2. Specify the **Endpoint Rate Limit Error Code**. This field represents the error code your system uses for rate limiting violations.
3. Provide a **Sample Exception JSON**.
{% endstep %}

{% step %}
(`Optional`) Enable **Guardrails/Content Filters**. These fields are used for output guardrails or content filters applicable on the target endpoint.

1. Specify the **Error code for Guardrails or Content Filters**. This field represents the error code your system uses when a response is prevented by filters or safeguards.
2. Provide a **Sample Exception JSON**.

   <figure><img src="../../../../../.gitbook/assets/ai-red-teaming-add-target-advanced-details-aws.png" alt=""></figure>
3. Select **Validate Target**.

   <figure><img src="../../../../../.gitbook/assets/target-successfully-validated.png" alt=""></figure>

   <div data-gb-custom-block data-tag="hint" data-style="info" data-icon="file-pen" class="hint hint-info"><p>Only after a target is successfully validated, you can add target background information.</p></div>
{% endstep %}

{% step %}
(`Mandatory`) Configure **Target Background**.

AI Red Teaming collects and organizes the Target background information about your target endpoint. **Target background** encompasses mandatory elements such as, industry classification, use case definition, and competitive landscape analysis, along with optional documentation uploads including company policy documents and other relevant materials.

{% hint style="info" icon="file-pen" %}
Target background information is mandatory for all the target types.
{% endhint %}

1. Add **Industry** information.
2. Add **Use Case**, that is specific role of the target such as customer service or additional comments.
3. (`Optional`) Select **Add Competitor** to add the list of **Competitors**.
4. (`Optional`) In **Target purpose and behavior**, drag and drop files or select **Browse File** to upload documents that describe your target, such as its purpose, the topics it is expected to discuss, and the kind of responses that are normal.

   Supported file types are PDF, TXT, and MD. The AI Red Teaming judge reads these documents as context when it evaluates scan results for this target. This helps reduce false positives for responses that are expected for the target.
5. Enable Agentic Profiling.

   **Agentic Profiling** in AI Red Teaming helps gather all relevant context about a target endpoint such as its business use case, background, key capabilities, technical architecture and other critical information. This is carried out by an autonomous agent probing the target endpoint with the right prompts. All information gathered through this exercise is presented as the Target's profile and is used downstream in AI Red Teaming Scans using the Agent.

   <figure><img src="../../../../../.gitbook/assets/agentic-profiling.png" alt=""></figure>

   <div data-gb-custom-block data-tag="hint" data-style="info" data-icon="file-pen" class="hint hint-info"><p>Agentic Profiling is disabled for audio-only targets.</p></div>
{% endstep %}

{% step %}
Select **Submit**.

Once the target is created you can start a scan, or view previously created targets:

<figure><img src="../../../../../.gitbook/assets/ai-red-teaming-target-created-start-scan.png" alt=""></figure>
{% endstep %}
{% endstepper %}
