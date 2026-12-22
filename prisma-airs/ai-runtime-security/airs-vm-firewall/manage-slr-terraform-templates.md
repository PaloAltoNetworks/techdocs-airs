---
description: View and manage SLR Terraform templates in Strata Cloud Manager .
source_url: https://docs.paloaltonetworks.com/prisma-airs/ai-runtime-security/airs-vm-firewall/manage-slr-terraform-templates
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

# View and Manage SLR Terraform Templates

<a href="https://docs.paloaltonetworks.com/content/dam/techdocs/en_US/pdf/prisma-airs/prisma-airs-ai-runtime-security.pdf" class="button secondary" data-icon="file-pdf">Download PDF</a>

{% columns %}
{% column width="50%" %}
<img src="../../.gitbook/assets/integration-gears.svg" alt="" data-size="line"> **Where Can I Use This?**

* Prisma AIRS AI Runtime Security Risk Assessment in AWS
{% endcolumn %}

{% column width="50%" %}
<img src="../../.gitbook/assets/approved-check.svg" alt="" data-size="line"> **What Do I Need?**

<i class="fa-clone">:clone:</i> [Security Lifecycle Review for AWS](deploy-slr-for-aws/README.md)
{% endcolumn %}
{% endcolumns %}

{% stepper %}
{% step %}
Log in to Strata Cloud Manager.
{% endstep %}

{% step %}
Select **Insights** > **Prisma AIRS** > **Prisma AIRS AI Runtime: Network intercept**.
{% endstep %}

{% step %}
Click on the deployment shield icon at the top right corner.
{% endstep %}

{% step %}
The **SLR Monitoring** tab lists the SLR deployments with the following details:

* **Terraform template name.**
* Deployment Type. This is the SLR deployment type:
  * GWLB-based centralized deployment is indicated as "AWS\_SLR\_CENTRALIZED".
  * Per application VPC-based deployment is indicated as "AWS\_SLR\_DEDICATED".
* **Cloud** service provider, which the SLR will monitor.
* Stata Cloud Manager **Region**.
* **Application**: Count of applications installed.
* **Created**: The SLR report creation date.
* SLR deployment **Status** indicating if the SLR firewall is deployed.
* **Actions**: You can download and delete the SLR report and view the associated firewalls.

<figure><img src="../../.gitbook/assets/slr-monitoring-deployment-terraforms.png" alt=""></figure>

See [View and Manage SLR Reports](slr-reports-view-manage.md) for details on managing reports.
{% endstep %}
{% endstepper %}
