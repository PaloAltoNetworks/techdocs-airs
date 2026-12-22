---
description: Remove specific labels from a scan using their keys. Keys that do not exist on the scan are ignored.
source_url: https://docs.paloaltonetworks.com/prisma-airs/ai-supply-chain-security/ai-supply-chain-security/model-security-to-secure-your-ai-models/organize-security-scans-with-custom-labels/organize-security-scans-with-custom-labels-remove-labels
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

# Scan Label Deletion

<a href="https://docs.paloaltonetworks.com/content/dam/techdocs/en_US/pdf/prisma-airs/ai-supply-chain-security.pdf" class="button secondary" data-icon="file-pdf">Download PDF</a>

## RemoveLabels API

Remove specific labels from a scan using their keys. Keys that do not exist on the scan are ignored.

**Using CLI**

{% code overflow="wrap" %}
```
model-security delete-scan-labels \
    --scan-uuid "550e8400-e29b-41d4-a716-446655440000" \
    --keys "temporary" \
    --keys "draft" \
    --keys "old-label"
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

scan_uuid = UUID("550e8400-e29b-41d4-a716-446655440000")

# Remove specific labels by key
client.delete_scan_labels(
    scan_uuid=scan_uuid,
    keys=["temporary", "draft", "old-label"]
)

print(f"Labels removed from scan {scan_uuid}")
```
{% endcode %}
