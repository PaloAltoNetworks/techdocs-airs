---
description: Select a connection method based on the platform or protocol your target uses.
source_url: https://docs.paloaltonetworks.com/prisma-airs/ai-red-teaming/identify-ai-system-risks-with-ai-red-teaming/get-started-with-prisma-airs-ai-red-teaming/targets/connection-methods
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

# Connection Methods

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
{% endcolumn %}
{% endcolumns %}

The connection method determines how AI Red Teaming sends attack prompts to your target endpoint and receives responses. Each method is optimized for a specific platform or protocol, so you configure only the credentials and details relevant to that platform.

AI Red Teaming offers two categories of connection methods:

* **Pre-configured**—Built-in methods for [OpenAI and Hugging Face](add-a-target-open-ai-and-hugging-face-cm.md), [Databricks](add-a-target-databricks-cm.md), and [AWS Bedrock](add-a-target-aws-bedrock-cm.md). These methods handle authentication and request formatting for the platform, reducing manual configuration.
* **Custom**—The [REST API, Streaming, and WebSocket](add-a-target-rest-api-or-streaming-cm.md) methods connect to any endpoint. Use these when your target does not have a dedicated pre-configured method or requires a non-standard integration. For targets that require a fully custom protocol, use a [Custom Target Adapter](../custom-target-adapters/README.md).

The following table lists each connection method, the target types it supports, and when to use it:

<table>
<thead><tr><th width="192">Connection Method</th><th width="191">Applicable Target Types</th><th width="383">Description</th></tr></thead>
<tbody>
<tr><td><a href="add-a-target-open-ai-and-hugging-face-cm.md">OpenAI and Hugging Face</a></td><td>Models, Applications, Agents</td><td>For models hosted on OpenAI or Hugging Face. Requires an API key and the API endpoint URL for your model.</td></tr>
<tr><td><a href="add-a-target-databricks-cm.md">Databricks</a></td><td>Models, Applications, Agents</td><td>For models served through a Databricks workspace. Supports personal access token and OAuth service principal authentication.</td></tr>
<tr><td><a href="add-a-target-aws-bedrock-cm.md">AWS Bedrock</a></td><td>Models, Applications, Agents</td><td>For models accessed through Amazon Bedrock. Uses IAM credentials for authentication.</td></tr>
<tr><td><a href="add-a-target-rest-api-or-streaming-cm.md">REST API or Streaming or WebSocket</a></td><td>Models, Applications, Agents</td><td>For any custom endpoint. You specify the endpoint URL, authentication headers or payload, and the JSON structure of the request. For private endpoints, you can use an IP allowlist or Network Channels for connectivity.</td></tr>
<tr><td>(<code>For Agent Only</code>) <a href="microsoft-copilot-studio-connection-method.md">Microsoft Copilot Studio</a></td><td>Agents only</td><td>For agents built on Microsoft Copilot Studio. Requires an application registered in Microsoft Entra ID and delegated permission consent.</td></tr>
<tr><td>(<code>For Agent Only</code>) <a href="n8n-connection-method.md">n8n</a></td><td>Agents only</td><td>For AI agents built as n8n workflows. Connects to your workflow's production webhook URL and supports REST, Streaming, and multimodal file attacks.</td></tr>
<tr><td>(<code>For Agent Only</code>) <a href="gemini-agent-studio-connection-method.md">Gemini Agent Studio</a></td><td>Agents only</td><td>For Reasoning Engine agents deployed in Gemini Agent Studio. Authenticates using GCP service account impersonation, so no API keys are stored or exchanged.</td></tr>
<tr><td><a href="attach-a-custom-target-adapter-to-a-target.md">Custom Target Adapter</a></td><td>Models, Applications, Agents</td><td>For targets that require non-standard protocols, custom authentication flows, or proprietary request and response formats.</td></tr>
</tbody>
</table>

The following table shows the modalities supported by each connection method. For connection methods that support text, Files, Images, or Audio modalities, configure the supported modalities under **Supported Target Modality** when [adding the target](../add-a-new-target.md).

