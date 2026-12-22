---
description: Learn how to generate a device certificate that enables secure communication with Palo Alto Networks licensing servers.
source_url: https://docs.paloaltonetworks.com/prisma-airs/ai-runtime-security/airs-vm-firewall/generate-a-device-certificate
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

# Generate a Device Certificate for Prisma AIRS AI Runtime Firewall

<a href="https://docs.paloaltonetworks.com/content/dam/techdocs/en_US/pdf/prisma-airs/prisma-airs-ai-runtime-security.pdf" class="button secondary" data-icon="file-pdf">Download PDF</a>

{% columns %}
{% column width="50%" %}
<img src="../../.gitbook/assets/integration-gears.svg" alt="" data-size="line"> **Where Can I Use This?**

* Palo Alto Networks Customer Support Portal
{% endcolumn %}

{% column width="50%" %}
<img src="../../.gitbook/assets/approved-check.svg" alt="" data-size="line"> **What Do I Need?**

<i class="fa-clone">:clone:</i> [Prisma AIRS Licenses](../prisma-airs-licenses.md)

<i class="fa-clone">:clone:</i> An outbound internet connection from the Prisma AIRS deployment

<i class="fa-clone">:clone:</i> Access to specific FQDNs and ports for certificate retrieval
{% endcolumn %}
{% endcolumns %}

Before you can deploy Prisma AIRS AI Runtime firewall, you must generate a device certificate using a Registration PIN. This certificate is required to retrieve your site license entitlements and to securely connect to Prisma AIRS and other Cloud-Delivered Security Services

(CDSS).

* The device certificate ensures secure identity and license validation for the Prisma AIRS deployment.
* The Registration PIN is unique to your Customer Support account and allows the system to auto-register and fetch licenses at launch.

To retrieve the site licenses when you launch the Prisma AIRS AI Runtime firewall, include the auto registration PIN ID and value in the deployment.

Network Requirements:

To allow the Prisma AIRS AI Runtime firewall instance to retrieve the device certificate, ensure your network allows outbound traffic to the following:

<table>
<thead><tr><th>FQDN</th><th>Ports</th></tr></thead>
<tbody>
<tr><td><ul><li><p>http://ocsp.paloaltonetworks.com</p></li><li><p>http://crl.paloaltonetworks.com</p></li><li><p>http://ocsp.godaddy.com</p></li></ul></td><td><p>TCP 80</p></td></tr>
<tr><td><ul><li><p>https://api.paloaltonetworks.com</p></li><li><p>http://apitrusted.paloaltonetworks.com</p></li><li><p>https://certificatetrusted.paloaltonetworks.com</p></li><li><p>https://certificate.paloaltonetworks.com</p></li></ul></td><td><p>TCP 443</p></td></tr>
<tr><td><ul><li>*.gpcloudservice.com</li></ul></td><td><p>TCP 444 and TCP 443</p></td></tr>
</tbody>
</table>

The Registration PIN allows you to apply a site license to your Prisma AIRS AI Runtime firewall at initial startup. The auto registration PIN enables you to automatically register your usage-based firewalls at launch with the Customer Support Portal and retrieve site licenses. Use your Registration PIN before it expires. If you don't, you must return to the Customer Support Portal to generate a new one.

You’ll use the Registration PIN ID and value during the Prisma AIRS deployment to auto-register the instance and retrieve the site license. Keep them available and protected until deployment is complete.

{% stepper %}
{% step %}
Log in to the Palo Alto Networks [Customer Support Portal](https://support.paloaltonetworks.com/) with your account credentials.
{% endstep %}

{% step %}
Generate the Registration PIN.

1. Select **Products** > **Device Certificates** > **Generate Registration PIN**.
2. Enter a **Description**.
3. Select a **PIN Expiration** time-period from the drop-down.
4. Click **Generate Registration PIN**.
5. Save the PIN ID and value.

   <div data-gb-custom-block data-tag="hint" data-style="info" data-icon="file-pen" class="hint hint-info"><p>Ensure to use the PIN ID and value before it expires.</p></div>
{% endstep %}
{% endstepper %}
