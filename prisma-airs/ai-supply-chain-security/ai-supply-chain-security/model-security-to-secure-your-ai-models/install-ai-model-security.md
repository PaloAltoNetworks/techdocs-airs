---
description: Install AI Model Security Python package that provides both a command-line interface and a Python SDK.
source_url: https://docs.paloaltonetworks.com/prisma-airs/ai-supply-chain-security/ai-supply-chain-security/model-security-to-secure-your-ai-models/install-ai-model-security
source_modified: Nov 19, 2026
pan_tags:
  - pan:productcategory/prisma-airs
  - pan:informationtype/ai-supply-chain-security
  - pan:book-type/panw-blue-theme
  - pan:book-name/prisma-airs-ai-supply-chain-security
tags:
  - productcategory-prisma-airs
  - informationtype-ai-supply-chain-security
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

# Install AI Model Security

<a href="https://docs.paloaltonetworks.com/content/dam/techdocs/en_US/pdf/prisma-airs/ai-supply-chain-security.pdf" class="button secondary" data-icon="file-pdf">Download PDF</a>

{% columns %}
{% column width="50%" %}
<img src="../../../.gitbook/assets/integration-gears.svg" alt="" data-size="line"> **Where Can I Use This?**

* Prisma AIRS (AI Supply Chain Security)
{% endcolumn %}

{% column width="50%" %}
<img src="../../../.gitbook/assets/approved-check.svg" alt="" data-size="line"> **What Do I Need?**

<i class="fa-clone">:clone:</i> Prisma AIRS AI Supply Chain Security License

<i class="fa-clone">:clone:</i> Strata Cloud Manager IAM Service Account with appropriate permissions
{% endcolumn %}
{% endcolumns %}

## Prerequisites <a href="#task-skf_qlv_g3c" id="task-skf_qlv_g3c"></a>

This section outlines the prerequisites for implementing AI Model Security with Palo Alto Networks SASE integration.

**Network Configurations**

The following domains must be accessible (allow outbound HTTPS traffic) for AI Model Security to function properly.

**Global Endpoints**

**Palo Alto Networks Endpoints**

* *https://api.sase.paloaltonetworks.com/aims*—AI Model Security API endpoint
* *https://auth.apps.paloaltonetworks.com*—Authentication endpoint

**Third-Party Endpoints**

