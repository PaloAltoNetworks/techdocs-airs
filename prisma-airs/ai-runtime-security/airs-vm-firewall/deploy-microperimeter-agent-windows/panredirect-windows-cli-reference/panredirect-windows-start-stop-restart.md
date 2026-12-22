---
description: Control the panredirect driver service — activate, deactivate, or reload redirection on all configured interfaces.
source_url: https://docs.paloaltonetworks.com/prisma-airs/ai-runtime-security/airs-vm-firewall/deploy-microperimeter-agent-windows/panredirect-windows-cli-reference/panredirect-windows-start-stop-restart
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

# panredirect start, stop, and restart

<a href="https://docs.paloaltonetworks.com/content/dam/techdocs/en_US/pdf/prisma-airs/prisma-airs-ai-runtime-security.pdf" class="button secondary" data-icon="file-pdf">Download PDF</a>

## start

Instruct the driver to activate redirection on every interface that has been previously enabled via `enable`.

{% code overflow="wrap" %}
```
panredirect.exe start
```
{% endcode %}

No additional options. Equivalent to starting the panredirect Windows service.

## stop

Instruct the driver to deactivate redirection on all interfaces without removing them from the configuration.

{% code overflow="wrap" %}
```
panredirect.exe stop
```
{% endcode %}

No additional options. Traffic passes through unmodified while the driver is stopped. The configuration is preserved and redirection resumes on the next `start`.

## restart

Instruct the driver to reload config and restart redirection on every interface that has been previously enabled via `enable`.

{% code overflow="wrap" %}
```
panredirect.exe restart
```
{% endcode %}

No additional options. Equivalent to stopping and starting the panredirect Windows service.
