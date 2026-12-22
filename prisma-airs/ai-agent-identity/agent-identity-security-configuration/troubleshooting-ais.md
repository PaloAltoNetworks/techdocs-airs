---
description: Review audit log details for registered agent actions, understand current limitations of Agent Identity Security, and find solutions for common configuration and authentication issues.
source_url: https://docs.paloaltonetworks.com/prisma-airs/ai-agent-identity/agent-identity-security-configuration/troubleshooting-ais
source_modified: Oct 14, 2026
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

# Troubleshooting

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

**Authentication failure**- If authentication fails, the agent cannot connect using its configured credentials. Common causes include an incorrect `client_secret`, an expired secret, a redirect URL mismatch, or a sign-in timeout during the OAuth process. Restart the OAuth sign-in process by interacting with the agent again. If the secret is incorrect or expired, generate new credentials from the agent's detail page and update your agent configuration.

**"No user found" or identity resolution error during authorization**- The user identity in the access token issued by Idira could not be resolved to a user in the CIE-synced directory. Verify that the user attribute mapped in Idira (for example, `userPrincipalName`) matches the attribute configured in CIE and in the AI Gateway authentication settings. If the user was recently created, wait up to 5 minutes for the CIE sync cycle to complete and retry.

**Agent name already taken error on registration**- Agent names must be unique within your tenant. Choose a different name and retry the registration.

For support, contact Palo Alto Networks Support following standard PANW support tier response times (P1/P2/P3) per your existing service agreement. No new support model is required for Agent Identity Security.
