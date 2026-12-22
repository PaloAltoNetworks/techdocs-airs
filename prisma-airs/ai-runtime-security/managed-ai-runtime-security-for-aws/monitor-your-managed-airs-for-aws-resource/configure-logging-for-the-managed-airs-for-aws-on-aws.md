---
description: Configure Managed AIRS for AWS logging.
source_url: https://docs.paloaltonetworks.com/prisma-airs/ai-runtime-security/managed-ai-runtime-security-for-aws/monitor-your-managed-airs-for-aws-resource/configure-logging-for-the-managed-airs-for-aws-on-aws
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

# View Logs Natively in AWS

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

Managed AI Runtime security resource is an instance of the Cloud NGFW service platform, you can [view logs natively in AWS](../../../../cloud-ngfw-aws/administration/monitor-your-cloud-ngfw-resource/view-cloud-ngfw-logs-in-strata-logging-service.md) similar to other Cloud NGFW resources in Strata Cloud Manager.

You can then download the file and use a JSON reader to view the logs in a more readable format. In addition to the log information, each log entry also contains a header that records the date, priority, time, firewall host name, log type, year, month, day, hour, minute, and second.

<figure><img src="../../../.gitbook/assets/s3-bucket-log-file.png" alt=""></figure>

If you send log files to a Kinesis Firehose, logs are sent to the stream name that you specify and then to the final destination; such as an S3 Bucket, Datadog, or Splunk. The source for your Kinesis firehose must be **Direct PUT or other sources**. In addition to the log information, each log entry also contains a header that records the date, priority, time, firewall hostname, log type, year, month, day, hour, minute, second, region, firewall name, and AWS account ID. The NGFW adds the region, firewall name, and AWS account ID to the logs to help identify where the log was generated because this information isn't included in the log file name. You can then download the JSON file for viewing.

{% hint style="info" icon="file-pen" %}
The times and dates recorded in log entries and log file names are displayed in UTC time. However, the log dates displayed in the AWS console are displayed in your local time and date.

Although URL filtering data is a subtype of the Threat log category, Cloud NGFW implements special handling for these logs. URL filtering logs are routed to a **separate, dedicated log group** rather than being bundled into the primary Threat log group. Ensure you look for or allocate a separate log path explicitly for URL filtering logs when verifying your AWS destination services (like CloudWatch).
{% endhint %}

## Enable Logs in the Strata Cloud Manager console <a href="#task-ct2_lkd_bhc" id="task-ct2_lkd_bhc"></a>

If you have previously started from [Strata Cloud Manager](https://docs.paloaltonetworks.com/managed-airs-for-aws-aws/getting-started/getting-started-from-the-strata-cloud-manager), you can access the Managed AIRS for AWS page in the Strata Cloud Manager console to enable logs.

### Enable Traffic & Threat Logs for AWS Destinations

You can access the Managed AIRS for AWS page in the Strata Cloud Manager console to enable AWS log destinations.

{% stepper %}
{% step %}
Log in to the SCM Console.
{% endstep %}

{% step %}
Go to **Configurations** > **Managed AIRS for AWS**.
{% endstep %}

{% step %}
Select the **Managed AIRS for AWS** resource.

<figure><img src="../../../.gitbook/assets/scm-log2.png" alt=""></figure>

If you select S3 as the log destination, you can specify the S3 bucket ARN. This step assumes that you have previously created resource-level (bucket) policies to add permissions on the S3 bucket that provides access to the Managed AIRS for AWS account (124755910362)

If you select Cloudwatch Log Group or Kinesis Data FireHose as the log destination, you can specify the name of the resource. This step assumes that you have previously onboarded the AWS account (where these AWS destinations are present) to establish the cross-account IAM permissions to access the Cloudwatch Log Group or Kinesis Data FireHose.
{% endstep %}

{% step %}
Click **Save**.

<figure><img src="../../../.gitbook/assets/scmlogs.png" alt=""></figure>
{% endstep %}
{% endstepper %}
