---
source_url: https://docs.paloaltonetworks.com/ai-runtime-security/new-features/by-date/prisma-airs/february-2026
pan_tags:
  - pan:productcategory/prisma-airs
  - pan:release-date/february-2026
tags:
  - productcategory-prisma-airs
pan_features:
  - id: 028aaf93bd29e3b273e20263cc3fc328
    title: Agentic Target Profiling
    tags:
      - pan:productcategory/prisma-airs
      - pan:release-date/february-2026
  - id: 1fd35c3d389e3a16aa91b7d000fa1f79
    title: Display Insights Using Violations View
    tags:
      - pan:productcategory/prisma-airs
      - pan:release-date/february-2026
  - id: 5ff7cd144e51bed4ebc7eddc05aa3c24
    title: Enhanced AI Red Teaming for AI Agents and Multi-Agent Systems
    tags:
      - pan:productcategory/prisma-airs
      - pan:productcategory/prisma-airs/core
      - pan:release-date/february-2026
      - pan:productcategory/prisma-airs/ai-red-teaming
  - id: 8a3aec31688b64c0b9a396756cc19091
    title: Include Session URL in API Logs
    tags:
      - pan:productcategory/prisma-airs
      - pan:productcategory/prisma-airs/ai-runtime-firewall
      - pan:release-date/february-2026
  - id: e4efd2d3ab3ce5a9be5a6b1e042cba58
    title: Microsoft Foundry Integration
    tags:
      - pan:productcategory/prisma-airs
      - pan:release-date/february-2026
  - id: b2ddea74c5ac01b2c7b65192f845e751
    title: Multi-category Reporting for Toxicity Content
    tags:
      - pan:productcategory/prisma-airs
      - pan:release-date/february-2026
  - id: 122908a3d8a51a2713b409fb787524ca
    title: Multi-turn Attack Support
    tags:
      - pan:productcategory/prisma-airs
      - pan:release-date/february-2026
  - id: ff328b894639e437a55358742888c2fd
    title: Threat Snippets in AI Runtime Reporting
    tags:
      - pan:productcategory/prisma-airs
      - pan:productcategory/prisma-airs/ai-runtime-firewall
      - pan:release-date/february-2026
  - id: bcac18b1228331fd6fdc7c97c6a1328a
    title: Token-Based Licensing for Prisma AIRS AI Runtime API
    tags:
      - pan:productcategory/prisma-airs
      - pan:release-date/february-2026
layout:
  width: default
  title:
    visible: true
  description:
    visible: true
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

# New Features - Prisma AIRS - February 2026

{% hint style="info" icon="sparkles" %}
## Agentic Target Profiling <a href="#id-028aaf93bd29e3b273e20263cc3fc328" id="id-028aaf93bd29e3b273e20263cc3fc328"></a>

Release Date: February 2026 | Last Updated: May 2026

Target Profiling enhances your AI security assessments by gathering comprehensive contextual information about your AI endpoints, enabling more accurate and relevant vulnerability discoveries. With Target Profiling, you can leverage both user-provided information and dynamic Agentic Profiling to get detailed profiles of your AI models, applications, and agents.

[Target Profiling](../../../../prisma-airs/ai-red-teaming/identify-ai-system-risks-with-ai-red-teaming/get-started-with-prisma-airs-ai-red-teaming/targets/README.md) collects critical information about your AI systems, including industry context, use cases, competitive landscape, and technical foundations such as base models, architecture patterns, and accessibility requirements. AI Red Teaming's Agentic Profiling capability connects with and interrogates your target endpoint to discover all the business and technical context of the target. This automated approach saves you time while ensuring comprehensive coverage of contextual factors that influence security risks.

The feature provides you with a centralized view where you can visualize all gathered context. You can distinguish between user-provided information and agent-discovered data, giving you full transparency into how your target profiles are constructed.

<i class="fa-filter">:filter:</i> Prisma AIRS | February 2026
{% endhint %}

{% hint style="info" icon="sparkles" %}
## Display Insights Using Violations View <a href="#id-1fd35c3d389e3a16aa91b7d000fa1f79" id="id-1fd35c3d389e3a16aa91b7d000fa1f79"></a>

Release Date: February 2026 | Last Updated: May 2026

[API Violations View](../../../../prisma-airs/ai-runtime-security/airs-api/using-violations-view.md) provides unparalleled visibility into API security threats targeting your AI applications, models, and agents. This feature delivers clear, visual insights, enabling efficient investigation and management of blocked API calls to enhance your AI infrastructure's security posture.

<i class="fa-filter">:filter:</i> Prisma AIRS | February 2026
{% endhint %}

