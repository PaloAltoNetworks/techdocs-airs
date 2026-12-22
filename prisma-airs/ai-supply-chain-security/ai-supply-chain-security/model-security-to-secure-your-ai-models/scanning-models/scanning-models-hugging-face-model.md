---
description: Scan a model hosted on Hugging Face.
source_url: https://docs.paloaltonetworks.com/prisma-airs/ai-supply-chain-security/ai-supply-chain-security/model-security-to-secure-your-ai-models/scanning-models/scanning-models-hugging-face-model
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

# Hugging Face Model Scans

<a href="https://docs.paloaltonetworks.com/content/dam/techdocs/en_US/pdf/prisma-airs/ai-supply-chain-security.pdf" class="button secondary" data-icon="file-pdf">Download PDF</a>

## Scan a Hugging Face Model

To scan a model hosted on Hugging Face, provide the model URI and your security group UUID. For Hugging Face AI models, only `model_uri` is required.

{% hint style="success" icon="trophy" %}
Before you start the model scanning process:

* Ensure that the security group source type must match the source of the model that you are scanning. For example, you cannot use a S3 security group on a Hugging Face.
* Verify and ensure that HuggingFace.co domain (https://huggingface.co/) is allowed.
* Ensure that the `ignore_patterns` and `allow_patters` do not overlap with each other.
{% endhint %}

We don’t support private Hugging Face repositories. You can only scan public Hugging Face repositories. If you want to scan private Hugging Face repository, then you can download the model and scan it using local model scan.

{% hint style="info" icon="file-pen" %}
When creating a scan, you can attach up to 50 custom labels to help [organize your scans](../organize-security-scans-with-custom-labels/README.md).
{% endhint %}

**Scan using CLI**

{% code overflow="wrap" %}
```
model-security scan \
  --security-group-uuid "12345678-1234-1234-1234-123456789012" \
  --model-uri "https://huggingface.co/microsoft/DialoGPT-medium" \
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
    model_uri="https://huggingface.co/microsoft/DialoGPT-medium",
    labels={ "env": "production" }
)

print(f"Scan completed: {result.eval_outcome}")
```
{% endcode %}

The AI Model Security automatically fetches the latest version from Hugging Face. To scan a specific version, include the version parameter.

**Scan using CLI**

{% code overflow="wrap" %}
```
model-security scan \
  --security-group-uuid "12345678-1234-1234-1234-123456789012" \
  --model-uri "https://huggingface.co/microsoft/DialoGPT-medium" \
  --model-version "7b40bb0f92c45fefa957d088000d8648e5c7fa33"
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
    model_uri="https://huggingface.co/microsoft/DialoGPT-medium",
    model_version="7b40bb0f92c45fefa957d088000d8648e5c7fa33"
)
```
{% endcode %}

## Filter Files in Hugging Face Scans

Large Hugging Face repositories may contain files you don't need to scan. Use global patterns to include or exclude specific files.

**Scan using CLI**

{% code overflow="wrap" %}
```
model-security scan \
  --security-group-uuid "12345678-1234-1234-1234-123456789012" \
  --model-uri "https://huggingface.co/microsoft/DialoGPT-medium" \
  --allow-patterns "*.bin" "*.json" \
  --ignore-patterns "*.md" "*.txt"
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
    model_uri="https://huggingface.co/microsoft/DialoGPT-medium",
    allow_patterns=["*.bin", "*.json"],
    ignore_patterns=["*.md", "*.txt"]
)
```
{% endcode %}
