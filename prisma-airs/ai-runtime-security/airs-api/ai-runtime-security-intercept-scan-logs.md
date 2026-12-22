---
description: 'View the Prisma AIRS AI Runtime: API intercept scan logs.'
source_url: https://docs.paloaltonetworks.com/prisma-airs/ai-runtime-security/airs-api/ai-runtime-security-intercept-scan-logs
source_modified: Fri Nov 20 09:12:20 PST 2026
pan_tags:
  - pan:productcategory/prisma-airs
  - pan:informationtype/admin
  - pan:book-type/panw-blue-theme
tags:
  - productcategory-prisma-airs
  - informationtype-admin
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

# Prisma AIRS API Scan Logs

<a href="https://docs.paloaltonetworks.com/content/dam/techdocs/en_US/pdf/prisma-airs/prisma-airs-ai-runtime-security.pdf" class="button secondary" data-icon="file-pdf">Download PDF</a>

{% columns %}
{% column width="50%" %}
<img src="../../.gitbook/assets/integration-gears.svg" alt="" data-size="line"> **Where Can I Use This?**

* Prisma AIRS AI Runtime: API intercept threat logs
{% endcolumn %}

{% column width="50%" %}
<img src="../../.gitbook/assets/approved-check.svg" alt="" data-size="line"> **What Do I Need?**

<i class="fa-clone">:clone:</i> [Onboard Prisma AIRS APIs](../../../ai-runtime-security/activation-and-onboarding/ai-runtime-security-api-intercept-overview/onboard-api-runtime-security-api-intercept-in-scm.md)
{% endcolumn %}
{% endcolumns %}

This page summarizes the API threat logs detected by the Prisma AIRS AI Runtime: APIs.

Before you begin, onboard Prisma AIRS AI Runtime: API intercept in Strata Cloud Manager to add your application, generate an API key, and create a security profile.

To view the PPrisma AIRS AI Runtime: API intercept threat logs.

