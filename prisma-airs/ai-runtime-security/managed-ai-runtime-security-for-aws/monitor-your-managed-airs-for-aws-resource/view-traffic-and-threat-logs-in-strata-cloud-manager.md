---
description: View traffic and threat logs for your Managed AIRS for AWS resource through the Strata Logging Service in Strata Cloud Manager.
source_url: https://docs.paloaltonetworks.com/prisma-airs/ai-runtime-security/managed-ai-runtime-security-for-aws/monitor-your-managed-airs-for-aws-resource/view-traffic-and-threat-logs-in-strata-cloud-manager
source_modified: Fri Nov 20 09:12:20 PST 2026
pan_tags:
  - pan:productcategory/prisma-airs
  - pan:book-type/panw-blue-theme
tags:
  - productcategory-prisma-airs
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

# View Traffic and Threat Logs in Strata Cloud Manager

<a href="https://docs.paloaltonetworks.com/content/dam/techdocs/en_US/pdf/prisma-airs/prisma-airs-ai-runtime-security.pdf" class="button secondary" data-icon="file-pdf">Download PDF</a>

{% columns %}
{% column width="50%" %}
<img src="../../../.gitbook/assets/integration-gears.svg" alt="" data-size="line"> **Where Can I Use This?**

* Managed AIRS for AWS
{% endcolumn %}

{% column width="50%" %}
<img src="../../../.gitbook/assets/approved-check.svg" alt="" data-size="line"> **What Do I Need?**

<i class="fa-clone">:clone:</i> Access to Strata Cloud Manager (SCM)
{% endcolumn %}
{% endcolumns %}

On Strata Cloud Manager (SCM), you can instantly access a filtered log view in the Strata Logging Service (SLS) for your Managed AIRS resource.

**View AI Traffic and Threat SLS Logs**

To successfully monitor and analyze your AI traffic as described, the configurations and logs are managed across two **Strata Cloud Manager (SCM)** and **Amazon Web Services (AWS)**.

**Logging Setup**: In your Strata Cloud Manager, ensure that log forwarding destinations, such as Secure Log Streaming (SLS) and AWS CloudWatch log groups, are properly tied to the active AIRS firewall configuration.

**SLS Traffic Logs:** Open the SLS log viewer to monitor parsed sessions. By filtering sessions where the metadata field AI Traffic resolves to *True*, you can view detailed baseline diagnostic telemetry, highlighting the origin Kubernetes IDs, active application classifications (e.g., Amazon Bedrock Base), encryption status, and proxy flow histories.

**SLS Threat Logs:** Review the dedicated AI Security logs to pinpoint security incidents caught by the cloud inspection loop. Threats matching configured policy flags will clearly register with an AI Security subtype tag. This gives security teams detailed log reports showing the exact malicious prompt strings sent by the container client and the resulting block or alert verdict passed down by the firewall.

**View Managed AIRS logs in Strata Cloud Manager**

Following are the steps to analyze traffic and threat logs without manually constructing log queries in Strata Cloud Manager:

{% stepper %}
{% step %}
Log in to the **Strata Cloud Manager (SCM)** console.
{% endstep %}

{% step %}
Go to **Configurations > Managed AIRS for AWS**. This will display the list of your Managed AIRS for AWS resources.
{% endstep %}

{% step %}
Click **Firewall ID** of the specific Managed AIRS for AWS resource you want to view. This opens the detailed overview page for that particular firewall.
{% endstep %}

{% step %}
Click **View Logs** link on the overview panel.

This action will open the **Log Viewer**, typically in a new tab, and it will be automatically filtered to show the logs specifically for the Managed AIRS for AWS resource you selected in above **step 3**.
{% endstep %}
{% endstepper %}
