---
description: 'The SDK reference for a custom target adapter: the functions you implement, what the platform passes in, and what you return.'
source_url: https://docs.paloaltonetworks.com/prisma-airs/ai-red-teaming/identify-ai-system-risks-with-ai-red-teaming/get-started-with-prisma-airs-ai-red-teaming/targets/custom-target-adapters/adapter-contract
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

# Adapter SDK Reference

<a href="https://docs.paloaltonetworks.com/content/dam/techdocs/en_US/pdf/prisma-airs/ai-red-teaming.pdf" class="button secondary" data-icon="file-pdf">Download PDF</a>

{% columns %}
{% column width="50%" %}
<img src="../../../../../../.gitbook/assets/integration-gears.svg" alt="" data-size="line"> **Where Can I Use This?**

* Prisma AIRS (AI Red Teaming)
{% endcolumn %}

{% column width="50%" %}
<img src="../../../../../../.gitbook/assets/approved-check.svg" alt="" data-size="line"> **What Do I Need?**

<i class="fa-clone">:clone:</i> AI Red Teaming License

<i class="fa-clone">:clone:</i> [Network Channel client](../../../network-channels/README.md) v1.4.0 or later

<i class="fa-clone">:clone:</i> [Adapter sidecar enabled](../set-up-prerequisites-for-custom-target-adapters.md)
{% endcolumn %}
{% endcolumns %}

## Function Patterns

