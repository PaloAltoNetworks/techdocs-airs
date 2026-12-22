---
description: Agent Identity Security is an add-on module for Prisma AIRS AI Gateway that gives every enterprise AI agent a unique, verifiable identity with OAuth 2.1 client credentials, fine-grained access policies over Model Context Protocol (MCP) server tools, and full dual-attribution audit logging — integrated with your existing identity provider through Cloud Identity Engine. Register AI agents to receive unique identifiers and OAuth 2.1 client credentials, configure your agent application to use those credentials, and define access policies that govern which user-agent pairs can invoke which MCP server tools.
source_url: https://docs.paloaltonetworks.com/prisma-airs/ai-agent-identity/agent-identity-security-configuration/agent-identity-register-agents-access-policies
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

# Register Your Agent Identity and Configure Access Policies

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

{% stepper %}
{% step %}
**Register your AI agents.**

Registering an agent creates a persistent Agent ID and issues the OAuth 2.1 client credentials the agent uses to authenticate to the AI Gateway.

1. In Strata Cloud Manager, go to **AI Security** > **AI Identity** > **Agent Identities**.
2. Click **Register Agent Identities**.

   <figure><img src="../../.gitbook/assets/register-agent-identity.png" alt=""></figure>
3. Complete the registration fields:

<table>
<thead><tr><th width="234">Field</th><th width="469">Description</th></tr></thead>
<tbody>
<tr><td><strong>Agent Name</strong></td><td>A unique display name for the agent. Names must be unique within your tenant.</td></tr>
<tr><td><strong>Description</strong></td><td>A brief description of what the agent does.</td></tr>
<tr><td><strong>Framework</strong></td><td>Select the agent framework (for example, LangChain, AutoGen, CrewAI, or other).</td></tr>
<tr><td><strong>Redirect URL</strong></td><td>The callback URL the agent listens on for the OAuth redirect after user authentication. For agents deployed in the cloud, this is the agent's publicly accessible callback endpoint. For agents running locally during development, this is typically <code>http://localhost:&lt;port&gt;/callback</code>.</td></tr>
<tr><td><strong>Owner Email</strong></td><td>(Optional) Assign an owner by selecting a user from your connected IdP directory in Idira. As you type, the field displays an autocomplete list of user identities sourced from the connected directory.</td></tr>
<tr><td><strong>Team</strong></td><td>(Optional) Enter a team name.</td></tr>
<tr><td><strong>Workspace Access</strong></td><td>Select the AI Gateway workspace this agent will operate within. The agent can access MCP servers registered in the same workspace. Multiple workspaces can be selected.</td></tr>
</tbody>
</table>

<figure><img src="../../.gitbook/assets/register-agent-identity-2.png" alt=""></figure>

4. Click **Register Agent**.
5. Click **Copy All to Clipboard** to copy the generated credentials.

   <figure><img src="../../.gitbook/assets/agent-successful.png" alt=""></figure>

   On successful registration, the system assigns a globally unique Agent ID (UUID) and generates OAuth 2.1 client credentials: a `client_id` and a `client_secret`.

   <div data-gb-custom-block data-tag="hint" data-style="warning" data-icon="circle-exclamation" class="hint hint-warning"><p>The <code>client_secret</code> is displayed only once, at registration time. Copy and store it immediately in your organization's secrets manager (for example, AWS Secrets Manager or Azure Key Vault). If you lose the secret, you must delete the agent and register it again.</p></div>
{% endstep %}

{% step %}
Configure your AI agent application with the registration credentials.

After saving the credentials from the registration screen, you must make them available to your agent application:

* In development environments, you can store them in a local .env file or configuration JSON but never commit secrets to source control.
* Store credentials in your organization's secrets manager and inject them into your agent at runtime via environment variables or a secrets-fetch call.

Your agent code must be configured to:

* Use the client\_id as the OAuth client identifier.
* Use the client\_secret at the AI Gateway's token endpoint to complete the OAuth 2.1 authorization code flow.
* Send requests through the AI Gateway endpoint (not directly to the MCP server). The Gateway URL uses a slug-based path format: `https://<your-gateway-domain>/mcp/<mcp-server-slug>`.

Once configured, launch your agent and initiate a request. In your browser you are redirected to the URL advertised by the Gateway. In this process, the browser is redirected to Idira, which federates to your enterprise IdP (such as Okta or Microsoft Entra ID) for user sign-in. You may also be redirected to the MCP server's authorization server if it uses an OAuth 2.1 authorization code flow. At the end of the flow, the agent receives an authorization code from the Gateway, which it exchanges for an access token from the Gateway to complete authentication before routing the request to the target MCP server.

{% hint style="info" icon="file-pen" %}
For an AI agent to access an MCP server on behalf of a user, all three entities the **Agent Identity**, the **Target MCP Server**, and the **User** must be assigned to the same Workspace in the AI Gateway:

1. **Verify MCP Registry Setup:** In Strata Cloud Manager, go to **AI Gateway > Integrations > MCP Registry**.
2. **Assign Workspaces:** Verify that your target MCP server is assigned to the workspace where both your registered agent and delegating user reside.
3. **Tool Capabilities & OAuth Metadata:** The MCP server entry defines available tools (which can be toggled on/off individually) along with its underlying backend execution URL and OAuth metadata.
4. **Default Access Control Policies:** Access permissions across users, agents, and MCP servers within a workspace are governed by the AI Gateway's policy engine. Ensure appropriate access policies are configured to grant runtime execution rights for the user-agent pair.
{% endhint %}
{% endstep %}

{% step %}
Configure access policies to govern agent tool access.

Access policies control which users, acting through which agents, may call which MCP server tools. Policies are enforced by the AI Gateway at runtime on every MCP request.

1. In Strata Cloud Manager, go to **AI Gateway** > **Agent Identity** > **Policies** > **Manage AI Gateway**.

   <figure><img src="../../.gitbook/assets/add-access-policy1.png" alt=""></figure>
2. Click **Add Access Policies** to create a new policy, or click an existing policy to edit it.

   <figure><img src="../../.gitbook/assets/add-access-policy-2.png" alt=""></figure>
3. In the **Agents** section, search for and attach the target agents.

   <figure><img src="../../.gitbook/assets/add-access-policy-3-4.png" alt=""></figure>
4. In the **Users and User Groups** section, select specific users or user groups, or select **Apply to Any User**.

   <figure><img src="../../.gitbook/assets/add-access-policy-3.png" alt=""></figure>
5. In the **MCP Authorization** section, click **Add Target MCP Servers & Tools**, select the target MCP servers registered in the workspace, and configure the allowed tool execution scopes (allow all or restrict specific tools).

   <figure><img src="../../.gitbook/assets/add-access-policy-final.png" alt=""></figure>
6. Click **Add Access Policy** (or **Save Changes** for existing policies) to publish the policy to the AI Gateway data plane.
{% endstep %}
{% endstepper %}

Agent Identity Security is configured. Every registered agent has a unique Agent ID and OAuth 2.1 client credentials. Access policies are enforced at runtime on every MCP tool call, and all agent actions are logged with full dual-attribution for audit and compliance purposes.
