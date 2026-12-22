---
description: Manage the selective steering rule list for a redirected interface. Rules are evaluated in order; the first match wins. If no rule matches, the default action is to redirect the packet to the firewall.
source_url: https://docs.paloaltonetworks.com/prisma-airs/ai-runtime-security/airs-vm-firewall/deploy-microperimeter-agent-windows/panredirect-windows-cli-reference/panredirect-windows-rule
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

# panredirect rule

<a href="https://docs.paloaltonetworks.com/content/dam/techdocs/en_US/pdf/prisma-airs/prisma-airs-ai-runtime-security.pdf" class="button secondary" data-icon="file-pdf">Download PDF</a>

## Syntax

{% code overflow="wrap" %}
```
panredirect.exe rule SUBCOMMAND
```
{% endcode %}

## Sub-subcommands

<table>
<thead><tr><th width="255">Sub-subcommand</th><th width="511">Description</th></tr></thead>
<tbody>
<tr><td><code>rule list</code></td><td>Print all rules across all interfaces.</td></tr>
<tr><td><code>rule append</code></td><td>Add a new rule at the end of an interface's rule list.</td></tr>
<tr><td><code>rule insert</code></td><td>Insert a new rule at a specific index.</td></tr>
<tr><td><code>rule delete</code></td><td>Delete a rule by index.</td></tr>
</tbody>
</table>

## Rule Fields

Every rule matches on a combination of the following fields. Omitting a field (or passing `any`) makes it a wildcard that matches all values.

<table>
<thead><tr><th width="192">Field</th><th width="191">CLI Option</th><th width="383">Accepted Values</th></tr></thead>
<tbody>
<tr><td>Protocol</td><td><code>--proto</code></td><td><code>any</code>, <code>tcp</code>, <code>udp</code>, <code>icmp</code>, or a decimal/hex protocol number (0–255).</td></tr>
<tr><td>Remote IP</td><td><code>--remoteip</code></td><td><code>any</code> or an IPv4 CIDR (for example, <code>192.168.1.0/24</code>).</td></tr>
<tr><td>Remote port</td><td><code>--remoteport</code></td><td><code>any</code> or a decimal port number (1–65535); meaningful only for TCP/UDP.</td></tr>
<tr><td>Local IP</td><td><code>--localip</code></td><td><code>any</code> or an IPv4 CIDR.</td></tr>
<tr><td>Local port</td><td><code>--localport</code></td><td><code>any</code> or a decimal port number (1–65535); meaningful only for TCP/UDP.</td></tr>
<tr><td>Action</td><td><code>--action</code></td><td><code>pass</code> — let the packet through without redirection; <code>redirect</code> — send to the firewall.</td></tr>
</tbody>
</table>

{% hint style="info" icon="file-pen" %}
"Remote" refers to the far-end address/port of the connection as seen by the host (source for inbound, destination for outbound). "Local" refers to the host-side address/port.
{% endhint %}

## rule list

Print all steering rules across every configured interface.

{% code overflow="wrap" %}
```
panredirect.exe rule list
```
{% endcode %}

No additional options.

Example output:

{% code overflow="wrap" %}
```
PS C:\> panredirect.exe rule list
ifname                                   rule# proto remoteip         rport localip          lport action
---------------------------------------- ----- ----- ---------------- ----- ---------------- ----- --------
Ethernet1                                0     any   192.168.142.10   any   any              any   redirect
```
{% endcode %}

## rule append

Append a new rule to the end of the rule list for the specified interface. Equivalent to `rule insert` with the highest possible index.

{% code overflow="wrap" %}
```
panredirect.exe rule append --iface <name> --action <pass|redirect>
[--proto <proto>] [--remoteip <CIDR>] [--remoteport <port>]
[--localip <CIDR>] [--localport <port>] [--commit]
```
{% endcode %}

