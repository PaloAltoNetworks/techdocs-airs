---
description: Version history of the Network Channels client ( panw-network-client Helm chart) including new features and fixes for each release.
source_url: https://docs.paloaltonetworks.com/prisma-airs/ai-red-teaming/identify-ai-system-risks-with-ai-red-teaming/get-started-with-prisma-airs-ai-red-teaming/network-channels/network-channels-client-versions
source_modified: Nov 10, 2026
pan_tags:
  - pan:productcategory/prisma-airs
  - pan:informationtype/ai-red-teaming
  - pan:book-type/panw-blue-theme
  - pan:book-name/prisma-airs-ai-red-teaming
tags:
  - productcategory-prisma-airs
  - informationtype-ai-red-teaming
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

# Network Channels Client Versions

<a href="https://docs.paloaltonetworks.com/content/dam/techdocs/en_US/pdf/prisma-airs/ai-red-teaming.pdf" class="button secondary" data-icon="file-pdf">Download PDF</a>

{% columns %}
{% column width="50%" %}
<img src="../../../../.gitbook/assets/integration-gears.svg" alt="" data-size="line"> **Where Can I Use This?**

* Prisma AIRS (AI Red Teaming)
{% endcolumn %}

{% column width="50%" %}
<img src="../../../../.gitbook/assets/approved-check.svg" alt="" data-size="line"> **What Do I Need?**

<i class="fa-clone">:clone:</i> Prisma AIRS AI Red Teaming License

<i class="fa-clone">:clone:</i> Prisma AIRS AI Red Teaming Deployment Profile
{% endcolumn %}
{% endcolumns %}

When you create a Network Channel or upgrade the client using the procedures in [Networks Channels Management](networks-channels-management.md), you specify the `panw-network-client` Helm chart version to deploy. The following table lists all available versions and the new features and bug fixes introduced in each version.

<table>
<thead><tr><th width="154">Version</th><th width="305">New Features</th><th width="307">Fixes</th></tr></thead>
<tbody>
<tr><td><p><strong>1.4.3</strong></p></td><td>NA</td><td><p><strong>Security patches</strong>—This release updates the Network Channels client's Go runtime, Go dependencies, and base operating-system image to address published vulnerabilities. There are no functional or configuration changes.</p></td></tr>
<tr><td><p><strong>1.4.2</strong></p></td><td>NA</td><td><p><strong>SSL certificate verification for custom target adapters</strong>—When you disable SSL certificate verification in the Helm chart, it now applies to traffic sent to custom targets through the adapter sidecar.</p></td></tr>
<tr><td><p><strong>1.4.0</strong></p></td><td><p><strong>Custom target adapters</strong>—Integrate custom targets by running your own <a href="../targets/custom-target-adapters/README.md">adapter scripts</a> alongside the Network Channels client. Enable the optional adapter sidecar in the Helm chart (disabled by default), and the client securely routes custom-adapter traffic through the tunnel.</p></td><td><p><strong>More reliable automated upgrades</strong>—Automated upgrades that reuse your existing configuration no longer fail when the adapter sidecar option isn't set.</p></td></tr>
<tr><td><p><strong>1.3.3</strong></p></td><td>NA</td><td><ul><li><strong>Custom CA certificate startup fix</strong>—If you configured a custom CA certificate, your deployment could become unresponsive during startup in version 1.3.2. This version resolves the issue.</li><li><strong>Security patches</strong>—This version addresses vulnerabilities in the network channel client.</li></ul></td></tr>
<tr><td><p><strong>1.3.0</strong></p></td><td><p><strong>WebSocket target support</strong>—The Network Channels client can now proxy WebSocket-based targets through the tunnel, in addition to HTTP/REST targets.</p></td><td>NA</td></tr>
<tr><td><p><strong>1.2.3</strong></p></td><td><p><strong>Custom CA certificates</strong>—Run the Network Channels client behind a TLS-intercepting firewall by supplying your own CA certificate, either inline or from an existing secret.</p></td><td>NA</td></tr>
<tr><td><p><strong>1.2.0</strong></p></td><td><p><strong>Proxy configuration</strong>—Configure HTTP/HTTPS/no-proxy settings and additional environment variables for the Network Channels client directly in the Helm chart, for deployments that egress through a corporate proxy.</p></td><td>NA</td></tr>
<tr><td><p><strong>1.0.4</strong></p></td><td><p><strong>Network Channel Client Initial Version</strong>—Deploy the client inside your network to connect your private targets to AI Red Teaming over a secure outbound tunnel, with no inbound ports required.</p></td><td>NA</td></tr>
</tbody>
</table>