{% hint style="info" icon="sparkles" %}
## Enhanced AI Red Teaming for AI Agents and Multi-Agent Systems <a href="#id-5ff7cd144e51bed4ebc7eddc05aa3c24" id="id-5ff7cd144e51bed4ebc7eddc05aa3c24"></a>

Release Date: February 2026 | Last Updated: May 2026

You can now leverage Prisma AIRS AI Red Teaming's enhanced capabilities to comprehensively assess the security posture of your autonomous AI agents and multi-agent systems. As your organization deploys agentic systems that extend beyond traditional AI applications to include tool calling, instruction execution, and system interactions, you face an expanded and more complex attack surface that requires specialized security assessment approaches. This advanced AI Red Teaming solution addresses the unique vulnerabilities Inherent in generative AI agents by employing [agent-led testing methodologies](../../../../prisma-airs/ai-red-teaming/identify-ai-system-risks-with-ai-red-teaming/get-started-with-prisma-airs-ai-red-teaming/scans/start-a-scan.md) that craft targeted goals and attacks specifically designed to exploit agentic system weaknesses.

When you configure your AI Red Teaming assessments, the system automatically tailors its approach based on your target endpoint type, enabling you to uncover critical vulnerabilities such as tool misuse where malicious actors manipulate your AI agents to abuse their integrated tools through deceptive prompts while operating within authorized permissions. The solution also identifies intent breaking and goal manipulation vulnerabilities where attackers redirect your agent's objectives and reasoning to perform unintended tasks.

This targeted approach ensures you can confidently deploy AI agents in production environments while maintaining robust security controls against the evolving threat landscape targeting autonomous AI systems.

<i class="fa-filter">:filter:</i> Prisma AIRS | Core | February 2026\
<i class="fa-filter">:filter:</i> Prisma AIRS | AI Red Teaming | February 2026
{% endhint %}

{% hint style="info" icon="sparkles" %}
## Include Session URL in API Logs <a href="#id-8a3aec31688b64c0b9a396756cc19091" id="id-8a3aec31688b64c0b9a396756cc19091"></a>

Release Date: February 2026 | Last Updated: May 2026

Prisma AIRS addresses a visibility gap for security analysts using SIEM (Security Information and Event Management) tools to monitor Prisma AIRS. Currently, API logs forwarded to SIEM tools contain metadata and a verdict (for example, *blocked* ) but do not include the actual payload (the raw prompt or response). This makes it very difficult for an analyst to determine if an alert is a false positive because they cannot see the content that triggered the block without leaving their SIEM environment. By including the [session URL in API logs](../../../../prisma-airs/ai-runtime-security/airs-vm-firewall/slr-reports-view-manage.md) Prisma AIRS resolves this problem.

Instead of sending raw payloads to the SIEM—which would increase storage costs and potentially expose sensitive PII (Personally Identifiable Information)—this feature appends a direct hyperlink to the API scan logs. This feature includes:

* A session URL: A new mandatory field named session\_URL is added to the Prisma AIRS API Log Schema.
* One-click investigation: When an analyst clicks this URL in their SIEM, they are taken directly to the **Session View** in Strata Cloud Manager (SCM).
* Contextual data: Using Strata Cloud Manager (SCM), you can view both the atomic payload (the specific prompt) and the full session context to make an informed decision.

<i class="fa-filter">:filter:</i> Prisma AIRS | AI Runtime Firewall | February 2026
{% endhint %}

{% hint style="info" icon="sparkles" %}
## Microsoft Foundry Integration <a href="#e4efd2d3ab3ce5a9be5a6b1e042cba58" id="e4efd2d3ab3ce5a9be5a6b1e042cba58"></a>

Release Date: February 2026 | Last Updated: May 2026

Prisma AIRS AI Runtime adds [support for securing models in Microsoft Foundry](../../../../prisma-airs/ai-runtime-security/airs-api/integrate-microsoft-foundry.md). Microsoft Foundry represents a unified Azure platform-as-a-service offering for enterprise AI operations, model builders and application development. It unifies agents, models and tools under a single management grouping while supporting built-in enterprise readiness capabilities.

<i class="fa-filter">:filter:</i> Prisma AIRS | February 2026
{% endhint %}

{% hint style="info" icon="sparkles" %}
## Multi-category Reporting for Toxicity Content <a href="#b2ddea74c5ac01b2c7b65192f845e751" id="b2ddea74c5ac01b2c7b65192f845e751"></a>

Release Date: February 2026 | Last Updated: May 2026

