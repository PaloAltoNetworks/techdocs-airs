---
description: Addressed issues in Prisma AIRS .
source_url: https://docs.paloaltonetworks.com/prisma-airs/release-notes/addressed-issues
source_modified: Wed Sep 09 22:07:53 PDT 2026
pan_tags:
  - pan:productcategory/prisma-airs
  - pan:informationtype/release-note
  - pan:book-type/panw-blue-theme
tags:
  - productcategory-prisma-airs
  - informationtype-release-note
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

# Addressed Issues

<a href="https://docs.paloaltonetworks.com/content/dam/techdocs/en_US/pdf/prisma-airs/prisma-airs-release-notes.pdf" class="button secondary" data-icon="file-pdf">Download PDF</a>

Review the addressed issues in Prisma AIRS.

<table>
<thead><tr><th width="192">ISSUE ID</th><th width="574">DESCRIPTION</th></tr></thead>
<tbody>
<tr><td><strong>PAN-318125</strong></td><td><p>On newly bootstrapped 12.1.6 AI-Runtime Firewalls using an AIRS authcode, the AI Profile fails to be applied on the firewall.</p><p><strong>Workaround</strong>: Reboot the VM.</p></td></tr>
<tr><td><strong>PAN-265124</strong></td><td><p><strong>K8s Pod Outbound Traffic Blocked by DNS-Security</strong></p><p>When an "allow-all" rule is configured in <a href="http://stratacloudmanager.paloaltonetworks.com/">Strata Cloud Manager</a> (<strong>Manage</strong> &gt; <strong>Configuration</strong> &gt; <strong>NGFW and Prisma Access</strong> &gt; <strong>Security Services</strong> &gt; <strong>Security Policy</strong>) with the default "best-practice" <strong>Profile Group</strong>, outbound traffic from a K8s pod to the internet may be blocked due to DNS-Security restrictions.</p><p><strong>Workaround:</strong>To ensure outbound traffic functions correctly on Azure/AWS, set the security <strong>Profile Group</strong> to "None" instead of "best-practice."</p></td></tr>
<tr><td><strong>ADI-34257</strong></td><td>Cloning a security policy rule (<strong>Manage</strong> &gt; <strong>Configuration</strong> &gt; <strong>NGFW and Prisma Access</strong> &gt; <strong>Security Services</strong> &gt; <strong>Security Policy</strong>) in <a href="http://stratacloudmanager.paloaltonetworks.com/">Strata Cloud Manager</a> that uses an AI profile group does not update the AI profile usage in the cloned rule.</td></tr>
<tr><td><strong>ADI-34273</strong></td><td>When moving an AI Security profile (<strong>Manage</strong> &gt; <strong>Configuration</strong> &gt; <strong>NGFW and Prisma Access</strong> &gt; <strong>Security Services</strong> &gt; <strong>AI Security</strong>) in <a href="http://stratacloudmanager.paloaltonetworks.com/">Strata Cloud Manager</a> from one device scope to another, deleting the security profile in the new device scope fails.</td></tr>
<tr><td><p><strong>PAN-264445</strong></p><p><code>Fixed in 11.2.3-h1</code></p></td><td>SSL traffic failed between secure pods with decryption enabled, leading to SSL handshake problems as packets were routed to the incorrect endpoint.</td></tr>
<tr><td><p><strong>PAN-268187</strong></p><p><code>Fixed in 11.2.3-h1</code></p></td><td>Traffic log incorrectly showed non-AI HTTP/2 traffic as AI traffic. Logs are now accurate, reflecting only actual AI traffic.</td></tr>
<tr><td><p><strong>PAN-266218</strong></p><p><code>Fixed in 11.2.3-h1</code></p></td><td>Kubernetes cluster ID from the CNI was not detected, resulting in missing AWS traffic object IDs in east-west and outbound traffic session information.</td></tr>
<tr><td><p><strong>PAN-266219</strong></p><p><code>Fixed in 11.2.3-h1</code></p></td><td>Kubernetes cluster ID was missing in the HTTP/2 traffic logs under <strong>Incidents and Alerts</strong> &gt; <strong>Log Viewer</strong> &gt; <strong>Firewall/AI Security</strong> on the <a href="http://stratacloudmanager.paloaltonetworks.com/">Strata Cloud Manager</a>.</td></tr>
</tbody>
</table>

## PAN-CNI 4.0.x

The following table shows what has changed with each Prisma AIRS CNI release.

<table>
<thead><tr><th width="192">ISSUE ID</th><th width="574">DESCRIPTION</th></tr></thead>
<tbody>
<tr><td><strong>CN-304</strong></td><td><p>Incorrect file permissions within the PAN-CNI container image affected <strong>logrotate</strong> configuration files, stopping the log rotation process and causing <strong>pan-cni.log</strong> to grow until disk space was fully depleted. This issue is now resolved.</p></td></tr>
<tr><td><strong>CN-305</strong></td><td><p>In Azure AKS environments, the one-hour rotation of service account tokens caused PAN-CNI to become inoperable after one hour of operation. This issue is now resolved.</p></td></tr>
<tr><td><strong>CN-306</strong></td><td><p>When workloads lacked labels, PAN-CNI could not start the associated pod successfully. This issue is now resolved.</p></td></tr>
<tr><td><strong>CN-307</strong></td><td><p>When annotations existed at both the namespace and pod levels, PAN-CNI repeatedly attempted to register the same routes during CIDR steering. This issue is now resolved; namespace-level annotations take precedence over pod-level annotations.</p></td></tr>
</tbody>
</table>
