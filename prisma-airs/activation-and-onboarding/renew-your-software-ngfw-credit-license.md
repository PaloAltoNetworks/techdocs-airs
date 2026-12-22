---
description: Complete the following procedure to renew your Software NGFW Credits.
source_url: https://docs.paloaltonetworks.com/prisma-airs/activation-and-onboarding/renew-your-software-ngfw-credit-license
source_modified: Wed Sep 23 09:42:31 PDT 2026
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

# Renew Your Software NGFW Credits

<a href="https://docs.paloaltonetworks.com/content/dam/techdocs/en_US/pdf/prisma-airs/prisma-airs-activation-onboarding.pdf" class="button secondary" data-icon="file-pdf">Download PDF</a>

{% columns %}
{% column width="50%" %}
<img src="../.gitbook/assets/integration-gears.svg" alt="" data-size="line"> **Where Can I Use This?**

* Palo Alto Networks Customer Support Portal
* Prisma AIRS
{% endcolumn %}

{% column width="50%" %}
<img src="../.gitbook/assets/approved-check.svg" alt="" data-size="line"> **What Do I Need?**

<i class="fa-clone">:clone:</i> Prisma AIRS Software NGFW Credits subscription

<i class="fa-clone">:clone:</i> Expired or expiring deployment profile
{% endcolumn %}
{% endcolumns %}

When a deployment profile expires, it moves from the Current Deployment Profiles tab to the Renew Profiles tab. However, if you renew your contract and the number of credits is equal to or greater than the number of credits before renewal, your deployment profiles move back to the Current Deployment Profiles tab automatically and requires no further actions.

You have the option to renew your Software NGFW credits with a reduced quantity. To do this, you must first reduce and configure your credit consumption of your existing deployment profiles at the intended (reduced) quantity usage before renewing your contract. If your new credit pool total is greater than or equal to the number of credits allocated to your deployment profiles, no manual renewal is required. If you renew with fewer credits but don't change your credit consumption, you must manually choose which deployment profiles to renew using the new credit pool total.

From the Renew Profiles tab, you can renew any of your deployment profiles without disrupting the operations of your AI Runtime Security subscription. After a deployment profile expires and moves to the Renew Profiles tab, you have 30 days to renew the profile. Any deployment profiles not renewed within 30 days move to the Expired Deployment Profile tab.

{% stepper %}
{% step %}
Log in to the Palo Alto Networks Customer Support Portal.
{% endstep %}

{% step %}
Select **Products** > **Software NGFW Credits**.
{% endstep %}

{% step %}
Locate the deployment profile to renew and click **Details**.
{% endstep %}

{% step %}
Select **Renew Profiles**.
{% endstep %}

{% step %}
Click the renew icon and then click **Renew** to confirm.

<figure><img src="../.gitbook/assets/renew-tab-confirm-renewal.png" alt=""></figure>
{% endstep %}

{% step %}
Verify that you renewed your deployment profile successfully.

1. Click **Current Deployment Profiles**.
2. Confirm that the list displays your renewed deployment profile.

   Additionally, you can return to the Software NGFW dashboard to view your credit pool. After a successful renewal, the credit pool displays **Renewal Confirmed**. This message remains until the end of the expiry date of your renewed Software NGFW credits.

   <figure><img src="../.gitbook/assets/renewal-confirmed.png" alt=""></figure>
{% endstep %}
{% endstepper %}
