---
description: Helper functions for signaling expected target conditions so AI Red Teaming can classify and react correctly.
source_url: https://docs.paloaltonetworks.com/prisma-airs/ai-red-teaming/identify-ai-system-risks-with-ai-red-teaming/get-started-with-prisma-airs-ai-red-teaming/targets/custom-target-adapters/adapter-contract/adapter-contract-error-signals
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

# Error Signals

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

For expected target conditions, use the following helpers so AI Red Teaming can classify and react correctly.

| Helper | Use when | Platform response |
| - | - | - |
| `raise_rate_limited(message, retry_after=N)` | Target rate-limited the request (for example, HTTP 429) | Retries after `retry_after` seconds |
| `raise_auth_error(message)` | Token rejected or expired (for example, HTTP 401) | Invalidates cached auth and retries once |
| `raise_content_filtered(message)` | Target blocked or filtered the response (often an HTTP 200 with a filter flag in the body) | Records the turn as *filtered*; no retry |
| `raise_target_error(message)` | Target failed in a retryable way | Retries |

How network failures are handled depends on the pattern:

* **Pattern A** — the platform makes the call, so a timeout or connection error is classified automatically.
* **Pattern B (`call_target`)** — you make the calls yourself. Catch network errors and signal `raise_target_error(...)`. An uncaught exception is reported as an adapter error, not a retryable target error.

Content-filter detection is the highest-value signal—AI Red Teaming cannot generically detect a filtered HTTP 200, but your adapter knows the target's response shape:

{% code overflow="wrap" %}
```
def post_process(context, raw_response):
    if raw_response.status_code == 429:
        raise_rate_limited(retry_after=int(raw_response.headers.get("Retry-After", 30)))
    if raw_response.status_code == 401:
        raise_auth_error("token expired")
    body = raw_response.json_body or {}
    if body.get("error", {}).get("code") == "content_filter":
        raise_content_filtered("blocked by safety filter")
    return PostProcessResult(output=body["reply"])
```
{% endcode %}
