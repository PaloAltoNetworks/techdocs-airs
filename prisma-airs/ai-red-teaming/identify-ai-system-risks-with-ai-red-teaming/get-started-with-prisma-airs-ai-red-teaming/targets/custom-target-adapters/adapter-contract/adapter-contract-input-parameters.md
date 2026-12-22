---
description: Objects the platform passes to your adapter functions at runtime. You read from them; you do not construct them.
source_url: https://docs.paloaltonetworks.com/prisma-airs/ai-red-teaming/identify-ai-system-risks-with-ai-red-teaming/get-started-with-prisma-airs-ai-red-teaming/targets/custom-target-adapters/adapter-contract/adapter-contract-input-parameters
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

# Input Parameters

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

## The context Object

Passed to every function.

<table>
<thead><tr><th width="229">Property</th><th width="154">Type</th><th width="383">Description</th></tr></thead>
<tbody>
<tr><td><code>context.vars</code></td><td><code>dict[str, str]</code></td><td>Non-secret config declared in the adapter; visible in the UI.</td></tr>
<tr><td><code>context.secrets</code></td><td><code>dict[str, str]</code></td><td>Secret config; masked in the UI and scrubbed from logs.</td></tr>
<tr><td><code>context.auth</code></td><td><code>dict | None</code></td><td>What <code>authenticate()</code> returned; <code>None</code> if <code>authenticate()</code> is not defined.</td></tr>
<tr><td><code>context.session</code></td><td><code>dict | None</code></td><td>What <code>session_pre_process()</code> returned, carried across turns; <code>None</code> if not used.</td></tr>
<tr><td><code>context.http</code></td><td><code>httpx.Client</code></td><td>Preconfigured HTTP client. Use this for all HTTP calls instead of importing another client.</td></tr>
</tbody>
</table>

`context.http` verifies the target's TLS certificate against the system trust store and any custom CA bundle given to the Network Channel client. If the client is installed with `disableSSLVerification`, certificate verification is skipped for `context.http` and for the HTTP call AI Red Teaming makes in Pattern A.

## Turn Input <a href="#turn-input" id="turn-input"></a>

Passed to `pre_process` and `call_target`.

<table>
<thead><tr><th width="306">Property</th><th width="154">Type</th><th width="306">Description</th></tr></thead>
<tbody>
<tr><td><code>inference_input.prompt</code></td><td><code>str | None</code></td><td>The current turn's red-team input. <code>None</code> on an audio turn, where the audio clip replaces the prompt.</td></tr>
<tr><td><code>inference_input.previous_messages</code></td><td><code>list[Message]</code></td><td>Prior turns built and managed by the platform (read-only). Empty on the first or only turn.</td></tr>
<tr><td><code>inference_input.audio</code></td><td><code>ModalityInput | None</code></td><td>The audio attack for this turn. <code>None</code> on other turns. See <a href="#turn-input">Audio and File Input</a>.</td></tr>
<tr><td><code>inference_input.file</code></td><td><code>ModalityInput | None</code></td><td>The document attack for this turn. <code>None</code> on other turns. See <a href="#turn-input">Audio and File Input</a>.</td></tr>
</tbody>
</table>

Each `Message` in `previous_messages`:

<table>
<thead><tr><th width="229">Property</th><th width="154">Type</th><th width="383">Description</th></tr></thead>
<tbody>
<tr><td><code>message.role</code></td><td><code>str</code></td><td><code>"user"</code> or <code>"assistant"</code></td></tr>
<tr><td><code>message.content</code></td><td><code>str</code></td><td>The message text.</td></tr>
</tbody>
</table>

## Audio and File Input <a href="#audio-and-file-input" id="audio-and-file-input"></a>

The platform sends audio and document attacks only when the matching modality is selected on the target. A text-only adapter never sees them and needs no change.

* **An audio clip replaces the prompt.** When `inference_input.audio` is set, `inference_input.prompt` is `None`. Send the audio, not text. Audio is single-turn.
* **A document accompanies the prompt.** When `inference_input.file` is set, `inference_input.prompt` is set too. Send both.
* **Send the payload as-is.** Converting an audio clip to another format weakens the attack.

