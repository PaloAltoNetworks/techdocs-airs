---
description: The panredirect.exe is the user-space management tool for the panredirect WFP callout driver. It reads and writes the configuration blob stored in the registry and optionally controls the driver service.
source_url: https://docs.paloaltonetworks.com/prisma-airs/ai-runtime-security/airs-vm-firewall/deploy-microperimeter-agent-windows/panredirect-windows-cli-reference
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

# panredirect Windows CLI Reference

<a href="https://docs.paloaltonetworks.com/content/dam/techdocs/en_US/pdf/prisma-airs/prisma-airs-ai-runtime-security.pdf" class="button secondary" data-icon="file-pdf">Download PDF</a>

## Synopsis

{% code overflow="wrap" %}
```
panredirect.exe [OPTIONS] SUBCOMMAND
```
{% endcode %}

## Global Options

<table>
<thead><tr><th width="255">Flag</th><th width="511">Description</th></tr></thead>
<tbody>
<tr><td><code>-h, --help</code></td><td>Print help and exit.</td></tr>
<tr><td><code>-d, --debug</code></td><td>Enable debug logging (sets log level to <code>PAN_DEBUG</code>).</td></tr>
</tbody>
</table>

## Subcommands

<table>
<thead><tr><th width="255">Subcommand</th><th width="511">Description</th></tr></thead>
<tbody>
<tr><td><a href="panredirect-windows-version.md"><code>version</code></a></td><td>Print version.</td></tr>
<tr><td><a href="panredirect-windows-configure.md"><code>configure</code></a></td><td>Configure redirection.</td></tr>
<tr><td><a href="panredirect-windows-enable.md"><code>enable</code></a></td><td>Enable redirection on one or more interfaces.</td></tr>
<tr><td><a href="panredirect-windows-disable.md"><code>disable</code></a></td><td>Disable redirection on one or more interfaces.</td></tr>
<tr><td><a href="panredirect-windows-diag.md"><code>diag</code></a></td><td>Collect diagnostics.</td></tr>
<tr><td><a href="panredirect-windows-start-stop-restart.md"><code>start</code></a></td><td>Start redirection on all configured interfaces.</td></tr>
<tr><td><a href="panredirect-windows-start-stop-restart.md"><code>stop</code></a></td><td>Stop redirection on all configured interfaces.</td></tr>
<tr><td><a href="panredirect-windows-start-stop-restart.md"><code>restart</code></a></td><td>Restart redirection on all configured interfaces.</td></tr>
<tr><td><a href="panredirect-windows-status.md"><code>status</code></a></td><td>Show redirection status.</td></tr>
<tr><td><a href="panredirect-windows-health-check.md"><code>health_check</code></a></td><td>Run health check.</td></tr>
<tr><td><a href="panredirect-windows-rule.md"><code>rule</code></a></td><td>Manage selective steering rules.</td></tr>
<tr><td><a href="panredirect-windows-dump-config.md"><code>dump-config</code></a></td><td>Dump the current config blob to stdout in hex.</td></tr>
<tr><td><a href="panredirect-windows-export-config.md"><code>export-config</code></a></td><td>Export the config blob to a binary file.</td></tr>
<tr><td><a href="panredirect-windows-import-config.md"><code>import-config</code></a></td><td>Import a config blob from a binary file.</td></tr>
</tbody>
</table>
