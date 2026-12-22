---
description: Model Context Protocol is a standardized communication framework that connects Large Language Models (LLMs) with external tools, data sources, and.
source_url: https://docs.paloaltonetworks.com/prisma-airs/ai-agent-identity/prisma-airs-mcp-server-for-centralized-ai-agent-security
source_modified: Wed Oct 14 21:24:12 PDT 2026
pan_tags:
  - pan:productcategory/prisma-airs
  - pan:informationtype/ai-agent-identity
  - pan:book-type/panw-blue-theme
tags:
  - productcategory-prisma-airs
  - informationtype-ai-agent-identity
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

# Prisma AIRS MCP Server for Centralized AI Agent Security

<a href="https://docs.paloaltonetworks.com/content/dam/techdocs/en_US/pdf/prisma-airs/ai-agent-identity.pdf" class="button secondary" data-icon="file-pdf">Download PDF</a>

{% columns %}
{% column width="50%" %}
<img src="../.gitbook/assets/integration-gears.svg" alt="" data-size="line"> **Where Can I Use This?**

* Security-in-Code with Prisma AIRS AI Runtime: API intercept
{% endcolumn %}

{% column width="50%" %}
<img src="../.gitbook/assets/approved-check.svg" alt="" data-size="line"> **What Do I Need?**

<i class="fa-clone">:clone:</i> [Prisma AIRS Licenses](prisma-airs-licenses.md)

<i class="fa-clone">:clone:</i> [Strata Logging Service License](../../strata-logging-service/activation-and-onboarding/license-overview.md) license

<i class="fa-clone">:clone:</i> Access to the purchase confirmation email

<i class="fa-clone">:clone:</i> Palo Alto Networks Customer Support Portal credentials
{% endcolumn %}
{% endcolumns %}

[Model Context Protocol (MCP)](https://modelcontextprotocol.io/docs/getting-started/intro) is a standardized communication framework that acts as a medium between LLMs and contextual information like tools and prompts.

MCP acts as a standardized communication layer between LLMs and tools, requiring all tool providers to follow the same protocol. This enables you to build AI agents that can easily integrate with various tools through a unified interface, simplifying development and ensuring consistent interactions.

<figure><img src="../.gitbook/assets/mcp.png" alt=""></figure>

MCP streamlines AI development by replacing custom tool integrations with a standardized communication protocol. This approach reduces maintenance overhead, simplifies updates, and provides a scalable architecture that can efficiently connect LLMs to hundreds of external tools through a single, unified interface.

The Model Context Protocol architecture consists of three interconnected components that work together to enable seamless AI-tool integration.

* **MCP Host** represents the AI Agent or environment where AI-driven tasks are performed, such as Claude Desktop or Cursor, an AI-driven development tool. This host operates the MCP client and serves as the primary interface for integrating tools and data while enabling interaction with external services.
* **MCP Client** acts as a crucial intermediary that facilitates all communication between the MCP host and various MCP servers. The client is responsible for sending requests and gathering comprehensive information about available server services, ensuring smooth data flow throughout the system.
* **MCP Server** functions as a gateway that enables client interaction with external services. Each server executes tasks through three essential functionalities: Tools that invoke external services and APIs to execute tasks on behalf of the AI model, Resources that expose both structured and unstructured datasets from sources like local files, databases, and cloud platforms, and Prompts that manage reusable templates to enhance model responses, maintain consistency, and simplify repeated actions.

<figure><img src="../.gitbook/assets/mcp-components.png" alt=""></figure>