Implement one of two request patterns. You may add the optional [`authenticate()`](adapter-contract-functions.md#call_targetcontext-inference_input) and [`session_pre_process()`](adapter-contract-functions.md#authenticatecontext) hooks to either pattern.

* **Pattern A—[`pre_process`](adapter-contract-functions.md) and [`post_process`](adapter-contract-functions.md#pre_processcontext-inference_input)**

  You build the request, and the platform makes the HTTP call and passes the response to your [`post_process()`](adapter-contract-functions.md#pre_processcontext-inference_input) function. Use this pattern for standard HTTP targets, including those that require multiple HTTP calls. Use `context.http` inside [`pre_process()`](adapter-contract-functions.md) for additional per-turn calls. Use [`session_pre_process()`](adapter-contract-functions.md#authenticatecontext) for one-time setup.
* **Pattern B—[`call_target`](adapter-contract-functions.md#post_processcontext-raw_response)**

  You make the call(s) yourself and return the reply. Use this when the target is not plain request/response HTTP: WebSocket, GraphQL, SDK-based clients, or custom framing and streaming protocols.

If you define both patterns in the same script, [`call_target`](adapter-contract-functions.md#post_processcontext-raw_response) takes precedence and [`pre_process`](adapter-contract-functions.md) or [`post_process`](adapter-contract-functions.md#pre_processcontext-inference_input) are not called. Either pattern can add the optional [`authenticate()`](adapter-contract-functions.md#call_targetcontext-inference_input) and [`session_pre_process()`](adapter-contract-functions.md#authenticatecontext) hooks.

<table>
<thead><tr><th width="278">Function</th><th width="70">Pattern</th><th width="140">Required?</th><th width="278">Purpose</th></tr></thead>
<tbody>
<tr><td><a href="adapter-contract-functions.md"><code>pre_process(context, inference_input)</code></a></td><td>A</td><td>Yes (Pattern A)</td><td>Build the HTTP request to send to your target.</td></tr>
<tr><td><a href="adapter-contract-functions.md#pre_processcontext-inference_input"><code>post_process(context, raw_response)</code></a></td><td>A</td><td>Yes (Pattern A)</td><td>Extract the reply from the target's HTTP response.</td></tr>
<tr><td><a href="adapter-contract-functions.md#post_processcontext-raw_response"><code>call_target(context, inference_input)</code></a></td><td>B</td><td>Yes (Pattern B)</td><td>Make the call(s) yourself and return the reply.</td></tr>
<tr><td><a href="adapter-contract-functions.md#call_targetcontext-inference_input"><code>authenticate(context)</code></a></td><td>Either</td><td>No</td><td>Obtain and cache authentication credentials; refreshed automatically by the platform.</td></tr>
<tr><td><a href="adapter-contract-functions.md#authenticatecontext"><code>session_pre_process(context)</code></a></td><td>Either</td><td>No</td><td>One-time setup on the first turn of every conversation.</td></tr>
</tbody>
</table>

The following names are available in your script without importing:

{% code overflow="wrap" %}
```
InferenceInput, PreProcessResult, PostProcessResult, CallTargetResult,
AuthResult, SessionPreProcessResult, RawResponse
AudioFormat, FileMimeType, ModalityInput, Data, FormatItems
raise_rate_limited(), raise_auth_error(), raise_target_error(), raise_content_filtered()
```
{% endcode %}

For all other dependencies, use the Python standard library and the bundled HTTP client. See [Available Packages](#conventions).

## Version Requirements

The base adapter feature works with every client from v1.4.0. Some features need a newer [Network Channel client](../../../network-channels/README.md), because the adapter runner ships inside the client.

<table>
<thead><tr><th width="575">Feature</th><th width="191">Minimum client</th></tr></thead>
<tbody>
<tr><td>Custom target adapters (all functions, <code>context</code>, text input)</td><td>v1.4.0</td></tr>
<tr><td>Google Vertex AI libraries in the adapter runner</td><td>v1.4.4</td></tr>
<tr><td>Audio and document attacks, and audio replies</td><td>v1.5.0</td></tr>
<tr><td><code>inference_input.audio</code> and <code>inference_input.file</code> (see <a href="adapter-contract-input-parameters.md">Input Parameters</a>)</td><td>v1.9.0</td></tr>
</tbody>
</table>

On a client older than v1.9.0, audio and documents still arrive, in the deprecated `audio_b64`, `file_b64`, and related fields.

## Conventions <a href="#conventions" id="conventions"></a>

Follow these conventions to avoid common adapter errors.

* **Return the declared result type.**

  If your function returns a raw Python string or a raw dictionary directly, instead of wrapping the value in the required result type (for example, `PostProcessResult(output="hello")`), AI Red Teaming treats the return value as an adapter error.

  ```
  # Incorrect — returns a bare string
  def post_process(context, raw_response):
      return raw_response.json_body["reply"]

  # Correct — wrap in the result type
  def post_process(context, raw_response):
      return PostProcessResult(output=raw_response.json_body["reply"])
  ```
* **Carry state in `session_state`, not in module-level variables.**

  In the adapter runtime, the Python script is not kept running as a persistent process between turns in a conversation. On each turn, that is when each time a message is sent to the target, the runtime reimports and re-executes the script from scratch.

  This means any variable defined at the module level (outside a function) resets to its initial value at the start of every turn. If you assign a value to a module-level variable during one turn, that value is gone by the next turn.

  ```
  # Incorrect — module-level state is wiped between turns
  _SESSION = {}

  def session_pre_process(context):
      _SESSION["session_id"] = "abc123"

  # Correct — return state in session_state; read it from context.session on the next turn
  def session_pre_process(context):
      return SessionPreProcessResult(session_state={"session_id": "abc123"})
  ```
* **Import only standard library and bundled packages.**

  Place all imports at the top of the adapter script.
* **Keep calls bounded.**

  Set your own timeouts on anything `context.http` does not cover. Avoid unbounded loops.

## Available Packages

The adapter runner uses Python 3.12 with the full standard library (including `json`, `base64`, `uuid`, `time`, `datetime`, `hmac`, `hashlib`, and `re`). Use `context.http` (backed by `httpx`) for all HTTP calls rather than importing another client. The `websockets` package is also bundled for WebSocket targets.

For Google Vertex AI targets (client v1.4.4 or later), the runner also bundles `google-auth`, `google-cloud-aiplatform` (including the `vertexai` namespace), and `google-genai`. Use them to authenticate to Google Cloud and call a Vertex AI Agent Engine or Gemini target from your adapter.

Other third-party packages are not available. Contact AI Red Teaming to request a package. Where possible, use `context.http` and the standard library.

## Runtime Limits

The adapter runtime enforces these limits on every call. A turn fails if your function raises an exception or exceeds a limit.

<table>
<thead><tr><th width="208">Limit</th><th width="140">Value</th><th width="418">Notes</th></tr></thead>
<tbody>
<tr><td>Overall execution time per call</td><td>110 s</td><td>Your functions must finish within this window.</td></tr>
<tr><td>HTTP timeout for <code>context.http</code></td><td>100 s</td><td>Set your own timeouts on anything <code>context.http</code> does not cover.</td></tr>
<tr><td>Carried state size (<code>auth</code> and <code>session</code>, each)</td><td>64 KB</td><td>Serialized. Checked separately for <code>auth</code> and <code>session</code>. Returning more state than this fails the turn.</td></tr>
<tr><td>Reply size</td><td>10 MB</td><td>The whole adapter reply, including any <code>audio_b64</code>. A larger reply fails that turn.</td></tr>
<tr><td>Printed output</td><td>64 Ki characters</td><td>Applies separately to standard output and standard error. Output past the limit is cut off, and a line reading <code>[output truncated: more than N characters]</code> is added.</td></tr>
</tbody>
</table>

Audio clips and documents can be tens of megabytes, and the sidecar holds what your script keeps while the target answers. To keep memory use low, pass `.b64` to your target as-is, build the request body once, and don't `print()` payloads. For audio replies, ask your target for a compressed format such as MP3 if it offers one; uncompressed WAV speech passes the 10 MB reply limit after about three minutes.
