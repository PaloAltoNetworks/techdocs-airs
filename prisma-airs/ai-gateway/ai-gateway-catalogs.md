---
description: AI Gateway Catalogs give your workspace a single, governed view of every AI resource available to it — LLMs provisioned by your organization admin, MCP servers your agents can call, and autonomous agents registered in your organization.
source_url: https://docs.paloaltonetworks.com/prisma-airs/ai-gateway/ai-gateway-catalogs
source_modified: Sep 25, 2026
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

# AI Gateway Catalogs

<a href="https://docs.paloaltonetworks.com/content/dam/techdocs/en_US/pdf/prisma-airs/ai-gateway.pdf" class="button secondary" data-icon="file-pdf">Download PDF</a>

{% columns %}
{% column width="50%" %}
<img src="../.gitbook/assets/integration-gears.svg" alt="" data-size="line"> **Where Can I Use This?**

* Prisma AIRS AI Gateway (Americas region)
{% endcolumn %}

{% column width="50%" %}
<img src="../.gitbook/assets/approved-check.svg" alt="" data-size="line"> **What Do I Need?**

<i class="fa-clone">:clone:</i> AI Gateway activated

<i class="fa-clone">:clone:</i> At least one LLM integration configured by an organization admin
{% endcolumn %}
{% endcolumns %}

[AI Gateway Catalogs](https://docs.gw.prismaairs.com/docs/aigw/product/catalogs/llms) centralize your AI infrastructure by providing a single, workspace-scoped view of all approved models, available MCP servers, and registered agent endpoints. Accessible in Strata Cloud Manager under **AI Security > AI Gateway > Catalogs**, the catalog displays organization-level resources as soon as an admin configures the corresponding integrations.

The Catalogs section has three tabs:

* **LLMs** — Lists every large language model provisioned for this workspace. The tab has two views:
  * **Configured LLMs** — Models that have been explicitly enabled for this workspace by the organization admin through a Provider Integration. These are the models your workspace is authorized to call through the gateway.
  * **Available Models** — The broader set of models supported by AI Gateway across all connected providers, including models not yet enabled for this workspace. Use this view to identify models you want to request access to.
* **MCP Servers & Tools** — Lists all Model Context Protocol (MCP) servers registered in your organization that this workspace can access. AI agents and copilots call these MCP servers through AI Gateway's MCP Gateway proxy, so tool invocations are governed, observable, and subject to workspace access policy.
* **Agents** — Lists all autonomous agents registered in your organization that are accessible to this workspace. The Agent catalog is the inventory that underpins AI Gateway's Agent Gateway capability, enabling governed agent-to-agent (A2A) communication between registered agents.

For complete details on how organization admins provision models, MCP servers, and agents into catalogs, see the [AI Gateway Catalogs](https://docs.gw.prismaairs.com/docs/aigw/product/catalogs/llms).
