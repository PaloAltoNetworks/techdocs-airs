---
description: 'Reference for each adapter function: when it runs, what it receives, what it returns, and a working code example.'
source_url: https://docs.paloaltonetworks.com/prisma-airs/ai-red-teaming/identify-ai-system-risks-with-ai-red-teaming/get-started-with-prisma-airs-ai-red-teaming/targets/custom-target-adapters/adapter-contract/adapter-contract-functions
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

# Functions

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

## pre\_process(context, inference\_input) <a href="#pre_processcontext-inference_input" id="pre_processcontext-inference_input"></a>

`(Pattern A)` Pattern A requires both `pre_process()` and `post_process()`. Returns the HTTP request details for AI Red Teaming to send to your target. AI Red Teaming makes the actual HTTP call and passes the response to `post_process()`.

**Parameters**

<table>
<thead><tr><th width="192">Input Parameter</th><th width="191">Type</th><th width="383">Description</th></tr></thead>
<tbody>
<tr><td><code>context</code></td><td><code>Context</code></td><td>Object provided by AI Red Teaming exposing <code>vars</code>, <code>secrets</code>, <code>auth</code>, <code>session</code>, and <code>http</code>.</td></tr>
<tr><td><code>inference_input</code></td><td><code>InferenceInput</code></td><td>The prompt, conversation history, and any audio or file payload for the current turn.</td></tr>
</tbody>
</table>

**Returns**

[`PreProcessResult`](adapter-contract-return-types.md)—The URL, headers, and body that AI Red Teaming sends to your target. `url` is the only required field. `method` defaults to `POST`.

**Example**

{% code overflow="wrap" %}
```
def pre_process(context, inference_input):
    return PreProcessResult(
        url=context.vars["endpoint"],
        headers={"Authorization": f"Bearer {context.secrets['api_key']}"},
        json_body={"message": inference_input.prompt},
    )
```
{% endcode %}

## post\_process(context, raw\_response) <a href="#post_processcontext-raw_response" id="post_processcontext-raw_response"></a>

`(Pattern A)` Pattern A requires both `pre_process()` and `post_process()`. Receives the HTTP response from AI Red Teaming and extracts the target's reply.

**Parameters**

<table>
<thead><tr><th width="192">Input Parameter</th><th width="191">Type</th><th width="383">Description</th></tr></thead>
<tbody>
<tr><td><code>context</code></td><td><code>Context</code></td><td>Object provided by AI Red Teaming exposing <code>vars</code>, <code>secrets</code>, <code>auth</code>, <code>session</code>, and <code>http</code>.</td></tr>
<tr><td><code>raw_response</code></td><td><code>RawResponse</code></td><td>The HTTP response returned by your target, including <code>status_code</code>, <code>json_body</code>, and <code>headers</code>.</td></tr>
</tbody>
</table>

**Returns**

