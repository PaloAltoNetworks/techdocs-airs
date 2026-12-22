---
description: Learn about Managed AIRS for AWS resource monitoring.
source_url: https://docs.paloaltonetworks.com/prisma-airs/ai-runtime-security/managed-ai-runtime-security-for-aws/monitor-your-managed-airs-for-aws-resource
source_modified: Nov 20, 2026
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

# Monitor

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

You can monitor the service's overall health and gain deep insights into traffic and operations using Managed AIRS for AWS logs and metrics.

Managed AIRS for AWS resources are instances of the Cloud NGFW service. To monitor the overall health of the Managed AIRS for AWS service, check the **[Palo Alto Networks status page](https://status.paloaltonetworks.com)**. This page provides region-specific status information and allows you to subscribe to service notifications, ensuring you are aware of any ongoing service events.

## Traffic and Threat Logs

Managed AIRS for AWS publishes a variety of logs to help you monitor traffic and threats for analysis and compliance. These [traffic and threat logs](https://docs.paloaltonetworks.com/cloud-ngfw-aws/administration/monitor-your-cloud-ngfw-resource/configure-logging-for-the-managed-airs-for-aws-on-aws) provide detailed information about network sessions passing through your Managed AIRS for AWS resource. Analyze permitted and denied traffic, inspect source/destination IP addresses, URLs, port numbers, and protocols. This data is crucial for understanding traffic patterns, identifying potential security threats, and troubleshooting connectivity issues. These can be streamed to other AWS services for analysis and alarming.

* **Destinations:**
  * **Amazon CloudWatch:** Stream logs for real-time monitoring and analysis.
  * **Amazon S3 bucket:** Store logs for long-term retention and further investigation.
  * **Amazon Kinesis Firehose:** Stream logs to third-party providers for integration with external analytic platforms.
  * **Strata Logging Service:** Stream logs to Palo Alto Networks Strata Logging Service for real-time monitoring and advanced analysis.
* **Viewing Logs:**
  * **AWS:** Use the AWS Cloudwatch console.
  * **Palo Alto Networks:** Use the Strata Cloud Management (SCM) log viewer.

## Performance and Health Metrics

Managed AIRS for AWS publishes a variety of metrics to help you monitor resource health, performance, and traffic usage. These resources assess the overall health of your Managed AIRS for AWS resources, identify performance bottlenecks, and detect anomalies.

* **Destination:** Managed AIRS for AWS publishes [custom metrics](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/publishingMetrics.html) to [AWS CloudWatch](http://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/WhatIsCloudWatch.html).

* **Monitoring:** Managed AIRS for AWS streams these metrics to a CloudWatch namespace in your AWS account. You can use these metrics to access historical performance data. You can also set **alarms** that monitor specific thresholds and send notifications when these thresholds are reached.

## Audit Logs

[Audit logs](https://docs.paloaltonetworks.com/cloud-ngfw-aws/administration/monitor-your-managed-airs-for-aws-resource/enable-audit-logging-on-managed-airs-for-aws) track user and API activity within your Managed AIRS for AWS tenant. These logs help you audit operations related to firewall resources, such as creating, updating, or deleting rules and policies. Reviewing these logs helps maintain a historical record of configuration changes and ensures compliance with security requirements.

* **Destination:** Managed AIRS for AWS streams audit logs to **Amazon CloudWatch** tracking all tenant activity.
* **Viewing Logs:** Use the AWS Cloudwatch console.
