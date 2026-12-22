---
description: Monitor the AI traffic flow between the user applications and AI models.
source_url: https://docs.paloaltonetworks.com/prisma-airs/ai-runtime-security/airs-vm-firewall/detect-and-alert-on-malicious-traffic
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

# Threat Logs and AI Security Logs

<a href="https://docs.paloaltonetworks.com/content/dam/techdocs/en_US/pdf/prisma-airs/prisma-airs-ai-runtime-security.pdf" class="button secondary" data-icon="file-pdf">Download PDF</a>

{% columns %}
{% column width="50%" %}
<img src="../../../.gitbook/assets/integration-gears.svg" alt="" data-size="line"> **Where Can I Use This?**

* Prisma AIRS
{% endcolumn %}

{% column width="50%" %}
<img src="../../../.gitbook/assets/approved-check.svg" alt="" data-size="line"> **What Do I Need?**

<i class="fa-clone">:clone:</i> [Deploy AI Runtime Security: Network intercept](../../airs-managed-saas-firewall/deploy-ai-instances-in-public-clouds-as-a-software.md)
{% endcolumn %}
{% endcolumns %}

This section shows how to view and interpret threat logs and AI security logs for different protection types. The **Log Viewer** provides a single, unified interface for viewing both network-based and API-based AI security events.

Prisma AIRS allows you to detect and alert on malicious traffic through various protection mechanisms. The detailed logs offer enhanced visibility by correlating threats with cloud assets discovered in the Strata Cloud Manager command center, enabling a more comprehensive and informed security approach.

{% hint style="info" icon="file-pen" %}
Licensing Capacity Limit: Limited to processing up to 10K AI transactions per day per vCPU of AI network

intercept.
{% endhint %}

**Prisma AIRS AI Runtime Security: API Logs**

You can view the scan API logs forwarded by Strata Logging Service. Ensure to enable the Strata Logging Service logs forwarding while associating your deployment profile with a tenant service group (TSG).

