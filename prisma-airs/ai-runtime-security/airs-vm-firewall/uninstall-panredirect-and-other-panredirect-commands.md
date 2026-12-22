---
description: Orient yourself with the pan-redirect commands.
source_url: https://docs.paloaltonetworks.com/prisma-airs/ai-runtime-security/airs-vm-firewall/uninstall-panredirect-and-other-panredirect-commands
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

# Uninstall Pan-redirect and Other Pan-redirect Commands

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

To uninstall Panredirect:

1. Stop the Panredirect using the command:

   ```
   panredirect stop
   ```
2. Disable the panredirect using the command:

   ```
   panredirect disable <interface number>
   ```
3. Execute the command:

   ```
   sudo dnf remove panredirect
   ```

{% hint style="info" icon="file-pen" %}
The `dnf` is specific to RedHat Linux.
{% endhint %}

## Other Panredirect Commands

| Command | Description |
| - | - |
| `panredirect status` | To check if panredirect is enabled. |
| `panredirect stop` | To stop redirection from all the interfaces. |
| `panredirect start` | To start the redirection of traffic. |
| `systemctl enable panredirect` | To make panredirect persistent across reboot. |
| `systemctl start panredirect` | To make panredirect persistent across reboot. |
|  | To check persistence across reboot. |

{% code overflow="wrap" %}
```
[root@rhel9 ~]# systemctl enable panredirect
[root@rhel9 ~]# systemctl start panredirect
[root@rhel9 ~]#
[root@rhel9 ~]# systemctl status panredirect
● panredirect.service - PAN redirect
     Loaded: loaded (/usr/lib/systemd/system/panredirect.service; enabled; preset: disabled)
     Active: active (exited) since Fri 2026-02-13 12:47:41 CST; 1 week 3 days ago
   Main PID: 1099 (code=exited, status=0/SUCCESS)
        CPU: 204ms

Feb 13 12:47:40 rhel9 systemd[1]: Starting PAN redirect...
Feb 13 12:47:40 rhel9 panredirect[1099]: 2026-02-13 12:47:40,745 - WARNING - Failed to send telemetry. Error [Errno 101] Network is unreachable. Attempt: 0
Feb 13 12:47:41 rhel9 panredirect[1099]: 2026-02-13 12:47:41,962 - INFO - Started redirection on all configured interfaces
Feb 13 12:47:41 rhel9 systemd[1]: Finished PAN redirect.
[root@rhel9 ~]#
```
{% endcode %}

**For host firewall redirection**, execute the following command:

{% code overflow="wrap" %}
```
sudo firewall-cmd --zone=public --add-port=6081/udp --permanent
sudo firewall-cmd --reload
```
{% endcode %}

{% hint style="info" icon="file-pen" %}
The `firewall-cmd` is specific to RedHat Linux.
{% endhint %}
