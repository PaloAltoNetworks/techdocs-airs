---
description: Harvest dynamic IP-to-tag mappings from public EKS, GKE, and AKS clusters in Strata Cloud Manager to enforce tag-based security policy.
source_url: https://docs.paloaltonetworks.com/prisma-airs/ai-runtime-security/airs-vm-firewall/harvest-ip-tags-public-kubernetes-clusters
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

# Cloud IP-Tag Harvesting: Public Kubernetes Cluster Support

<a href="https://docs.paloaltonetworks.com/content/dam/techdocs/en_US/pdf/prisma-airs/prisma-airs-ai-runtime-security.pdf" class="button secondary" data-icon="file-pdf">Download PDF</a>

{% columns %}
{% column width="50%" %}
<img src="../../../.gitbook/assets/integration-gears.svg" alt="" data-size="line"> **Where Can I Use This?**

* Prisma AIRS - AI Runtime Security
{% endcolumn %}

{% column width="50%" %}
<img src="../../../.gitbook/assets/approved-check.svg" alt="" data-size="line"> **What Do I Need?**

<i class="fa-clone">:clone:</i> [Prisma AIRS Licenses](../../../activation-and-onboarding/prisma-airs-licenses.md)

<i class="fa-clone">:clone:</i> Strata Cloud Manager Essentials or SCM Pro with Strata Logging Service

<i class="fa-clone">:clone:</i> Edit access to the EKS, GKE, AKS cluster
{% endcolumn %}
{% endcolumns %}

Strata Cloud Manager (SCM) Cloud IP-Tag Harvesting collects dynamic IP-to-tag mappings from Kubernetes workloads and distributes them to your **AI Runtime Security** firewalls. Because Kubernetes and AI workloads are highly ephemeral, AIRS firewall uses these harvested tags (namespaces, services, and pod labels) to enforce granular, real-time security policies across dynamic container environments without manual IP tracking. Nothing is installed in your clusters, and access is read-only.

Cloud IP-Tag Harvesting supports **Public Kubernetes Clusters** across **Amazon EKS, Google Cloud GKE, and Microsoft Azure AKS**. **The cluster must have a public API server endpoint.** The system connects through the public endpoint, such as service, endpoint, and node IPs, so firewalls that see this traffic can enforce policy on it.

Allows AI Runtime Security firewall to resolve dynamic Kubernetes endpoints continuously, ensuring policies that reference tags such as `k8s.exsvc_<service-name>` (the external IP of a LoadBalancer service) or `k8s.app.<value>` (a pod label) remain accurate as workloads scale and change.

For more information, see the following:

* [Prerequisites](public-kubernetes-cluster-ip-tag-prerequisites.md)
* [Configure IP-Tag Collector to Send IP-Tags to Edge Service for Public Cluster](configure-ip-tag-collector-public-cluster.md)
* [Troubleshooting](troubleshoot-public-kubernetes-cluster-ip-tags.md)
