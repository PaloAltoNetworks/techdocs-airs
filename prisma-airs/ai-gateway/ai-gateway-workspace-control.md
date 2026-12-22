---
description: Workspace Control gives organization admins a central view of every workspace in their AI Gateway organization — showing each workspace's name, slug, creation date, and last update — and lets them create new workspaces for teams, projects, or applications.
source_url: https://docs.paloaltonetworks.com/prisma-airs/ai-gateway/ai-gateway-workspace-control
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

# AI Gateway Workspace Control

<a href="https://docs.paloaltonetworks.com/content/dam/techdocs/en_US/pdf/prisma-airs/ai-gateway.pdf" class="button secondary" data-icon="file-pdf">Download PDF</a>

{% columns %}
{% column width="50%" %}
<img src="../.gitbook/assets/integration-gears.svg" alt="" data-size="line"> **Where Can I Use This?**

* Prisma AIRS AI Gateway (Americas region)
{% endcolumn %}

{% column width="50%" %}
<img src="../.gitbook/assets/approved-check.svg" alt="" data-size="line"> **What Do I Need?**

<i class="fa-clone">:clone:</i> AI Gateway activated

<i class="fa-clone">:clone:</i> Organization owner or admin role in Strata Cloud Manager
{% endcolumn %}
{% endcolumns %}

[AI Gateway Workspace Control](https://docs.gw.prismaairs.com/docs/aigw/product/enterprise-offering/org-management) provides organization admins with a centralized inventory to manage the complete lifecycle of every workspace across the enterprise. Accessible in Strata Cloud Manager under **AI Security** > **AI Gateway** > **Workspace Control**, it streamlines access management, cost attribution, and project offboarding from a single interface.

A workspace is AI Gateway's unit of isolation. Each workspace is a logical container that scopes LLM integrations, budget limits, rate limits, guardrail policies, security keys, and routing configurations to a specific team or application. Traffic from one workspace cannot access the models or data of another. When a workspace is created, the gateway automatically generates a **virtual key** — a scoped credential developers include in the `x-portkey-virtual-key` request header to route requests to that workspace's allowed LLM integrations.

The Workspace Control page lists all workspaces in your organization with the following details:

* **Workspace Name** — The human-readable label for the workspace (for example, `gour_test_workspace` or `main_workspace`).
* **Slug** — A unique, system-generated identifier for the workspace (for example, `ws-gour-47ee54`), used in API calls and configuration references.
* **Created At** — The date and time the workspace was created.
* **Last Update** — The date and time the workspace configuration was last modified.

From the Workspace Control page, organization admins can create new workspaces using the **+ Create Workspace** button. Within each workspace, workspace managers can configure integrations, create security keys, define policies, and manage team membership independently of other workspaces.

For complete details on the workspace hierarchy, user roles and permissions, and managing workspace lifecycle, see the [AI Gateway workspace control](https://docs.gw.prismaairs.com/docs/aigw/product/enterprise-offering/org-management) documentation.
