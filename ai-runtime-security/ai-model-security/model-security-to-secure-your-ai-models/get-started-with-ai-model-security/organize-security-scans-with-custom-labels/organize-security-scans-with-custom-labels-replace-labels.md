---
description: Replace the complete set of existing labels on the scan with the new provided labels.
source_url: https://docs.paloaltonetworks.com/ai-runtime-security/ai-model-security/model-security-to-secure-your-ai-models/get-started-with-ai-model-security/organize-security-scans-with-custom-labels/organize-security-scans-with-custom-labels-replace-labels
source_modified: Tue Sep 01 00:57:11 PDT 2026
hidden: true
pan_tags:
  - pan:productcategory/prisma-airs
  - pan:informationtype/ai-supply-chain-security
  - pan:book-type/panw-blue-theme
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

# Set Scan Labels

<a href="https://docs.paloaltonetworks.com/content/dam/techdocs/en_US/pdf/ai-runtime-security/ai-model-security.pdf" class="button secondary" data-icon="file-pdf">Download PDF</a>

## SetLabels API

Replace the complete set of existing labels on the scan with the new provided labels.

**Using CLI**

{% code overflow="wrap" %}
```
model-security set-scan-labels \
    --scan-uuid "550e8400-e29b-41d4-a716-446655440000" \
    --labels '[{"key":"env","value":"staging"},{"key":"version","value":"v2-0"},{"key":"deployed","value":"false"}]'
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

# Replace all existing labels
client.set_scan_labels(
    scan_uuid=scan_uuid,
    data=LabelsCreateRequestSchema(
        labels=[
            LabelSchema(key="env", value="staging"),
            LabelSchema(key="version", value="v2-0"),
            LabelSchema(key="deployed", value="false"),
        ]
    )
)

print(f"Labels set for scan {scan_uuid} (all previous labels removed)")
```
{% endcode %}