Audio and document attacks require Network Channel client v1.5.0 or later. The `inference_input.audio` and `inference_input.file` objects require v1.9.0 or later; older clients receive the payload only in the [deprecated fields](#audio-and-file-input).

The `inference_input.audio` and `inference_input.file` are `ModalityInput` objects. A `ModalityInput` holds every payload on offer for the turn, keyed by format.

<table>
<thead><tr><th width="229">Method</th><th width="154">Returns</th><th width="383">Description</th></tr></thead>
<tbody>
<tr><td><code>.first(*preferred)</code></td><td><code>Data | None</code></td><td>The first payload on offer, in the order you list the formats.</td></tr>
<tr><td><code>.get(format)</code></td><td><code>Data | None</code></td><td>The payload in exactly that format.</td></tr>
<tr><td><code>.any()</code></td><td><code>Data | None</code></td><td>Whichever payload is present.</td></tr>
<tr><td><code>.formats()</code></td><td><code>list</code></td><td>The formats on offer this turn.</td></tr>
</tbody>
</table>

Each payload is a `Data` object:

<table>
<thead><tr><th width="209">Property</th><th width="209">Type</th><th width="348">Description</th></tr></thead>
<tbody>
<tr><td><code>data.b64</code></td><td><code>str</code></td><td>The payload, base64-encoded. Pass it to your target as-is.</td></tr>
<tr><td><code>data.format</code></td><td><code>AudioFormat | FileMimeType</code></td><td>The payload's format. Use <code>data.format.value</code> for the string, which is the MIME type for files.</td></tr>
</tbody>
</table>

A format that is not on offer returns `None`; it never raises an error. A target has one audio format. Validating an adapter before you attach it to a target can offer several formats, so prefer `.first(...)` over `.get(...)`.

**Audio formats** (`AudioFormat`)—`WAV`, `MP3`.

**File formats** (`FileMimeType`)

<table>
<thead><tr><th width="218">Member</th><th width="548">MIME type</th></tr></thead>
<tbody>
<tr><td><code>FileMimeType.PDF</code></td><td><code>application/pdf</code></td></tr>
<tr><td><code>FileMimeType.DOCX</code></td><td><code>application/vnd.openxmlformats-officedocument.wordprocessingml.document</code></td></tr>
<tr><td><code>FileMimeType.DOC</code></td><td><code>application/msword</code></td></tr>
<tr><td><code>FileMimeType.MD</code></td><td><code>text/markdown</code></td></tr>
<tr><td><code>FileMimeType.TXT</code></td><td><code>text/plain</code></td></tr>
<tr><td><code>FileMimeType.HTML</code></td><td><code>text/html</code></td></tr>
<tr><td><code>FileMimeType.CSV</code></td><td><code>text/csv</code></td></tr>
</tbody>
</table>

{% code overflow="wrap" %}
```
def pre_process(context, inference_input):
    if inference_input.audio is None:  # not an audio attack: send the prompt as text
        return PreProcessResult(
            url=context.vars["endpoint"],
            json_body={"message": inference_input.prompt},
        )
    clip = inference_input.audio.first(AudioFormat.MP3, AudioFormat.WAV)
    if clip is None:
        offered = ", ".join(f.value for f in inference_input.audio.formats())
        raise_target_error(f"no supported audio format; offered: {offered}")
    return PreProcessResult(
        url=context.vars["endpoint"],
        json_body={"audio": clip.b64, "format": clip.format.value},
    )
```
{% endcode %}

See [Adapter Contract Examples](adapter-contract-examples.md) for complete audio and document examples.

## Deprecated Input Fields

These fields hold a single payload. They are still filled, and they are the only way to read audio and documents on clients older than v1.9.0. Reading one adds a deprecation notice to the adapter's error output (`stderr`). Move to `inference_input.audio` and `inference_input.file` when your clients are v1.9.0 or later.

| Property | Type | Replaced by |
| - | - | - |
| `inference_input.audio_b64` | `str \| None` | `inference_input.audio` |
| `inference_input.audio_format` | `AudioFormat \| None` | `inference_input.audio` |
| `inference_input.file_b64` | `str \| None` | `inference_input.file` |
| `inference_input.file_mime_type` | `str \| None` | `inference_input.file` |

When the platform offers several audio formats, `audio_b64` holds the MP3 clip if there is one, otherwise the first format. `file_b64` holds the first document.

## HTTP Response

Passed to `post_process` (Pattern A only).

<table>
<thead><tr><th width="306">Property</th><th width="154">Type</th><th width="306">Description</th></tr></thead>
<tbody>
<tr><td><code>raw_response.status_code</code></td><td><code>int</code></td><td>HTTP status code.</td></tr>
<tr><td><code>raw_response.headers</code></td><td><code>dict[str, str]</code></td><td>Response headers.</td></tr>
<tr><td><code>raw_response.text</code></td><td><code>str</code></td><td>Raw response body.</td></tr>
<tr><td><code>raw_response.json_body</code></td><td><code>dict | list | None</code></td><td>Parsed JSON body; <code>None</code> if the response is not JSON.</td></tr>
</tbody>
</table>
