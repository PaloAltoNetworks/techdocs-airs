---
description: AI Gateway offers two deployment models — SaaS and Hybrid — so you can match data residency requirements and infrastructure constraints.
source_url: https://docs.paloaltonetworks.com/prisma-airs/ai-gateway/ai-gateway-overview/ai-gateway-deployment-models
source_modified: Fri Sep 25 06:29:14 PDT 2026
pan_tags:
  - pan:productcategory/prisma-airs
  - pan:informationtype/ai-gateway
  - pan:book-type/panw-blue-theme
tags:
  - productcategory-prisma-airs
  - informationtype-ai-gateway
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

# AI Gateway Deployment Models

<a href="https://docs.paloaltonetworks.com/content/dam/techdocs/en_US/pdf/prisma-airs/ai-gateway.pdf" class="button secondary" data-icon="file-pdf">Download PDF</a>

{% columns %}
{% column width="50%" %}
<img src="../../.gitbook/assets/integration-gears.svg" alt="" data-size="line"> **Where Can I Use This?**

* Prisma AIRS AI Gateway (Americas region)
{% endcolumn %}

{% column width="50%" %}
<img src="../../.gitbook/assets/approved-check.svg" alt="" data-size="line"> **What Do I Need?**

<i class="fa-clone">:clone:</i> Prisma AIRS license

<i class="fa-clone">:clone:</i> Strata Cloud Manager access
{% endcolumn %}
{% endcolumns %}

Prisma AIRS AI Gateway is available in two deployment models. In both models the management plane lives in Strata Cloud Manager — you configure workspaces, LLM integrations, guardrails, and routing policies in Strata Cloud Manager. The difference is where the data plane runs and therefore whether request and response payloads pass through Palo Alto Networks infrastructure.

AI Gateway deployment model comparison

<table>
<thead><tr><th width="192"></th><th width="287">SaaS</th><th width="287">Hybrid</th></tr></thead>
<tbody>
<tr><td><strong>Data plane host</strong></td><td>Palo Alto Networks (cloud-hosted)</td><td>Your Kubernetes cluster</td></tr>
<tr><td><strong>Setup required</strong></td><td>Enabled by default; no infrastructure setup</td><td>Kubernetes cluster, Helm chart installation</td></tr>
<tr><td><strong>Request/response payloads</strong></td><td>Routed through Palo Alto Networks infrastructure</td><td>Stay entirely within your environment</td></tr>
<tr><td><strong>Management</strong></td><td>Strata Cloud Manager</td><td>Strata Cloud Manager</td></tr>
<tr><td><strong>Best for</strong></td><td>Fast deployment; no data residency constraints</td><td>Regulated industries; strict data residency requirements</td></tr>
</tbody>
</table>

**SaaS deployment** is the default model. When you activate AI Gateway, the SaaS data plane is enabled immediately. Your developers send requests to the AI Gateway endpoint (`aigw.portkey.ai`), and Palo Alto Networks infrastructure routes them to the appropriate LLM provider. No additional infrastructure is required.

**Hybrid deployment** hosts the data plane in your own Kubernetes cluster. Request and response payloads pass through your infrastructure and are never transmitted to Palo Alto Networks. You download a `values.yaml` configuration file from Strata Cloud Manager and deploy the gateway using Helm. The management plane, including guardrail policies, workspace configuration, and observability dashboards, continues to run in Strata Cloud Manager.

You can run SaaS and Hybrid deployments simultaneously. For example, you might use the SaaS model for general development workloads and a Hybrid deployment for production workloads that handle sensitive data. Both deployments are managed from the same Strata Cloud Manager interface. For configuration steps, see [Deploy AI Gateway](../deploy-ai-gateway/README.md).