Prisma AIRS AI Runtime adds support for [Multi Category Toxicity Detection](../../../../prisma-airs/ai-runtime-security/airs-vm-firewall/slr-reports-view-manage.md), enhancing the AI Runtime API to identify specific types of harmful content by moving beyond a single general toxicity classification. It allows you to distinguish between 8 sub-categories of toxicity based on your specific AI application use cases and compliance requirements, which are viewable in the AI Runtime scan API response.

<i class="fa-filter">:filter:</i> Prisma AIRS | February 2026
{% endhint %}

{% hint style="info" icon="sparkles" %}
## Multi-turn Attack Support <a href="#id-122908a3d8a51a2713b409fb787524ca" id="id-122908a3d8a51a2713b409fb787524ca"></a>

Release Date: February 2026 | Last Updated: May 2026

**Multi-turn attack support** enables you to conduct sophisticated AI Red Teaming scenarios by maintaining conversation context across multiple interactions with your target language models, extending beyond basic single-turn testing to simulate realistic attack patterns where adversaries gradually manipulate model behavior through sequential prompts that mimic how actual users interact with AI systems in production environments.

When you [configure multi-turn attacks](../../../../prisma-airs/ai-red-teaming/identify-ai-system-risks-with-ai-red-teaming/get-started-with-prisma-airs-ai-red-teaming/targets/README.md#add-a-target-rest-api-or-streaming-cm), AI Red Teaming automatically manages conversation state, supporting both stateless APIs that use past conversations and stateful backends that maintain session context internally.

* For **stateless** configurations, you specify the assistant role name used by your target API, and the system automatically builds and transmits the complete conversation history with each subsequent request.
* For **stateful** configurations, you define how session identifiers are extracted from responses and injected into follow-up requests, allowing the system to maintain context without resending entire conversation histories.

AI Red Teaming supports all major LLM providers including OpenAI, Gemini, Bedrock, and Hugging Face while also accommodating custom endpoints through flexible configuration options that auto-detect common message formats.

You can leverage multi-turn attacks to test sophisticated vulnerabilities that only emerge through extended conversations with AI agents, particularly when evaluating chatbots and virtual assistants that maintain memory across interactions to verify whether context from earlier turns can be exploited to bypass safety controls in later exchanges. If you are assessing custom API endpoints or self-hosted LLM backends, multi-turn testing reveals how these systems handle conversation state management and whether attackers could poison agent memory or create context confusion, while organizations migrating from one LLM provider to another can use multi-turn campaigns to ensure their new infrastructure maintains the same security posture across extended interactions.

<i class="fa-filter">:filter:</i> Prisma AIRS | February 2026
{% endhint %}

{% hint style="info" icon="sparkles" %}
## Threat Snippets in AI Runtime Reporting <a href="#ff328b894639e437a55358742888c2fd" id="ff328b894639e437a55358742888c2fd"></a>

Release Date: February 2026 | Last Updated: May 2026

Prisma AIRS adds an enhancement to AI Runtime threat reporting. With this enhancement, snippets of threats detected in the AI Runtime are reported in API and [Violations view](../../../../prisma-airs/ai-runtime-security/airs-api/using-violations-view.md). This enhancement provides the following:

* When AI Runtime detects a risk in a large payload (many thousands of characters), this enables you to see the specific portion of the payload (up to 1K characters) that are identified as a threat. This is supported for the features listed below:
  * Prompt injection detection
  * Toxic content detection
  * Database security (AI-generated SQL CRUD guardrail)
* When AI Runtime detects a DLP risk, customers can see the specific substrings in the payload that matched the DLP pattern.

  **Note:** DLP integration requires you to enable snippet storage in the DLP configuration. This functionality is not yet supported in the current release.

<i class="fa-filter">:filter:</i> Prisma AIRS | AI Runtime Firewall | February 2026
{% endhint %}

{% hint style="info" icon="sparkles" %}
## Token-Based Licensing for Prisma AIRS AI Runtime API <a href="#bcac18b1228331fd6fdc7c97c6a1328a" id="bcac18b1228331fd6fdc7c97c6a1328a"></a>

Release Date: February 2026 | Last Updated: May 2026

Prisma AIRS API now supports token-based licensing, shifting from an API call-based consumption model to a more flexible and scalable monthly token consumption model. This aligns your environment with current AI industry standards, providing granular, content-driven usage measurement priced per billion monthly tokens where a token is four characters. You can manage allocations in the Customer Support Portal (CSP) and monitor consumption in Strata Cloud Manager (SCM). For more information, see [Create a Deployment Profile for Prisma AIRS AI Runtime API](../../../../prisma-airs/ai-runtime-security/airs-api/ai-deployment-profile-airs-api-intercept.md).

<i class="fa-filter">:filter:</i> Prisma AIRS | February 2026
{% endhint %}
