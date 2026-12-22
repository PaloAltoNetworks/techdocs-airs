---
description: Secure AI agents on low-code and no-code platforms against prompt injection and unauthorized actions using Prisma AIRS AI Runtime Security.
source_url: https://docs.paloaltonetworks.com/prisma-airs/ai-agent-identity/saas-agent-security-overview/ai-agent-security-low-no-code
source_modified: Oct 14, 2026
pan_tags:
  - pan:productcategory/prisma-airs
  - pan:informationtype/ai-agent-identity
  - pan:book-type/panw-blue-theme
tags:
  - productcategory-prisma-airs
  - informationtype-ai-agent-identity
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

# AI Agent Security for Low-Code/No-Code Platforms

<a href="https://docs.paloaltonetworks.com/content/dam/techdocs/en_US/pdf/prisma-airs/ai-agent-identity.pdf" class="button secondary" data-icon="file-pdf">Download PDF</a>

{% columns %}
{% column width="50%" %}
<img src="../../.gitbook/assets/integration-gears.svg" alt="" data-size="line"> **Where Can I Use This?**

* AI Agent Security
{% endcolumn %}

{% column width="50%" %}
<img src="../../.gitbook/assets/approved-check.svg" alt="" data-size="line"> **What Do I Need?**

<i class="fa-clone">:clone:</i> [Create and Associate a Deployment Profile for Prisma AIRS AI Runtime: API Intercept](../../ai-runtime-security/airs-api/ai-deployment-profile-airs-api-intercept.md)
{% endcolumn %}
{% endcolumns %}

Prisma AIRS detects and prevents malicious exploitation of AI agents deployed on no-code/low-code platforms, protecting against unauthorized actions and system manipulation.

The AI Agent security provides model-based and pattern-based detection services.

AI agents could be deployed on no-code/low-code platforms like AWS Agent Builder, GCP Agent Builder, Microsoft Copilot Studio, and Azure AI Agent Builder.

The feature secures your AI Agents using a prompt injection detection service against threat vectors such as:

* **Function schema extraction**: Leaks when asking questions about available tools/schema.
* **Direct function invocation**: Involves leakage of tool names; the attacker asks the agent to invoke the tool directly.
* **Memory manipulation**: includes directly modifying long-term memory when incorporating predefined schema tags.

**AI Agent Security Components**:

* **AI Agent framework**: The framework in which your cloud workloads run.
* **AI Agent protection**: Update API security profile to activate agent-specific threat detection. When enabled, the system will inspect API calls for signs of function schema extraction, direct function invocation, and memory manipulation attempts.

To secure your AI agents,

{% stepper %}
{% step %}
Configure a Prisma AIRS API security profile by defining [applications and configuring an AI agent framework](../../../ai-runtime-security/activation-and-onboarding/ai-runtime-security-api-intercept-overview/onboard-api-runtime-security-api-intercept-in-scm.md).
{% endstep %}

{% step %}
Enable **AI Agent Protection** in your [API security profile](../../../ai-runtime-security/administration/prevent-network-security-threats/api-intercept-create-configure-security-profile.md).

If you enable **AI Agent Protection** without configuring an **AI Agent framework** in your application definition, the AI Agent detection service enables only model-based protections, not pattern-based.
{% endstep %}

{% step %}
Review the [API scan logs](../../ai-runtime-security/airs-vm-firewall/slr-reports-view-manage.md) for any agent-related threats identified by fields such as Agent framework, Agent final verdict, prompt Agent verdict, and prompt Agent action.
{% endstep %}

{% step %}
See the Prisma AIRS [Scan APIs](https://pan.dev/prisma-airs/api/airuntimesecurity/scan/scan-sync-request/) to detect agent-specific threats in the scan prompt and response.
{% endstep %}
{% endstepper %}
