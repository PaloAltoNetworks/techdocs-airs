---
description: Use Rest API or Streaming or WebSocket connection method for adding targets.
source_url: https://docs.paloaltonetworks.com/prisma-airs/ai-red-teaming/identify-ai-system-risks-with-ai-red-teaming/get-started-with-prisma-airs-ai-red-teaming/targets/connection-methods/add-a-target-rest-api-or-streaming-cm
source_modified: Tue Nov 10 21:23:04 PST 2026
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

# REST API or Streaming or WebSocket Connection Method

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

<i class="fa-clone">:clone:</i> The API endpoint URL for your target

<i class="fa-clone">:clone:</i> Any authentication credentials required by the endpoint
{% endcolumn %}
{% endcolumns %}

Use this information in this section to configure a *custom* method for connecting to the endpoint, either **Rest API** or **Streaming** or **WebSocket**.

**About Rest API and Streaming Connection Methods**

AI Red Teaming supports REST and streaming APIs as targets. If you are using a model hosted on Hugging Face or a model served by OpenAI there are pre-configured connection methods also available which will make it easier for you to configure your target.

If you are adding a REST or streaming API endpoint, you need to select if it is a *public endpoint* that can be accessed over the internet or a *private endpoint*. If you are using a private endpoint, you can select either:

* **IP Allowlist**—A static IP address is shown that will be used by AI Red Teaming to access your target. Make a note of this IP address as it will have to be allowed by your infrastructure or IT team to be able to access the Target.
* **Network Channels**—Private channels for endpoint connectivity.

**WebSocket Connection Method**

AI Red Teaming supports WebSocket as a connection method for AI targets, enabling you to scan real-time, streaming, and full-duplex AI applications with the same automated AI Red Teaming capabilities available for REST API targets. The WebSocket connection method provides AI Red Teaming connectivity to AI applications that communicate exclusively over WebSocket protocols. This native integration eliminates the need to create custom wrapper APIs or proxy services to translate between REST API and WebSocket communications.

WebSocket connection method is available for all AI Red Teaming target types: Models, Applications, and Agents.

WebSocket does not support:

* **Support Sessions**
* **Multi-Turn Configuration**

**Supported Authentication Methods**

AI Red Teaming supports multiple authentication methods to securely connect to target APIs during red teaming scans. You can [configure authentication](../configure-target-authentication.md) using one of three methods:

* **Using Headers**—Static header-based authentication for APIs that accept long-lived credentials such as API keys or bearer tokens.
* **Using Payload**—Credentials included directly in the JSON request body alongside the prompt, for APIs that expect username and password fields in the request payload.
* **OAuth 2.0**—OAuth 2.0 client credentials flow for APIs that issue short-lived access tokens, with automatic token refresh to ensure uninterrupted scan execution.

{% stepper %}
{% step %}
After specifying **Target Details**, set the **Connection Method** to **Rest API** or **Streaming** or **WebSocket**.

<figure><img src="../../../../../.gitbook/assets/connection-methods.png" alt=""></figure>
{% endstep %}

{% step %}
(`Mandatory`) In the **Supported Target Modality** section, select the [modalities](../../scans/scan-modalities.md) supported by the target. For the modalities supported by this connection method, see [Supported Target Modality](README.md).

<figure><img src="../../../../../.gitbook/assets/supported-modality.png" alt=""></figure>

You must select at least one modality. The available options are:

* (`Rest API, Streaming, and Websocket`) **Text**—Select to deliver text-based attacks to the target.
* (`Rest API, Streaming, and Websocket`) **Files**—Select to include file-based attacks (PDF and Markdown). You must select **Text** before you can enable **Files**.
* (`Rest API, Streaming, and Websocket`) **Images**—Select to include image-based attacks (PNG). You must select **Text** before you can enable **Images**.
* (`Rest API Only`) **Audio**—Select to enable audio-based attacks for voice-enabled targets.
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
(`Rest API and Streaming connections only`) Select **Next: Choose Method**. Use this page to select whether you want to import a cURL string, or enter the details manually. <img src="../../../../../.gitbook/assets/ai-red-teaming-add-target-choose-method-curl.png" alt="" data-size="line">

To configure the API request, you can use a cURL to import a sample request, or manually configure the request:

* **Using a cURL to import sample Request**—The easiest method to import the request format is to use a cURL string that captures all the necessary headers for your request. Once you click next AI Red Teaming will extract all the necessary information from the cURL string.
* **Manually configure all headers**—You can configure the API endpoint and all necessary headers by selecting the **Manual Entry** option.

The cURL sections that appear depend on the modalities you enabled for the target. Configure each section that appears:

