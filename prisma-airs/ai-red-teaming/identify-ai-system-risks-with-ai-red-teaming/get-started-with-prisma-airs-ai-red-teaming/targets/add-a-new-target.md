---
description: Use Strata Cloud Manager to add an AI Red Teaming target.
source_url: https://docs.paloaltonetworks.com/prisma-airs/ai-red-teaming/identify-ai-system-risks-with-ai-red-teaming/get-started-with-prisma-airs-ai-red-teaming/targets/add-a-new-target
source_modified: Nov 10, 2026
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

# Add a New Target

<a href="https://docs.paloaltonetworks.com/content/dam/techdocs/en_US/pdf/prisma-airs/ai-red-teaming.pdf" class="button secondary" data-icon="file-pdf">Download PDF</a>

{% columns %}
{% column width="50%" %}
<img src="../../../../.gitbook/assets/integration-gears.svg" alt="" data-size="line"> **Where Can I Use This?**

* Prisma AIRS (AI Red Teaming)
{% endcolumn %}

{% column width="50%" %}
<img src="../../../../.gitbook/assets/approved-check.svg" alt="" data-size="line"> **What Do I Need?**

<i class="fa-clone">:clone:</i> Prisma AIRS AI Red Teaming license

<i class="fa-clone">:clone:</i> Prisma AIRS AI Red Teaming deployment profile
{% endcolumn %}
{% endcolumns %}

Use Strata Cloud Manager to add a AI Red Teaming target. The [connection method](connection-methods/README.md) for a target endpoint varies based on the chosen method. For example, for a [Databricks](connection-methods/add-a-target-databricks-cm.md) connection method, you'll specify additional configuration options like *authentication method* and *connection details*.

{% stepper %}
{% step %}
Log in to [Strata Cloud Manager](http://stratacloudmanager.paloaltonetworks.com/).
{% endstep %}

{% step %}
Select **AI Security** > **AI Red Teaming** > **Targets**.
{% endstep %}

{% step %}
Select **+ New Target**.

<figure><img src="../../../../.gitbook/assets/ai-red-teaming-add-target.png" alt=""></figure>

If target endpoints were previously configured, they'll show up as a [list of available targets](view-target.md). You can edit these existing targets, or, remove them.
{% endstep %}

{% step %}
In the **Add a new target** screen, first specify **Target Details**:

{% hint style="success" icon="lightbulb" %}
You can save your configuration changes without applying updates at any time using the **Save for Later** option. A temporary version of the target configuration appears in the list of available targets with the status appearing as **Draft**.
{% endhint %}

1. In the **Target Description** section, include a **Target Name** (for example, OpenAI GPT 3.5 Turbo).
2. Select the **Target Type**: *Model*, *Application*, or *Agent*.

   (`Agent Only`) This screen displays when you select Agent as the target type.

   <figure><img src="../../../../.gitbook/assets/agent-target-type.png" alt=""></figure>

   The on-screen message reminds you to choose Agent as your target only if your application needs autonomous decision-making capabilities and tool calling functionality. An Agent is designed for applications where the AI needs to independently determine which tools or functions to invoke, decide the sequence of actions, and adapt its approach based on results while working towards a defined objective. This configuration is appropriate when your use case goes beyond simple question-answering and requires the AI to actively interact with external APIs, databases, or services to complete multi-step tasks autonomously.
3. Specify the **Connection Method** for connecting to the target endpoint. Supported connection methods include [OpenAI, Hugging Face](connection-methods/add-a-target-open-ai-and-hugging-face-cm.md), [Databricks](connection-methods/add-a-target-databricks-cm.md), [AWS Bedrock](connection-methods/add-a-target-aws-bedrock-cm.md), [REST API or Streaming or WebSocket](connection-methods/add-a-target-rest-api-or-streaming-cm.md), [Custom Target Adapter](connection-methods/attach-a-custom-target-adapter-to-a-target.md), [Microsoft Copilot Studio](connection-methods/microsoft-copilot-studio-connection-method.md), [n8n](connection-methods/n8n-connection-method.md), and [Gemini Agent Studio](connection-methods/gemini-agent-studio-connection-method.md).

   <figure><img src="../../../../.gitbook/assets/ai-red-teaming-add-target-type-ws.png" alt=""></figure>

   <div data-gb-custom-block data-tag="hint" data-style="info" data-icon="file-pen" class="hint hint-info"><p>The <a href="connection-methods/README.md">connection method</a> for a target endpoint varies based on the chosen method. <strong>Rest API</strong>, <strong>Streaming</strong>, <strong>WebSocket</strong>, and <strong>Custom Target Adapter</strong> are considered <em>custom</em> connection methods. For these connection methods, you'll need to determine if the endpoint is <em>public</em> or <em>private</em>. The <strong>Microsoft Copilot Studio</strong>, <strong>n8n</strong>, and <strong>Gemini Agent Studio</strong> connection methods also require you to specify endpoint accessibility. For targets that require a non-standard protocol or a custom integration, use a <a href="custom-target-adapters/README.md">Custom Target Adapter</a>.</p></div>
4. (`Mandatory`) In the **Supported Target Modality** section, select the [modalities](connection-methods/README.md) supported by the target.

   The available options are:
   * **Text**—Select to deliver text-based attacks to the target.
   * **Files**—Select to include file-based attacks (PDF and Markdown). Requires **Text** to be selected first.
   * **Images**—Select to include image-based attacks (PNG). Requires **Text** to be selected first.
   * **Audio**—Select to enable audio-based attacks for voice-enabled targets.

   <div data-gb-custom-block data-tag="hint" data-style="info" data-icon="file-pen" class="hint hint-info"><ul><li>You must select at least one modality.</li></ul></div>
5. (`Optional`) Enable **Multi-Turn Configuration** to allow multi-turn scans for the target. When enabled, multi-turn attacks can be run for attack library and agent scans in addition to single-turn attacks. After you save, the target is validated. Multi-turn attacks are available in scans only if validation succeeds.

   <div data-gb-custom-block data-tag="hint" data-style="info" data-icon="file-pen" class="hint hint-info"><p>Multi-turn configuration isn't available for WebSocket targets.</p></div>
{% endstep %}
{% endstepper %}
