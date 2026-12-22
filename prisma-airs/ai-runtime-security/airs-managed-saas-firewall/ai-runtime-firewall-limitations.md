---
description: Capacity limits and regional constraints for Prisma AIRS AI Runtime Firewall deployments.
source_url: https://docs.paloaltonetworks.com/prisma-airs/ai-runtime-security/airs-managed-saas-firewall/ai-runtime-firewall-limitations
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

# Prisma AIRS AI Runtime Firewall Limitations

<a href="https://docs.paloaltonetworks.com/content/dam/techdocs/en_US/pdf/prisma-airs/prisma-airs-ai-runtime-security.pdf" class="button secondary" data-icon="file-pdf">Download PDF</a>

{% columns %}
{% column width="50%" %}
<img src="../../.gitbook/assets/integration-gears.svg" alt="" data-size="line"> **Where Can I Use This?**

* Prisma AIRS AI Runtime Security
{% endcolumn %}

{% column width="50%" %}
<img src="../../.gitbook/assets/approved-check.svg" alt="" data-size="line"> **What Do I Need?**

<i class="fa-clone">:clone:</i> No prerequisites needed
{% endcolumn %}
{% endcolumns %}

* Licensing Capacity Limit: Limited to processing up to 10K AI transactions per day per vCPU of Prisma AIRS AI Runtime: Network intercept.
* The following regions are supported:
  * Strata Cloud Manager and tenant service group (TSG): US, UK, India, Canada, and Singapore regions only.
  * Cloud Service Providers (AWS, Azure, and GCP): Any region supported.
  * Log Storage and AI Traffic Processing:
    * All logs are stored in the above supported regions.
    * All AI traffic is sent to the US region for threat inspection.
* Prisma AIRS AI Runtime: Network intercept can harvest IP-tags only from public and hybrid clusters on GCP, Azure, and AWS cloud platforms.
* Prisma AIRS AI Runtime: Network intercept is supported for private clouds, for example, ESXi, KVM, Rancher, and Rosa OpenShift.
