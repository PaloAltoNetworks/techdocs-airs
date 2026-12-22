---
description: Resolve missing Kubernetes IP-tags in the Tag Mapping State view by checking permissions, network access, and label filters.
source_url: https://docs.paloaltonetworks.com/prisma-airs/ai-runtime-security/airs-vm-firewall/harvest-ip-tags-public-kubernetes-clusters/troubleshoot-public-kubernetes-cluster-ip-tags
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

# Troubleshooting

<a href="https://docs.paloaltonetworks.com/content/dam/techdocs/en_US/pdf/prisma-airs/prisma-airs-ai-runtime-security.pdf" class="button secondary" data-icon="file-pdf">Download PDF</a>

{% columns %}
{% column width="50%" %}
<img src="../../../.gitbook/assets/integration-gears.svg" alt="" data-size="line"> **Where Can I Use This?**

* Prisma AIRS - AI Runtime Security
{% endcolumn %}

{% column width="50%" %}
<img src="../../../.gitbook/assets/approved-check.svg" alt="" data-size="line"> **What Do I Need?**

<i class="fa-clone">:clone:</i> Tag distribution configured in Strata Cloud Manager for a public Kubernetes cluster

<i class="fa-clone">:clone:</i> Edit access to the EKS, GKE, AKS cluster
{% endcolumn %}
{% endcolumns %}

If a cluster's tags do not appear in the Tag Mapping State view, check the following in order:

* **Terraform banner:** Confirm there is no "apply the new Terraform" warning banner in SCM. Re-apply if prompted. After re-applying, the banner can take up to 24 hours to clear. Cluster monitoring starts within 15 minutes regardless.
* **Public endpoint:** Confirm the cluster has a public API server endpoint. Private clusters are not supported.
* **IP allowlist:** If the API server endpoint is IP-restricted, confirm that both of the Palo Alto Networks IPs for your tenant region are allowlisted (see Prerequisites).
* **EKS:** Confirm the authentication mode is API or API\_AND\_CONFIG\_MAP, and that the access entry with `AmazonEKSAdminViewPolicy` exists on that specific cluster.
* **AKS:** Confirm Microsoft Entra ID is enabled, and that the custom role (Azure RBAC) or ClusterRole (Kubernetes RBAC) is applied correctly.
* **GKE:** Confirm `roles/container.viewer` is granted at the project level to the correct service account.
* **Labels mode:** Confirm tag key-value pairs match exactly (case-sensitive) what is set on the cluster in the cloud portal.
* **Wait:** Allow approximately 15 minutes after any permission change before rechecking.
