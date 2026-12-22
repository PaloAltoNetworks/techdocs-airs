---
description: A list of Prisma AIRS AI Runtime prerequisites and limitations.
source_url: https://docs.paloaltonetworks.com/ai-runtime-security/activation-and-onboarding/upgrade-airs-image/prerequisites
source_modified: Tue Aug 11 09:28:58 PDT 2026
hidden: true
pan_tags:
  - pan:productcategory/prisma-airs
  - pan:informationtype/activation-and-onboarding
  - pan:book-type/panw-yellow-theme
  - pan:book-name/ai-runtime-security-activation-onboarding
tags:
  - productcategory-prisma-airs
  - informationtype-activation-and-onboarding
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

# Prisma AIRS Setup Prerequisites and Limitations

<a href="https://docs.paloaltonetworks.com/content/dam/techdocs/en_US/pdf/ai-runtime-security/ai-runtime-security-activation-and-onboarding.pdf" class="button secondary" data-icon="file-pdf">Download PDF</a>

{% columns %}
{% column width="50%" %}
<img src="../../.gitbook/assets/integration-gears.svg" alt="" data-size="line"> **Where Can I Use This?**

* Prisma AIRS AI Runtime
{% endcolumn %}

{% column width="50%" %}
<img src="../../.gitbook/assets/approved-check.svg" alt="" data-size="line"> **What Do I Need?**

<i class="fa-clone">:clone:</i> [Prisma AIRS AI Runtime Licenses](../../../prisma-airs/activation-and-onboarding/prisma-airs-licenses.md)
{% endcolumn %}
{% endcolumns %}

## Prerequisites <a href="#concept-mxk_hbx_b2c" id="concept-mxk_hbx_b2c"></a>

* [Prisma AIRS AI Runtime Licenses](../../../prisma-airs/activation-and-onboarding/prisma-airs-licenses.md).
* Review the [AI Models on Public Clouds Support Table](../../../prisma-airs/getting-started/ai-models-public-clouds-support.md).
* [Terraform](https://developer.hashicorp.com/terraform/install) version > 1.3 and < 2.
* Each Prisma AIRS AI Runtime: Network intercept requires a minimum of 4 vCPUs.
* `Optional` [Helm](https://helm.sh/docs/intro/install/) if you want to protect the Kubernetes clusters.
* Enable Cloud Management for Prisma AIRS AI Runtime: Network intercept using Strata Cloud Manager.

  <div data-gb-custom-block data-tag="hint" data-style="info" data-icon="file-pen" class="hint hint-info"><p>Contact Palo Alto Networks support or your account team and provide the following information: tenant service group (TSG) ID, tenant name, and region.</p></div>

## Limitations <a href="#concept-efp_kbx_b2c" id="concept-efp_kbx_b2c"></a>

* Licensing Capacity Limit: Limited to processing up to 10K AI transactions per day per vCPU of Prisma AIRS AI Runtime: Network intercept.
* The following regions are supported:
  * Strata Cloud Manager and tenant service group (TSG): US regions only.
  * Cloud Service Providers (AWS, Azure, and GCP): Any region supported.
  * Log Storage and AI Traffic Processing:
    * All logs are stored in the US region.
    * All AI traffic is sent to the US region for threat inspection.
* Prisma AIRS AI Runtime can harvest IP-tags only from public and hybrid clusters on GCP, Azure, and AWS cloud platforms.
* Prisma AIRS AI Runtime is supported for private clouds, for example, ESXi, KVM, Rancher, and Rosa OpenShift.
