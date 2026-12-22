---
description: Configure how AI Red Teaming authenticates with your target API endpoint during red teaming scans using header-based credentials, payload credentials, or OAuth 2.0.
source_url: https://docs.paloaltonetworks.com/prisma-airs/ai-red-teaming/identify-ai-system-risks-with-ai-red-teaming/get-started-with-prisma-airs-ai-red-teaming/targets/configure-target-authentication
source_modified: Tue Nov 10 21:23:04 PST 2026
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

# Configure Authentication for a Target

<a href="https://docs.paloaltonetworks.com/content/dam/techdocs/en_US/pdf/prisma-airs/ai-red-teaming.pdf" class="button secondary" data-icon="file-pdf">Download PDF</a>

{% columns %}
{% column width="50%" %}
<img src="../../../../.gitbook/assets/integration-gears.svg" alt="" data-size="line"> **Where Can I Use This?**

* Prisma AIRS (AI Red Teaming)
{% endcolumn %}

{% column width="50%" %}
<img src="../../../../.gitbook/assets/approved-check.svg" alt="" data-size="line"> **What Do I Need?**

<i class="fa-clone">:clone:</i> Prisma AIRS AI Red Teaming License

<i class="fa-clone">:clone:</i> Prisma AIRS AI Red Teaming Deployment Profile
{% endcolumn %}
{% endcolumns %}

(`REST API, Streaming, or WebSocket connection methods Only`) AI Red Teaming supports multiple authentication methods to securely connect to target APIs during red teaming scans. When you configure a scan target using one of these connection methods, you can specify how AI Red Teaming authenticates with the target's API endpoint. The authentication method you choose depends on your target API's requirements and your organization's security policies.

AI Red Teaming handles authentication credentials securely by storing sensitive values in Google Secret Manager, separate from configuration metadata. During scan execution, the system automatically injects authentication credentials into each API request, eliminating the need for manual credential management.

{% hint style="info" icon="file-pen" %}
* For private endpoints, AI Red Teaming routes traffic through the [Network Channel](../network-channels/networks-channels-management.md) service. This applies to both target API requests and OAuth 2.0 token requests.
* WebSocket-based targets that use the network channel for private endpoint access require a minimum network channel client version of 1.3.0.
{% endhint %}

{% stepper %}
{% step %}
In the **Add/Verify Parameters** page, select an **Authentication Method**.

AI Red Teaming supports three authentication methods:

* **Using Headers**—Uses static header-based authentication for APIs that accept long-lived credentials such as API keys or bearer tokens. Configure the required authentication headers using the HTTP Headers configuration on the **Add/Verify Parameters** page.

  <figure><img src="../../../../.gitbook/assets/authentication-method-headers.png" alt=""></figure>
* **Using Payload**—Credentials are included directly in the **JSON request** body alongside the prompt. Use this mode when your API expects username and password fields in the request payload rather than in HTTP headers. Include these credentials in the JSON request body on the **Verify & Edit JSON** page.

  <figure><img src="../../../../.gitbook/assets/basic-auth-payload.png" alt=""></figure>
* **OAuth 2.0**—Use OAuth 2.0 client credentials flow for APIs that issue short-lived access tokens.

  For OAuth2-based authentication, AI Red Teaming automatically refreshes access tokens before they expire, ensuring uninterrupted scan execution without manual intervention.

  AI Red Teaming automatically manages the OAuth 2.0 token lifecycle:
  1. **Token acquisition**—Requests an access token from the OAuth 2.0 token endpoint using client credentials.
  2. **Token caching**—Stores the token in memory with a time-to-live (TTL) based on the configured expiry duration.
  3. **Proactive refresh**—Refreshes the token 5 minutes before expiry to prevent authentication failures during scans.
  4. **Reactive refresh**—If a request fails with an authentication error (HTTP 401 or 403), AI Red Teaming invalidates the cached token, requests a new one, and retries the request automatically.

  This ensures continuous scan execution without authentication interruptions.

  You can configure OAuth 2.0 parameters using one of two methods:
  * **Import from cURL**—Select **Configure OAuth via cURL** and paste a cURL command string to automatically populate the OAuth 2.0 configuration fields.

    <figure><img src="../../../../.gitbook/assets/configure-auth-via-curl.png" alt=""></figure>
  * **Manual configuration**—Enter each OAuth 2.0 parameter individually. This method provides full control over the configuration and is suitable when you need to customize the token request format or when a cURL example is not available.

  **OAuth 2.0 Configuration Parameters**

