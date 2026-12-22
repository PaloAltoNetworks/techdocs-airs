---
description: Write the current configuration blob to a binary file. The blob is compacted before writing so the file contains only live blocks (no deleted-block gaps). The file can later be restored with import-config .
source_url: https://docs.paloaltonetworks.com/prisma-airs/ai-runtime-security/airs-vm-firewall/deploy-microperimeter-agent-windows/panredirect-windows-cli-reference/panredirect-windows-export-config
source_modified: Nov 20, 2026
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

# panredirect export-config

<a href="https://docs.paloaltonetworks.com/content/dam/techdocs/en_US/pdf/prisma-airs/prisma-airs-ai-runtime-security.pdf" class="button secondary" data-icon="file-pdf">Download PDF</a>

## Syntax

{% code overflow="wrap" %}
```
panredirect.exe export-config --configfile <path>
```
{% endcode %}

## Options

<table>
<thead><tr><th width="242">Option</th><th width="121">Required</th><th width="403">Description</th></tr></thead>
<tbody>
<tr><td><code>--configfile PATH</code></td><td>Yes</td><td>File system path where the binary config blob will be written. The file is created or truncated.</td></tr>
</tbody>
</table>

## Example

{% code overflow="wrap" %}
```
# Back up the current configuration before making changes
panredirect.exe export-config --configfile C:\Backup\panredirect_config.bin
```
{% endcode %}
