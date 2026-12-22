---
description: Set up Prisma® AIRS™ in Strata Cloud Manager so that Cortex Agentic Endpoint Security (AES) can enforce AI security policies on AI coding agents running on developer endpoints.
source_url: https://docs.paloaltonetworks.com/prisma-airs/ai-runtime-security/airs-api/prisma-airs-integration-with-cortex-aes
source_modified: Nov 20, 2026
pan_tags:
  - pan:productcategory/prisma-airs
  - pan:book-type/panw-blue-theme
tags:
  - productcategory-prisma-airs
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

# Prisma AIRS Integration with Cortex AES for AI Coding Agent Security

<a href="https://docs.paloaltonetworks.com/content/dam/techdocs/en_US/pdf/prisma-airs/prisma-airs-ai-runtime-security.pdf" class="button secondary" data-icon="file-pdf">Download PDF</a>

{% columns %}
{% column width="50%" %}
<img src="../../.gitbook/assets/integration-gears.svg" alt="" data-size="line"> **Where Can I Use This?**

* Prisma AIRS — AI Runtime Security (API Intercept)
{% endcolumn %}

{% column width="50%" %}
<img src="../../.gitbook/assets/approved-check.svg" alt="" data-size="line"> **What Do I Need?**

<i class="fa-clone">:clone:</i> Prisma AIRS AI Runtime API application

<i class="fa-clone">:clone:</i> Cortex AES subscription
{% endcolumn %}
{% endcolumns %}

Prisma AIRS integrates with Cortex Agentic Endpoint Security (AES), an endpoint governance platform, to secure AI coding tools such as Claude Code, Cursor, Codex, GitHub Copilot, and Antigravity on developer endpoints. Prisma AIRS inspects the content flowing through those agents — prompts, MCP tool calls, and network calls — and returns an enforcement verdict. AES owns everything around that verdict on the endpoint: it decides which agents, endpoint groups, and events are in scope, deploys and manages the AIRS hooks on every device with API keys handled centrally, enforces the verdict and informs the developer inside the agent's chat, and records every verdict in the AES portal attributed to the device, agent, session, and policy. You define detection rules once, as security profiles in the Prisma AIRS console in Strata Cloud Manager. You then create runtime policies in the AES console, and each policy references one Prisma AIRS security profile. AES supports multiple policies, so you can map a different security profile to each AI coding agent. AES deploys the policy to your endpoints with no per-device hook setup.

Prisma AIRS inspects user prompts before they reach the LLM, external MCP tool calls before execution, and network calls (WebFetch and WebSearch) before and after execution. It detects prompt injection, sensitive data leakage, malicious URLs, toxic content, and credential leakage.

Because the integration relies on hooks, what Prisma AIRS can inspect depends on the hook capabilities of each AI coding agent. Most agents don't provide a hook for LLM responses, so Prisma AIRS doesn't inspect them. The integration also doesn't inspect responses from MCP tool calls. Some agents don't support every interception point. For example, GitHub Copilot doesn't provide a hook to inspect prompts. See the [AES documentation](https://docs.koi.ai/integration-guides/prisma-airs-runtime-enforcement) for the interception points each agent supports.

{% hint style="info" icon="file-pen" %}
AES on the endpoint doesn't call the Prisma AIRS API directly. It sends scan requests to the AES service at `api.prod.koi.security`, and Prisma AIRS inspects them from there. Allow outbound HTTPS traffic from your endpoints to `api.prod.koi.security`.
{% endhint %}

A security profile specifies which detectors run and their configured actions — for example, prompt injection set to block. Once connected, AES fetches your security profiles so a runtime policy can reference one by name. To enable this integration, [set up Prisma AIRS in Strata Cloud Manager](https://docs.google.com/document/d/17c1q8xL5Yc-UNFS-r89-TD88sEsM7RNMJsjUXdCU46g/edit?tab=t.0#heading=h.tap5nt159nfr) and then [complete the remaining configuration in the AES portal](https://docs.koi.ai/integration-guides/prisma-airs-runtime-enforcement).

## Set Up Prisma AIRS for the AES Integration <a href="#task-pmp_4bc_rkc" id="task-pmp_4bc_rkc"></a>

Complete the following steps in Strata Cloud Manager before you configure the integration in the AES console. All configuration specific to AES — connecting the integration, creating a runtime policy, and deploying hooks to endpoints — is covered in the [AES documentation](https://docs.koi.ai/integration-guides/prisma-airs-runtime-enforcement). The only value you copy between the two consoles is the service account credential; AES uses it to fetch your API keys and security profiles.

{% stepper %}
{% step %}
Create a service account in Strata Cloud Manager to generate the credentials AES uses to connect to Prisma AIRS.

1. Add a Service Account.
2. Enter a name for the service account.
3. Assign the RBAC role required for Prisma AIRS API access. Minimum permissions required are Read Only roles for API Keys and Profiles roles. Ensure the following permissions are assigned under the AI Runtime Security API:

   <figure><img src="../../.gitbook/assets/koi-permissions.png" alt=""></figure>
4. Click **Save** and copy the Client ID and Client Secret.

{% hint style="info" icon="file-pen" %}
These credentials are displayed only once. Store them securely before continuing — you will enter them in the AES console in a later step.
{% endhint %}
{% endstep %}

{% step %}
Create a runtime API application and generate an API key to use across scans for a given policy.

For more information, see [Manage Applications, API Keys, Security Profiles, and Custom Topics](airs-apirs-manage-api-keys-profile-apps.md) for steps to create the application and generate the key.

{% hint style="info" icon="file-pen" %}
Create one API key per policy. If you plan to apply different security profiles across policies, create a separate API key for each.
{% endhint %}
{% endstep %}

{% step %}
Create a security profile to define which detectors run on events that AES forwards to Prisma AIRS.

See [Create and Configure API Security Profile](api-intercept-create-configure-security-profile.md) for steps to configure detectors — for example, set prompt injection to block, or add data loss prevention and malicious URL detectors.

{% hint style="warning" icon="circle-minus" %}
If an AES policy targets more agents than the selected security profile covers, those agents will not be fully protected. Scope the security profile and the AES policy to the same set of agents to ensure consistent coverage.
{% endhint %}
{% endstep %}

{% step %}
Complete the integration setup in the AES console using the Client ID and Client Secret from Step 1.

AES uses the service account credentials to fetch your API keys and security profiles automatically. For all remaining configuration steps, see the [AES documentation](https://docs.koi.ai/integration-guides/prisma-airs-runtime-enforcement).
{% endstep %}
{% endstepper %}
