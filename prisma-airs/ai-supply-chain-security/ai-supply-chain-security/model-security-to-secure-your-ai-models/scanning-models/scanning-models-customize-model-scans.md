---
description: Customize your AI model scans.
source_url: https://docs.paloaltonetworks.com/prisma-airs/ai-supply-chain-security/ai-supply-chain-security/model-security-to-secure-your-ai-models/scanning-models/scanning-models-customize-model-scans
source_modified: Thu Nov 19 23:57:39 PST 2026
hidden: true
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

# Customize Model Scans

<a href="https://docs.paloaltonetworks.com/content/dam/techdocs/en_US/pdf/prisma-airs/ai-supply-chain-security.pdf" class="button secondary" data-icon="file-pdf">Download PDF</a>

## Customize Model Scans

You can configure scan execution and adjust result timeout settings.

**Customize Scan using CLI**

{% code overflow="wrap" %}
```
model-security scan \
  --security-group-uuid "12345678-1234-1234-1234-123456789012" \
  --model-uri "<model_uri>" \
  --poll-interval-secs 10 \
  --poll-timeout-secs 900 \
  --download-timeout-secs 1800 \             # Object storage download timeout
  --download-dir "/custom/download/path"\    # Object storage download location
  --cleanup-download-dir \			# Cleanup downloads after scan
  --block-on-errors
```
{% endcode %}

**Customize Scan using Python SDK**

{% code overflow="wrap" %}
```
from model_security_client.api import ModelSecurityAPIClient

# Initialize the client with download configuration
client = ModelSecurityAPIClient(
    base_url="https://api.sase.paloaltonetworks.com/aims",
    download_timeout_secs=1800,            # Object storage download timeout
    download_dir="/custom/download/path",  # Object storage download location
    cleanup_download_dir=True              # Cleanup downloads after scan
)

# Perform scan with polling configuration
result = client.scan(
    security_group_uuid="12345678-1234-1234-1234-123456789012",
    model_uri="<model_uri>",
    poll_interval_secs=10,
    poll_timeout_secs=900,
)
```
{% endcode %}

Following are the configuration options to customize the scan for AI models.

<table>
<thead><tr><th width="256">Configuration Option</th><th width="320">Description</th><th width="190">Default Value</th></tr></thead>
<tbody>
<tr><td><code>download_timeout_secs</code></td><td>(<code>Object storage scans only</code>) Specify the timeout duration for model downloads from cloud storage.</td><td>600 seconds</td></tr>
<tr><td><code>download_dir</code></td><td>(<code>Object storage scans only</code>) Specify the destination directory for downloading models from object storage.</td><td>~/.cache/airsms/</td></tr>
<tr><td><code>cleanup_download_dir</code></td><td>(<code>Object storage scans only</code>) Remove downloaded models after scanning to conserve disk space.</td><td>False</td></tr>
<tr><td><code>poll_interval_secs</code></td><td>Specify the frequency of scan status checks.</td><td>5 seconds</td></tr>
<tr><td><code>poll_timeout_secs</code></td><td>Specify the maximum wait time for scan completion.</td><td>600 seconds</td></tr>
<tr><td></td><td></td><td></td></tr>
<tr><td><code>block_on_errors</code></td><td>(<code>CLI only</code>) CLI exits with an error code when scan errors occurs.</td><td>NA</td></tr>
</tbody>
</table>
