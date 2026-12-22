---
description: Manually Deploy and bootstrap Prisma AIRS AI Runtime Firewall for public and private clouds.
source_url: https://docs.paloaltonetworks.com/prisma-airs/getting-started/manual-bootstrap-ai-firewall
source_modified: Mon Sep 21 04:02:01 PDT 2026
hidden: true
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

# Manually Deploy and Bootstrap Prisma AIRS AI Runtime Firewall

<a href="https://docs.paloaltonetworks.com/content/dam/techdocs/en_US/pdf/prisma-airs/prisma-airs-getting-started.pdf" class="button secondary" data-icon="file-pdf">Download PDF</a>

{% columns %}
{% column width="50%" %}
<img src="../.gitbook/assets/integration-gears.svg" alt="" data-size="line"> **Where Can I Use This?**

* Manual Bootstrapping for Prisma AIRS AI Runtime Firewall
{% endcolumn %}

{% column width="50%" %}
<img src="../.gitbook/assets/approved-check.svg" alt="" data-size="line"> **What Do I Need?**

<i class="fa-clone">:clone:</i> [Prisma AIRS Licenses](../activation-and-onboarding/prisma-airs-licenses.md)

<i class="fa-clone">:clone:</i> Create a Deployment Profile for Prisma AIRS Firewall in [Strata Cloud Manager](../ai-runtime-security/airs-vm-firewall/create-an-ai-instance-deployment-profile-in-csp.md) or [Panorama](../ai-runtime-security/airs-vm-firewall/ai-runtime-deployment-profile-panorama.md).

<i class="fa-clone">:clone:</i> [Generate a Device Certificate](../ai-runtime-security/airs-vm-firewall/generate-a-device-certificate.md).
{% endcolumn %}
{% endcolumns %}

This page covers the configurations to manually deploy and bootstrap Prisma AIRS AI Runtime Firewall in public and private clouds.

Download the firewall image from your cloud marketplace, configure bootstrap parameters, and deploy the firewall with the Terraform module. After deployment, you can manage the firewall using either Strata Cloud Manager or Panorama to push security policy rules and configurations to the firewall.

{% stepper %}
{% step %}
Log in to your cloud Marketplace, such as AWS, Azure, and GCP.
{% endstep %}

{% step %}
Search for **AI Runtime Security**.
{% endstep %}

{% step %}
Select **Launch** or **Get it Now** as per your marketplace terminology and follow the configurations.
{% endstep %}

{% step %}
[Choose a Bootstrap Method](../../vm-series/getting-started/bootstrap-the-vm-series-firewall/README.md):

* `init-cfg.txt`(applicable for public and private clouds).
* User data (applicable only for public cloud).
* AWS secret manager (applicable only for AWS cloud).
{% endstep %}

{% step %}
Download the Terraform module for your cloud architecture.
{% endstep %}
{% endstepper %}

## Bootstrapping Parameters for `init-cfg.txt` File <a href="#task-vpg_y5v_v2c" id="task-vpg_y5v_v2c"></a>

The sample [init-cfg.txt](../../vm-series/getting-started/bootstrap-the-vm-series-firewall/create-bootstrap-configuration-files.md) file contains the parameters to bootstrap the Prisma AIRS AI Runtime Firewall; you can use an `ISO` image or a block storage device on private clouds, or create a bootstrap package within your public cloud storage.

