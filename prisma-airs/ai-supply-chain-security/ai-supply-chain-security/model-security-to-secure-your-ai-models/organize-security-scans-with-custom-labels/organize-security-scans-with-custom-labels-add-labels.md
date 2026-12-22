---
description: Add new labels or modify existing ones on a scan.
source_url: https://docs.paloaltonetworks.com/prisma-airs/ai-supply-chain-security/ai-supply-chain-security/model-security-to-secure-your-ai-models/organize-security-scans-with-custom-labels/organize-security-scans-with-custom-labels-add-labels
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

# Add Scan Labels

<a href="https://docs.paloaltonetworks.com/content/dam/techdocs/en_US/pdf/prisma-airs/ai-supply-chain-security.pdf" class="button secondary" data-icon="file-pdf">Download PDF</a>

## `AddLabels` API

Add new labels or modify existing ones on a scan. When a label key already exists, the previous value will be replaced:

**Using CLI**

{% code overflow="wrap" %}
```
model-security add-scan-labels \
    --scan-uuid "550e8400-e29b-41d4-a716-446655440000" \
    --labels '[{"key":"owner","value":"alice"},{"key":"priority","value":"high"},{"key":"reviewed","value":"true"}]'
```
{% endcode %}

**Using Python SDK**

{% code overflow="wrap" %}
```
from uuid import UUID
from model_security_client.api import ModelSecurityAPIClient
from model_security_client.generated.data.models.LabelsCreateRequestSchema import LabelsCreateRequestSchema
from model_security_client.generated.data.models.LabelSchema import LabelSchema

client = ModelSecurityAPIClient(
    base_url="https://api.sase.paloaltonetworks.com/aims"
)

scan_uuid = UUID("550e8400-e29b-41d4-a716-446655440000")


# Add new labels or update existing ones
client.add_scan_labels(
    scan_uuid=scan_uuid,
    data=LabelsCreateRequestSchema(
        labels=[
            LabelSchema(key="owner", value="alice"),
            LabelSchema(key="priority", value="high"),
            LabelSchema(key="reviewed", value="true"),
        ]
    )
)
```
{% endcode %}
