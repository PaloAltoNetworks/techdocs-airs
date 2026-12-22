---
description: AI Gateway Admin Settings give organization owners a centralized control surface for configuring organization-wide defaults, managing gateway deployments, setting authentication and encryption policies, enforcing organization-level guardrails, and extending the gateway with plugins.
source_url: https://docs.paloaltonetworks.com/prisma-airs/ai-gateway/ai-gateway-admin-settings
source_modified: Fri Sep 25 06:29:14 PDT 2026
pan_tags:
  - pan:productcategory/prisma-airs
  - pan:informationtype/ai-gateway
  - pan:book-type/panw-blue-theme
tags:
  - productcategory-prisma-airs
  - informationtype-ai-gateway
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

# AI Gateway Admin Settings

<a href="https://docs.paloaltonetworks.com/content/dam/techdocs/en_US/pdf/prisma-airs/ai-gateway.pdf" class="button secondary" data-icon="file-pdf">Download PDF</a>

{% columns %}
{% column width="50%" %}
<img src="../.gitbook/assets/integration-gears.svg" alt="" data-size="line"> **Where Can I Use This?**

* Prisma AIRS AI Gateway (Americas region)
{% endcolumn %}

{% column width="50%" %}
<img src="../.gitbook/assets/approved-check.svg" alt="" data-size="line"> **What Do I Need?**

<i class="fa-clone">:clone:</i> AI Gateway activated

<i class="fa-clone">:clone:</i> Organization owner role in Strata Cloud Manager
{% endcolumn %}
{% endcolumns %}

[AI Gateway Admin Settings](https://docs.gw.prismaairs.com/docs/aigw/self-hosting/hybrid-deployments/gateway-registration) provide top-level governance by establishing global security controls, baseline guardrails, and compliance standards across your entire enterprise. Accessible in Strata Cloud Manager under **AI Security** > **AI Gateway** > **Admin Settings**, these organization-wide controls ensure consistent protection across every workspace before any team-level policies are applied.

Admin Settings has eight tabs:

* **General** — Organization details that define how the gateway presents itself and how users join. This tab shows and lets you configure your **Gateway URL** (the inference endpoint your applications call for LLM requests) and your **MCP Gateway URL** (the endpoint AI agents use to call MCP servers through the gateway). It also lets you manage allowed email domains so that users from approved corporate domains can self-provision into the organization without requiring an explicit invitation.
* **Gateway Registration** — Available for Enterprise customers running AI Gateway in Hybrid deployment mode. Gateway Registration connects a self-hosted data plane (running in your own Kubernetes cluster) to the AI Gateway management plane, so that configuration — prompt templates, routing configs, integrations, and API keys — is pushed from Strata Cloud Manager to your data plane without request payloads leaving your environment.
* **Authentication** — Organization-wide authentication settings, including SSO configuration (AI Gateway supports SSO with any custom OIDC provider) and service account management for Admin API access.
* **Encryption** — Key management settings for encrypting credentials and sensitive data. This tab supports integration with your organization's KMS so that secrets referenced in integrations and configs are managed under your own key hierarchy.
* **Security** — Organization-level security controls, including settings that govern how the gateway handles inline configurations, blocks unauthorized API usage patterns, and enforces TLS requirements for data plane communication.
* **Organization Properties** — Custom metadata properties that can be attached to the organization and inherited by workspaces. Organization properties are used to enrich analytics and audit logs with business context (for example, cost center, environment tier, or compliance classification).
* **Organization Guardrails** — Content policies that apply to every workspace in the organization, regardless of workspace-level guardrail settings. Organization guardrails enforce a baseline security posture — for example, a PII detection rule or a prompt injection policy — that no workspace can bypass. Specific workspaces can be explicitly excluded from an organization guardrail if needed.
* **Plugins** — Custom extensions that add capabilities to the gateway pipeline. Plugins can intercept and transform requests and responses, integrate with external services, or enforce custom business logic that is not covered by built-in guardrail types.

For complete details on gateway registration for Hybrid deployments, SSO configuration, KMS integration, and organization guardrail management, see the [AI Gateway Admin Settings](https://docs.gw.prismaairs.com/docs/aigw/self-hosting/hybrid-deployments/gateway-registration) documentation.
