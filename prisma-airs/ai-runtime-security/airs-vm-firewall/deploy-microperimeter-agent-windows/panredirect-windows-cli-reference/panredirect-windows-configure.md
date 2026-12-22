---
description: Write the global redirection parameters to the configuration blob. Must be run before enable or start .
source_url: https://docs.paloaltonetworks.com/prisma-airs/ai-runtime-security/airs-vm-firewall/deploy-microperimeter-agent-windows/panredirect-windows-cli-reference/panredirect-windows-configure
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

# panredirect configure

<a href="https://docs.paloaltonetworks.com/content/dam/techdocs/en_US/pdf/prisma-airs/prisma-airs-ai-runtime-security.pdf" class="button secondary" data-icon="file-pdf">Download PDF</a>

## Syntax

{% code overflow="wrap" %}
```
panredirect.exe configure --fwip <IP> [--fwsubnet <CIDR>]
[--hc on|off] [--hc_interval <sec>] [--hc_fail_count <N>]
[--hc_pkt <spec>]
```
{% endcode %}

## Options

<table>
<thead><tr><th width="214">Option</th><th width="92">Required</th><th width="154">Default</th><th width="306">Description</th></tr></thead>
<tbody>
<tr><td><code>--fwip IP</code></td><td>Yes</td><td>—</td><td>IPv4 address of the firewall appliance that receives redirected traffic.</td></tr>
<tr><td><code>--fwsubnet CIDR</code></td><td>No</td><td>—</td><td>IPv4 CIDR of the firewall subnet. Required only when firewall instances sit behind a load balancer operating in Direct Server Return (DSR) mode.</td></tr>
<tr><td><code>--hc on|off</code></td><td>No</td><td><code>on</code></td><td>Enable or disable the kernel health-check worker. When <code>off</code>, no probe packets are sent and <code>health_check_state</code> stays <code>0</code>.</td></tr>
<tr><td><code>--hc_interval SECONDS</code></td><td>No</td><td><code>1</code></td><td>Probe interval in seconds (range: 1–86400). The worker sends one probe per interval, or skips it if live firewall traffic was seen within that window.</td></tr>
<tr><td><code>--hc_fail_count COUNT</code></td><td>No</td><td><code>3</code></td><td>Number of consecutive missed intervals before <code>health_check_state</code> drops to <code>0</code> (range: 1–255). The firewall is considered stale after <code>hc_interval × hc_fail_count</code> seconds with no reply.</td></tr>
<tr><td><code>--hc_pkt 5-TUPLE</code></td><td>No</td><td><code>udp:169.254.1.1:45000:169.254.1.2:45000</code></td><td>Probe 5-tuple in <code>proto:src_ip:src_port:dst_ip:dst_port</code> format. <code>proto</code> must be <code>tcp</code> or <code>udp</code>.</td></tr>
</tbody>
</table>

## Examples

{% code overflow="wrap" %}
```
# Minimal — single firewall instance, default health-check settings
panredirect.exe configure --fwip 10.0.0.1

# Load-balanced firewall pool with DSR
panredirect.exe configure --fwip 10.0.0.1 --fwsubnet 10.0.0.0/24

# Aggressive health-check: probe every 500 ms, declare stale after 2 misses
panredirect.exe configure --fwip 10.0.0.1 --hc_interval 1 --hc_fail_count 2

# Custom probe 5-tuple using TCP
panredirect.exe configure --fwip 10.0.0.1 --hc_pkt tcp:169.254.1.1:45000:169.254.1.2:45000

# Disable health checks entirely
panredirect.exe configure --fwip 10.0.0.1 --hc off
```
{% endcode %}
