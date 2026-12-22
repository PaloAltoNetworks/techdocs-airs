---
description: Collect a diagnostics bundle (driver state, counters, event log excerpts) and write it to a file.
source_url: https://docs.paloaltonetworks.com/prisma-airs/ai-runtime-security/airs-vm-firewall/deploy-microperimeter-agent-windows/panredirect-windows-cli-reference/panredirect-windows-diag
source_modified: Fri Nov 20 09:12:20 PST 2026
pan_tags:
  - pan:productcategory/prisma-airs
  - pan:informationtype/ai-runtime-security
  - pan:book-type/panw-blue-theme
tags:
  - productcategory-prisma-airs
  - informationtype-ai-runtime-security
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

# panredirect diag

<a href="https://docs.paloaltonetworks.com/content/dam/techdocs/en_US/pdf/prisma-airs/prisma-airs-ai-runtime-security.pdf" class="button secondary" data-icon="file-pdf">Download PDF</a>

## Syntax

{% code overflow="wrap" %}
```
panredirect.exe diag --out <path>
```
{% endcode %}

## Options

<table>
<thead><tr><th width="212">Option</th><th width="128">Required</th><th width="426">Description</th></tr></thead>
<tbody>
<tr><td><code>--out TEXT</code></td><td>Yes</td><td>File system path where the diagnostics archive will be written.</td></tr>
</tbody>
</table>

## Example

{% code overflow="wrap" %}
```
panredirect.exe diag --out C:\Temp\panredirect_diag.zip
```
{% endcode %}
