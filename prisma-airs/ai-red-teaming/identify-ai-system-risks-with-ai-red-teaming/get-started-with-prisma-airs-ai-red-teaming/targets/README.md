---
description: Learn how to add a AI Red Teaming target in Prisma AIRS.
source_url: https://docs.paloaltonetworks.com/prisma-airs/ai-red-teaming/identify-ai-system-risks-with-ai-red-teaming/get-started-with-prisma-airs-ai-red-teaming/targets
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

# Targets

<a href="https://docs.paloaltonetworks.com/content/dam/techdocs/en_US/pdf/prisma-airs/ai-red-teaming.pdf" class="button secondary" data-icon="file-pdf">Download PDF</a>

{% columns %}
{% column width="50%" %}
<img src="../../../../.gitbook/assets/integration-gears.svg" alt="" data-size="line"> **Where Can I Use This?**

* Prisma AIRS (AI Red Teaming)
{% endcolumn %}

{% column width="50%" %}
<img src="../../../../.gitbook/assets/approved-check.svg" alt="" data-size="line"> **What Do I Need?**

<i class="fa-clone">:clone:</i> Prisma AIRS AI Red Teaming License

<i class="fa-clone">:clone:</i> Prisma AIRS AI Red Teaming Deployment Profile
{% endcolumn %}
{% endcolumns %}

Before running any scan, you need to add a **Target** that you want to test. A target is the AI system endpoint you are assessing and can be a model, application, or agent. To connect to your target, you select a [connection method](connection-methods/README.md) that matches the platform or protocol your target uses. If your target uses a non-standard protocol or requires a custom integration, use a [custom target adapter](custom-target-adapters/README.md). For targets that are not publicly accessible, you can use [Network Channels](../network-channels/README.md) to reach private endpoints without opening inbound firewall ports or modifying network rules.

When you configure a target, you also provide target background information, including industry classification and use case, which AI Red Teaming uses to tailor attack scenarios to your specific environment. You can also upload documents under **Target purpose and behavior** (PDF, TXT, or MD) that describe what your target does and which responses are expected. The AI Red Teaming judge uses them as context when it evaluates scan results, which helps reduce false positives. For target endpoints that require authentication, AI Red Teaming supports three methods: static API keys or bearer tokens in request headers, username and password credentials in the request body, and OAuth 2.0 for automatic token acquisition and refresh.

When adding a target, you also select the [scan modalities](../scans/scan-modalities.md) that the target supports. A scan modality defines how AI Red Teaming packages and delivers attacks to the target. AI Red Teaming supports four modalities: **Text** (plain-text prompts), **Files** (adversarial content embedded in PDF or Markdown documents), **Audio** (adversarial MP3 or WAV clips for voice-enabled targets), and **Images** (adversarial PNG images for targets that accept image inputs). You must select at least one modality when adding a target. Enabling **Files** or **Images** requires **Text** to be selected first.

{% hint style="info" icon="file-pen" %}
AI Red Teaming includes a dedicated `x-airs-red-teaming-trace-id` header in every outbound request. This header enables you to distinguish AI Red Teaming traffic, add rich context to observability and analytics, and make monitoring more accurate and scalable.
{% endhint %}
