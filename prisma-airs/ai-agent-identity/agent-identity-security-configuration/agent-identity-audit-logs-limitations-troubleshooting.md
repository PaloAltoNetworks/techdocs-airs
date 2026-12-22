---
description: Review audit log details for registered agent actions, understand current limitations of Agent Identity Security, and find solutions for common configuration and authentication issues.
source_url: https://docs.paloaltonetworks.com/prisma-airs/ai-agent-identity/agent-identity-security-configuration/agent-identity-audit-logs-limitations-troubleshooting
source_modified: Wed Oct 14 21:24:12 PDT 2026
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

# Limitations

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

This section outlines the functional boundaries, regional support, and deployment prerequisites for the current release of Agent Identity Security. Ensure your environment meets these structural requirements before configuring tenant settings or establishing access policies.

* **Regional availability:** Agent Identity Security is currently available in US East (N. Virginia) only. Expansion to additional regions is planned for future releases.
* **Dedicated Idira tenant:** Activating Agent Identity Security always creates a new, dedicated Idira tenant, even for customers who already have one. It cannot be merged with or migrated into an existing Idira tenant.
* **Fixed tenant mode:** The Idira tenant created for Agent Identity Security works only through Prisma AIRS. It cannot later be converted into a standalone Idira tenant.
* **AI Gateway required:** Agent Identity Security requires AI Gateway to be deployed on the same tenant.
* **Management through Prisma AIRS only:** Agent identity is managed only from the Prisma AIRS user interface on Strata Cloud Manager.
* **Enterprise Hosted Agents Only:** Agent Identity Security supports enterprise-hosted AI agents. Endpoint or client-based AI agents are currently not supported.
* **Scope of Access Policies:** Access policies currently apply only to Model Context Protocol (MCP) interactions. Agent-to-Agent (A2A) communication policies are currently not supported.