* *\*.pkg.dev/*—To download the Model Security Client from the Palo Alto Networks private GCP registry
* *pypi.org/*—To support pip during the installation process
* *files.pythonhosted.org/*—To fetch standard public Python dependencies, such as the click package used by the Model Security Client

**Model Scanner Requirements**

<table>
<thead><tr><th>CPU</th><th>Memory (RAM)</th><th>Disk Space</th></tr></thead>
<tbody>
<tr><td><ul><li><p>Minimum: 2 CPU cores</p></li><li><p>Recommended: 4+ CPU cores for optimal performance</p></li></ul></td><td><ul><li><p>Minimum: 2 GB RAM</p></li><li><p>Recommended: 4 GB RAM for optimal performance</p></li></ul></td><td><p>Minimum: Sufficient disk space to store the AI model being scanned</p><p><i class="fa-file-pen">:file-pen:</i> Models sourced from Hugging Face do not require local storage. For local models, allocate disk space equivalent to at least twice the model size.</p><p>Recommended: 10 GB+ of free disk space for local model scanning and temporary files.</p></td></tr>
</tbody>
</table>

**Software Requirements**

<table>
<thead><tr><th>Python</th><th>Operating System</th><th>Additional Tools</th></tr></thead>
<tbody>
<tr><td><ul><li><p>Required Version: Python 3.11 or Python 3.12</p></li><li><p>Package Manager: pip (latest version recommended)</p></li><li><p>Additional packages required:</p><ul><li><code>airs-schemas</code> (0.2.5)</li><li><code>click</code> (8.4.2)</li><li><code>httpx</code> (0.28.1)</li><li><code>httpx-retries</code> (0.6.0)</li><li><code>modelscan-pai</code> (1.9.2)</li><li><code>orjson</code> (3.11.9)</li><li><code>packaging</code> (26.0)</li><li><code>pydantic</code> (2.12.5)</li><li><code>pyjwt</code> (2.13.0)</li></ul></li></ul></td><td><ul><li><p>Linux (Ubuntu 20.04+, RHEL 8+, or equivalent)</p></li><li><p>macOS 11+</p></li><li><p>Windows 10/11 with WSL2</p></li></ul></td><td><p><code>jq</code>—command-line JSON processor; required by the pip index link generation script to parse JSON responses. Not installed by default on most Linux distributions, including Ubuntu.</p></td></tr>
</tbody>
</table>

## Install AI Model Security <a href="#task-acd_mlv_g3c" id="task-acd_mlv_g3c"></a>

To scan both internal and external models, you require either AI Model Security CLI or SDK. AI Model Security is available as a Python package that offers both a command-line interface and a Python SDK. Install the package using your preferred Python package manager.

{% stepper %}
{% step %}
Generate the `pip` index link.

Copy the script below and save it to your local environment (alternatively, you can create your own script using this as a reference).

{% code overflow="wrap" %}
```
#!/bin/bash
#
# Model Security Private PyPI Authentication Script
# Authenticates with SCM and retrieves PyPI repository URL
#

set -euo pipefail

# Check required environment variables
: "${MODEL_SECURITY_CLIENT_ID:?Error: MODEL_SECURITY_CLIENT_ID not set}"
: "${MODEL_SECURITY_CLIENT_SECRET:?Error: MODEL_SECURITY_CLIENT_SECRET not set}"
: "${TSG_ID:?Error: TSG_ID not set}"

# Set default endpoints
API_ENDPOINT="${MODEL_SECURITY_API_ENDPOINT:-https://api.sase.paloaltonetworks.com/aims}"
TOKEN_ENDPOINT="${MODEL_SECURITY_TOKEN_ENDPOINT:-https://auth.apps.paloaltonetworks.com/oauth2/access_token}"

# Get SCM access token
TOKEN_RESPONSE=$(curl -sf -X POST "$TOKEN_ENDPOINT" \
    -H "Content-Type: application/x-www-form-urlencoded" \
    -u "$MODEL_SECURITY_CLIENT_ID:$MODEL_SECURITY_CLIENT_SECRET" \
    -d "grant_type=client_credentials&scope=tsg_id:$TSG_ID") || {
    echo "Error: Failed to obtain SCM access token" >&2
    exit 1
}

SCM_TOKEN=$(echo "$TOKEN_RESPONSE" | jq -r '.access_token')
if [[ -z "$SCM_TOKEN" || "$SCM_TOKEN" == "null" ]]; then
    echo "Error: Failed to extract access token from response" >&2
    exit 1
fi

# Get PyPI URL
PYPI_RESPONSE=$(curl -sf -X GET "$API_ENDPOINT/mgmt/v1/pypi/authenticate" \
    -H "Authorization: Bearer $SCM_TOKEN") || {
    echo "Error: Failed to retrieve PyPI URL" >&2
    exit 1
}

PYPI_URL=$(echo "$PYPI_RESPONSE" | jq -r '.url')
if [[ -z "$PYPI_URL" || "$PYPI_URL" == "null" ]]; then
    echo "Error: Failed to extract PyPI URL from response" >&2
    exit 1
fi

echo "$PYPI_URL"
```
{% endcode %}
{% endstep %}

{% step %}
Set up authentication using environment variables.

After placing the script in an executable location, you'll need to set several environment variables before running it. Both the AI Model Security CLI and SDK require authentication credentials set as environment variables. The client automatically manages OAuth2 authentication with the provided credentials.

{% code overflow="wrap" %}
```
export MODEL_SECURITY_CLIENT_ID=<your-client-id>
export MODEL_SECURITY_CLIENT_SECRET=<your-client-secret>
export TSG_ID=<your-tsg-id>
export MODEL_SECURITY_API_ENDPOINT="https://api.sase.paloaltonetworks.com/aims"
```
{% endcode %}

**Mandatory Environment Variables**

| Environmental Variable | Description |
| - | - |
| `MODEL_SECURITY_CLIENT_ID` | Client ID of the Strata Cloud Manager service account. |
| `MODEL_SECURITY_CLIENT_SECRET` | Client secret of the Strata Cloud Manager service account. |
| `TSG_ID` | TSG ID of your tenant service group. |
| `MODEL_SECURITY_API_ENDPOINT` | URL of the AI Model Security API service. |

**Optional Environment Variables**

<table>
<thead><tr><th>Environmental Variable</th><th>Description</th></tr></thead>
<tbody>
<tr><td colspan="2"><strong>Set Commands</strong></td></tr>
<tr><td><code>--base-url</code></td><td>Base URL of the Model Security API that overrides the <code>MODEL_SECURITY_API_ENDPOINT</code> environment variable.</td></tr>
<tr><td><code>--log-level</code></td><td><p>Log level settings:</p><ul><li>critical</li><li>error</li><li>(<code>default</code>) info</li><li><p>debug</p><p>Setting debug log level is helpful when you want to troubleshoot any issue.</p></li></ul></td></tr>
<tr><td><code>--silent</code></td><td><code>(CLI only)</code> Disables all output and logging to standard output.</td></tr>
<tr><td colspan="2"><strong>Show commands</strong></td></tr>
<tr><td><code>--version</code> or <code>-v</code></td><td><code>(CLI only)</code> Displays the CLI version information.</td></tr>
<tr><td><code>--help</code></td><td><code>(CLI only)</code> Displays the help information.</td></tr>
</tbody>
</table>
{% endstep %}

{% step %}
Install AI Model Security package (both SDK and CLI) with `uv` or `pip`.

The SDK enables model scanning across multiple cloud storage platforms. Install the SDK with support for all model sources or select specific cloud providers to minimize package size.

Available model source types: `aws`, `gcp`, `azure`, `artifactory`, `gitlab`, and `all`.

1. Install AI Model Security package (both SDK and CLI) using `uv`, or.

   ```
   uv add "model-security-client[all]" --index $(/path/to/script.sh)
   ```
2. Install AI Model Security package (both SDK and CLI) using `pip`.

   ```
   pip install "model-security-client[all]" --extra-index-url <URL from Script>
   ```

   For example, to install AWS cloud storage support.

   ```
   pip install "model-security-client[aws]" --extra-index-url <URL from Script>
   ```

{% hint style="info" icon="file-pen" %}
The SDK leverages `boto3` for S3, `google-cloud-storage` for GCS, and `azure-storage-blob` for Azure. Authentication is handled by these underlying SDKs. Refer the respective SDK documentation for authentication setup and additional configuration options.

* AWS: [Credentials - Boto3 1.42.26 documentation](https://boto3.amazonaws.com/v1/documentation/api/latest/guide/credentials.html#environment-variables).
* GCS: [How Application Default Credentials works | Authentication | Google Cloud Documentation](https://docs.cloud.google.com/docs/authentication/application-default-credentials).
* Azure: [Authorize access to blobs using Microsoft Entra ID - Azure Storage](https://learn.microsoft.com/en-us/azure/storage/blobs/authorize-access-azure-active-directory).
* JFrog Artifactory:
  * Use basic authentication. Identity tokens are not supported.
    * [Access Tokens](https://jfrog.com/help/r/jfrog-platform-administration-documentation/access-tokens)
    * [Comparing Identity Reference Tokens With API Keys](https://jfrog.com/help/r/jfrog-platform-administration-documentation/comparing-identity-reference-tokens-with-api-keys)
  * The model-security-client requires the `ARTIFACTORY_TOKEN` environment variable for the token and `ARTIFACTORY_USERNAME` for the username.
* Gitlab Model Registry:
  * Generate token following the instructions in [REST API authentication | GitLab Docs](https://docs.gitlab.com/api/rest/authentication/).
  * The `model-security-client` requires the token as the `GITLAB_TOKEN` environment variable.
  * OAuth not supported, refer [OAuth 2.0 identity provider API](https://docs.gitlab.com/api/oauth2/#oauth-20-tokens-and-gitlab-registries) for details.
{% endhint %}
{% endstep %}

{% step %}
Initialize the AI Model Security Python SDK.

To use the Python SDK in your code, import and initialize the AI Model Security client.

{% code overflow="wrap" %}
```
from uuid import UUID
from model_security_client.api import ModelSecurityAPIClient

# Initialize the client
client = ModelSecurityAPIClient(
    base_url="https://api.sase.paloaltonetworks.com/aims"
)
```
{% endcode %}

The AI Model Security client uses the same environment variables for authentication as the CLI.
{% endstep %}
{% endstepper %}
