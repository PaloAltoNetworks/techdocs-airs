---
description: Orient yourself with Selective steering, health check and microperimeter telemetry.
source_url: https://docs.paloaltonetworks.com/prisma-airs/ai-runtime-security/airs-vm-firewall/selective-steering-and-microperimeter-exceptions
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

# Selective Steering and Microperimeter Exceptions

<a href="https://docs.paloaltonetworks.com/content/dam/techdocs/en_US/pdf/prisma-airs/prisma-airs-ai-runtime-security.pdf" class="button secondary" data-icon="file-pdf">Download PDF</a>

{% columns %}
{% column width="50%" %}
<img src="../../.gitbook/assets/integration-gears.svg" alt="" data-size="line"> **Where Can I Use This?**

* Prisma AIRS
{% endcolumn %}

{% column width="50%" %}
<img src="../../.gitbook/assets/approved-check.svg" alt="" data-size="line"> **What Do I Need?**

<i class="fa-clone">:clone:</i> Private and public cloud platforms, including ESXi, KVM, Nutanix, AWS, Azure, and GCP.
{% endcolumn %}
{% endcolumns %}

Selective steering allows you to create granular exceptions based on 5-tuple rules– protocol, source IP, source port, destination IP, and destination port. By setting the action to **pass**, the agent routes the specified traffic locally instead of redirecting it to the firewall.

PAN Traffic Redirector allows you to exempt specific traffic from redirection to the firewall. You use exceptions primarily to maintain management access to your workload such as SSH connectivity, if the firewall becomes unavailable or to allow specific trusted traffic to be routed locally.

Selective steering command examples:

{% code overflow="wrap" %}
```
panredirect rule append --interface ens224 --proto any --remoteip 192.168.100.7 --localip 192.168.100.13 --action pass
```
{% endcode %}

{% code overflow="wrap" %}
```
panredirect rule delete --index 3 -- interface ens224
```
{% endcode %}

{% code overflow="wrap" %}
```
panredirect rule insert --index1 --interface ens224 --proto any --remote 192.168.100.13 --localip 192.168.100.7 --action pass
```
{% endcode %}

{% code overflow="wrap" %}
```
panredirect rules
```
{% endcode %}

{% hint style="info" icon="file-pen" %}
* The `panredirect rules` lists the panredirect rules configured
* The rules are indexed and follow ascending order.
* The rules are indexed and follow ascending order.
{% endhint %}

## Health Check

The health check feature in Microperimeter (PAN Traffic Redirector) allows you to verify that the agent-based redirection is operational and that the Prisma AIRS™ firewall is correctly inspecting traffic. You should perform periodic health checks to ensure your workloads remain protected and to identify potential connectivity issues between the workload and the firewall.

To confirm that redirection is active and the GENEVE tunnel is communicating with the firewall, you can run the built-in health check command:

{% code overflow="wrap" %}
```
panredirect health_check
```
{% endcode %}

Verify the output displays **OK.** The command returns an exit code of 0 on success and 1 on failure.

{% hint style="info" icon="file-pen" %}
Configure the firewall to allow the default payload UDP with source IP/PORT 169.254.1.1:45000 and destination IP/PORT 169.254.1.2:45000
{% endhint %}

## Monitor Microperimeter Telemetry

Telemetry provides the visibility needed to manage your secure microsegmentation environment across data centers and public clouds.The PAN Traffic Redirector solution includes telemetry capabilities to track agent start, stop, and redirection.

To track telemetry information, execute the command:

{% code overflow="wrap" %}
```
/var/log/nginx less webserver-log microperimeter_tracker.log
```
{% endcode %}

<figure><img src="../../.gitbook/assets/microperimeter4.png" alt=""></figure>
