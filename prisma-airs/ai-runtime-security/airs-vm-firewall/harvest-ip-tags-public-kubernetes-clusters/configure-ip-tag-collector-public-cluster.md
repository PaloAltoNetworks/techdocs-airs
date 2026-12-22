---
description: Onboard your cloud account, configure tag distribution, and verify the Kubernetes IP-tags sent to your firewalls.
source_url: https://docs.paloaltonetworks.com/prisma-airs/ai-runtime-security/airs-vm-firewall/harvest-ip-tags-public-kubernetes-clusters/configure-ip-tag-collector-public-cluster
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

# Configure IP-Tag Collector to Send IP-Tags to Edge Service for Public Cluster

<a href="https://docs.paloaltonetworks.com/content/dam/techdocs/en_US/pdf/prisma-airs/prisma-airs-ai-runtime-security.pdf" class="button secondary" data-icon="file-pdf">Download PDF</a>

{% columns %}
{% column width="50%" %}
<img src="../../../.gitbook/assets/integration-gears.svg" alt="" data-size="line"> **Where Can I Use This?**

* Prisma AIRS - AI Runtime Security
{% endcolumn %}

{% column width="50%" %}
<img src="../../../.gitbook/assets/approved-check.svg" alt="" data-size="line"> **What Do I Need?**

<i class="fa-clone">:clone:</i> Kubernetes permissions and network access granted for each cluster you want to monitor

<i class="fa-clone">:clone:</i> Firewalls placed in a Firewall Folder in Strata Cloud Manager
{% endcolumn %}
{% endcolumns %}

{% stepper %}
{% step %}
Onboard the Service Account for your cloud provider.

[Onboard your cloud account](../../../../strata-cloud-manager/navigation/configuration-scm/configuration-ip-tag-collection/README.md)

{% hint style="info" icon="file-pen" %}
When onboarding using Terraform, the SCM wizard displays a downloadable .zip package containing the Terraform template. In AWS, after running `terraform apply` in your cloud CLI/console, copy the generated terminal outputs—such as the **IAM Role ARN** —and paste them back into the corresponding fields in the SCM wizard to finalize authentication. In GCP or Azure cloud environment, ensure that you apply the terraform and then click save configuration.
{% endhint %}

<figure><img src="../../../.gitbook/assets/onboard-review-summary.png" alt=""></figure>
{% endstep %}

{% step %}
Configure Tag Distribution

1. Under **IP Collection for Cloud Services**, locate your onboarded cloud account.
2. Click **Distribute** (or **Edit** an existing distribution).
3. **Enter General Info:**

   <figure><img src="../../../.gitbook/assets/enter-general-info.png" alt=""></figure>

   * Enter a **Tag Distribution Name**.
   * Select **Cloud Service via API** as the **Tag Collection Type**.
   * Select **Resources** to monitor:
     * **VM Workload:** Monitor virtual machine instances only.
     * **Public Cluster:** Monitor public Kubernetes clusters only.
     * **Both:** Monitor both VM workloads and public Kubernetes clusters under the same account.
   * **Polling Interval:** The polling interval (60–1,800 seconds) applies to VM workloads only. Kubernetes monitoring is event-driven—pod and service changes reach the firewall within seconds, and new clusters or permission changes are picked up within approximately 15 minutes. Lowering this value does not speed up Kubernetes tag updates.
4. In the **Select Tag Source** section, select your cluster.

   <figure><img src="../../../.gitbook/assets/select-tag-distribution.png" alt=""></figure>

   When **Public Cluster** or **Both** is selected, choose how clusters are targeted. In every mode, a cluster is monitored only after its prerequisites are in place and the system can successfully reach the API server. Only clusters that are ready are harvested and displayed for manual selection. If a monitored cluster later loses permissions, it remains selected, but monitoring is paused; monitoring resumes automatically (within approximately 15 minutes) once permissions are restored. One cluster can be included in more than one tag distribution.
   * **All Clusters:** Automatically monitors every discovered public cluster in the onboarded account.
   * **Choose Specific Clusters (Manual):** Select specific clusters from the drop-down list of discovered clusters.
   * **Match Clusters with Labels:** Define key-value filters against **cloud-level resource tags** (EKS resource tags, GKE cluster labels, or AKS resource tags)—not Kubernetes labels on pods or namespaces. Only clusters matching **all** specified pairs are monitored. Matching is exact and case-sensitive on both key and value. An empty value matches only an empty tag value, not all values. New clusters that gain matching tags are picked up automatically.
5. **Select Tag Destination:** Select the target **Firewall Folders** where the harvested IP-tag mappings should be pushed. Firewalls must already be placed in the folder before tags can be distributed to them.
6. Click **Save the Configuration**.
{% endstep %}

{% step %}
Verification & Tag Mapping Overview

