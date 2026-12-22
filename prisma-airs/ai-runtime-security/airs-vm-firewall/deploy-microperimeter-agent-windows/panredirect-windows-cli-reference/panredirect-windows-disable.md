---
description: Remove one or more NICs from the redirect configuration. Traffic on these interfaces is no longer intercepted after the next start , or immediately if --commit is given.
source_url: https://docs.paloaltonetworks.com/prisma-airs/ai-runtime-security/airs-vm-firewall/deploy-microperimeter-agent-windows/panredirect-windows-cli-reference/panredirect-windows-disable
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

# panredirect disable

<a href="https://docs.paloaltonetworks.com/content/dam/techdocs/en_US/pdf/prisma-airs/prisma-airs-ai-runtime-security.pdf" class="button secondary" data-icon="file-pdf">Download PDF</a>

## Syntax

{% code overflow="wrap" %}
```
panredirect.exe disable [--commit] <iface> [<iface> ...]
```
{% endcode %}

## Positional Arguments

<table>
<thead><tr><th width="212">Argument</th><th width="128">Required</th><th width="426">Description</th></tr></thead>
<tbody>
<tr><td><code>ifaces</code></td><td>Yes</td><td>One or more NIC friendly names to remove from redirection.</td></tr>
</tbody>
</table>

## Options

<table>
<thead><tr><th width="255">Option</th><th width="511">Description</th></tr></thead>
<tbody>
<tr><td><code>--commit</code></td><td>Restart the service immediately after updating the configuration.</td></tr>
</tbody>
</table>

## Examples

{% code overflow="wrap" %}
```
panredirect.exe disable Ethernet --commit
```
{% endcode %}
