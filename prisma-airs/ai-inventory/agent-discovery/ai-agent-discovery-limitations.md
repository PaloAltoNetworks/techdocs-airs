---
description: Learn about AI Agent Discovery limitations.
source_url: https://docs.paloaltonetworks.com/prisma-airs/ai-inventory/agent-discovery/ai-agent-discovery-limitations
source_modified: Fri Nov 06 05:17:23 PST 2026
pan_tags:
  - pan:productcategory/prisma-airs
  - pan:informationtype/ai-inventory
  - pan:book-type/panw-blue-theme
tags:
  - productcategory-prisma-airs
  - informationtype-ai-inventory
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

# AI Agent Discovery Limitations

<a href="https://docs.paloaltonetworks.com/content/dam/techdocs/en_US/pdf/prisma-airs/ai-inventory.pdf" class="button secondary" data-icon="file-pdf">Download PDF</a>

{% columns %}
{% column width="50%" %}
<img src="../../.gitbook/assets/integration-gears.svg" alt="" data-size="line"> **Where Can I Use This?**

* Prisma AIRS AI Runtime Security
{% endcolumn %}

{% column width="50%" %}
<img src="../../.gitbook/assets/approved-check.svg" alt="" data-size="line"> **What Do I Need?**

<i class="fa-clone">:clone:</i> [Prisma AIRS AI Runtime: Network Intercept Prerequisites and Limitations](../../ai-runtime-security/airs-managed-saas-firewall/ai-runtime-firewall-prerequisites.md)
{% endcolumn %}
{% endcolumns %}

This page provides information about current limitations with AI Agent Discovery.

| Cloud Provider | Area | Limitation |
| - | - | - |
| Azure | Runtime interactions | Azure Model logs are **not supported** in this initial phase. Therefore, the system will only show static configurations (models, knowledge bases, tools) but **no runtime invocation information** based on logs. |
| AWS | Version tracking | AWS model invocation logs do not have agent version or alias information. Consequently, one agent version's interactions will be mistakenly shown for all other versions if they share the same model, tools, or knowledge bases. |
| General | Security context | The discovery system will not provide threat information before and after applying protection in this first phase of implementation. |

## Additional Limitations <a href="#concept-arl_plr_hhc" id="concept-arl_plr_hhc"></a>

This section contains information about additional limitations to consider when using AI Agent Discovery.

**Region Availability of AIRS API and AIRS Discovery**

Strata Cloud Manager is region-specific; a region is required to deploy Strata Cloud Manager when activating it. While deployment profiles themselves are not region-specific, once associated with a Strata Cloud Manager tenant, they inherit the regional constraints of that tenant. Currently, there is a mismatch in regional coverage between Enterprise Agent Discovery (Network Intercept) and API Intercept:

| Enterprise Agent Discovery Supported Regions | API Intercept Support Regions |
| - | - |
| United State Americas | United States Americas |
| Singapore | Singapore |
| India | India |
| United Kingdom | Germany |
| Canada |  |

As a result, Strata Cloud Manager in United Kingdom and Canada will have Enterprise Agent Discovery functionality but cannot leverage API Intercept protection since API endpoints are not available in those regions.
