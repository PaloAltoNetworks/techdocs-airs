---
description: The typed result objects your adapter functions must return. Only fields marked as required must be set.
source_url: https://docs.paloaltonetworks.com/prisma-airs/ai-red-teaming/identify-ai-system-risks-with-ai-red-teaming/get-started-with-prisma-airs-ai-red-teaming/targets/custom-target-adapters/adapter-contract/adapter-contract-return-types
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

# Return Types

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

## PreProcessResult <a href="#preprocessresult" id="preprocessresult"></a>

Returned by [`pre_process()`](adapter-contract-functions.md).

{% code overflow="wrap" %}
```
PreProcessResult(
    url="https://api.example.com/chat",  # required
    method="POST",                       # optional — HTTP method (default: "POST")
    headers={},                          # optional — request headers
    json_body=None,                      # optional — JSON body (dict or list)
    data=None,                           # optional — form or raw body
    params=None,                         # optional — query-string parameters
)
```
{% endcode %}

{% hint style="info" icon="file-pen" %}
Set `json_body` or `data`, not both. If both are set, `data` takes precedence.
{% endhint %}

## PostProcessResult <a href="#postprocessresult" id="postprocessresult"></a>

Returned by [`post_process()`](adapter-contract-functions.md#pre_processcontext-inference_input).

{% code overflow="wrap" %}
```
PostProcessResult(
    output="the target's reply",  # the reply text; optional if audio_b64 is set
    audio_b64=None,               # optional: an audio reply, base64-encoded
    audio_format=None,            # optional: AudioFormat of the reply, if it differs from what was sent
    session_state=None,           # optional — set only if session state changed this turn;
                                  # None keeps the existing session
)
```
{% endcode %}

Set `output`, `audio_b64`, or both. At least one is required. A reply that contains only audio is valid; AI Red Teaming transcribes the audio. Audio replies require Network Channel client v1.5.0 or later.

## CallTargetResult <a href="#calltargetresult" id="calltargetresult"></a>

Returned by [`call_target()`](adapter-contract-functions.md#post_processcontext-raw_response).

{% code overflow="wrap" %}
```
CallTargetResult(
    output="the target's reply",  # the reply text; optional if audio_b64 is set
    audio_b64=None,               # optional: an audio reply, base64-encoded
    audio_format=None,            # optional: AudioFormat of the reply, if it differs from what was sent
    session_state=None,           # optional — set only if session state changed this turn;
                                  # None keeps the existing session
)
```
{% endcode %}

Set `output`, `audio_b64`, or both. At least one is required.

## AuthResult <a href="#authresult" id="authresult"></a>

Returned by [`authenticate()`](adapter-contract-functions.md#call_targetcontext-inference_input).

{% code overflow="wrap" %}
```
AuthResult(
    ttl=3600,               # required — seconds to cache before re-authenticating
    data={"token": "..."},  # required — any dict; available as context.auth in other functions
)
```
{% endcode %}

## SessionPreProcessResult

Returned by [`session_pre_process()`](adapter-contract-functions.md#authenticatecontext).

{% code overflow="wrap" %}
```
SessionPreProcessResult(
    session_state={"session_id": "..."},  # required — any dict; available as context.session
                                          # in pre_process, post_process, and call_target
)
```
{% endcode %}
