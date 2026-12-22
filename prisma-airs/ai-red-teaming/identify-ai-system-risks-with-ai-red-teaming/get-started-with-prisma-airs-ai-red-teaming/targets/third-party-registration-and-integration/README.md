---
description: Register AI Red Teaming as a trusted application in a third-party identity provider to authenticate and run security scans against protected APIs and AI agents.
source_url: https://docs.paloaltonetworks.com/prisma-airs/ai-red-teaming/identify-ai-system-risks-with-ai-red-teaming/get-started-with-prisma-airs-ai-red-teaming/targets/third-party-registration-and-integration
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

# Third-party Registration and Integration

<a href="https://docs.paloaltonetworks.com/content/dam/techdocs/en_US/pdf/prisma-airs/ai-red-teaming.pdf" class="button secondary" data-icon="file-pdf">Download PDF</a>

{% columns %}
{% column width="50%" %}
<img src="../../../../../.gitbook/assets/integration-gears.svg" alt="" data-size="line"> **Where Can I Use This?**

* Prisma AIRS (AI Red Teaming)
{% endcolumn %}

{% column width="50%" %}
<img src="../../../../../.gitbook/assets/approved-check.svg" alt="" data-size="line"> **What Do I Need?**

<i class="fa-clone">:clone:</i> Prisma AIRS AI Red Teaming License

<i class="fa-clone">:clone:</i> Prisma AIRS AI Red Teaming Deployment Profile

<i class="fa-clone">:clone:</i> (`For Entra ID scenarios`) An Azure account with an active subscription

<i class="fa-clone">:clone:</i> (`For Entra ID scenarios`) Admin access to Microsoft Entra ID (to grant application permissions)

<i class="fa-clone">:clone:</i> (`For n8n`) An active n8n instance (cloud or self-hosted) with a published workflow and production webhook URL

<i class="fa-clone">:clone:</i> (`For Gemini Agent Studio`) A GCP project with a Reasoning Engine agent deployed, with permission to create custom roles, service accounts, and manage IAM
{% endcolumn %}
{% endcolumns %}

Many AI systems and agents restrict access behind authentication layers. To run security scans against these protected targets, AI Red Teaming must authenticate as a trusted client before it can send attack payloads. Depending on the target, this means registering AI Red Teaming as an application in a third-party identity provider, or configuring webhook-level credentials that the target's endpoint validates on each request.

## Supported Authentication Scenarios

AI Red Teaming supports authentication for the following third-party integration scenarios:

* **OAuth 2.0 client credentials flow**: Use this when your target is a REST API or streaming endpoint protected by Azure Entra ID. This flow is designed for server-to-server, fully automated authentication. AI Red Teaming uses the `client_credentials` grant type to fetch and cache access tokens throughout the scan without requiring a user to be present. Token refresh is handled automatically.
* **Microsoft Copilot Studio**: Use this when your target is a Microsoft Copilot Studio agent. This scenario uses a one-time delegated authentication flow where you log in through Microsoft once to authorize AI Red Teaming. This generates a refresh token valid for 90 days that AI Red Teaming uses to authenticate for subsequent scans.
* **n8n**: Use this when your target is an AI agent built in n8n. n8n agents expose an authenticated webhook URL that AI Red Teaming calls directly. No identity provider registration is required. Authentication uses either a custom HTTP header (**Header Auth**) or standard credentials (**Basic Auth**) configured on the n8n Webhook node.
* **Gemini Agent Studio**: Use this when your target is an AI agent built in Gemini Agent Studio (Agent Platform). This scenario requires no OAuth 2.0 registration or identity provider. You create a custom IAM role and service account in your GCP project, then grant AI Red Teaming's connector service account the right to impersonate it. No credentials are downloaded or shared. Authentication uses GCP IAM role grants only.

| Scenario | Target Type | Auth Mechanism | User Interaction Required |
| - | - | - | - |
| OAuth 2.0 client credentials | REST APIs or streaming endpoints protected by Entra ID | `client_credentials` grant | None (fully automated) |
| Microsoft Copilot Studio | Copilot Studio agents | `authorization_code` grant (one-time) | Required once for initial authorization |
| n8n | n8n workflow agents (Agent target type) | Header Auth or Basic Auth on the n8n Webhook node | None (fully automated) |
| Gemini Agent Studio | Gemini Agent Studio agents (Reasoning Engine deployments) | GCP IAM impersonation (Service Account Token Creator) | None (fully automated) |

## What Registration Enables

For both Microsoft Entra ID scenarios, you register AI Red Teaming as an application in Microsoft Entra ID. The registration process differs depending on your target:

* (`For OAuth 2.0`) Configure Application permissions (not Delegated) and skip the redirect URI. AI Red Teaming authenticates using its own identity and does not require a user sign-in during scanning. Admin consent is required to activate the Application permissions.
* (`For Microsoft Copilot Studio`) Configure Delegated permissions with the `CopilotStudio.Copilots.Invoke` scope and add a redirect URI. The redirect URI receives the authorization code after your one-time login, which AI Red Teaming exchanges for a refresh token.

After registration, AI Red Teaming handles the full token lifecycle automatically, including token fetching, caching, and refresh, so scans run uninterrupted without manual intervention. To register your application and configure authentication, follow the steps in [Register Application on Microsoft Entra for AI Red Teaming](configure-entra-id-airt-oauth2.md). For supported grant types, token lifecycle management, and scope configuration details, see [Azure Entra ID and AI Red Teaming OAuth 2.0 Integration](entra-id-airt-oauth2.md).

## n8n Integration

n8n is a workflow automation platform for building AI agents. An n8n agent typically chains a Webhook trigger node, an AI model node, and a Respond to Webhook node. AI Red Teaming connects to the agent through its published webhook URL, sending attack prompts as HTTP POST requests and reading the AI model's responses.

n8n integration does not require application registration with an identity provider. You configure authentication directly on the n8n Webhook node and provide the same credentials when creating the target in AI Red Teaming. The n8n connection method supports REST and streaming response modes, single-turn and multi-turn conversations, and multimodal file attacks against n8n agents. To configure an n8n agent as a target, follow the steps in [n8n Connection Method](../connection-methods/n8n-connection-method.md). For authentication options, response modes, multi-turn behavior, and file attack details, see [n8n and AI Red Teaming Integration](n8n-airt-integration.md).

## Gemini Agent Studio Integration

Gemini Agent Studio (previously Vertex AI Agent Studio, now also called Agent Platform) lets you build no-code and low-code AI agents that run as Reasoning Engine deployments in your Google Cloud project. AI Red Teaming connects to these agents through the Vertex AI API using GCP service account impersonation — you create a dedicated service account and custom IAM role in your project, then grant AI Red Teaming's connector service account the right to impersonate it. No OAuth 2.0 registration, redirect URIs, or credentials are downloaded or shared.

To set up GCP IAM and add a Gemini Agent Studio agent as a target, see [Gemini Agent Studio and AI Red Teaming Integration](gemini-agent-studio-airt-integration.md) and [Gemini Agent Studio Connection Method](../connection-methods/gemini-agent-studio-connection-method.md).
