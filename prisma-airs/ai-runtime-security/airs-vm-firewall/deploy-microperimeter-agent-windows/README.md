---
description: Secure Windows workloads with L7-aware microsegmentation. Redirect east-west traffic to Prisma AIRS for deep inspection.
source_url: https://docs.paloaltonetworks.com/prisma-airs/ai-runtime-security/airs-vm-firewall/deploy-microperimeter-agent-windows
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

# Deploy the Microperimeter Agent on Windows Workloads

<a href="https://docs.paloaltonetworks.com/content/dam/techdocs/en_US/pdf/prisma-airs/prisma-airs-ai-runtime-security.pdf" class="button secondary" data-icon="file-pdf">Download PDF</a>

{% columns %}
{% column width="50%" %}
<img src="../../../.gitbook/assets/integration-gears.svg" alt="" data-size="line"> **Where Can I Use This?**

* Prisma AIRS
{% endcolumn %}

{% column width="50%" %}
<img src="../../../.gitbook/assets/approved-check.svg" alt="" data-size="line"> **What Do I Need?**

<i class="fa-clone">:clone:</i> NGFW license

<i class="fa-clone">:clone:</i> `panredirect` package installed on each protected workload

<i class="fa-clone">:clone:</i> Administrator privileges on target workloads
{% endcolumn %}
{% endcolumns %}

[Microperimeter](../microperimeter/README.md) provides Layer 7 (L7) aware microsegmentation for Windows workloads. It redirects east-west traffic to a Prisma AIRS firewall for deep inspection and policy enforcement. This establishes granular, application-layer security for internal network traffic, protecting critical assets from lateral movement and application-layer attacks.

The Microperimeter Agent, installed on Windows workloads, operates with kernel privileges. It intercepts the inbound and outbound L3 traffic, encapsulates it, and redirects it to a user-specified Prisma AIRS firewall. The Prisma AIRS firewall performs deep packet inspection at L7, enforcing security policies based on application identity and contextual information.

**Prerequisites**

Before deploying the Microperimeter Agent on Windows, ensure the following prerequisites are met:

* Windows workloads running non-End-of-Life (EOL) distributions and versions in your environment.
* Windows workloads residing in private cloud datacenters or public cloud environments.
* Direct IP connectivity between your Windows workloads and the designated Prisma AIRS firewall in your network.
* L3 traffic redirection enabled for inspection in your environment.
* Prisma AIRS firewall 12.1.5 or higher, deployed in your environment with one of the following configurations: greater than 9 GB memory, 4.5 GB to 9 GB memory, Public Cloud-BYOL, Public Cloud-PAYG, or Private Cloud.
* IP address of your designated Prisma AIRS firewall's data interface known and available.

{% stepper %}
{% step %}
Obtain the Microperimeter agent for Windows.

1. Login to your Customer Support Portal and access software updates.
2. Select the **Windows installer** package for the Microperimeter agent.
{% endstep %}

{% step %}
Install the Microperimeter agent on your Windows workload.

1. Execute the downloaded **Windows installer** package on your Windows workload.
2. Follow the on-screen instructions to complete the installation.

{% hint style="info" icon="file-pen" %}
`panredirect.msi` is the Windows Installer package that can be installed in various attended and unattended ways, including Group Policy Objects, Microsoft Configuration Manager, Microsoft Intune, or third-party tools. Consult your Windows administrator for options specific to your environment.
{% endhint %}
{% endstep %}

{% step %}
Configure the firewall data interface IP for redirection.

{% code overflow="wrap" %}
```
panredirect configure --fwip <firewall_data_interface_ip>
```
{% endcode %}
{% endstep %}

{% step %}
Enable redirection on the target network interface.

{% code overflow="wrap" %}
```
panredirect enable <nic1_name> <nic2_name>
```
{% endcode %}
{% endstep %}

{% step %}
Configure the rule list using `panredirect rule insert` or `panredirect rule append` commands.

See the [command line reference](panredirect-windows-cli-reference/README.md) for a complete description. For example:

{% code overflow="wrap" %}
```
panredirect rules list
panredirect rule append --iface <nic_name> --action redirect ...
```
{% endcode %}
{% endstep %}

{% step %}
Restart `panredirect` to apply changes.

{% code overflow="wrap" %}
```
panredirect restart
```
{% endcode %}
{% endstep %}

{% step %}
Verify geneve tunnel status.

{% code overflow="wrap" %}
```
Panredirect.exe status
```
{% endcode %}

<figure><img src="../../../.gitbook/assets/panredirect-status.png" alt=""></figure>
{% endstep %}

{% step %}
Verify agent status and traffic redirection.

1. Check the Microperimeter agent's health monitoring status.

   ```
   panredirect health_check
   ```

   <figure><img src="../../../.gitbook/assets/panredirect-health-check.png" alt=""></figure>

   <figure><img src="../../../.gitbook/assets/panredirect-health-check2.png" alt=""></figure>
2. Confirm network traffic from your Windows workload is redirected to your Prisma AIRS firewall for inspection by observing firewall logs or using network monitoring tools.

   <figure><img src="../../../.gitbook/assets/show-session-all.png" alt=""></figure>

   <figure><img src="../../../.gitbook/assets/microperimeter-windows.png" alt=""></figure>

{% hint style="info" icon="file-pen" %}
To stop redirection and revert all changes on a workload, run `panredirect disable <nic_name>`.
{% endhint %}
{% endstep %}
{% endstepper %}
