---
description: Configure the Palo Alto Networks MCP server using Prisma AIRS in Strata Cloud Manager.
source_url: https://docs.paloaltonetworks.com/prisma-airs/ai-agent-identity/understanding-the-prisma-airs-mcp-server/configure-mcp-server-security-using-prisma-airs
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

# Configure MCP Server Security Using Prisma AIRS

<a href="https://docs.paloaltonetworks.com/content/dam/techdocs/en_US/pdf/prisma-airs/ai-agent-identity.pdf" class="button secondary" data-icon="file-pdf">Download PDF</a>

{% columns %}
{% column width="50%" %}
<img src="../../.gitbook/assets/integration-gears.svg" alt="" data-size="line"> **Where Can I Use This?**

* Security-in-Code with Prisma AIRS AI Runtime: API intercept
{% endcolumn %}

{% column width="50%" %}
<img src="../../.gitbook/assets/approved-check.svg" alt="" data-size="line"> **What Do I Need?**

<i class="fa-clone">:clone:</i> [Prisma AIRS Licenses](../prisma-airs-licenses.md)

<i class="fa-clone">:clone:</i> [Strata Logging Service License](../../../strata-logging-service/activation-and-onboarding/license-overview.md) license

<i class="fa-clone">:clone:</i> Access to the purchase confirmation email

<i class="fa-clone">:clone:</i> Palo Alto Networks Customer Support Portal credentials
{% endcolumn %}
{% endcolumns %}

## Prerequisites <a href="#task-cgy_5sk_pgc" id="task-cgy_5sk_pgc"></a>

{% stepper %}
{% step %}
Create and associate a [deployment profile](../../ai-runtime-security/airs-api/ai-deployment-profile-airs-api-intercept.md) for Prisma AIRS AI Runtime API intercept in your Customer Support Portal.
{% endstep %}

{% step %}
[Onboard Prisma AIRS AI Runtime API intercept](../../../ai-runtime-security/activation-and-onboarding/ai-runtime-security-api-intercept-overview/onboard-api-runtime-security-api-intercept-in-scm.md) in Strata Cloud Manager.
{% endstep %}

{% step %}
[Manage applications, API keys, security profiles, and custom topics](../../ai-runtime-security/airs-api/airs-apirs-manage-api-keys-profile-apps.md) in Strata Cloud Manager.
{% endstep %}
{% endstepper %}

## Configure the Prisma AIRS MCP Server <a href="#task-dcf_vsk_pgc" id="task-dcf_vsk_pgc"></a>

{% stepper %}
{% step %}
Authentication Setup—Create authentication keys (API Key or OAuth 2.0 token) required for MCP server access with any one of the following methods.

1. (`Method1`) [Generate Prisma AIRS API key](../../../ai-runtime-security/activation-and-onboarding/ai-runtime-security-api-intercept-overview/onboard-api-runtime-security-api-intercept-in-scm.md). This key is generated during the onboarding process in Strata Cloud Manager. Include the API key in MCP server configurations using the *x-pan-token* header. or,
2. (`Method2`) [Generate OAuth 2.0](../../ai-runtime-security/airs-api/airs-apirs-manage-api-keys-profile-apps.md) token in Strata Cloud Manager. Include the OAuth 2.0 token in the MCP server configuration using the *Authorization* header.
{% endstep %}

{% step %}
Create an AI Security Profile. [Configure one or more AI profiles](../../ai-runtime-security/airs-api/airs-apirs-manage-api-keys-profile-apps.md) for the detection features you want to use with Prisma AIRS API tools.

There are three ways to pass profile when using Prisma AIRS MCP Server:

* Add the profile name or id to the MCP Server configuration in the header (example: *x-pan-profile: your-profile-name-or-id*), or
* Specify this profile name or the profile ID (in the `profile` input field) on all the MCP tool calls, or
* Toggle **Linked** to enable **Security Profile Linking** to link to an existing Security Profile automatically (based on the AI application the Security Profile is linked with).

  <figure><img src="../../.gitbook/assets/mcp-server-security-profile-linking.png" alt=""></figure>
{% endstep %}

{% step %}
Configure the MCP client.

You can have a unique MCP client architecture as per your requirement that varies with:

* Application category and intended use case (such as, AI Agent, IDE, and CLI)
* Development framework and programming language (such as, Python, Go, Java, TypeScript)
* Deployment platform and environment (such as, desktop, browser, server-side, docker, and serverless)

Although your MCP client implementations may vary, all MCP clients must specify the following minimum MCP server parameters:

* (`Mandatory`) Authentication—Auth token or API key.
* (`Mandatory`) Protocol Type—streamhttp or sse.
* (`Mandatory`) HTTP API endpoint —Prisma AIRS MCP server endpoint URL:
  * streamhttp: https://service.api.aisecurity.paloaltonetworks.com/mcp, or
  * SSE: https://service.api.aisecurity.paloaltonetworks.com/mcp/sse

  <div data-gb-custom-block data-tag="hint" data-style="info" data-icon="file-pen" class="hint hint-info"><p>Following are the MCP server API endpoints based on the regions to select while creating a Prisma AIRS AI Runtime API intercept deployment profile:</p><ul><li>US: https://service.api.aisecurity.paloaltonetworks.com/mcp</li><li>EU: https://service-de.api.aisecurity.paloaltonetworks.com/mcp</li><li>IN: https://service-in.api.aisecurity.paloaltonetworks.com/mcp</li><li>SG: https://service-sg.api.aisecurity.paloaltonetworks.com/mcp</li></ul></div>
* (`Optional`) AI Profile Name or ID—Profile name or ID (for example, x-pan-profile: your-profile-name-or-id). The **[Security Profile Linking](#task-dcf_vsk_pgc)** (when enabled) automatically associates the default Security Profile with the AI profile and passed as a header.

Example client configuration code:

{% code overflow="wrap" %}
```
{
  "servers": {
    "prisma-airs": {
      "type": "http",
      "url": "https://service.api.aisecurity.paloaltonetworks.com/mcp",
      "headers": {
        "x-pan-token": "your-api-key",
        "x-pan-profile": "your-profile(optional)"
      }
    }
  }
}
```
{% endcode %}

{% hint style="info" icon="file-pen" %}
The Palo Alto Networks MCP server tool descriptions don’t guarantee that your agent's LLM will invoke the server. AI agents and applications are responsible for building specific integration points to invoke Palo Alto Networks MCP tools. These integration points include system prompts, MS copilot connectors, and MS copilot topics.
{% endhint %}
{% endstep %}

{% step %}
Monitor the MCP server logs. In the [log viewer](../../../strata-cloud-manager/navigation/log-viewer.md), review the MCP attributes **Sub Type** (PANW MCP Server) and **Scan Type** (`sync: pan_inline_tool`, `async: pan_batch_tool`) for troubleshooting any issues.

<figure><img src="../../.gitbook/assets/mcp-sever-log-viewer.png" alt=""></figure>
{% endstep %}
{% endstepper %}