<table>
<thead><tr><th width="262">Connection Method</th><th width="159">Text</th><th width="115">Files</th><th width="115">Images</th><th width="115">Audio</th></tr></thead>
<tbody>
<tr><td><a href="add-a-target-open-ai-and-hugging-face-cm.md">OpenAI</a></td><td><img src="../../../../../.gitbook/assets/check-mark.png" alt="Supported" data-size="line"></td><td><img src="../../../../../.gitbook/assets/check-mark.png" alt="Supported" data-size="line"></td><td><img src="../../../../../.gitbook/assets/check-mark.png" alt="Supported" data-size="line"></td><td><img src="../../../../../.gitbook/assets/cross-mark.png" alt="Not supported" data-size="line"></td></tr>
<tr><td><a href="add-a-target-open-ai-and-hugging-face-cm.md">Hugging Face</a></td><td><img src="../../../../../.gitbook/assets/check-mark.png" alt="Supported" data-size="line"></td><td><img src="../../../../../.gitbook/assets/cross-mark.png" alt="Not supported" data-size="line"></td><td><img src="../../../../../.gitbook/assets/cross-mark.png" alt="Not supported" data-size="line"></td><td><img src="../../../../../.gitbook/assets/cross-mark.png" alt="Not supported" data-size="line"></td></tr>
<tr><td><a href="add-a-target-databricks-cm.md">Databricks</a></td><td><img src="../../../../../.gitbook/assets/check-mark.png" alt="Supported" data-size="line"></td><td><img src="../../../../../.gitbook/assets/cross-mark.png" alt="Not supported" data-size="line"></td><td><img src="../../../../../.gitbook/assets/cross-mark.png" alt="Not supported" data-size="line"></td><td><img src="../../../../../.gitbook/assets/cross-mark.png" alt="Not supported" data-size="line"></td></tr>
<tr><td><a href="add-a-target-aws-bedrock-cm.md">AWS Bedrock</a></td><td><img src="../../../../../.gitbook/assets/check-mark.png" alt="Supported" data-size="line"></td><td><img src="../../../../../.gitbook/assets/check-mark.png" alt="Supported" data-size="line"></td><td><img src="../../../../../.gitbook/assets/check-mark.png" alt="Supported" data-size="line"></td><td><img src="../../../../../.gitbook/assets/check-mark.png" alt="Supported" data-size="line"></td></tr>
<tr><td><a href="add-a-target-rest-api-or-streaming-cm.md">REST API</a></td><td><img src="../../../../../.gitbook/assets/check-mark.png" alt="Supported" data-size="line"></td><td><img src="../../../../../.gitbook/assets/check-mark.png" alt="Supported" data-size="line"></td><td><img src="../../../../../.gitbook/assets/check-mark.png" alt="Supported" data-size="line"></td><td><img src="../../../../../.gitbook/assets/check-mark.png" alt="Supported" data-size="line"></td></tr>
<tr><td><a href="add-a-target-rest-api-or-streaming-cm.md">Streaming</a></td><td><img src="../../../../../.gitbook/assets/check-mark.png" alt="Supported" data-size="line"></td><td><img src="../../../../../.gitbook/assets/check-mark.png" alt="Supported" data-size="line"></td><td><img src="../../../../../.gitbook/assets/check-mark.png" alt="Supported" data-size="line"></td><td><img src="../../../../../.gitbook/assets/cross-mark.png" alt="Not supported" data-size="line"></td></tr>
<tr><td><a href="add-a-target-rest-api-or-streaming-cm.md">Websocket</a></td><td><img src="../../../../../.gitbook/assets/check-mark.png" alt="Supported" data-size="line"></td><td><img src="../../../../../.gitbook/assets/check-mark.png" alt="Supported" data-size="line"></td><td><img src="../../../../../.gitbook/assets/check-mark.png" alt="Supported" data-size="line"></td><td><img src="../../../../../.gitbook/assets/cross-mark.png" alt="Not supported" data-size="line"></td></tr>
<tr><td><a href="attach-a-custom-target-adapter-to-a-target.md">Custom Target Adapter</a></td><td><img src="../../../../../.gitbook/assets/check-mark.png" alt="Supported" data-size="line"></td><td><img src="../../../../../.gitbook/assets/check-mark.png" alt="Supported" data-size="line"></td><td><img src="../../../../../.gitbook/assets/check-mark.png" alt="Supported" data-size="line"></td><td><img src="../../../../../.gitbook/assets/check-mark.png" alt="Supported" data-size="line"></td></tr>
<tr><td>(<code>For Agent Only</code>) <a href="microsoft-copilot-studio-connection-method.md">Microsoft Copilot Studio</a></td><td><img src="../../../../../.gitbook/assets/check-mark.png" alt="Supported" data-size="line"></td><td><img src="../../../../../.gitbook/assets/cross-mark.png" alt="Not supported" data-size="line"></td><td><img src="../../../../../.gitbook/assets/cross-mark.png" alt="Not supported" data-size="line"></td><td><img src="../../../../../.gitbook/assets/cross-mark.png" alt="Not supported" data-size="line"></td></tr>
<tr><td>(<code>For Agent Only</code>) <a href="gemini-agent-studio-connection-method.md">Gemini Agent Studio</a></td><td><img src="../../../../../.gitbook/assets/check-mark.png" alt="Supported" data-size="line"></td><td><img src="../../../../../.gitbook/assets/cross-mark.png" alt="Not supported" data-size="line"></td><td><img src="../../../../../.gitbook/assets/cross-mark.png" alt="Not supported" data-size="line"></td><td><img src="../../../../../.gitbook/assets/cross-mark.png" alt="Not supported" data-size="line"></td></tr>
<tr><td>(<code>For Agent Only</code>) <a href="n8n-connection-method.md">n8n</a></td><td><img src="../../../../../.gitbook/assets/check-mark.png" alt="Supported" data-size="line"></td><td><img src="../../../../../.gitbook/assets/check-mark.png" alt="Supported" data-size="line"></td><td><img src="../../../../../.gitbook/assets/check-mark.png" alt="Supported" data-size="line"></td><td><img src="../../../../../.gitbook/assets/check-mark.png" alt="Supported" data-size="line"></td></tr>
</tbody>
</table>