<table>
<thead><tr><th>init-cfg.txt for Strata Cloud Manager -managed Firewall</th><th>init-cfg.txt for Panorama -managed Firewall</th></tr></thead>
<tbody>
<tr><td><p><code>type=dhcp-client // Use static or dhcp-client</code></p><p><code>dhcp-accept-server-domain=yes // Required when type=dhcp-client</code></p><p><code>dhcp-accept-server-hostname=yes // Required when type=dhcp-client</code></p><p><code>dhcp-send-client-id=yes // Required when type=dhcp-client</code></p><p><code>dhcp-send-hostname=yes // Required when type=dhcp-client</code></p><p><code>dgname=host_1_directory</code></p><p><code>plugin-op-commands=advance-routing:enable</code></p><p><code>panorama-server=cloud</code></p><p><code>mgmt-interface-swap=enable (optional, if the firewall is behind a LB) // applicable only for public cloud</code></p><p><code>dns-primary=10.5.6.6</code></p><p><code>dns-secondary=10.5.6.7</code></p><p><code>vm-series-auto-registration-pin-id="9ae5bb4a-d67f-41d9-8295-15b77e90c2c1" //Device Certificate PIN ID.</code></p><p><code>vm-series-auto-registration-pin-value="f9ef920f8f5845dab3a2b285bedd23ea" //Device Certificate PIN value</code></p></td><td><p><code>type=static // Use static or dhcp-client</code></p><p><code>ip-address=10.x.x.19 // Required when type=static</code></p><p><code>default-gateway=10.x.x.1 // Required when type=static</code></p><p><code>netmask=255.255.255.0 // Required when type=static</code></p><p><code>dgname=finance_dg*</code></p><p><code>vm-auth-key=7550362253*****</code></p><p><code>plugin-op-commands=advance-routing:enable</code></p><p><code>panorama-server=10.x.x.20*</code></p><p><code>panorama-server-2=10.x.x.21*</code></p><p><code>mgmt-interface-swap=enable (optional, if the firewall is behind a LB) // applicable only for public cloud</code></p><p><code>tplname=FINANCE_TG4*</code></p><p><code>// Enter your dns primary and secondary IP addresses</code></p><p><code>dns-primary=&lt;a1.b1.c1.d1&gt;10.5.6.6</code></p><p><code>dns-secondary=&lt;a2.b2.c2.d2&gt;</code></p><p><code>vm-series-auto-registration-pin-id ="9ae5bb4a-d67f-41d9-8295-15b77e90c2c1" //Device Certificate PIN ID.</code></p><p><code>vm-series-auto-registration-pin-value="f9ef920f8f5845dab3a2b285bedd23ea" //Device Certificate PIN value</code></p></td></tr>
</tbody>
</table>

## Routing Configuration <a href="#task-u14_qxv_v2c" id="task-u14_qxv_v2c"></a>

Prisma AIRS AI Runtime Firewall supports different routing configurations based on the management platform. For example, Strata Cloud Manager supports advanced routing with only the Logical Router (LR) for advanced routing in cloud-native environments.

While, Panorama supports Logical Router (LR) and Virtual Router (VR) for various deployment scenarios; including on-premises and hybrid environments. In existing Panorama deployments, the routing option (LR or VR) depends on the chosen folder configuration:

* For LR configuration in [Strata Cloud Manager](../../ngfw/networking/advanced-routing/configure-a-logical-router/README.md) and [Panorama](../../ngfw/help/10-2/network/network-virtual-routers/README.md): set `plugin-op-commands=` `advance-routing:enable`
* For VR configuration in [Panorama](../../ngfw/help/10-2/network/network-virtual-routers/README.md): no specific parameter needed (default option).

{% hint style="info" icon="file-pen" %}
This section outlines manual deployment steps. For automated deployments using the Terraform template from Strata Cloud Manager, advanced routing is enabled by default, and Logical Router (LR) is the default option when using Panorama for routing configuration.
{% endhint %}

## Configure Labels in Your Cloud Environment for Manual Deployments <a href="#task-dgj_kyv_v2c" id="task-dgj_kyv_v2c"></a>

When deploying the firewall manually, ensure you have the following labels (key-value pairs) in your Terraform template.

{% hint style="info" icon="file-pen" %}
The deployment Terraform you generate from Strata Cloud Manager, automatically adds the required labels to organize your Prisma AIRS AI Runtime Firewall.
{% endhint %}

* Add the following labels (key-value pairs) under Tags in the Terraform template file under your downloaded path \`\<azure|aws-deployment-terraform-path>/architecture/security\_project/terraform.tfvars\`. The value of these keys must be unique.
* For **GCP**: \`paloaltonetworks\_com-trust\` and \`paloaltonetworks\_com-occupied\`.
* For **Azure** and **AWS**: \`paloaltonetworks.com-trust\` and \`paloaltonetworks.com-occupied\`.
* Ensure the network interface name in the security\_project Terraform is suffixed by \`-trust-vpc\`.
