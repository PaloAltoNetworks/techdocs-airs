---
description: Transfer credits between Software NGFW pools in the same account or a different account.
source_url: https://docs.paloaltonetworks.com/prisma-airs/activation-and-onboarding/transfer-credits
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

# Transfer Credits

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

<i class="fa-clone">:clone:</i> Two credit pools in the same contract (source and destination)
{% endcolumn %}
{% endcolumns %}

From the Customer Support Portal (CSP), transfer credits to a credit pool in the same account, between credit pools from the same contract, or to a credit pool in a different account that you can access.

{% hint style="info" icon="file-pen" %}
Credits must be transferred between the pools within the same contract (parent/child).
{% endhint %}

* [Different CSP Account](#transfer-credits-different-csp-account)
* [Different Pool in this Account](#transfer-credits-different-pool)

## Different CSP Account <a href="#transfer-credits-different-csp-account" id="transfer-credits-different-csp-account"></a>

Transfer credits to a credit pool in a different CSP account.

{% stepper %}
{% step %}
Log in to your CSP account.
{% endstep %}

{% step %}
Select **Products** > **Software NGFW Credits**.

* Identify the source credit pool and make note of the Credit Pool ID.
* Identify the destination credit pool and make note of the Credit Pool ID.

  If the destination is in a different account, select it from the **Current Account** dropdown on the upper left, and Select **Products** > **Software NGFW Credits**. Find the destination and note the credit type and the Credit Pool ID.
{% endstep %}

{% step %}
Go to the source credit pool and click **Transfer Credits** on the bottom left.
{% endstep %}

{% step %}
Choose Different CSP account.

1. **Transfer to**—Choose an account name.
2. **As credit type**—Choose a credit type. At this time, the source and destination type must be the same.
3. **Credit Pool ID#**—Choose a Credit pool ID number.

   If the destination account does not have any credit pools of the chosen type, the CSP prompts you to create a credit pool.
4. **Amount to transfer**—Enter the amount to transfer.
{% endstep %}

{% step %}
Select **Update Credits**.

You might need to wait a short time or refresh your screen to see the change.
{% endstep %}

{% step %}
To view credit transactions for a pool, select **Details** and select **Audit Trail**.
{% endstep %}
{% endstepper %}

## Different Pool in this Account <a href="#transfer-credits-different-pool" id="transfer-credits-different-pool"></a>

Transfer credits to a different pool in the same CSP account.

{% stepper %}
{% step %}
Log in to your CSP account.
{% endstep %}

{% step %}
Select **Products** > **Software NGFW Credits**.

* Identify the destination credit pool and make note of the Credit Pool ID.
* If there isn't a destination credit pool of the type you specify, you are prompted to create a new credit pool.
{% endstep %}

{% step %}
Go to the source credit pool and select **Transfer Credits** on the bottom left.
{% endstep %}

{% step %}
Select **Different Pool in this Account**.

1. **New credit type**—Choose a credit type. At this time, the source and destination type must be the same.
2. **Credit Pool ID#**—Choose a Credit pool ID number.

   If the destination account does not have any credit pools of the chosen type, the CSP prompts you to create a credit pool.
3. **Amount to transfer**—Enter the amount to transfer.
{% endstep %}

{% step %}
Select **Update Credits**.

You might need to wait a short time or refresh your screen to see the change.
{% endstep %}

{% step %}
To view credit transactions for a pool, select **Details** and select **Audit Trail**.

If you want to transfer credits between pools, the expiration dates must be the same on both credit pools.
{% endstep %}
{% endstepper %}