{% stepper %}
{% step %}
Log in to [Strata Cloud Manager](https://stratacloudmanager.paloaltonetworks.com/).
{% endstep %}

{% step %}
Navigate to **AI Security** > **API Applications**.

<figure><img src="../../.gitbook/assets/airs-apis-scan-logs.png" alt=""></figure>
{% endstep %}

{% step %}
In the **API Scan Log** page, you can:

* View the number of text records, API calls made, and threats detected.
* See the scan logs organized into Benign and threat categories.
* Get details on the Scan ID, API Key, Profile ID, Profile Name, Application Name, Model Name, Report ID, prompt detection types (request or response), verdict, and the corresponding action taken.
* Customize the columns displayed in Settings.
* Choose the **Past 24 Hours** drop-down at the top right to filter the logs by your desired time.

Also see the section on [Manage Applications, API Keys, Security Profiles, and Custom Topics](airs-apirs-manage-api-keys-profile-apps.md).
{% endstep %}
{% endstepper %}

## Configure Session URL in API Logs <a href="#task-lss_3mv_33c" id="task-lss_3mv_33c"></a>

To configure the **Session URL in API Logs** feature, you must ensure that your Prisma AIRS environment is correctly forwarding logs to your SIEM via the Strata Logging Service. The feature works by automatically appending a `session_URL` field to the standard API log schema.

{% stepper %}
{% step %}
Log in to [Strata Cloud Manager](https://stratacloudmanager.paloaltonetworks.com/).
{% endstep %}

{% step %}
Navigate to **Incidents and Alerts** > **Log Viewer.** Verify that you see the AIRS AI Runtime Security API log type.
{% endstep %}

{% step %}
Select **Firewall/AI Security**.
{% endstep %}

{% step %}
Ensure **Strata Logging Service** log forwarding is enabled. This is typically done while associating your deployment profile with a Tenant Service Group (TSG).

{% hint style="success" icon="lightbulb" %}
Strata Logging Service generates the AI security logs when AI security threats are detected between AI applications and AI models. These logs include detailed threat snippet identification and reporting and provide in-depth threat information and reports for different protection types such as AI model protection, AI application protection, and AI data protection. For more information, see [Threat Logs and AI Security Logs](../airs-vm-firewall/detect-and-alert-on-malicious-traffic/README.md).
{% endhint %}
{% endstep %}

{% step %}
To receive logs containing the `session_URL` in your SIEM:

1. Create a **Log Forwarding Profile**: In SCM, specify the log type (Prisma AIRS API) and the destination (your SIEM's IP/URL).
2. Select attributes. While the session\_URL is a mandatory field in the new schema, ensure your SIEM is configured to parse this new **String** field from the incoming JSON or Syslog stream.

   When you configure log forwarding to a SIEM, Prisma AIRS automatically enriches the standard API scan log with the session\_URL field. Below is a representation of how this appears in the JSON structure of a log entry sent to your SIEM:

   ```
   {
     "timestamp": "2025-10-01T14:10:45Z",
     "scan_id": "[scan ID]",
     "app_name": "SmartSync",
     "verdict": "Block",
     "threat_type": "Prompt Injection",
     "severity": "Critical",
     "model_name": "GPT-5",
     "user_ip": "[IP address]",
     "session_URL": "https://stratacloudmanager.paloaltonetworks.com/ai-runtime/sessions/[session-number]"
   }
   ```

   <div data-gb-custom-block data-tag="hint" data-style="success" data-icon="lightbulb" class="hint hint-success"><p>The log includes standard metadata alongside the new mandatory field.</p></div>

   There are a few key fields in the log output related to the session URL:
   * `scan_id`: A unique identifier for the specific atomic API call that was scanned.
   * `session_URL`: The new **String** field containing the direct link to the full conversation context in Strata Cloud Manager (SCM).
   * `verdict`: Indicates the action taken (e.g., **Block**), which identifies this entry as a violation.
{% endstep %}
{% endstepper %}

### Rate Limiting

API Rate Limiting for AI Runtime Security's Scan API controls the volume and frequency of API requests made by individual tenants. This mechanism enforces per-tenant limits on both the number of requests and the volume of tokens processed, ensuring equitable resource distribution and service stability in your environment. Without rate limiting, a single tenant could consume excessive API capacity, degrading service quality for other tenants sharing the same infrastructure. This feature mitigates that risk by enforcing limits derived from your tenant's subscription, preventing "noisy neighbor" issues and ensuring fair resource allocation.

{% hint style="success" icon="lightbulb" %}
To ensure service stability, requests that arrive in short bursts may be throttled even if the overall rate limit has not been reached. Palo Alto Networks recommends distributing requests evenly over time for best results.
{% endhint %}

The AI Runtime Security API Rate Limiting feature introduces a systematic mechanism to enforce per-tenant limits on Scan API usage to ensure service stability and fair resource distribution. Previously, the system lacked enforcement, allowing single tenants to potentially degrade service for others. This solution addresses that by:

* **Automated Scaling**: Automatically calculating Request Rate (RPS) and Volume (TPM) limits based on a tenant’s monthly billion token subscription.
* **Precision Control**: Utilizing an Apigee gateway layer to enforce limits at the Auth Code level, with built-in "floor" bounds to ensure even small tenants maintain a minimum viable service level.
* **Operational Flexibility**: Providing operators with the ability to manually override limits or tune specific parameters (like peak factors and burst allowances) for customers with unique traffic profiles.
* **Safe Rollout**: Implementing a phased "Shadow Mode" approach to observe real-world traffic patterns before moving to gradual, cohort-based enforcement.

{% hint style="success" icon="lightbulb" %}
The auto-calculation formula is designed to translate a tenant's subscription into concrete technical limits (RPS and TPM) while accounting for traffic spikes and data density.
{% endhint %}

**How it works**

Rate limits are enforced across two dimensions:

* RPS (Requests Per Second) — controls call frequency
* TPM (Tokens Per Minute) — controls data volume/payload density

Both are auto-calculated based on each customer's deployment profile Monthly Billion Tokens (MBT) quota.

**Tiers**

| MBT Quota | RPS | TPM |
| - | - | - |
| Less than or equal to 5 MBT | 50 RPS | 2.5M TPM |
| Each +1B above 5B | +5 RPS | +0.5M TPM |
| Maximum cap | 150 RPS | 15M TPM |

{% hint style="info" icon="file-pen" %}
The formulas are:

* `RPS = 50 + max(0, MBT - 5) × 5`
* `TPM = 2.5M + max(0, MBT - 5) × 0.5M`
{% endhint %}

**What happens when limits are exceeded**

The API returns an HTTP 429 ***Too Many Requests*** error. Callers (apps, gateways, agents) need to handle this gracefully. Note that even if the overall rate hasn't been reached, bursty traffic may also be throttled — Palo Alto Networks recommends distributed, even traffic.

**Overrides**

If your environment exceeds the 150 RPS / 15M TPM maximums you’ll need to [contact Palo Alto Networks Support](https://support.paloaltonetworks.com/Support/Index).

### API Rate Limit Request Process

Ensure all prerequisites are met prior to initiating the rate increase request process. Requests that do not meet these conditions will be returned for correction.

* Rate increases may only be requested **after** the customer has purchased tokens.
* Requests must be limited to detection services that are **already enabled** in the customer's profile.
* Note that some detection services have a greater impact on overall system capacity than others.

Before beginning this process, confirm that you meet all prerequisites described above.

1. Submit a rate increase request. You must officially ask for a rate increase; raise a [support case](https://support.paloaltonetworks.com/Support/Index) and communicate with your account team.
2. The request must include all of the following information:
   * The type of limit to change: lower or upper limit, and whether it is RPS or Token-based.
   * The list of detection services that you have enabled and are actively using.
