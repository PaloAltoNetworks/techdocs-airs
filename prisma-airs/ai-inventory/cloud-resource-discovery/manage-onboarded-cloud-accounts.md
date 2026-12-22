---
description: Enable or disable accounts and services, refresh asset discovery on demand, and offboard onboarded cloud accounts in Strata Cloud Manager .
source_url: https://docs.paloaltonetworks.com/prisma-airs/ai-inventory/cloud-resource-discovery/manage-onboarded-cloud-accounts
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

# Manage Onboarded Cloud Accounts in Prisma AIRS

<a href="https://docs.paloaltonetworks.com/content/dam/techdocs/en_US/pdf/prisma-airs/ai-inventory.pdf" class="button secondary" data-icon="file-pdf">Download PDF</a>

{% columns %}
{% column width="50%" %}
<img src="../../.gitbook/assets/integration-gears.svg" alt="" data-size="line"> **Where Can I Use This?**

* Prisma AIRS
{% endcolumn %}

{% column width="50%" %}
<img src="../../.gitbook/assets/approved-check.svg" alt="" data-size="line"> **What Do I Need?**

<i class="fa-clone">:clone:</i> Prisma AIRS license

<i class="fa-clone">:clone:</i> Access to Strata Cloud Manager

<i class="fa-clone">:clone:</i> A cloud account (AWS, Azure, or GCP) [onboarded and activated in Prisma AIRS](onboard-and-activate-cloud-account-in-scm/README.md)
{% endcolumn %}
{% endcolumns %}

Prisma® AIRS™ gives you ongoing operational control over cloud accounts after they are onboarded. You can independently manage the lifecycle of each account and the services running on it: activate or deactivate individual monitoring capabilities, add new data collection services to an existing account without disrupting what is already running, refresh asset discovery on demand, and remove accounts cleanly by purging collected data or by permanently deleting the account registration.

Each cloud account is uniquely identified within a Tenant Service Group (TSG) by its cloud-native identifier (AWS Account ID, GCP Project ID, or Azure Subscription ID). Prisma AIRS enforces a one-account-per-identifier limit to prevent duplicate monitoring configurations. This limit applies only to new onboarding attempts. Legacy accounts previously onboarded under separate entries, such as accounts with distinct entries for Cloud IP Tag and Discovery, are supported. To extend an existing account with new services or updated permissions, edit the existing account entry rather than creating a new one.

{% stepper %}
{% step %}
Log in to [Strata Cloud Manager](https://stratacloudmanager.paloaltonetworks.com/).
{% endstep %}

{% step %}
Select **AI Security** > **Cloud Network Security** > **Cloud Accounts** and locate your cloud account.

Alternatively, select **AI Security** > **Cloud Network Security** > **Discover & Assess** and click the **Cloud Account Manager** icon.

<figure><img src="../../.gitbook/assets/airs-cloud-accounts-manage-list.png" alt=""></figure>
{% endstep %}

{% step %}
To enable or disable the account, use the icons in the **Actions** column.

1. To **disable** a cloud account, click the pause icon <img src="../../.gitbook/assets/pause-icon.png" alt="" data-size="line"> .
2. To **enable** a disabled cloud account, click the enable icon <img src="../../.gitbook/assets/enable-icon.png" alt="" data-size="line"> .

{% hint style="info" icon="file-pen" %}
Disabling an account stops all active services and sets the account status to **Disabled/Inactive**. Re-enabling restores all services to their previous states. Historical data is preserved in both cases.
{% endhint %}
{% endstep %}

{% step %}
To enable or disable an individual service without affecting other active services, select the account and toggle the service.

You can independently manage Discovery, Cloud IP Tag Collection, Auto-Security VPC, and Auto Traffic Redirection services.

<figure><img src="../../.gitbook/assets/airs-cloud-accounts-filter-permission-enabled.png" alt=""></figure>

{% hint style="info" icon="file-pen" %}
Disabling a service stops data collection for that service but preserves all historical data. Dashboards continue to show the last known state with a **Monitoring Disabled** status.
{% endhint %}
{% endstep %}

{% step %}
If you enable a service that requires cloud permissions not granted during initial onboarding, download the updated Terraform script when Strata Cloud Manager prompts you, and apply it in your cloud environment (AWS IAM, GCP IAM, or Azure App Registration).

Data collection resumes automatically after Strata Cloud Manager verifies the updated permissions.
{% endstep %}

{% step %}
To refresh asset discovery outside the scheduled polling cycle, click **Refresh Data**.

{% hint style="info" icon="file-pen" %}
On-demand refreshes are limited to once every 15 minutes per account. The **Refresh Data** button is unavailable during the cooldown period.
{% endhint %}
{% endstep %}

{% step %}
To add a new cloud account, click **Add Cloud Account** and complete the [cloud-specific onboarding steps](onboard-and-activate-cloud-account-in-scm/README.md).

{% hint style="info" icon="file-pen" %}
If the cloud account you are attempting to onboard already exists in this TSG, Strata Cloud Manager blocks the action.
{% endhint %}
{% endstep %}

{% step %}
To offboard a cloud account, select one of the following options from the **Actions** menu.

* **Purge / Delete Data**: Removes collected inventory models, application discovery data, and IP tag records while keeping the account registration intact.
  * If the account is enabled, existing data is cleared and fresh collection restarts immediately.
  * If the account is disabled, data is cleared and no new telemetry is gathered until the account is re-enabled.
* **Delete Account Permanently**: Removes the account registration, unlinks active service connections, and purges all associated historical data. The account is removed from the console immediately.

{% hint style="info" icon="file-pen" %}
If the account has active firewall deployments or deployment profiles, Strata Cloud Manager blocks deletion and prompts you to disassociate those deployments first.
{% endhint %}
{% endstep %}
{% endstepper %}
