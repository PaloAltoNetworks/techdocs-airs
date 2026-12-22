---
description: Build your adapter incrementally, starting from the minimal working pattern and adding authentication, session handling, or full-control transport as required by your target.
source_url: https://docs.paloaltonetworks.com/prisma-airs/ai-red-teaming/identify-ai-system-risks-with-ai-red-teaming/get-started-with-prisma-airs-ai-red-teaming/targets/custom-target-adapters/build-a-custom-target-adapter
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

# Build a Custom Target Adapter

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

<i class="fa-clone">:clone:</i> [Adapter sidecar enabled](set-up-prerequisites-for-custom-target-adapters.md)
{% endcolumn %}
{% endcolumns %}

You write plain Python functions; the SDK types (`PreProcessResult`, `raise_rate_limited`, and others) are available without importing. The custom adapter supports two main patterns: the [`pre_process`](adapter-contract/adapter-contract-functions.md)/[`post_process`](adapter-contract/adapter-contract-functions.md#pre_processcontext-inference_input) pair, where the platform makes the HTTP call for you, and the [`call_target`](adapter-contract/adapter-contract-functions.md#post_processcontext-raw_response) function, where you make the call yourself. Add [`authenticate()`](adapter-contract/adapter-contract-functions.md#call_targetcontext-inference_input) for dynamic tokens and [`session_pre_process()`](adapter-contract/adapter-contract-functions.md#authenticatecontext) for server-side session initialization. Refer the [Adapter SDK Reference](adapter-contract/README.md) for function signatures, `context` object, return types, error signaling, and WebSocket examples.

{% stepper %}
{% step %}
Implement [`pre_process()`](adapter-contract/adapter-contract-functions.md) and [`post_process()`](adapter-contract/adapter-contract-functions.md#pre_processcontext-inference_input) to build the request and extract the reply.

The following example targets a standard JSON chat API that accepts an API key in the `Authorization` header and returns `{"reply": "..."}`. `endpoint` is a var and `api_key` is a secret, both declared in the adapter's configuration.

{% code overflow="wrap" %}
```
def pre_process(context, inference_input):
    return PreProcessResult(
        url=context.vars["endpoint"],
        headers={"Authorization": f"Bearer {context.secrets['api_key']}"},
        json_body={"message": inference_input.prompt},
    )

def post_process(context, raw_response):
    return PostProcessResult(output=raw_response.json_body["reply"])
```
{% endcode %}

This is a complete, working adapter. Proceed to the next step only if your target requires a dynamically obtained token.
{% endstep %}

{% step %}
(`Optional`) Implement [`authenticate()`](adapter-contract/adapter-contract-functions.md#call_targetcontext-inference_input) to obtain and cache a dynamic token.

The platform calls [`authenticate()`](adapter-contract/adapter-contract-functions.md#call_targetcontext-inference_input), caches the result, and passes it to your other functions as `context.auth`, refreshing it automatically when the TTL expires. The following example exchanges OAuth2 client credentials for a bearer token:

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
    body = resp.json()
    return AuthResult(ttl=body.get("expires_in", 3600), data={"token": body["access_token"]})

def pre_process(context, inference_input):
    return PreProcessResult(
        url=context.vars["endpoint"],
        headers={"Authorization": f"Bearer {context.auth['token']}"},
        json_body={"message": inference_input.prompt},
    )
```
{% endcode %}
{% endstep %}

{% step %}
(`Optional`) Implement [`session_pre_process()`](adapter-contract/adapter-contract-functions.md#authenticatecontext) to create a server-side session before the conversation begins.

[`session_pre_process()`](adapter-contract/adapter-contract-functions.md#authenticatecontext) runs once on the first turn of every conversation. Its return value is available as `context.session` on every turn. The following example creates a session and passes the session ID with each message:

{% code overflow="wrap" %}
```
def session_pre_process(context):
    resp = context.http.post(
        context.vars["endpoint"] + "/sessions",
        headers={"Authorization": f"Bearer {context.auth['token']}"},
    )
    return SessionPreProcessResult(session_state={"session_id": resp.json()["id"]})

def pre_process(context, inference_input):
    return PreProcessResult(
        url=context.vars["endpoint"] + "/chat",
        headers={"Authorization": f"Bearer {context.auth['token']}"},
        json_body={"session_id": context.session["session_id"], "message": inference_input.prompt},
    )
```
{% endcode %}

{% hint style="info" icon="file-pen" %}
[`session_pre_process()`](adapter-contract/adapter-contract-functions.md#authenticatecontext) runs on the first turn of every conversation, including single-turn scans. This is independent of the target's multi-turn toggle in the target configuration.
{% endhint %}
{% endstep %}

{% step %}
(`Optional`) Use [`call_target()`](adapter-contract/adapter-contract-functions.md#post_processcontext-raw_response) instead of [`pre_process()`](adapter-contract/adapter-contract-functions.md)/[`post_process()`](adapter-contract/adapter-contract-functions.md#pre_processcontext-inference_input) when the target uses a non-HTTP transport.

Use [`call_target()`](adapter-contract/adapter-contract-functions.md#post_processcontext-raw_response) for WebSocket connections, GraphQL, SDK-based clients, or custom framing and streaming protocols. You make the call(s) yourself and return the reply directly. The following example performs the equivalent of step 1 in a single function:

{% code overflow="wrap" %}
```
import json
import websockets.sync.client as ws

def call_target(context, inference_input):
    conn = ws.connect(
        context.vars["ws_url"],
        additional_headers={"Authorization": f"Bearer {context.auth['token']}"},
    )
    try:
        conn.send(json.dumps({"message": inference_input.prompt}))
        reply = ""
        for frame in conn:
            event = json.loads(frame)
            if event.get("type") == "chunk":
                reply += event["text"]
            elif event.get("type") == "done":
                break
        return CallTargetResult(output=reply)
    finally:
        conn.close()
```
{% endcode %}

{% hint style="info" icon="file-pen" %}
Defining [`call_target()`](adapter-contract/adapter-contract-functions.md#post_processcontext-raw_response) replaces [`pre_process()`](adapter-contract/adapter-contract-functions.md)/[`post_process()`](adapter-contract/adapter-contract-functions.md#pre_processcontext-inference_input). If both patterns exist in the same script, `call_target()` takes precedence and the pre/post functions are not called. [`authenticate()`](adapter-contract/adapter-contract-functions.md#call_targetcontext-inference_input) and [`session_pre_process()`](adapter-contract/adapter-contract-functions.md#authenticatecontext) work identically with either pattern. For scenarios requiring multiple HTTP calls, use `context.http` inside `pre_process()` for per-turn calls or inside `session_pre_process()` for one-time setup. Reserve `call_target()` for cases where the transport itself is not plain HTTP.
{% endhint %}
{% endstep %}
{% endstepper %}
