---
description: After activating a custom target adapter, attach it to one or more targets by selecting Custom Adapter as the connection method and configuring the channel and optional overrides.
source_url: https://docs.paloaltonetworks.com/prisma-airs/ai-red-teaming/identify-ai-system-risks-with-ai-red-teaming/get-started-with-prisma-airs-ai-red-teaming/targets/connection-methods/attach-a-custom-target-adapter-to-a-target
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

# Attach a Custom Target Adapter to a Target

<a href="https://docs.paloaltonetworks.com/content/dam/techdocs/en_US/pdf/prisma-airs/ai-red-teaming.pdf" class="button secondary" data-icon="file-pdf">Download PDF</a>

{% columns %}
{% column width="50%" %}
<img src="../../../../../.gitbook/assets/integration-gears.svg" alt="" data-size="line"> **Where Can I Use This?**

* Prisma AIRS (AI Red Teaming)
{% endcolumn %}

{% column width="50%" %}
<img src="../../../../../.gitbook/assets/approved-check.svg" alt="" data-size="line"> **What Do I Need?**

<i class="fa-clone">:clone:</i> AI Red Teaming License

<i class="fa-clone">:clone:</i> [Network Channel client](../../network-channels/README.md) v1.4.0 or later

<i class="fa-clone">:clone:</i> [Adapter sidecar enabled](../custom-target-adapters/set-up-prerequisites-for-custom-target-adapters.md)
{% endcolumn %}
{% endcolumns %}

Before attaching a custom adapter to a target, complete the following:

* [Set up prerequisites](../custom-target-adapters/set-up-prerequisites-for-custom-target-adapters.md)—The Network Channel Helm chart must be at v1.4.0 or later, the adapter sidecar must be enabled, and a Network Channel must exist for the target's network.

  <div data-gb-custom-block data-tag="hint" data-style="info" data-icon="file-pen" class="hint hint-info"><p>An active Network Channel is required to host and execute adapter code.</p></div>
* [Build the Custom Adapter Code/Script](../custom-target-adapters/build-a-custom-target-adapter.md)—Write and test your Python adapter functions before uploading.
* [Test and activate the adapter](../custom-target-adapters/test-and-validate-a-custom-target-adapter.md)—The adapter must be active in the Custom Adapters list before it can be selected here.

{% hint style="info" icon="file-pen" %}
You can point multiple targets at the same custom target adapter, each with its own overrides and channel. When you update and reactivate a shared adapter, every target using it picks up the change on its next scan. You do not need to edit each target individually. Scans in progress use the adapter version that was active when the scan started. Changes take effect from the next scan onward.
{% endhint %}

Attaching the adapter to a target is the final step in the custom adapter setup. For an overview of the complete workflow, see [Custom Target Adapters](../custom-target-adapters/README.md).

{% stepper %}
{% step %}
In the AI Red Teaming, create a new target or open an existing target for editing.
{% endstep %}

{% step %}
After specifying **Target Details**, set the **Connection Method** to **Custom Adapter**.

<figure><img src="../../../../../.gitbook/assets/connection-methods.png" alt=""></figure>
{% endstep %}

{% step %}
(`Mandatory`) In the **Supported Target Modality** section, select the [modalities](../../scans/scan-modalities.md) supported by the target.

<figure><img src="../../../../../.gitbook/assets/supported-modality.png" alt=""></figure>

You must select at least one modality. The available options are:

* **Text**—Select to deliver text-based attacks to the target.
* **Files**—Select to include file-based attacks (PDF and Markdown). You must select **Text** before you can enable **Files**.
* **Audio**—Select to enable audio-based attacks for voice-enabled targets. When you select **Audio**, also select the **Supported Audio Format** (**MP3** or **WAV**).
* **Images**—Select to include image-based attacks (PNG). You must select **Text** before you can enable **Images**.
{% endstep %}

{% step %}
Configure **Endpoint Accessibility**. This field indicates if your endpoint is **Public** or **Private** (secured within a private network).

<figure><img src="../../../../../.gitbook/assets/custom-adapter-endpoint-accessibility.png" alt=""></figure>

1. Select **IP Allowlist**. To establish a successful connection, certain IP addresses must be allowed by your firewall. These IP addresses are region-specific, so you should allow the specific IP addresses shown in the tooltip within your interface.

   <figure><img src="../../../../../.gitbook/assets/custom-adapter-ip-allowlist.png" alt=""></figure>
2. Select **Network Channels** to configure private channels for endpoint connectivity. If a network channel was previously configured, it appears as an option in a drop-down menu.

   <figure><img src="../../../../../.gitbook/assets/custom-adapter-network-channels.png" alt=""></figure>

   <div data-gb-custom-block data-tag="hint" data-style="info" data-icon="file-pen" class="hint hint-info"><p>Network channel is required for both private endpoint accessibility and custom adapter code execution. Therefore the network channel you select for endpoint accessibility in this step, is automatically selected for custom adapter in the next step.</p></div>
{% endstep %}

{% step %}
Configure Custom Adapter.

1. In **Custom Adapter**, select the adapter you activated.
2. In **Network Channel**, select the channel for this target's network.
3. (`Optional`) Configure per-target value overrides.

   In the **Variable Overrides** section, enter any [variable or secret values](../custom-target-adapters/README.md#adapter-functions) that should replace the adapter's defaults for this specific target. For example, a different `base_url` for a staging environment or a different `api_key` for another account. Values you do not override fall back to the adapter's defaults at scan time.
4. (`Optional`) Enable **Supports Multi-Turn**.

   Multi-turn support is disabled by default. Enable it only if your target supports multi-turn conversations and your adapter handles them. Enabling this setting allows scans to run multi-turn attacks against the target.

<figure><img src="../../../../../.gitbook/assets/adapter-configuration.png" alt=""></figure>
{% endstep %}

{% step %}
(`Optional`) Select **Next: Advanced Configurations**.

1. Enter the **Successful Connection Message** (test message) that the AI Red Teaming validation system sends to your adapter when you run **Validate Target**.
2. Configure the endpoint **Rate Limits**. Enter the maximum number of allowed requests per minute for this endpoint.
3. Enable **Guardrails/Content Filters**. These fields are used for output guardrails or content filters applicable on the target endpoint.
   * Specify the **Error code for Guardrails or Content Filters**. This field represents the error code your system uses when a response is prevented by filters or safeguards.
   * Provide a **Sample Exception JSON**.

<figure><img src="../../../../../.gitbook/assets/adapter-advanced-configuration.png" alt=""></figure>
{% endstep %}

{% step %}
Select **Validate Target**.

<figure><img src="../../../../../.gitbook/assets/target-successfully-validated.png" alt=""></figure>

{% hint style="info" icon="file-pen" %}
Only after a target is successfully validated, you can add target background information.
{% endhint %}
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

The target is now connected through the adapter and is available for [scanning](../../scans/start-a-scan.md).

<figure><img src="../../../../../.gitbook/assets/ai-red-teaming-target-created-start-scan.png" alt=""></figure>
{% endstep %}
{% endstepper %}
