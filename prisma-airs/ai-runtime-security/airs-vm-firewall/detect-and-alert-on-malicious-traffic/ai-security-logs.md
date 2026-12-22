---
description: View AI security logs with Strata Logging Service .
source_url: https://docs.paloaltonetworks.com/prisma-airs/ai-runtime-security/airs-vm-firewall/detect-and-alert-on-malicious-traffic/ai-security-logs
source_modified: Fri Nov 20 09:12:20 PST 2026
hidden: true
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

# With Strata Logging Service - AI Security Logs

<a href="https://docs.paloaltonetworks.com/content/dam/techdocs/en_US/pdf/prisma-airs/prisma-airs-ai-runtime-security.pdf" class="button secondary" data-icon="file-pdf">Download PDF</a>

{% columns %}
{% column width="50%" %}
<img src="../../../.gitbook/assets/integration-gears.svg" alt="" data-size="line"> **Where Can I Use This?**

* AI Security Logs Inspection in Strata Cloud Manager
{% endcolumn %}

{% column width="50%" %}
<img src="../../../.gitbook/assets/approved-check.svg" alt="" data-size="line"> **What Do I Need?**

<i class="fa-clone">:clone:</i> [Deploy Prisma AIRS AI Runtime Firewall for Panorama Managed Firewall](../deploy-panorama-managed-airs-firewall.md)
{% endcolumn %}
{% endcolumns %}

To ensure proper AI security monitoring and analysis, you should use **Firewall/AI Security logs** for detailed AI-specific threat information when using the Strata Logging Service. These logs provide more detailed information than standard threat logs.

{% hint style="info" icon="file-pen" %}
Strata Logging Service excludes Protected Model Traffic data for deployments in Germany, the Netherlands, and Australia at this time.
{% endhint %}

{% stepper %}
{% step %}
Log in to [Strata Cloud Manager](http://stratacloudmanager.paloaltonetworks.com/).
{% endstep %}

{% step %}
Select **Incidents and Alerts** > **Log Viewer**.
{% endstep %}

{% step %}
Select **Firewall/AI Security**.

* Strata Logging Service generates the AI security logs when AI security threats are detected between AI applications and AI models.
* Includes detailed threat snippet identification and reporting.
* Provide in-depth threat information and reports for different protection types such as AI model protection, AI application protection, and AI data protection.

  <div data-gb-custom-block data-tag="hint" data-style="info" data-icon="file-pen" class="hint hint-info"><p>Create an AI security profile and attach a model group with specific protections to monitor traffic between your AI models, AI applications, and AI data, and detect threats.</p></div>
* This log type is recommended for platforms with Strata Logging Service for log forwarding, and if you want detailed AI-specific threat information.

<figure><img src="../../../.gitbook/assets/ai-security-log-viewer.png" alt=""></figure>

A log is generated for each AI security threat detected between an AI application and model. The logs are generated for prompt injections, sensitive data leakage, malicious URLs detected, and AI-generated database queries.
{% endstep %}
{% endstepper %}

## Traffic Details <a href="#task-uyv_1lp_k2c" id="task-uyv_1lp_k2c"></a>

**Traffic Details**: Click on a log to view traffic logs showing general information about Prisma AIRS AI Runtime: Network intercept. The traffic details logs include:

* The AI model name, AI model CSP region name, AI incident type, AI incident subtype, AI security profile name, and an incident report ID for troubleshooting.
* The logs also include the session ID, source, and destination details.

<figure><img src="../../../.gitbook/assets/ai-security-log-details.png" alt=""></figure>

The AI security threats are categorized into AI incident types and subtypes:

<table>
<thead><tr><th width="154">Incident Type</th><th width="262">Incident Subtype</th><th width="350">Incident Subtype Details</th></tr></thead>
<tbody>
<tr><td>ai-model-protection</td><td>prompt-injection</td><td>NA</td></tr>
<tr><td>ai-app-protection</td><td>url-security</td><td>URL categories detected</td></tr>
<tr><td>ai-data-protection</td><td><p>data-rule</p><p>database-security</p></td><td><p>Data Rule: Name of DLP profile triggered</p><p>Database Security: type of database query detected (Create, Read, Update, or Delete)</p></td></tr>
<tr><td>model-denied</td><td></td><td>N/A</td></tr>
<tr><td>latency-block</td><td></td><td>N/A</td></tr>
</tbody>
</table>

## AI Security Report <a href="#task-dsd_vkp_k2c" id="task-dsd_vkp_k2c"></a>

**AI Security Report**: The AI Security Report tab provides detailed information on the AI traffic and specific AI threat logs. It includes threat snippet identification and reporting. The Prisma AIRS platform supports asynchronous identification of particular content snippets that trigger security detectors.

Each report includes a unique report ID to help debug logs.

1. **Model Protection**: The model protection report displays logs for any detected prompt injection threats. The prompt injection snippet (at most 1000 characters) helps identify the trigger and can include multiple snippets for complex payloads.

   <figure><img src="../../../.gitbook/assets/ai-security-report-model-protection.png" alt=""></figure>
2. **Application Protection**: The application protection report shows URL categories and the specific URLs in the payload that triggered these categories.

   <figure><img src="../../../.gitbook/assets/ai-security-report-application-protection.png" alt=""></figure>
3. **Data Protection**The data protection report lists DLP data patterns that were triggered and the masked content that caused each pattern to trigger. These logs are categorized based on low, medium, and high-severity alerts. The data protection report includes two main components:
   * **Matched Data Patterns (DLP):**
     * Shows matched Data Loss Prevention (DLP) data patterns that were triggered.
     * Display specific snippets of content matching DLP data patterns. Content is stored and masked based on **Manage** > **Data Loss Prevention** > **Settings** > **Sensitive Data** configuration.
     * Data pattern matches are categorized based on low, medium, and high **Confidence Level.**

     <figure><img src="../../../.gitbook/assets/ai-security-report-data-protection.png" alt=""></figure>
   * **Database Security:**
     * Shows content containing flagged AI-generated SQL database queries.
     * If multiple SQL queries are detected in the model response, the report shows up to 10 SQL queries (with each query limited to 1,000 characters). The queries are prioritized in the following order: Delete, Update, Create, and Read actions.
