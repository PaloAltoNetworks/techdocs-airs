---
description: Review audit log details for registered agent actions, understand current limitations of Agent Identity Security, and find solutions for common configuration and authentication issues.
source_url: https://docs.paloaltonetworks.com/prisma-airs/ai-agent-identity/agent-identity-security-configuration/audit-logs-and-traceability
source_modified: Wed Oct 14 21:24:12 PDT 2026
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

# Audit Logs and Traceability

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

Every action performed through a registered agent is logged with full attribution, allowing you to trace any sequence of tool calls back to a specific agent, user, and task. In your Strata Cloud Manager console, go to **AI Security** > **Agent Identity** > **Audit Logs**.

**Each log entry includes:**

* Agent Name
* Agent ID
* User (where a human user delegated to the agent)
* Path
* Model
* Timestamp
* Decision

Audit logs are delivered with a maximum delay of 1 minute, enabling near-real-time investigation of agent behavior during and after incidents.

Agent authentication events are managed through the **Idira Audit Service**. To view these logs within Idira, users must have the **Auditor role** assigned in Idira Identity. For centralized monitoring, Idira audit logs can be integrated directly with your enterprise SIEM system. Idira supports integrating Audit with SIEM applications so that you can monitor your services audit events in any third-party SIEM application. For more information, see [centralized monitoring](https://docs.cyberark.com/audit-and-reports/latest/en/content/hometileslps/lp-tile3.htm) and [Export audit activities to SIEM applications](https://docs.cyberark.com/setup/latest/en/content/setup-space/ecosystem-integration/integrate-siem-main.htm).
