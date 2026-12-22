---
description: Secure network traffic and enforce security policies across diverse environments with the Network Channels.
source_url: https://docs.paloaltonetworks.com/prisma-airs/ai-red-teaming/identify-ai-system-risks-with-ai-red-teaming/get-started-with-prisma-airs-ai-red-teaming/network-channels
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

# Network Channels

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

**Network Channels** is a secure connection solution that extends the capabilities of AI Red Teaming in two key ways:

* **Private Endpoint Access**—Safely access and analyze your internal endpoints without requiring firewall rules for specific IP addresses or opening inbound ports.
* **Custom Adapter Hosting**—Host and run Custom Adapters within your infrastructure, enabling AI Red Teaming to scan enterprise AI targets that require complex authentication, session management, or proprietary response formats.

Network channels help you achieve the following:

* Enhanced Security—No need to expose internal endpoints or modify firewall rules.
* Complete Control—Initiate and terminate connections on demand.
* Easy Setup—Simple client installation process.
* Flexible Management—Create and manage multiple secure channels for different environments.
* Reusability—Use the same connection for multiple targets.
* Enterprise Ready—Designed for organizations with strict security requirements.
* Secure Custom Adapter Code—Network Channels automatically provide custom adapter code with a secure, pre-configured connection to your internal targets with no additional firewall rules, port openings, or network configuration required.

<figure><img src="../../../../.gitbook/assets/network-channels.png" alt=""></figure>

Network Channels consists of two main components client and server:

<table>
<thead><tr><th>CLIENT</th><th>SERVER</th></tr></thead>
<tbody>
<tr><td><ul><li>It is a lightweight daemon that runs in your infrastructure.</li><li>It initiates and outbound webSocket connection to AI Red Teaming servers and maintains it.</li><li>Once websocket connection is established, it proxies the requests from the server to your internal endpoints.</li><li>It consumes minimal system resources.</li></ul></td><td><ul><li>Manages WebSocket connections from client.</li><li>Handles authentication.</li><li>Routes requests from red teaming workers to the targets through the established websocket connections.</li></ul></td></tr>
</tbody>
</table>

Here’s what the AI Red Teaming system architecture looks like with network channel enabled:

<figure><img src="../../../../.gitbook/assets/network-channels-system-arc.png" alt=""></figure>

## Network Channels Technical Flow

1. Client initiates secure WebSocket connection to server.
2. Server authenticates client.
3. Persistent connection is established.
4. AI Red Teaming services make requests through the server.
5. Requests are forwarded to the client via the websocket.
6. Client forwards request to target endpoint.
7. Responses follow reverse path.

<figure><img src="../../../../.gitbook/assets/network-channels-callflow.png" alt=""></figure>
