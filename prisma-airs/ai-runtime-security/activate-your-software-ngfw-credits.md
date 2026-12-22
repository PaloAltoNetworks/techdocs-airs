---
description: Complete this process to activate your Software NGFW Credits.
source_url: https://docs.paloaltonetworks.com/prisma-airs/ai-runtime-security/activate-your-software-ngfw-credits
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

# Activate Your Software NGFW Credits

<a href="https://docs.paloaltonetworks.com/content/dam/techdocs/en_US/pdf/prisma-airs/prisma-airs-ai-runtime-security.pdf" class="button secondary" data-icon="file-pdf">Download PDF</a>

{% columns %}
{% column width="50%" %}
<img src="../.gitbook/assets/integration-gears.svg" alt="" data-size="line"> **Where Can I Use This?**

* Prisma AIRS
* Palo Alto Networks Customer Support Portal
{% endcolumn %}

{% column width="50%" %}
<img src="../.gitbook/assets/approved-check.svg" alt="" data-size="line"> **What Do I Need?**

<i class="fa-clone">:clone:</i> Prisma AIRS license (BYOL)

<i class="fa-clone">:clone:</i> Access to the Customer Support Portal

<i class="fa-clone">:clone:</i> Credit Administrator privileges
{% endcolumn %}
{% endcolumns %}

To use any Prisma AIRS capability, you must activate your Software NGFW Credits using the Palo Alto Networks Customer Support Portal. These credits enable your deployments and are tied to your BYOL Prisma AIRS license.

{% stepper %}
{% step %}
In the email, click **Start Activation** to view your available credit pools.
{% endstep %}

{% step %}
Select the credit pool you want to activate. Use the search field to filter your account list by name or number. If you've purchased multiple credit pools, they will be automatically selected by default. Check marks indicate which pools are eligible for activation and onboarding.

When proceeding, you will be prompted to sign in or authenticate.

{% hint style="info" icon="file-pen" %}
If you deselect a credit pool, a reminder appears letting you know that you will need to return to activate it later.
{% endhint %}

If you are an existing superuser or admin, the Credit Admin role is automatically added to your profile.

If you are new to the Customer Support Portal, an account is created for you with the Credit Admin role assigned.
{% endstep %}

{% step %}
Select **Start Activation**.
{% endstep %}

{% step %}
Select your support account (you can search by account number or name).

You can create multiple accounts within your organization.

When activating your credits, you must select one account per default credit pool.
{% endstep %}

{% step %}
Select the default credit pool.
{% endstep %}

{% step %}
Select **Deposit Credits**.

A message indicates that the deposit was successful.

Once activated, Credit Admins can:

* Allocate credits to specific Prisma AIRS deployments
* Transfer credits to other pools if needed
{% endstep %}

{% step %}
[Create and Associate a Deployment Profile for Prisma AIRS AI Runtime Firewall](airs-vm-firewall/create-an-ai-instance-deployment-profile-in-csp.md).
{% endstep %}
{% endstepper %}
