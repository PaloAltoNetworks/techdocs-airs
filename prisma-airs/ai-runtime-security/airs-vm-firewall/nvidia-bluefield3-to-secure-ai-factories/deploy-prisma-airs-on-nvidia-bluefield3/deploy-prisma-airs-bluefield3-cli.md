---
description: Configure DPU traffic steering rules for your NVIDIA BlueField-3 embedded Prisma AIRS firewalls using PAN-OS CLI commands.
source_url: https://docs.paloaltonetworks.com/prisma-airs/ai-runtime-security/airs-vm-firewall/nvidia-bluefield3-to-secure-ai-factories/deploy-prisma-airs-on-nvidia-bluefield3/deploy-prisma-airs-bluefield3-cli
source_modified: Fri Nov 20 09:12:20 PST 2026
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

# CLI

<a href="https://docs.paloaltonetworks.com/content/dam/techdocs/en_US/pdf/prisma-airs/prisma-airs-ai-runtime-security.pdf" class="button secondary" data-icon="file-pdf">Download PDF</a>

{% stepper %}
{% step %}
Enter configuration mode on the firewall to define steering flow rules using the following syntax:

{% code overflow="wrap" %}
```
set deviceconfig plugins vm_series steering-flow <rule-name> action
<inspect|allow|drop> in-port <port-name> priority <2-65535> match [
source-subnet <CIDR> ] [ destination-subnet <CIDR> ] [ protocol
<any|tcp|udp|icmp> ] [ source-port <0-65535> ] [ destination-port
<0-65535> ]
```
{% endcode %}
{% endstep %}

{% step %}
Configure steering rules for your traffic types. Use the following examples as a reference:

**Inspect HTTPS traffic from a host subnet:**

{% code overflow="wrap" %}
```
set deviceconfig plugins vm_series steering-flow test1 action
inspect in-port p0 priority 100 match source-subnet 10.1.1.0/24
destination-subnet 10.2.0.0/24 protocol tcp destination-port 443
commit
```
{% endcode %}

**Inspect all TCP traffic from a specific host IP:**

{% code overflow="wrap" %}
```
set deviceconfig plugins vm_series steering-flow
inspect-tcp-10-4-50-89 action inspect in-port p0 priority 50
match source-subnet 10.4.50.89/32 protocol tcp
commit
```
{% endcode %}
{% endstep %}

{% step %}
Verify the active steering flow rules:

{% code overflow="wrap" %}
```
admin@PA-VMARM> show plugins vm_series steering-flow
```
{% endcode %}

The output lists all configured steering rules with their name, enabled state, in-port, priority, action, protocol, source subnet, destination subnet, and port values. Example output:

{% code overflow="wrap" %}
```
Steering Flow Rules (501 configured):

Name             Enable  In-Port  Priority  Action   Protocol  Source Subnet    Dest Subnet     SPort  DPort
---------------------------------------------------------------------------------------------------------
SteeringRule-CPT  yes     p0       100       inspect  any       174.1.0.0/24     174.2.0.0/24    0      0
SteeringRule1     yes     p0       101       inspect  any       1.1.1.5          2.2.2.0/24      0      0
SteeringRule2     yes     p0       102       inspect  any       1.1.1.6          2.2.2.0/24      0      0
SteeringRule3     yes     p0       103       inspect  any       1.1.1.7          2.2.2.0/24      0      0
```
{% endcode %}
{% endstep %}

{% step %}
Verify traffic statistics and packet counts:

{% code overflow="wrap" %}
```
admin@PA-VMARM> show plugins vm_series steering-flow-stats
```
{% endcode %}
{% endstep %}
{% endstepper %}