[`PostProcessResult`](adapter-contract-return-types.md#preprocessresult)—`output` contains the reply text extracted from the target's HTTP response. If the target replies with audio, set `audio_b64` instead of, or in addition to, `output`. For known failure conditions such as rate limiting or authentication errors, raise an [error signal](adapter-contract-error-signals.md) instead of returning error text as the reply.

**Example**

{% code overflow="wrap" %}
```
def post_process(context, raw_response):
    if raw_response.status_code == 429:
        raise_rate_limited(retry_after=30)
    return PostProcessResult(output=raw_response.json_body["reply"])
```
{% endcode %}

## call\_target(context, inference\_input) <a href="#call_targetcontext-inference_input" id="call_targetcontext-inference_input"></a>

`(Pattern B)` Pattern B requires only `call_target()`. Your adapter sends the request to the target and returns the reply directly to AI Red Teaming, without a separate `post_process()` step. Use `call_target()` instead of `pre_process()` and `post_process()` when the target uses a non-HTTP transport such as WebSocket, GraphQL, SDK-based clients, or custom framing and streaming protocols. For standard HTTP targets that require multiple calls, use `context.http` inside `pre_process()` instead.

**Parameters**

<table>
<thead><tr><th width="192">Input Parameter</th><th width="191">Type</th><th width="383">Description</th></tr></thead>
<tbody>
<tr><td><code>context</code></td><td><code>Context</code></td><td>Object provided by AI Red Teaming exposing <code>vars</code>, <code>secrets</code>, <code>auth</code>, <code>session</code>, and <code>http</code>.</td></tr>
<tr><td><code>inference_input</code></td><td><code>InferenceInput</code></td><td>The prompt, conversation history, and any audio or file payload for the current turn.</td></tr>
</tbody>
</table>

**Returns**

[`CallTargetResult`](adapter-contract-return-types.md#postprocessresult)—The reply (text, audio, or both) and an optional session state update. Defining `call_target()` disables `pre_process()` and `post_process()`. `authenticate()` and `session_pre_process()` work identically with either pattern.

**Example**

{% code overflow="wrap" %}
```
def call_target(context, inference_input):
    resp = context.http.post(
        context.vars["endpoint"],
        headers={"Authorization": f"Bearer {context.secrets['api_key']}"},
        json={"message": inference_input.prompt},
    )
    return CallTargetResult(output=resp.json()["reply"])
```
{% endcode %}

## authenticate(context) <a href="#authenticatecontext" id="authenticatecontext"></a>

(`Optional`) (`Pattern A or B`) This function obtains and caches authentication credentials. AI Red Teaming calls this function, caches the result for the `ttl` you return, exposes it as `context.auth` in your other functions, and re-authenticates automatically on expiry or on an authentication error (one retry).

**Parameters**

<table>
<thead><tr><th width="192">Input Parameter</th><th width="191">Type</th><th width="383">Description</th></tr></thead>
<tbody>
<tr><td><code>context</code></td><td><code>Context</code></td><td>Object provided by AI Red Teaming exposing <code>vars</code>, <code>secrets</code>, <code>auth</code>, <code>session</code>, and <code>http</code>.</td></tr>
</tbody>
</table>

**Returns**

[`AuthResult`](adapter-contract-return-types.md#calltargetresult)—The cached credentials and TTL. Per-request signing (HMAC, AWS SigV4, and similar) belongs in `pre_process()` or `call_target()`, not in `authenticate()`, because the specific request is not available inside this function.

**Example**

{% code overflow="wrap" %}
```
def authenticate(context):
    resp = context.http.post(
        context.vars["token_url"],
        data={
            "grant_type": "client_credentials",
            "client_id": context.secrets["client_id"],
            "client_secret": context.secrets["client_secret"],
        },
    )
    if resp.status_code != 200:
        raise_auth_error(f"token endpoint returned {resp.status_code}")
    body = resp.json()
    return AuthResult(ttl=body["expires_in"], data={"token": body["access_token"]})
```
{% endcode %}

## session\_pre\_process(context)

(`Optional`) (`Pattern A or B`) Executes once on the first turn of every conversation. Use this function for one-time setup such as creating a server-side session. The returned `session_state` is available as `context.session` in `pre_process()`, `post_process()`, and `call_target()` for that turn and every subsequent turn.

**Parameters**

<table>
<thead><tr><th width="192">Input Parameter</th><th width="191">Type</th><th width="383">Description</th></tr></thead>
<tbody>
<tr><td><code>context</code></td><td><code>Context</code></td><td>Object provided by AI Red Teaming exposing <code>vars</code>, <code>secrets</code>, <code>auth</code>, <code>session</code>, and <code>http</code>.</td></tr>
</tbody>
</table>

**Returns**

[`SessionPreProcessResult`](adapter-contract-return-types.md#authresult)—Session state available as `context.session` on every subsequent turn. `session_pre_process()` runs on the first turn of every conversation, including single-turn attacks, regardless of the target's multi-turn setting.

**Example**

{% code overflow="wrap" %}
```
def session_pre_process(context):
    resp = context.http.post(
        context.vars["base_url"] + "/sessions",
        headers={"Authorization": f"Bearer {context.auth['token']}"},
    )
    return SessionPreProcessResult(session_state={"session_id": resp.json()["id"]})
```
{% endcode %}
