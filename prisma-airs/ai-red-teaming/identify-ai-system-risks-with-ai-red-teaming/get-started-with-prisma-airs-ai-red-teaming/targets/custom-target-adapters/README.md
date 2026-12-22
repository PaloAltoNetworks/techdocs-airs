---
description: A custom target adapter is a Python script that enables AI Red Teaming to communicate with AI targets that the built-in connectors do not support.
source_url: https://docs.paloaltonetworks.com/prisma-airs/ai-red-teaming/identify-ai-system-risks-with-ai-red-teaming/get-started-with-prisma-airs-ai-red-teaming/targets/custom-target-adapters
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

# Custom Target Adapters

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

## What Is a Custom Target Adapter?

A **custom target adapter** is a lightweight Python script that extends AI Red Teaming's connectivity to Applications, Agents, or Models not supported by its built-in connectors. For each red-team prompt, AI Red Teaming passes your script the prompt and your configuration. Your script calls the target, reads the reply, and returns the text to AI Red Teaming. Your adapter code and credentials run on your own infrastructure inside an *adapter sidecar*, alongside the Network Channel client you deploy. No user code and credentials execute in the AI Red Teaming.

Adapters replace bespoke proxy solutions with a standardized and reusable interface. A **bespoke proxy** is a custom-built intermediary server designed for a specific company or user to handle web traffic, rather than a generic or pre-packaged commercial proxy.

The following table compares a bespoke proxy approach with a custom target adapter:

| Without Adapters (Bespoke Proxy) | With a Custom Adapter |
| - | - |
| Each target requires a separate custom-built proxy that you develop and maintain. | You write Python functions to a standard interface. Function signatures, inputs, and return types are already defined for you. |
| You deploy and host the proxy yourself. | The adapter sidecar is bundled in the Network Channel Helm chart and is deployed with a single `helm upgrade`. |
| Manual coordination is required to verify the proxy is running. | The Network Channel heartbeat tells AI Red Teaming the connection is live. |
| You manually configure the endpoint URL, authentication method, request and response format in the web interface for each target. | Your script defines the authentication, request structure, and response parsing. No manual configuration in the web interface is required. |
| Every proxy is purpose-built for a single target and cannot be shared or reused across other targets. | You write one adapter and reuse it across multiple targets, each with its own configuration. |

Use a custom adapter when your target requires any of the following:

* Your target uses a custom request or response format, such as a custom JSON structure, multi-step API calls, or cryptographically signed requests.
* Your target requires a value generated fresh for each request, such as a UUID, timestamp, or nonce in the request body or headers.
* Your target requires a session created before the conversation begins, with the session ID carried across turns.
* Your target uses non-standard authentication, such as a custom token exchange, signed requests, or a multi-step login flow. Standard OAuth does not require an adapter.
* Your target uses a protocol the built-in connectors do not support, such as GraphQL, non-standard WebSocket framing, a multi-call REST flow, an SDK, or a custom streaming pattern.

Use a built-in connector if the only difference from a standard integration is a header value or base URL, or if your target uses standard OAuth.

## Adapter Functions <a href="#adapter-functions" id="adapter-functions"></a>

Implement the functions your target requires. The full function signatures, return types, and error signaling are in the **[Adapter SDK Reference](adapter-contract/README.md)**.

<table>
<thead><tr><th width="255">Function</th><th width="171">When It Runs</th><th width="340">Purpose</th></tr></thead>
<tbody>
<tr><td><a href="adapter-contract/adapter-contract-functions.md"><code>pre_process(context, inference_input)</code></a></td><td>Every turn</td><td>Builds the HTTP request: URL, headers, and body.</td></tr>
<tr><td><a href="adapter-contract/adapter-contract-functions.md#pre_processcontext-inference_input"><code>post_process(context, raw_response)</code></a></td><td>Every turn, after <code>pre_process</code></td><td>Extracts the reply text from the raw HTTP response.</td></tr>
<tr><td><a href="adapter-contract/adapter-contract-functions.md#post_processcontext-raw_response"><code>call_target(context, inference_input)</code></a></td><td>Every turn</td><td>Full-control alternative to <code>pre_process</code>/<code>post_process</code>. You make the call and return the reply directly. Use this for non-HTTP transports such as WebSocket, GraphQL, and SDK-based clients. If defined, <code>call_target</code> takes precedence over <code>pre_process</code>/<code>post_process</code>.</td></tr>
<tr><td><a href="adapter-contract/adapter-contract-functions.md#call_targetcontext-inference_input"><code>authenticate(context)</code></a></td><td>On demand; result is cached and auto-refreshed</td><td>Obtains auth credentials. The platform caches the result and exposes it to other functions as <code>context.auth</code>.</td></tr>
<tr><td><a href="adapter-contract/adapter-contract-functions.md#authenticatecontext"><code>session_pre_process(context)</code></a></td><td>First turn of every conversation, including single-turn scans</td><td>Initializes a server-side session. The return value is available as <code>context.session</code> for all turns in the conversation.</td></tr>
</tbody>
</table>

