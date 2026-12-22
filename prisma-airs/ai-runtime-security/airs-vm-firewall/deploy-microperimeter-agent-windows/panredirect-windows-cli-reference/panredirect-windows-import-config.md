---
description: Read a binary configuration blob from a file, validate it, and write it to the registry, replacing the current configuration.
source_url: https://docs.paloaltonetworks.com/prisma-airs/ai-runtime-security/airs-vm-firewall/deploy-microperimeter-agent-windows/panredirect-windows-cli-reference/panredirect-windows-import-config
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

# panredirect import-config

<a href="https://docs.paloaltonetworks.com/content/dam/techdocs/en_US/pdf/prisma-airs/prisma-airs-ai-runtime-security.pdf" class="button secondary" data-icon="file-pdf">Download PDF</a>

## Syntax

{% code overflow="wrap" %}
```
panredirect.exe import-config --configfile <path>
```
{% endcode %}

{% hint style="info" icon="file-pen" %}
Redirection must be stopped before importing. The command refuses to run if the panredirect service is currently active. Call `panredirect.exe stop` first.
{% endhint %}

## Options

<table>
<thead><tr><th width="242">Option</th><th width="121">Required</th><th width="403">Description</th></tr></thead>
<tbody>
<tr><td><code>--configfile PATH</code></td><td>Yes</td><td>File system path of the binary config blob to import. The file must have been produced by <code>export-config</code> or be a valid <code>PANCONFIG_HEADER</code>-prefixed blob.</td></tr>
</tbody>
</table>

## Validation

The blob is validated with the same `PANCheckConfigBlobV4` checker used during normal startup. If validation fails, the registry is not modified and the command exits with code `1`.

## Example

{% code overflow="wrap" %}
```
# Stop redirection, restore a saved configuration, then restart
panredirect.exe stop
panredirect.exe import-config --configfile C:\Backup\panredirect_config.bin
panredirect.exe start
```
{% endcode %}

## Exit Codes

<table>
<thead><tr><th width="154">Code</th><th width="612">Meaning</th></tr></thead>
<tbody>
<tr><td><code>0</code></td><td>Success.</td></tr>
<tr><td><code>1</code></td><td>Command failed (error details written to stderr / event log).</td></tr>
</tbody>
</table>