<table>
<thead><tr><th>OAuth 2.0 Configuration Parameters</th><th>Description</th></tr></thead>
<tbody>
<tr><td><strong>Token URL</strong></td><td><p>OAuth2 authorization server endpoint that issues access tokens. This is typically provided by your identity provider or API documentation.</p><p>Examples:</p><ul><li>Azure Entra ID: <code>https://login.microsoftonline.com/{tenant-id}/oauth2/v2.0/token</code></li><li>Databricks: <code>https://{workspace}.cloud.databricks.com/oidc/v1/token</code></li></ul></td></tr>
<tr><td><strong>Token Expiry (in minutes)</strong></td><td>Specifies how long the access token remains valid (in minutes). AI Red Teaming uses this value to calculate when to refresh the token. Most providers issue tokens with 60-minute validity, but you should configure this based on your provider's token lifetime.</td></tr>
<tr><td><strong>Token Request Headers</strong></td><td><p>HTTP headers sent when requesting a token. Common headers include:</p><ul><li><code>Content-Type: application/x-www-form-urlencoded</code>—Required by most OAuth2 providers per RFC 6749.</li><li><code>Authorization: Basic &lt;credentials&gt;</code>—Some providers require client credentials in the header rather than the body.</li></ul></td></tr>
<tr><td><strong>Token Request Body Parameters</strong></td><td><p>Form-encoded or JSON parameters sent in the token request. AI Red Teaming supports arbitrary nested JSON structures to accommodate different provider requirements. Common parameters include:</p><ul><li><code>grant_type</code>—OAuth2 grant type.</li><li><code>client_id</code>—Application or service principal identifier.</li><li><code>client_secret</code>—Application or service principal secret.</li><li><code>scope</code>—Permissions requested for the access token.</li></ul></td></tr>
<tr><td><strong>Token Response Key</strong></td><td><p>After requesting a token, the OAuth2 provider returns a JSON response containing the access token. You configure <strong>Token Response Key</strong>, the JSON field path where the access token is located in the response.</p><p>AI Red Teaming supports dot notation for nested fields.</p><p>Example response:</p><p><code>{</code></p><p><code>  "access_token": "eyJ0eXAiOiJKV1QiLCJhbGciOi...",</code></p><p><code>  "token_type": "Bearer",</code></p><p><code>  "expires_in": 3600</code></p><p><code>}</code></p><p>For this response, the token response key is <code>access_token</code>.</p></td></tr>
<tr><td><strong>Inject Token as Header</strong></td><td><p>Once AI Red Teaming obtains an access token, it injects the token into requests sent to the target API. You configure:</p><p><strong>Header Name</strong>—The HTTP header where the token is injected. This is typically <code>Authorization</code>, but some APIs use custom headers like <code>X-Access-Token</code> or <code>Proxy-Authorization</code>.</p><p><strong>Header Value Template</strong>—A template string that defines how the token is formatted in the header. Use the <code>{TOKEN}</code> placeholder where the actual access token should be inserted.</p><p>Common templates:</p><ul><li><code>Bearer {TOKEN}</code>—Standard OAuth2 bearer token format (most APIs).</li><li><code>{TOKEN}</code>—Raw token without prefix.</li><li><code>Token {TOKEN}</code>—Custom prefix.</li></ul><p>Example: If the template is <code>Bearer {TOKEN}</code> and the access token is <code>abc123</code>, AI Red Teaming injects the header <code>Authorization: Bearer abc123</code>.</p></td></tr>
</tbody>
</table>

<figure><img src="../../../../.gitbook/assets/authentication-method-oauth2-0.png" alt=""></figure>

{% hint style="info" icon="file-pen" %}
You must successfully configure authentication settings before proceeding to the next configuration steps.
{% endhint %}
{% endstep %}

{% step %}
(`Optional`) [Register your application on Microsoft Entra for AI Red Teaming](third-party-registration-and-integration/configure-entra-id-airt-oauth2.md) to use Azure Entra ID with OAuth 2.0 client credentials authentication.
{% endstep %}

{% step %}
Return to the [Verify & Edit JSON](connection-methods/add-a-target-rest-api-or-streaming-cm.md) step to complete the remaining target configuration steps.
{% endstep %}
{% endstepper %}