## Configure Variable Overrides for Variables and Secret

Instead of hard-coding values that change per environment or account, declare them as variables or secret. Your script reads them by key at runtime.

<table>
<thead><tr><th width="192">Type</th><th width="383">What It Stores</th><th width="191">Visibility</th></tr></thead>
<tbody>
<tr><td><strong>Variables</strong></td><td>Non-sensitive values such as URLs, IDs, and model names. For example, read using <code>context.vars["key"]</code>.</td><td>Visible in the web interface.</td></tr>
<tr><td><strong>Secret</strong></td><td>Sensitive values such as API keys, client secrets, and passwords. For example, read using <code>context.secrets["key"]</code>.</td><td>Masked in the web interface and scrubbed from logs.</td></tr>
</tbody>
</table>

{% hint style="info" icon="file-pen" %}
When you attach an adapter to a target, you can override any variable or secret for that target. For example, a different `base_url` for staging or a different account's `api_key`. At scan time, the target's overrides take precedence; values you do not override fall back to the adapter default. Your script reads `context.vars` and `context.secrets` and receives the resolved value.
{% endhint %}

## Runtime Limits

The adapter runtime enforces the following limits on every call. Design your functions to complete within these limits. A turn fails if your function raises an exception or times out.

<table>
<thead><tr><th width="255">Runtime Limit</th><th width="171">Value</th><th width="340">Notes</th></tr></thead>
<tbody>
<tr><td>Overall execution time per call</td><td>110 s</td><td>Your functions must complete within this window.</td></tr>
<tr><td>HTTP timeout for target calls</td><td>100 s</td><td>Applies to <code>context.http</code> calls.</td></tr>
<tr><td>Carried state size (auth and session combined)</td><td>64 KB</td><td>Serialized. Oversized session state ends the conversation.</td></tr>
<tr><td>Cold start</td><td>~50–200 ms</td><td>The script is loaded fresh per request.</td></tr>
<tr><td>Available packages</td><td>stdlib, <code>httpx</code>, <code>websockets</code></td><td>Contact AI Red Teaming to request additional packages.</td></tr>
</tbody>
</table>

A turn succeeds only when your function returns cleanly. A raised exception or timeout marks the turn as failed. Avoid unbounded loops, and set explicit timeouts on calls that `context.http` does not cover.

## How an Adapter Runs

AI Red Teaming loads and runs your adapter script on every turn:

1. AI Red Teaming sends your script and configuration through the encrypted Network Channel tunnel to the adapter sidecar on your infrastructure.
2. The sidecar loads your script fresh and calls your functions, passing a `context` object that contains your configuration, secrets, authentication state, session state, and a ready-to-use HTTP client.
3. Your code calls the target and returns the reply text.
4. The sidecar returns the reply, any error signals, and your `print()` output to AI Red Teaming.

<figure><img src="../../../../../.gitbook/assets/custom-target-adapter.png" alt=""></figure>

{% hint style="info" icon="file-pen" %}
**Your script is stateless.** Module-level globals and variables are discarded between turns.

The only state carried across turns is:

* **auth state** (returned by `authenticate()`, available as `context.auth`), and
* **session state** (returned by `session_pre_process()`, available as `context.session`).

To pass a value between turns, return it as `session_state`.
{% endhint %}

## How to Set Up a Custom Target Adapter

To implement a custom target adapter in your environment, complete the following steps in order:

1. [Set up prerequisites](set-up-prerequisites-for-custom-target-adapters.md). Upgrade the Network Channel Helm chart to v1.4.0 or later, enable the adapter sidecar, and configure a Network Channel for your private endpoint.

   <div data-gb-custom-block data-tag="hint" data-style="info" data-icon="file-pen" class="hint hint-info"><p>An active Network Channel is required to host and execute adapter code.</p></div>
2. [Build the adapter script](build-a-custom-target-adapter.md). Write your Python adapter using Pattern A (`pre_process` and `post_process`) for standard HTTP targets, or Pattern B (`call_target`) for WebSocket, GraphQL, or SDK-based targets. Optionally add `authenticate()` and `session_pre_process()`.
3. [Test and activate the adapter](test-and-validate-a-custom-target-adapter.md). Upload the script in the AI Red Teaming Web Interfaces (**AI Red Teaming** > **Custom Adapters**), run Validate to confirm the adapter runs correctly, then select **Create Adapter** to make it available to targets.
4. [Attach the adapter to a target](../connection-methods/attach-a-custom-target-adapter-to-a-target.md). On a new or existing target, set the **Connection Method** to **Custom Adapter**, select the adapter and Network Channel, and optionally configure per-target variable overrides.
5. [Run a scan](../../scans/start-a-scan.md). Select the target and start a scan. AI Red Teaming routes each red-team prompt through the adapter sidecar to your target and collects the results.
