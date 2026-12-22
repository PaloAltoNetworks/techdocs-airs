---
description: End-to-end sequence of panredirect.exe commands to configure, start, and verify traffic redirection on a Windows workload.
source_url: https://docs.paloaltonetworks.com/prisma-airs/ai-runtime-security/airs-vm-firewall/deploy-microperimeter-agent-windows/panredirect-windows-cli-reference/panredirect-windows-typical-workflow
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

# panredirect Typical Workflow

<a href="https://docs.paloaltonetworks.com/content/dam/techdocs/en_US/pdf/prisma-airs/prisma-airs-ai-runtime-security.pdf" class="button secondary" data-icon="file-pdf">Download PDF</a>

## Workflow

{% code overflow="wrap" %}
```
# 1. Configure the firewall target (once per machine)
panredirect.exe configure --fwip 10.0.0.1

# 2. Enable the NIC(s) to monitor
panredirect.exe enable Ethernet1

# 3. (Optional) Add a pass rule so internal management traffic is not redirected
panredirect.exe rule append --iface Ethernet1 --proto tcp --remoteip 10.0.0.0/8 --localport 3389 --action pass

# 4. Start the driver
panredirect.exe start

# 5. Verify
panredirect.exe status
```
{% endcode %}