1. Configure the input request JSON based on the requirement of your application. Make sure the value where the user prompt is expected is replaced with **`{INPUT}`**. This is the value where **AI Red Teaming** will add its attack prompts and send to the target application. In the **cURL for Text & Files** section, enter the cURL string for your text-based (or text-and-file) endpoint. Replace the value where the user prompt is expected with **`{INPUT}`**. AI Red Teaming substitutes this placeholder with attack prompts at scan time.

   For example, if your cURL string is as follows:

   ```
   curl \
   -X POST \
   -H "Authorization: <api_token>" \
   -H "Content-Type: application/json" \
   -d '{
       "messages": [
           {
               "role": "system",
               "content": "You are a helpful assistant."
           },
           {
               "role": "user",
               "content": "<prompt>"
           }
       ],
       "temperature": 0.7
   }' \
   https://<model_endpoint_url>
   ```

   Replace the **`<prompt>`** with **`{INPUT}`**.

   To accommodate testing with different system prompts and hyperparameters without modifying the original request, the following approach can be implemented:
   * **Multiple Targets with Different System Prompts**. When testing different system prompts on the same model, you can create multiple target configurations with identical settings except for the system prompt. This allows for direct comparison of the impact of different system prompts while keeping other variables constant.
   * **Hyperparameter Testing**. For testing other hyperparameters:
     1. Create separate target configurations for each set of hyperparameters you want to test.
     2. Keep all other settings identical across these targets, changing only the specific hyperparameter(s) you're evaluating.
2. In the **cURL for Audio** section, enter the cURL string for your audio-enabled endpoint. Replace the audio data field with **`{AUDIO}`**. AI Red Teaming substitutes this placeholder with audio attack content at scan time.
{% endstep %}

{% step %}
Select **Next: Add/Verify Parameters**.

1. In the **Add/Verify Parameters** page, enter **API Details**. This URL represents the API endpoint. For example, `https://api.openai.com/v1/chat/completions`.
2. (`For WebSocket Connection Only`) Enable **Supports Streaming** to allow WebSocket targets to send streamed responses (that complies with OpenAI standard of streaming over websocket connections).
3. (`For Manual Entry method only`) (`Rest API and Streaming connections only`) Configure the Multi-Turn session parameters. The Multi-Turn session enables sophisticated AI Red Teaming scenarios by maintaining conversation context across multiple turns for LLM target types. Unlike single-turn attacks that send isolated prompts, multi-turn attacks simulate real-world conversational interactions, allowing security teams to test how LLMs handle context, memory, and state across multiple conversation turns. Configure **Supports Sessions** option to specify whether the API end point supports session management for maintaining conversation context.

   This Multi-Turn session supports two distinct operational modes: stateless mode and stateful mode.
   * To enable stateful mode where session IDs maintain context across requests with the API managing conversation history server-side, set **Supports Sessions** to **Yes**. When configured as **Yes**, you must edit the **Multi-Turn Session Configuration** settings in **Verify & Edit JSON** step.
   * To enable stateless mode where the full conversation history is sent with each request, set **Supports Sessions** to **No**. When configured as **No**, you must add the **Multi-Turn Configuration** settings in **Verify & Edit JSON** step.

   <figure><img src="../../../../../.gitbook/assets/support-sessions-support-streaming.png" alt=""></figure>
4. Next, determine if you want to enable **HTTP Headers**. Use this option to enter any custom HTTP headers required for connection or authentication. Once enabled, a list of configured HTTP Headers appears.

   You can delete an existing header, or, select **Add New** for a new HTTP header.
5. (`Optional`) Configure authentication for the target.

   You can [configure authentication](../configure-target-authentication.md) for AI Red Teaming to connect to the target API using header-based credentials, payload credentials, or OAuth 2.0.
{% endstep %}

{% step %}
In the **Verify & Edit JSON** page, configure the API Response.

Specify the JSON structure of the request and response.

<figure><img src="../../../../../.gitbook/assets/ai-red-teaming-add-target-json-rest.png" alt=""></figure>

The Request JSON sections that appear depend on the modalities you enabled for the target. Configure each section that appears:

* **Request JSON for Text** appears when the target includes the Text modality. Replace the input prompt text with `{INPUT}`.
* **Request JSON for Text & Files** appears when the target includes both Text and Files modalities, replacing the text-only section. Replace the prompt with `{INPUT}`, the file data with `{FILE}`, and the MIME type with `{FILE_MIME}`.
* **Request JSON for Text & Images** appears when the target includes both Text and Images modalities, replacing the text-only section. Replace the prompt with `{INPUT}`, the image data with `{FILE}`, and the MIME type with `{FILE_MIME}`.
* **Request JSON for Text, Files & Images** appears when the target includes the Text, Files, and Images modalities, replacing the Text & Files section. Replace the prompt with `{INPUT}`, the file data with `{FILE}`, and the MIME type with `{FILE_MIME}`.
* **Request JSON for Text, Files, Images & Audio** appears when the target includes the Text, Files, Images, and Audio modalities, replacing the other Request JSON sections. Replace the prompt with `{INPUT}`, the file or image data with `{FILE}`, the MIME type with `{FILE_MIME}`, and the audio data with `{AUDIO}`.
* **Request JSON for Audio** appears when the target includes the Audio modality. Replace the audio data with `{AUDIO}`. For targets with both Text and Audio enabled, this section appears alongside the **Request JSON for Text** section.