1. Go to **Tag Mapping State** under the IP Collection dashboard.
2. Select your distribution or cluster to view collected tags.
3. **Generated Tag Structure:** Kubernetes tags are formatted automatically using the `k8s.` prefix.

**Tag format conventions:**

* `<cl>` is the cluster **name** (not the cluster ID or ARN).
* Custom pod labels: a label `app=web` becomes `k8s.app.web`.
* `k8s.svc_<name>` is applied to both the service cluster IP and its backend pod IPs, so one policy rule covers both.
* Spaces in tags are replaced with `_`.
* Tags longer than 127 characters are shortened and receive a hash suffix.
* Pods in the Succeeded or Failed phase are not tagged.

**Full tag reference:**

<table>
<thead><tr><th width="176">IP Address Type</th><th width="527">Tags Generated</th></tr></thead>
<tbody>
<tr><td><strong>Pod IP</strong></td><td><code>k8s.cl_&lt;cl&gt;</code>, <code>k8s.ns_&lt;ns&gt;</code>, <code>k8s.cl_&lt;cl&gt;.ns_&lt;ns&gt;</code>; owner tags: <code>k8s.ds_&lt;name&gt;</code> (Deamonset), <code>k8s.ss_&lt;name&gt;</code> (StatefulSet), or <code>k8s.rs_&lt;name&gt;</code> (ReplicaSet), plus full-form variant <code>k8s.cl_&lt;cl&gt;.ns_&lt;ns&gt;.ds_&lt;name&gt;</code>; per pod label: <code>k8s.&lt;key&gt;.&lt;value&gt;</code> and <code>k8s.cl_&lt;cl&gt;.ns_&lt;ns&gt;.&lt;key&gt;.&lt;value&gt;</code></td></tr>
<tr><td><strong>Service cluster IP</strong></td><td><code>k8s.ns_&lt;ns&gt;</code>, <code>k8s.svc_&lt;name&gt;</code>, <code>k8s.cl_&lt;cl&gt;.ns_&lt;ns&gt;</code>, <code>k8s.cl_&lt;cl&gt;.ns_&lt;ns&gt;.svc_&lt;name&gt;</code>, plus service labels and selector labels in <code>k8s.&lt;key&gt;.&lt;value&gt;</code> format</td></tr>
<tr><td><strong>Service external IP</strong> (LoadBalancer / externalIPs)</td><td><code>k8s.exsvc_&lt;name&gt;</code>, <code>k8s.cl_&lt;cl&gt;.ns_&lt;ns&gt;.exsvc_&lt;name&gt;</code></td></tr>
<tr><td><strong>Endpoint IPs</strong> (pods backing a service)</td><td><code>k8s.ns_&lt;ns&gt;</code>, <code>k8s.svc_&lt;name&gt;</code>, <code>k8s.cl_&lt;cl&gt;.ns_&lt;ns&gt;.svc_&lt;name&gt;</code></td></tr>
<tr><td><strong>Node internal IP</strong></td><td><code>k8s.nodes</code>, <code>k8s.cl_&lt;cl&gt;.nodes</code></td></tr>
<tr><td><strong>Node external IP</strong></td><td><code>k8s.ex_nodes</code>, <code>k8s.cl_&lt;cl&gt;.ex_nodes</code></td></tr>
</tbody>
</table>

**Example policy destinations:**

| Goal | Tag to reference in policy destination |
| - | - |
| Allow traffic to a LoadBalancer service (external IP) | `k8s.exsvc_<service-name>` |
| Allow traffic to pods with label `app=web` | `k8s.app.web` |
| Allow traffic to all pods in a namespace | `k8s.ns_<namespace>` |
| Allow traffic to all nodes in a cluster | `k8s.cl_<cl>.nodes` |

{% hint style="info" icon="file-pen" %}
If an access entry or permission is configured after setting up tag distribution, the system reconciles automatically and begins harvesting tags within approximately 15 minutes. No manual configuration restart is required.
{% endhint %}

**Important Considerations:**

* **Read-only access:** The system never modifies anything in your clusters.
* **Removing access removes tags:** If an access entry, custom role, or ClusterRole is removed, or if the onboarded credential stops working (for example, a role is deleted or trust is revoked), the cluster stops being monitored and its tags are withdrawn from your firewalls. Temporary network problems and timeouts do **not** remove tags.
* **Deleted clusters** stop being monitored automatically.
* **IP-tag pruning:** With pruning enabled, only Kubernetes tags referenced in your security policies are distributed to firewalls—the same behavior as for VM workloads. The Tag Mapping State view may show fewer tags than are generated.
* **Per-cluster status:** The Connection/Sync status columns in the UI reflect VM regions only. Per-cluster Kubernetes status is not available in this release.
{% endstep %}
{% endstepper %}