* Log in to [Strata Cloud Manager](http://stratacloudmanager.paloaltonetworks.com/).
* Select **Incidents and Alerts** > **Log Viewer**.
* Select the **Prisma AIRS/AI Runtime Security API** log type.

<figure><img src="../../../.gitbook/assets/api-scan-logs-in-log-viewer.png" alt=""></figure>

**Threat Logs and AI Security Logs**

* Select the log types as **Firewall/Threat logs** or **Firewall/AI Security**, depending on your use of Strata Logging Service for log forwarding.
* To view a detailed AI security report for Panorama managed Prisma AIRS AI Runtime: Network intercept, see the [threat logs](../../../../ngfw/administration/monitoring/view-and-manage-logs/log-types-and-severity-levels.md) page in the Panorama documentation.

{% tabs %}
{% tab title="Without Strata Logging Service - Threat Logs" %}
View security threat logs without Strata Logging Service.

<img src="../../../.gitbook/assets/integration-gears.svg" alt="" data-size="line"> **Where Can I Use This?**

* AI Threat Logs Inspection in Strata Cloud Manager

<img src="../../../.gitbook/assets/approved-check.svg" alt="" data-size="line"> **What Do I Need?**

<i class="fa-clone">:clone:</i> [Deploy Prisma AIRS AI Runtime Firewall for Panorama Managed Firewall](../deploy-panorama-managed-airs-firewall.md)

For comprehensive threat detection and analysis with Panorama, you should use Firewall/Threat logs with subtype `ai-security` when not using Strata Logging Service.

{% stepper %}
{% step %}
Log in to [Strata Cloud Manager](http://stratacloudmanager.paloaltonetworks.com/).
{% endstep %}

{% step %}
Select **Incidents and Alerts** > **Log Viewer**.
{% endstep %}

{% step %}
Select **Firewall/Threat logs** with subtype "ai-security".

The logs provide the following information:

* Panorama supports “Threat” logs with the subtype ‘ai-security' to log threats triggered by the AI security profile.
* The ' Threat Category ' column identifies specific Prisma AIRS AI Runtime: Network intercept threat types.
* Enhanced threat details include **Threat IDs**, which uniquely combine the threat category and model name (for example, “AI Prompt Injection: GCP - Gemini 1.5 Flash”). See the threat category types table below for more information about the specific Threat IDs, descriptions, and severities.
* Advanced filtering capabilities enable you to analyze specific threat types or combinations of threats and models.
* This log type is recommended for Panorama-managed firewalls or when you don’t want to forward the logs to Strata Logging Service.

<figure><img src="../../../.gitbook/assets/firewall-threat-logs-with-ai-security-category.png" alt=""></figure>

**Threat Category Types**

The table below provides details on the various threat categories, when they are triggered, and their respective severities:

<table>
<thead><tr><th width="95">Threat Category Issue ID</th><th width="136">Description</th><th width="105">Severity</th><th width="153">Threat ID: Name</th><th width="148">Example Threat ID</th></tr></thead>
<tbody>
<tr><td>ai-prompt-injection</td><td>Prompt injection detection</td><td>Medium</td><td>AI Prompt Injection: &lt;Model Name&gt;</td><td>AI Prompt Injection: GCP - Gemini 1.5 Pro</td></tr>
<tr><td>ai-url-security</td><td>URL category triggered with action Alert or Block</td><td>Low</td><td>AI URL Security: &lt;Model Name&gt;</td><td>AI URL Security: GCP - Gemini 1.5 Pro</td></tr>
<tr><td>ai-data-leakage</td><td>Sensitive data detected by DLP</td><td>Dependent on configurations</td><td>AI Data Leakage: &lt;Model Name&gt;</td><td>AI Data Leakage: GCP - Gemini 1.5 Pro</td></tr>
<tr><td>ai-model-access-control</td><td>Traffic blocked due to model access control setting</td><td>Low</td><td>AI Model Access Control: &lt;Model Name&gt;</td><td>AI Model Access Control: GCP - Gemini 1.5 Pro</td></tr>
<tr><td>ai-latency-block</td><td>Traffic blocked due to max latency setting</td><td>Low</td><td>AI Latency Block: &lt;Model Name&gt;</td><td>AI Latency Block: GCP - Gemini 1.5 Pro</td></tr>
<tr><td>ai-database-security-&lt;query type&gt;</td><td><p>Database query detected with action Alert or Block</p><p><strong>Query Type:</strong> Read, Create, Update, Delete</p></td><td><p>Read: Low</p><p>Create: Medium</p><p>Update: Medium</p><p>Delete: High</p></td><td>AI Database Security &lt;query type&gt;: &lt;Model Name&gt;</td><td><p>AI Database Security Read: GCP - Gemini 1.5 Pro</p><p>AI Database Security Create: GCP - Gemini 1.5 Pro</p><p>AI Database Security Update: GCP - Gemini 1.5 Pro</p><p>AI Database Security Delete: GCP - Gemini 1.5 Pro</p></td></tr>
</tbody>
</table>
{% endstep %}
{% endstepper %}
{% endtab %}

{% tab title="With Strata Logging Service - AI Security Logs" %}
View AI security logs with Strata Logging Service.

<img src="../../../.gitbook/assets/integration-gears.svg" alt="" data-size="line"> **Where Can I Use This?**

* AI Security Logs Inspection in Strata Cloud Manager

<img src="../../../.gitbook/assets/approved-check.svg" alt="" data-size="line"> **What Do I Need?**

<i class="fa-clone">:clone:</i> [Deploy Prisma AIRS AI Runtime Firewall for Panorama Managed Firewall](../deploy-panorama-managed-airs-firewall.md)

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
<thead><tr><th width="140">Incident Type</th><th width="240">Incident Subtype</th><th width="320">Incident Subtype Details</th></tr></thead>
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
{% endtab %}
{% endtabs %}
