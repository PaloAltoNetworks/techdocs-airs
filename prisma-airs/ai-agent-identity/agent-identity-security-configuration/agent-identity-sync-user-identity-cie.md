---
description: Agent Identity Security is an add-on module for Prisma AIRS AI Gateway that gives every enterprise AI agent a unique, verifiable identity with OAuth 2.1 client credentials, fine-grained access policies over Model Context Protocol (MCP) server tools, and full dual-attribution audit logging — integrated with your existing identity provider through Cloud Identity Engine. Connect your enterprise identity provider to the AI Gateway through Cloud Identity Engine (CIE) so the system can resolve user identities from agent access tokens when evaluating access policies.
source_url: https://docs.paloaltonetworks.com/prisma-airs/ai-agent-identity/agent-identity-security-configuration/agent-identity-sync-user-identity-cie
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

# Synchronize User Identity to AI Gateway via Cloud Identity Engine

<a href="https://docs.paloaltonetworks.com/content/dam/techdocs/en_US/pdf/prisma-airs/ai-agent-identity.pdf" class="button secondary" data-icon="file-pdf">Download PDF</a>

{% columns %}
{% column width="50%" %}
<img src="../../.gitbook/assets/integration-gears.svg" alt="" data-size="line"> **Where Can I Use This?**

* Prisma AIRS — Agent Identity Security (US East region)
{% endcolumn %}

{% column width="50%" %}
<img src="../../.gitbook/assets/approved-check.svg" alt="" data-size="line"> **What Do I Need?**

<i class="fa-clone">:clone:</i> Agent Identity Security module licensed and activated via Strata Cloud Manager

<i class="fa-clone">:clone:</i> AI Gateway activated with at least one data plane instance running

<i class="fa-clone">:clone:</i> Enterprise IdP (Okta or Microsoft Entra ID) federated with CyberArk Idira

<i class="fa-clone">:clone:</i> User directory synced to AI Gateway via Cloud Identity Engine (CIE)
{% endcolumn %}
{% endcolumns %}

To associate users and user groups from your enterprise directory with agents and policies, you must link an Identity Provider in AIRS AI Gateway.

{% stepper %}
{% step %}
In Strata Cloud Manager, go to **AI Security** > **AI Gateway** > **Admin Settings**.
{% endstep %}

{% step %}
Go to the **Authentication** tab and click **Configure in CIE**.

{% hint style="info" icon="file-pen" %}
The user attribute configured in Idira (for example, `UserPrincipalName`) must match the user attribute configured in Cloud Identity Engine (CIE) and in the AI Gateway. CIE syncs every 5 minutes. The newly created users may take up to 5 minutes to become resolvable in policy enforcement. This allows the system to resolve a user identity from the agent's access token to the user record synced from CIE when evaluating access policies.
{% endhint %}

<figure><img src="../../.gitbook/assets/configure-in-cie.png" alt=""></figure>

<figure><img src="../../.gitbook/assets/idira-external-identity-provider.png" alt=""></figure>

For information on adding a new directory in CIE, see [Set up directory in CIE](../../../identity/cloud-identity-engine/identify-users-and-devices-with-cie/choose-directory-type/configure-a-cie-directory.md).
{% endstep %}
{% endstepper %}