<table>
<thead><tr><th width="199">Option</th><th width="100">Required</th><th width="134">Default</th><th width="333">Description</th></tr></thead>
<tbody>
<tr><td><code>--iface TEXT</code></td><td>Yes</td><td>—</td><td>NIC friendly name. The interface must already be enabled.</td></tr>
<tr><td><code>--action TEXT</code></td><td>Yes</td><td>—</td><td><code>pass</code> or <code>redirect</code>.</td></tr>
<tr><td><code>--proto TEXT</code></td><td>No</td><td><code>any</code></td><td>Protocol filter.</td></tr>
<tr><td><code>--remoteip TEXT</code></td><td>No</td><td><code>any</code></td><td>Remote IPv4 CIDR filter.</td></tr>
<tr><td><code>--remoteport TEXT</code></td><td>No</td><td><code>any</code></td><td>Remote port filter (TCP/UDP only).</td></tr>
<tr><td><code>--localip TEXT</code></td><td>No</td><td><code>any</code></td><td>Local IPv4 CIDR filter.</td></tr>
<tr><td><code>--localport TEXT</code></td><td>No</td><td><code>any</code></td><td>Local port filter (TCP/UDP only).</td></tr>
<tr><td><code>--commit</code></td><td>No</td><td>—</td><td>Restart the service after appending the rule.</td></tr>
</tbody>
</table>

Examples:

{% code overflow="wrap" %}
```
# Pass all DNS traffic without redirecting it
panredirect.exe rule append --iface Ethernet --proto udp --remoteport 53 --action pass

# Redirect all TCP traffic to 10.1.0.0/16
panredirect.exe rule append --iface Ethernet --proto tcp --remoteip 10.1.0.0/16 --action redirect --commit
```
{% endcode %}

## rule insert

Insert a new rule at a specific 0-based index in the rule list for the specified interface. Existing rules at that index and beyond are shifted down by one.

{% code overflow="wrap" %}
```
panredirect.exe rule insert --index <N> --iface <name> --action <pass|redirect>
[--proto <proto>] [--remoteip <CIDR>] [--remoteport <port>]
[--localip <CIDR>] [--localport <port>] [--commit]
```
{% endcode %}

<table>
<thead><tr><th width="199">Option</th><th width="100">Required</th><th width="134">Default</th><th width="333">Description</th></tr></thead>
<tbody>
<tr><td><code>--index INT</code></td><td>Yes</td><td>—</td><td>0-based position at which to insert the rule.</td></tr>
<tr><td><code>--iface TEXT</code></td><td>Yes</td><td>—</td><td>NIC friendly name. The interface must already be enabled.</td></tr>
<tr><td><code>--action TEXT</code></td><td>Yes</td><td>—</td><td><code>pass</code> or <code>redirect</code>.</td></tr>
<tr><td><code>--proto TEXT</code></td><td>No</td><td><code>any</code></td><td>Protocol filter.</td></tr>
<tr><td><code>--remoteip TEXT</code></td><td>No</td><td><code>any</code></td><td>Remote IPv4 CIDR filter.</td></tr>
<tr><td><code>--remoteport TEXT</code></td><td>No</td><td><code>any</code></td><td>Remote port filter (TCP/UDP only).</td></tr>
<tr><td><code>--localip TEXT</code></td><td>No</td><td><code>any</code></td><td>Local IPv4 CIDR filter.</td></tr>
<tr><td><code>--localport TEXT</code></td><td>No</td><td><code>any</code></td><td>Local port filter (TCP/UDP only).</td></tr>
<tr><td><code>--commit</code></td><td>No</td><td>—</td><td>Restart the service after inserting the rule.</td></tr>
</tbody>
</table>

Example:

{% code overflow="wrap" %}
```
# Insert a "pass ICMP" rule at position 0 (highest priority)
panredirect.exe rule insert --index 0 --iface Ethernet --proto icmp --action pass
```
{% endcode %}

## rule delete

Delete the rule at a specific 0-based index from the rule list for the specified interface. Rules after the deleted entry are shifted up by one.

{% code overflow="wrap" %}
```
panredirect.exe rule delete --index <N> --iface <name> [--commit]
```
{% endcode %}

<table>
<thead><tr><th width="242">Option</th><th width="121">Required</th><th width="403">Description</th></tr></thead>
<tbody>
<tr><td><code>--index INT</code></td><td>Yes</td><td>0-based index of the rule to delete. Use <code>rule list</code> to find the index.</td></tr>
<tr><td><code>--iface TEXT</code></td><td>Yes</td><td>NIC friendly name.</td></tr>
<tr><td><code>--commit</code></td><td>No</td><td>Restart the service after deleting the rule.</td></tr>
</tbody>
</table>

Example:

{% code overflow="wrap" %}
```
# Delete rule 0 on Ethernet and apply immediately
panredirect.exe rule delete --index 0 --iface Ethernet --commit
```
{% endcode %}
