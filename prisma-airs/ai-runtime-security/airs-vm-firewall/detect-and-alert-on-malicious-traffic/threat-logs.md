---
description: View security threat logs without Strata Logging Service .
source_url: https://docs.paloaltonetworks.com/prisma-airs/ai-runtime-security/airs-vm-firewall/detect-and-alert-on-malicious-traffic/threat-logs
source_modified: Nov 20, 2026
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

# Without Strata Logging Service - Threat Logs

<a href="https://docs.paloaltonetworks.com/content/dam/techdocs/en_US/pdf/prisma-airs/prisma-airs-ai-runtime-security.pdf" class="button secondary" data-icon="file-pdf">Download PDF</a>

{% columns %}
{% column width="50%" %}
<img src="../../../.gitbook/assets/integration-gears.svg" alt="" data-size="line"> **Where Can I Use This?**

* AI Threat Logs Inspection in Strata Cloud Manager
{% endcolumn %}

{% column width="50%" %}
<img src="../../../.gitbook/assets/approved-check.svg" alt="" data-size="line"> **What Do I Need?**

<i class="fa-clone">:clone:</i> [Deploy Prisma AIRS AI Runtime Firewall for Panorama Managed Firewall](../deploy-panorama-managed-airs-firewall.md)
{% endcolumn %}
{% endcolumns %}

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
<thead><tr><th width="105">Threat Category Issue ID</th><th width="150">Description</th><th width="116">Severity</th><th width="169">Threat ID: Name</th><th width="163">Example Threat ID</th></tr></thead>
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
