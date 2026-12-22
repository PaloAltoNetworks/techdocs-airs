---
description: Include labels during scan creation by providing the labels parameter.
source_url: https://docs.paloaltonetworks.com/prisma-airs/ai-supply-chain-security/ai-supply-chain-security/model-security-to-secure-your-ai-models/organize-security-scans-with-custom-labels/organize-security-scans-with-custom-labels-create-scan-api-with-labels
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

# Include Label while Scan Creation

<a href="https://docs.paloaltonetworks.com/content/dam/techdocs/en_US/pdf/prisma-airs/ai-supply-chain-security.pdf" class="button secondary" data-icon="file-pdf">Download PDF</a>

## `CreateScan` API with Labels

Include labels during scan creation by providing the `labels` parameter:

**Using CLI**

{% code overflow="wrap" %}
```
model-security scan \
    --security-group-uuid "your-security-group-uuid" \
    --model-uri "https://huggingface.co/microsoft/DialoGPT-medium" \
    -l env=production \
    -l team=ml-platform \
    -l region=us-west \
    -l compliance=soc2
```
{% endcode %}

**Using Python SDK**

{% code overflow="wrap" %}
```
from uuid import UUID
from model_security_client.api import ModelSecurityAPIClient

client = ModelSecurityAPIClient(
    base_url="https://api.sase.paloaltonetworks.com/aims"
)

# Scan with labels attached
result = client.scan(
    security_group_uuid=UUID("your-security-group-uuid"),
    model_uri="https://huggingface.co/microsoft/DialoGPT-medium",
    labels={
        "env": "production",
        "team": "ml-platform",
        "region": "us-west",
        "compliance": "soc2"
    }
)

print(f"Scan {result.uuid} created with labels")
print(f"Labels: {result.labels}")
```
{% endcode %}
