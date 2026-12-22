---
description: Scan a model that is stored locally.
source_url: https://docs.paloaltonetworks.com/prisma-airs/ai-supply-chain-security/ai-supply-chain-security/model-security-to-secure-your-ai-models/scanning-models/scanning-models-local-model
source_modified: Thu Nov 19 23:57:39 PST 2026
hidden: true
pan_tags:
  - pan:productcategory/prisma-airs
  - pan:informationtype/ai-supply-chain-security
  - pan:book-type/panw-blue-theme
  - pan:book-name/tabs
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

# Local Model Scans

<a href="https://docs.paloaltonetworks.com/content/dam/techdocs/en_US/pdf/prisma-airs/ai-supply-chain-security.pdf" class="button secondary" data-icon="file-pdf">Download PDF</a>

## Scan a Local Model

For models stored locally, specify the path to the model directory. To scan a model from the local disk, only `model_path` is required.

{% hint style="success" icon="trophy" %}
Before you start the model scanning process:

* Ensure that the security group source type must match the source of the model that you are scanning. For example, you cannot use a Hugging Face security group on a local model. If you don’t provide any model URI, then by default local disk source type is used.
* Validate that the model path points to the correct storage location.
* The `ignore_patterns` and `allow_patters` is not applicable for local model scans.
* Running a model scan can consume up to 4GB memory depending on the size and type of the model. Therefore, ensure that the environment used for the scanning has sufficient resources. Verify if you've enough space to download and sàve the model being scanned.
* Use `model_path` to specify the local disk location for models.
{% endhint %}

{% hint style="info" icon="file-pen" %}
When creating a scan, you can attach up to 50 custom labels to help [organize your scans](../organize-security-scans-with-custom-labels/README.md).
{% endhint %}

**Scan using CLI**

{% code overflow="wrap" %}
```
model-security scan \
  --security-group-uuid "12345678-1234-1234-1234-123456789012" \
  --model-path "path/to/local/model" \
  -l env=production
```
{% endcode %}

**Scan using Python SDK**

{% code overflow="wrap" %}
```
from model_security_client.api import ModelSecurityAPIClient

# Initialize the client
client = ModelSecurityAPIClient(
    base_url="https://api.sase.paloaltonetworks.com/aims"
)
result = client.scan(
    security_group_uuid="12345678-1234-1234-1234-123456789012",
    model_path="path/to/local/model",
    labels={ "env": "production" }
)
```
{% endcode %}
