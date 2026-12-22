---
description: Scan a model from object storages like Amazon S3, Google Cloud Storage, Azure Blob Storage, JFrog Artifactory, and Gitlab Model Registry.
source_url: https://docs.paloaltonetworks.com/prisma-airs/ai-supply-chain-security/ai-supply-chain-security/model-security-to-secure-your-ai-models/scanning-models/scanning-models-object-storage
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

# Model Scans from Object Storage

<a href="https://docs.paloaltonetworks.com/content/dam/techdocs/en_US/pdf/prisma-airs/ai-supply-chain-security.pdf" class="button secondary" data-icon="file-pdf">Download PDF</a>

## Scan a Model from Object Storage

We support object storages Amazon S3, Google Cloud Storage, Azure Blob Storage, JFrog Artifactory, and Gitlab Model Registry. To scan an AI model from these cloud storage models, provide the URL of these models as `model_uri` parameter while calling the scan on the SDK.

The model security SDK will perform the download for you and queue the model for scan.

{% hint style="info" icon="file-pen" %}
When creating a scan, you can attach up to 50 custom labels to help [organize your scans](../organize-security-scans-with-custom-labels/README.md).
{% endhint %}

**Scan using CLI**

{% code overflow="wrap" %}
```
model-security scan \
  --security-group-uuid "12345678-1234-1234-1234-123456789012" \

  --model-uri "<model_uri>" \
  --model-name "production-classifier" \
  --model-author "ml-team" \
  --model-version "v2.1" \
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

    model_uri="<model_uri>",
    model_name="production-classifier",
    model_author="ml-team",
    model_version="v2.1",
    labels={ "env": "production" }
)
```
{% endcode %}

The `model_uri` parameter must use the format of supported cloud storage platforms:

* Amazon S3 (`s3://`)
* Google Cloud Storage (`gs://`)
* Azure Blob Storage (`https://[account].blob.core.windows.net/`)
* JFrog Artifactory (`https://[instance].jfrog.io/`)
* GitLab Model Registry (`https://[gitlab-instance]/-/ml/models/`)

The CLI shows scan results in real-time as they finish. Each scan tests the model against all active rules in your Security Group. The output shows whether the model passes or fails based on your rule configuration.

A model fails if any blocking rule detects a violation. Non-blocking rules record findings without preventing the model from being approved.
