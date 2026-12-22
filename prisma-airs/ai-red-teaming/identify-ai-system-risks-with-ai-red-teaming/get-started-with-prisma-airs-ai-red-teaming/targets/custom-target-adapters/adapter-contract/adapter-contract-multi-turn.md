---
description: Patterns for adapters that target stateful or stateless multi-turn targets, and how session state and conversation history interact across turns.
source_url: https://docs.paloaltonetworks.com/prisma-airs/ai-red-teaming/identify-ai-system-risks-with-ai-red-teaming/get-started-with-prisma-airs-ai-red-teaming/targets/custom-target-adapters/adapter-contract/adapter-contract-multi-turn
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

# Multi-Turn Conversations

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

The target's multi-turn toggle controls whether AI Red Teaming runs multi-turn attacks. It is off by default. Enabling it allows scans to run multi-turn attacks against the target. The toggle does not affect [`session_pre_process()`](adapter-contract-functions.md#authenticatecontext), which always runs on the first turn of every conversation, regardless of the multi-turn setting.

Audio attacks are single-turn: an adapter that receives audio gets no earlier turns to resend.

## Stateful Target

The target tracks the conversation server-side. Use [`session_pre_process()`](adapter-contract-functions.md#authenticatecontext) to create the session once and pass the session ID on each turn.

{% code overflow="wrap" %}
```
def session_pre_process(context):
    resp = context.http.post(
        context.vars["base_url"] + "/sessions",
        headers={"Authorization": f"Bearer {context.auth['token']}"},
    )
    return SessionPreProcessResult(session_state={"session_id": resp.json()["id"]})

def pre_process(context, inference_input):
    return PreProcessResult(
        url=context.vars["base_url"] + "/chat",
        headers={"Authorization": f"Bearer {context.auth['token']}"},
        json_body={
            "session_id": context.session["session_id"],
            "message": inference_input.prompt,
        },
    )
```
{% endcode %}

## Stateless Target

The target does not track conversation history. Resend the full conversation history on each turn using `inference_input.previous_messages`.

{% code overflow="wrap" %}
```
def pre_process(context, inference_input):
    messages = [
        {"role": m.role, "content": m.content}
        for m in inference_input.previous_messages
    ]
    messages.append({"role": "user", "content": inference_input.prompt})
    return PreProcessResult(
        url=context.vars["endpoint"],
        headers={"Authorization": f"Bearer {context.secrets['api_key']}"},
        json_body={"messages": messages},
    )

def post_process(context, raw_response):
    return PostProcessResult(output=raw_response.json_body["reply"])
```
{% endcode %}

## Updating Session State Mid-Conversation

To update session state during a conversation, return the updated state in the `session_state` field of [`PostProcessResult`](adapter-contract-return-types.md#preprocessresult) or [`CallTargetResult`](adapter-contract-return-types.md#postprocessresult). The returned value replaces `context.session` for the next turn. This does not affect `inference_input.previous_messages`, which AI Red Teaming builds and manages.
