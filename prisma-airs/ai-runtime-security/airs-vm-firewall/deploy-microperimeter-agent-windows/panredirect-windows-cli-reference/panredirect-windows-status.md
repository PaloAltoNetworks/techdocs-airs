---
description: Print the current redirection status for every configured interface, including whether the driver is running and which interfaces are active.
source_url: https://docs.paloaltonetworks.com/prisma-airs/ai-runtime-security/airs-vm-firewall/deploy-microperimeter-agent-windows/panredirect-windows-cli-reference/panredirect-windows-status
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

# panredirect status

<a href="https://docs.paloaltonetworks.com/content/dam/techdocs/en_US/pdf/prisma-airs/prisma-airs-ai-runtime-security.pdf" class="button secondary" data-icon="file-pdf">Download PDF</a>

## Syntax

{% code overflow="wrap" %}
```
panredirect.exe status
```
{% endcode %}

No additional options.

## Example

{% code overflow="wrap" %}
```
PS C:\> panredirect.exe status
IF_GUID                                  IF_NAME     ENA   ACT   FW_IP            VNI
---------------------------------------- ----------- ----- ----- ---------------- ------
3bcbd9d8-285f-4e45-88d5-cdde5cbb7ae4     Ethernet1   yes   yes   192.168.142.5    48813
9a20d404-0b85-4480-913a-35716dc8519f     Ethernet0   no    -     -                -
```
{% endcode %}
