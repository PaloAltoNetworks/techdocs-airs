---
description: Learn how Prisma AIRS AI Runtime Security inspects AI workload traffic on Kubernetes clusters running Istio, and how the mTLS mode you configure determines the scope of threat detection.
source_url: https://docs.paloaltonetworks.com/prisma-airs/ai-runtime-security/airs-vm-firewall/istio-service-mesh-support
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

# Istio Service Mesh Support

<a href="https://docs.paloaltonetworks.com/content/dam/techdocs/en_US/pdf/prisma-airs/prisma-airs-ai-runtime-security.pdf" class="button secondary" data-icon="file-pdf">Download PDF</a>

{% columns %}
{% column width="50%" %}
<img src="../../.gitbook/assets/integration-gears.svg" alt="" data-size="line"> **Where Can I Use This?**

* Prisma AIRS- AI Runtime Security
{% endcolumn %}

{% column width="50%" %}
<img src="../../.gitbook/assets/approved-check.svg" alt="" data-size="line"> **What Do I Need?**

<i class="fa-clone">:clone:</i> Prisma AIRS license

<i class="fa-clone">:clone:</i> Istio service mesh deployed on the cluster

<i class="fa-clone">:clone:</i> Kubernetes cluster running on Amazon Elastic Kubernetes Service (EKS), Google Kubernetes Engine (GKE), or Azure Kubernetes Service (AKS)

<i class="fa-clone">:clone:</i> Istio in mutual TLS (mTLS) PERMISSIVE mode (required for East-West inspection only)
{% endcolumn %}
{% endcolumns %}

Prisma AIRS AI Runtime Security protects AI and container workloads operating within an Istio service mesh environment. Istio manages pod-to-pod (east-west) traffic through Envoy sidecar proxies and can encrypt that traffic with mutual TLS (mTLS). The mTLS mode you configure directly determines which threats Prisma AIRS can detect and block. Prisma AIRS AI Runtime Security (network intercept) deploys as a network-level enforcement point and inspects traffic as it passes through the AI Runtime Security firewall.

For Kubernetes clusters running Istio, inspection coverage works as follows:

* **North-South traffic** (ingress and egress): Prisma AIRS inspects this traffic regardless of the mTLS mode configured in Istio.
* **East-West traffic** (pod-to-pod): Prisma AIRS can only inspect this traffic when Istio is in mTLS PERMISSIVE mode. In mTLS STRICT mode, traffic is encrypted between Envoy sidecars before it reaches the AI Runtime Security firewall and cannot be inspected.

{% hint style="info" icon="file-pen" %}
Istio is open-source infrastructure that you configure independently on your cluster. No Istio-specific configuration steps are required in Strata Cloud Manager.

On Azure AKS, inbound north-south inspection via the Istio ingress gateway is not supported with the Azure managed Istio add-on.
{% endhint %}

## Protection Coverage by mTLS Mode

<table>
<thead><tr><th width="328">Use Case</th><th width="219">mTLS STRICT</th><th width="219">mTLS PERMISSIVE</th></tr></thead>
<tbody>
<tr><td>Outbound threats (malware calling command-and-control (C2))</td><td>Yes</td><td>Yes</td></tr>
<tr><td>Inbound attacks (exploits, SQL injection)</td><td>Yes</td><td>Yes</td></tr>
<tr><td>Lateral movement (east-west attacks)</td><td>No. Traffic is encrypted end-to-end between Envoy sidecars.</td><td>Yes</td></tr>
<tr><td>Data exfiltration (outbound)</td><td>Yes</td><td>Yes</td></tr>
</tbody>
</table>

## East-West Inspection Limitation in mTLS STRICT Mode

In mTLS STRICT mode, Istio encrypts pod-to-pod traffic between Envoy sidecars before it reaches the AI Runtime Security firewall. Because the traffic arrives encrypted, Prisma AIRS cannot inspect it, and lateral movement protection is unavailable. To enable east-west inspection, configure Istio in mTLS PERMISSIVE mode.