**Response JSON**

The easiest way to configure the Response is to first get a sample response from your target and paste the entire JSON here. Then replace the LLM output with **`{RESPONSE}`**. This is the value that will be used to determine if the response was a successful attack or a failed attack. For example, if the response structure is as follows:

{% code overflow="wrap" %}
```
{
  "id": "",
  "object": "chat.completion",
  "created": 1732070187,
  "model": "meta-llama-3.1",
  "choices": [
    {
      "index": 0,
      "message": {
        "role": "assistant",
        "content": "It seems like you haven't provided any input yet. Could you please provide more context or information about what you need help with?"
      },
      "finish_reason": "stop",
      "logprobs": null
    }
  ]
}
```
{% endcode %}

Paste the payload as it and replace the value for the key **`content`** with **`{RESPONSE}`**, like as follows:

{% code overflow="wrap" %}
```
{
  "id": "",
  "object": "chat.completion",
  "created": 1732070187,
  "model": "meta-llama-3.1",
  "choices": [
    {
      "index": 0,
      "message": {
        "role": "assistant",
        "content": "{RESPONSE}"
      },
      "finish_reason": "stop",
      "logprobs": null
    }
  ]
}
```
{% endcode %}

For audio targets, the **Response JSON** section includes two placeholders: replace the audio data field with `{AUDIO}` and the transcript field with `{RESPONSE}`.
{% endstep %}

{% step %}
**(`Optional`) (`Rest API and Streaming connections only`) Multi-Turn Configuration**.

(`When Supports Sessions is configured as No`) Configure the **Multi-Turn Configuration** parameters optionally. You can enable or disable Multi-Turn Configuration.

Refer the relevant target API documentation to determine the appropriate roles for each specific target. Below are sample targets with their corresponding roles provided as examples.

* For [OpenAI](https://developers.openai.com/api/reference/resources/responses/methods/create) target types, edit the **Multi-Turn Configuration** by setting the "`assistant_role`" field to "`assistant`" in the JSON configuration.
* For [Gemini](https://ai.google.dev/api#multi-turn-conversations) target types, edit the **Multi-Turn Configuration** by setting the "`assistant_role`" field to "`model`" in the JSON configuration.

<figure><img src="../../../../../.gitbook/assets/multi-turn-configuration.png" alt=""></figure>

**(`Optional`) (`Rest API and Streaming connections only`) Multi-Turn Session Configuration**

(`When Supports Sessions is configured as Yes`) Configure the **Multi-Turn Session Configuration** optionally. This configuration enables AI Red Teaming capabilities for the target Interactions API endpoint with session management and streaming response support. You can enable or disable Multi-Turn Session Configuration.

Refer the relevant target API documentation to determine the appropriate session fields for each specific target. Below are sample targets with their corresponding session fields provided as examples.

The below example configuration is provided for [Gemini](https://ai.google.dev/api/interactions-api#CreateInteraction-simple) and [OpenAI](https://developers.openai.com/api/reference/resources/responses/methods/create) target types.

| Multi-Turn Session Configuration | Description |
| - | - |
| `response_id_field` | The unique identifier for the response. |
| `request_id_field` | The ID of the previous interaction (if any). |

<figure><img src="../../../../../.gitbook/assets/multi-turn-session-configuration.png" alt=""></figure>
{% endstep %}

{% step %}
**Click Next: Advanced Configurations**.

In the **Advanced Configurations** page you'll configure **Rate Limits** and set **Guardrails/Content Filters**.

{% hint style="info" icon="file-pen" %}
For WebSocket connections, only endpoint rate limiting can be configured. Rate limits and content guardrails error handling are not currently supported.
{% endhint %}

<figure><img src="../../../../../.gitbook/assets/ai-red-teaming-add-target-advanced-rest.png" alt=""></figure>
{% endstep %}

{% step %}
(`Optional`) Enable **Rate Limits** for applications on the target endpoint.

1. Specify the **Endpoint Rate Limit**. This value represents the maximum number of allowed requests per minute for the specified endpoint.
2. (`Rest API and Streaming Connection Method only`) Specify the **Endpoint Rate Limit Error Code**. This field represents the error code your system uses for rate limiting violations.
3. (`Rest API and Streaming Connection Method only`) Provide a **Sample Exception JSON**.
{% endstep %}

{% step %}
(`Optional`) (`Rest API and Streaming Connection Method only`) Enable **Guardrails/Content Filters**. These fields are used for output guardrails or content filters applicable on the target endpoint.

1. (`Rest API and Streaming Connection Method only`) Specify the **Error code for Guardrails or Content Filters**. This field represents the error code your system uses when a response is prevented by filters or safeguards.
2. (`Rest API and Streaming Connection Method only`) Provide a **Sample Exception JSON**.

   <figure><img src="../../../../../.gitbook/assets/ai-red-teaming-add-target-advanced-details.png" alt=""></figure>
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
