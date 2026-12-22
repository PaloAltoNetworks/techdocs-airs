---
description: The ListScans API includes a labels_query parameter that enables scan filtering based on labels.
source_url: https://docs.paloaltonetworks.com/prisma-airs/ai-supply-chain-security/ai-supply-chain-security/model-security-to-secure-your-ai-models/organize-security-scans-with-custom-labels/organize-security-scans-with-custom-labels-scan-filtering-using-labels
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

# Scan Filtering using Labels

<a href="https://docs.paloaltonetworks.com/content/dam/techdocs/en_US/pdf/prisma-airs/ai-supply-chain-security.pdf" class="button secondary" data-icon="file-pdf">Download PDF</a>

## Using `ListScans` API with `labels_query`

The `ListScans` API includes a `labels_query` parameter that enables scan filtering based on labels. This parameter supports AND/OR logic with grouping functionality.

The `labels_query` syntax combines label filters with logical operators.

**Label Filters**

A label filter follows the format `key:value_type` where:

* `key:value`—Match exact key-value pair (for example, `env:prod`).
* `key:*`—Match any value for the specified key (for example, `env:*`)

**Operators**

Valid operators are:

* `AND`—Logical AND operation (for example, `env:prod AND team:guardian`).
* `OR`—Logical OR operation (for example, `env:prod OR env:staging`).
* `( )`—Single-level grouping for precedence (for example, `(env:prod OR env:staging) AND team:platform`).

  <div data-gb-custom-block data-tag="hint" data-style="info" data-icon="file-pen" class="hint hint-info"><p>Nested subqueries are not supported (for example, <code>((env:prod OR env:dev) AND team:ml) OR region:us-west</code>).</p></div>

**Using CLI**

{% code overflow="wrap" %}
```
model-security list-scans \
    --labels-query "(env:production OR env:staging) AND (team:ml-platform OR team:security)"
```
{% endcode %}

**Using Python SDK**

{% code overflow="wrap" %}
```
from model_security_client.api import ModelSecurityAPIClient

client = ModelSecurityAPIClient(base_url="https://api.sase.paloaltonetworks.com/aims")

# List scans that have a label key 'env' with value 'production' or 'staging' and have a label key 'team' with value 'ml-platform' or 'security'
scans = client.list_scans(
    labels_query="(env:production OR env:staging) AND (team:ml-platform OR team:security)"
)

for scan in scans.scans:
    print(f"Scan {scan.uuid}: {scan.model_uri}")
    print(f"  Labels: {scan.labels}")
    print(f"  Outcome: {scan.eval_outcome}")
```
{% endcode %}
