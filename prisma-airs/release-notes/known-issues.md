---
description: A list of known issues in Prisma AIRS .
source_url: https://docs.paloaltonetworks.com/prisma-airs/release-notes/known-issues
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

# Known Issues

<a href="https://docs.paloaltonetworks.com/content/dam/techdocs/en_US/pdf/prisma-airs/prisma-airs-release-notes.pdf" class="button secondary" data-icon="file-pdf">Download PDF</a>

Review the list of known issues as per the latest release for Prisma AIRS:

<table>
<thead><tr><th width="167">Issue ID</th><th width="599">Description</th></tr></thead>
<tbody>
<tr><td><strong>PAN-318125</strong></td><td><p>In newly bootstrapped 12.1.5 AI-Runtime Firewalls, it is observed that the AI profile fails to be applied.</p><p><strong>Workaround</strong>: Reboot the firewall and then push the configuration.</p></td></tr>
<tr><td><strong>PAN-314483</strong></td><td><p>In a Panorama HA configuration, if the primary Panorama is not active and a new HSF cluster node is created, the cluster node might remain in the 'init' state. This occurs because the synchronization of IPsec keys fails.</p><p><strong>Workaround</strong>: The primary Panorama must be active to bring up a new cluster node.</p></td></tr>
<tr><td><strong>PAN-3144171</strong></td><td><p>An incompatibility in configuration was detected on nodes subsequent to a Panorama HA upgrade in a Prisma AIRS HSF cluster, causing the nodes to transition into a failed state.</p><p><strong>Workaround</strong>: After a software upgrade for an HA Panorama, you must manually full push the configuration to all cluster nodes.</p></td></tr>
<tr><td><strong>PAN-312912</strong></td><td><p>Occasionally, after the deployment of a new Prisma AIRS HSF cluster or a critical service restart on a node, some nodes may fail to process traffic due to a CVM and SMT mismatch.</p><p><strong>Workaround</strong>: To recover, simultaneously reboot all nodes within the cluster.</p></td></tr>
<tr><td><strong>PAN-311219</strong></td><td><p>In Prisma AIRS HSF clusters, leader re-election issues are observed following cluster control or traffic link failures.</p><p><strong>Workaround</strong>:</p><ol><li><p>Reboot the nodes which are in FAILED state.</p><p>And/Or</p></li><li><p>Suspend and unsuspend any one of ONLINE gateway nodes.</p></li></ol></td></tr>
<tr><td><strong>PAN-311601</strong></td><td><p>Occasionally, when a node transitions to a failed state due to a fault, it may become stuck in a <code>session clearing fault</code> state.</p><p><strong>Workaround</strong>: Reboot the node after removing all the fault conditions.</p></td></tr>
<tr><td><strong>PAN-310328</strong></td><td><p>A cluster node may occasionally become stuck in the <code>init</code> state during state transitions, usually due to the reason <code>Session table sharding not complete</code>.</p><p><strong>Workaround</strong>: Reboot the node after removing all the fault conditions.</p></td></tr>
<tr><td><strong>AIFW-3506</strong></td><td><p>KVM Prisma AIrs HSF cluster VMs utilizing the virtio interface type default to a single queue.</p><p><strong>Workaround</strong>: To increase the number of queues, you must shut down the VM and modify the interface XML within the domain configuration.</p></td></tr>
<tr><td><strong>SLR-2531</strong></td><td><p>In deployments where there is no Security Lifecycle Review (SLR) firewall deployed but a regular Prisma AIRS inline firewall exists, the <strong>Overview</strong> section of the SLR report fails to display some information; for example, the <em>Application Inventory Overview</em> in the <strong>Traffic Flow Overview</strong> page. This issue only occurs when the firewall sends logs to the Strata Logging Service (SLS) in large volumes.</p></td></tr>
<tr><td><strong>AIFW-3035</strong></td><td><p>During a scale-in event, terminating an instance may take approximately 15 minutes to perform the delicensing workflow and effectively release CSP credits.</p></td></tr>
<tr><td><strong>AIFW-1555</strong></td><td><p><strong>Helm Installation Fails Due to Incorrect Endpoints in YAML</strong></p><p>When you download a deployment Terraform with traffic steering inspection enabled, the `pan-cni-svc-eps.yaml` file may incorrectly contain multiple endpoints, even if you selected only one zone in the <a href="../ai-runtime-security/airs-managed-saas-firewall/deploy-ai-instances-in-public-clouds-as-a-software.md">deployment workflow</a>. This can cause the Helm installation to fail.</p><p><strong>Workaround:</strong> Manually modify the <code>pan-cni-svc-eps.yaml</code> file to remove the extra endpoint information, and ensure it reflects only the zones you selected during configuration.</p></td></tr>
<tr><td><strong>AIFW-790</strong></td><td><p><strong>Pod Traffic Discovery Limitation in AWS Kubernetes Clusters</strong></p><p>Prisma AIRS: Network intercept may not fully discover unprotected pod traffic in Kubernetes clusters running on AWS. This impacts the visibility of such traffic in the Strata Cloud Manager discovery command center despite enabling <a href="../ai-inventory/cloud-resource-discovery/onboard-and-activate-cloud-account-in-scm/aws-onboarding-prerequisites.md">AWS VPC flow logs</a>.</p><p><strong>Workaround</strong>: To discover the pod’s traffic, add the <strong>AmazonEKSAdminViewPolicy</strong> to the K8s cluster for the role you created when applying the onboarding Terraform.</p></td></tr>
<tr><td><strong>AIFW-717</strong></td><td><p><strong>Model Traffic Display Delay in AWS Environments</strong></p><p>Prisma AIRS: Network intercept may not immediately display unprotected model traffic on the <a href="../ai-inventory/ai-traffic-and-application-visibility/ai-traffic-network-risk-analysis.md">Models page</a> for AWS environments. This occurs because the system cannot properly match instance identifiers between flow logs and model invocation logs, particularly when instance profiles and IAM roles use different naming conventions. As a result, AI traffic from applications to Bedrock models may not appear in the Models page despite being actively used.</p></td></tr>
<tr><td><strong>AIFW-750</strong></td><td>When you destroy the `security_project` Terraform, the Terraform deployment screen (<strong>Insights</strong> &gt; <strong>AI Runtime Security</strong>) still shows the firewall with a <strong>Deployed</strong> status. You can manually <strong>delete</strong> the Terraform item for the firewall from the deployment screen.</td></tr>
<tr><td><strong>AIFW-720</strong></td><td><p>The <a href="../ai-inventory/cloud-resource-discovery/onboard-and-activate-cloud-account-in-scm/README.md">onboarding</a> workflow in Strata Cloud Manager fails if your Strata Logging Service has expired.</p><p>Verify your Strata Logging Service license status when creating a deployment profile in the Customer Support Portal. If the Strata Logging Service has expired, renew it before onboarding a cloud account to ensure successful onboarding Terraform generation.</p></td></tr>
<tr><td><strong>AIFW-506</strong></td><td><p>The Application breakdown section on the Applications page (<strong>Strata Cloud Manager</strong> &gt; <strong>Insights</strong> &gt; <strong>Prisma AIRS</strong> &gt; <strong>Prisma AIRS AI Runtime - Network Intercept</strong>) may show a discrepancy in the total number of applications. The breakdown of VM and Pod applications may not sum up to the total number of applications displayed at the top of the page. This is because some applications are categorized as both VM and Pod types, ltheir inclusion in both respective counts within the breakdown. However, the total application count remains accurate, representing the unique number of applications across all types.</p><p><img src="../.gitbook/assets/aifw-506scm-discovery-applications-count-mismatch.png" alt=""></p></td></tr>
<tr><td><strong>PAN-280130</strong></td><td>GKE Autopilot clusters do not support <a href="../ai-runtime-security/airs-vm-firewall/scm-config-protect-vms-k8s/README.md">Helm deployments</a> due to restrictions on modifying the kube-system namespace.</td></tr>
<tr><td><strong>AIFW-690</strong></td><td><a href="../ai-inventory/cloud-resource-discovery/onboard-and-activate-cloud-account-in-scm/onboard-gcp-cloud-account-in-scm.md">GCP account onboarding</a> requires a 10-second wait after a successful Terraform application before clicking "Done" to complete the process.</td></tr>
<tr><td><strong>PAN-256741</strong></td><td><p><strong>Traffic Routing Blocked Between `fw-trust-vpc` and `app-vpc`</strong></p><p>Traffic routing between fw-trust-vpc and app-vpc via VPC peering is currently blocked because the route export from fw-trust-vpc to app-vpc for 0.0.0.0/0 to ILB is hindered by an existing default gateway route in the app-vpc.</p><p><strong>Workaround</strong>: Create a default route in the app-vpc which uses the Prisma AIRS ILB as the next hop. This ensures traffic routes correctly through the Prisma AIRS: Network intercept (AI firewall), enforcing security policies.</p></td></tr>
<tr><td><strong>PLUG-16395</strong></td><td>IPv6 Tags harvesting is not supported.</td></tr>
<tr><td><strong>AIFW-421</strong></td><td><p><strong>Missing CIDR retrieval during AI Runtime Security deployment</strong></p><p>While deploying an Prisma AIRS: Network intercept in <a href="http://stratacloudmanager.paloaltonetworks.com/">Strata Cloud Manager</a>, selecting the application namespace does not retrieve the cluster pod and service CIDR.</p><p><strong>Workaround</strong>: After generating the Terraform configuration, please allow list these CIDR values in the Firewall Trust VPC firewall rule.</p></td></tr>
<tr><td><strong>PAN-266547</strong></td><td><p><strong>Tag Collector in TC Mode enters Maintenance Mode after upgrade to `v11.2.3`</strong></p><p>The issue occurs when you upgrade the AI Runtime Security tag collector from `v11.2.2-h1` to `v11.2.3`, the tag-collector enters a rebooting loop and eventually goes to maintenance mode.</p><p><strong>Workaround</strong>: Don’t upgrade to `v11.2.3` as the auto-commit feature is not triggered in `v11.2.3`.</p></td></tr>
<tr><td><strong>PAN-266547</strong></td><td><p>Tag Collector running `v11.2.2-h1` enters Maintenance Mode with instance types other than `n2-standard-4` and `Standard_DS3_v2` post bootstrap. This is due to incorrect capacity file computation and excessive memory usage.</p><p><strong>Workaround</strong>: Use `n2-standard-4` or `Standard_DS3_v2` instance sizes for running `v11.2.2-h1` to avoid this issue.</p></td></tr>
</tbody>
</table>
