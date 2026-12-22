---
description: Learn how to activate the Strata Logging Service .
source_url: https://docs.paloaltonetworks.com/prisma-airs/ai-runtime-security/activate-strata-logging-service
source_modified: Fri Nov 20 09:12:20 PST 2026
hidden: true
pan_tags:
  - pan:productcategory/prisma-airs
  - pan:informationtype/activation-and-onboarding
  - pan:book-type/panw-blue-theme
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

# Activate Strata Logging Service

<a href="https://docs.paloaltonetworks.com/content/dam/techdocs/en_US/pdf/prisma-airs/prisma-airs-ai-runtime-security.pdf" class="button secondary" data-icon="file-pdf">Download PDF</a>

{% columns %}
{% column width="50%" %}
<img src="../.gitbook/assets/integration-gears.svg" alt="" data-size="line"> **Where Can I Use This?**

* Prisma AIRS (API Intercept)
* Strata Cloud Manager
{% endcolumn %}

{% column width="50%" %}
<img src="../.gitbook/assets/approved-check.svg" alt="" data-size="line"> **What Do I Need?**

<i class="fa-clone">:clone:</i> [Strata Logging Service license](../../strata-logging-service/activation-and-onboarding/license-overview.md)

<i class="fa-clone">:clone:</i> Access to the purchase confirmation email

<i class="fa-clone">:clone:</i> Palo Alto Networks Customer Support Portal credentials
{% endcolumn %}
{% endcolumns %}

When your Strata Logging Service subscription expires, you will have a 30-day grace period to renew your license before log data is deleted.

{% stepper %}
{% step %}
Click the link in your purchase confirmation email.
{% endstep %}

{% step %}
Select your Strata Logging Service subscription and click **Activate Subscription**.
{% endstep %}

{% step %}
Log in to the [Hub](https://apps.paloaltonetworks.com/) with your Palo Alto Networks customer support credentials.
{% endstep %}

{% step %}
Select the customer support account that you want to associate with your subscription.
{% endstep %}

{% step %}
Create a new [tenant service group](../../strata-cloud-manager/subscription-and-tenant-management/manage-multitenants/what-is-a-tenant.md) (TSG) or select an existing TSG.

* If you are activating the Strata Logging Service instance in a new TSG, select **Create New** from the Tenant drop-down list and then enter a tenant name.
* If you want to add the Strata Logging Service instance to an existing TSG, select the TSG from the drop-down list.

{% hint style="info" icon="file-pen" %}
A tenant can have only one Strata Logging Service instance running on it.
{% endhint %}
{% endstep %}

{% step %}
Select the geographical **Region** for your Strata Logging Service instance.
{% endstep %}

{% step %}
Add a Strata Logging Service instance to the TSG.
{% endstep %}

{% step %}
Verify the storage space and region for your Strata Logging Service instance.

If you choose to [store log data](../../strata-logging-service/activation-and-onboarding/onboard-overview/onboard-devices/README.md#task-hbq_srw_bdc) in Strata Logging Service, Strata Logging Service keeps a record of your logs for future reference.
{% endstep %}

{% step %}
Review your selections, Agree to the Terms and Conditions, and click **Activate Now**.
{% endstep %}
{% endstepper %}
