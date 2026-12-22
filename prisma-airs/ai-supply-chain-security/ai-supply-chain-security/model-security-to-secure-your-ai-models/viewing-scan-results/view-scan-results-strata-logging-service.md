---
description: Each model scan automatically generates a log entry in Strata Logging Service, capturing the scan outcome, model details, and security violations.
source_url: https://docs.paloaltonetworks.com/prisma-airs/ai-supply-chain-security/ai-supply-chain-security/model-security-to-secure-your-ai-models/viewing-scan-results/view-scan-results-strata-logging-service
source_modified: Thu Nov 19 23:57:39 PST 2026
hidden: true
pan_tags:
  - pan:productcategory/prisma-airs
  - pan:informationtype/ai-supply-chain-security
  - pan:book-type/panw-blue-theme
  - pan:book-name/prisma-airs-ai-supply-chain-security
tags:
  - productcategory-prisma-airs
  - informationtype-ai-supply-chain-security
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

# Strata Logging Service

<a href="https://docs.paloaltonetworks.com/content/dam/techdocs/en_US/pdf/prisma-airs/ai-supply-chain-security.pdf" class="button secondary" data-icon="file-pdf">Download PDF</a>

Each time AI Model Security scans a model, the result is recorded as a log entry in your tenant's Strata™ Logging Service, capturing the verdict, model details, and any security violations found.

{% hint style="info" icon="file-pen" %}
No configuration is required within Model Security. Entries appear automatically once Strata Logging Service is active on your tenant.
{% endhint %}

To get started, [enable Strata Logging Service](../../../../../strata-logging-service/README.md) on your tenant. Once active, model security scan entries appear in the [Log Viewer](https://docs.paloaltonetworks.com/strata-logging-service/administration/view-logs/retrieve-logs) alongside your other security logs, where you can search, filter, and export scan activity for monitoring, investigation, and compliance.

## Scan Log Fields <a href="#scan-log-fields" id="scan-log-fields"></a>

{% hint style="info" icon="file-pen" %}
`scan_uuid` is the only required field; all others are optional. Enum fields include both a numeric ID and a text label. Use the text label when filtering or displaying results.
{% endhint %}

The following fields are logged for each model scan.

<table>
<thead><tr><th width="168">Field</th><th width="112">Datatype</th><th width="278">Description</th><th width="208">Example</th></tr></thead>
<tbody>
<tr><td><code>scan_uuid</code></td><td>String</td><td>Unique ID of the scan; use it to correlate with the scan's API record.</td><td><code>57d86937-1ba6-4637-b303-87798f555d09</code></td></tr>
<tr><td><code>time_started</code></td><td>String</td><td>Timestamp of when the scan started, in UTC using ISO-8601 format.</td><td><code>2026-05-07T14:29:58.000Z</code></td></tr>
<tr><td><code>created_by</code></td><td>String</td><td>ID of the user or service account that initiated the scan.</td><td><code>9b2e1f44-3c7a-4d61-8a0e-2f5c1d9e7b10</code></td></tr>
<tr><td><code>scan_origin</code></td><td>Enum</td><td>Channel used to trigger the scan: SDK (<code>MODEL_SECURITY_SDK</code>), REST API (<code>MODEL_SECURITY_API</code>), or web interface (<code>MODEL_SECURITY_FRONTEND</code>).</td><td><code>MODEL_SECURITY_SDK</code></td></tr>
<tr><td><code>source_type</code></td><td>Enum</td><td>Storage backend the model was pulled from: <code>HUGGING_FACE</code>, <code>S3</code>, <code>GCS</code>, <code>AZURE</code>, <code>LOCAL</code>, <code>ARTIFACTORY</code>, <code>GITLAB</code>.</td><td><code>HUGGING_FACE</code></td></tr>
<tr><td><code>eval_outcome</code></td><td>Enum</td><td><p>Security policy outcome for the scan:</p><ul><li><code>ALLOWED</code> — the model passed all rules and is permitted for use.</li><li><code>BLOCKED</code> — the model violated one or more rules and is not permitted.</li><li><code>ERROR</code> — the scan did not complete successfully and no verdict was reached.</li></ul></td><td><code>BLOCKED</code></td></tr>
<tr><td><code>error_code</code></td><td>Enum</td><td>Set only when a scan does not complete successfully: <code>RESOURCE_NOT_FOUND</code>, <code>INTERNAL_ERROR</code>, <code>SCAN_DATA_PENDING</code>. Not set when the scan completes successfully.</td><td><code>INTERNAL_ERROR</code></td></tr>
<tr><td><code>error_message</code></td><td>String</td><td>Plain-language error detail returned when a scan does not complete successfully.</td><td>Model file not found at source</td></tr>
<tr><td><code>total_files_scanned</code></td><td>Integer</td><td>Total number of model files evaluated during the scan.</td><td>12</td></tr>
<tr><td><code>total_files_skipped</code></td><td>Integer</td><td>Total number of model files skipped during the scan.</td><td>1</td></tr>
<tr><td><code>enabled_rule_count</code></td><td>Integer</td><td>Number of security rules active and applied during this scan.</td><td>8</td></tr>
<tr><td><code>rule_passed_count</code></td><td>Integer</td><td>Number of security rules the model complied with during the scan.</td><td>7</td></tr>
<tr><td><code>rule_failed_count</code></td><td>Integer</td><td>Number of security rules the model did not comply with during the scan.</td><td>1</td></tr>
<tr><td><code>violation_count</code></td><td>Integer</td><td>Total number of security violations detected during the scan.</td><td>2</td></tr>
<tr><td><code>security_group_name</code></td><td>String</td><td>Name of the security group applied to this scan.</td><td><code>production-models-sg</code></td></tr>
<tr><td><code>security_group_uuid</code></td><td>String</td><td>Unique ID of the security group applied to this scan.</td><td><code>a1b2c3d4-5678-90ab-cdef-1234567890ab</code></td></tr>
<tr><td><code>labels</code></td><td>String</td><td>User-defined labels on the scan, as a JSON string.</td><td><code>{"team":"ml-platform","env":"prod"}</code></td></tr>
<tr><td><code>scanner_version</code></td><td>String</td><td>Version of the model scanning engine.</td><td>1.0.0</td></tr>
<tr><td><code>sdk_version</code></td><td>String</td><td>Version of the client SDK that started the scan.</td><td>0.9.2</td></tr>
<tr><td><code>model_uri</code></td><td>String</td><td>Full URI of the scanned model, including the storage backend prefix.</td><td><code>hf://meta-llama/Llama-2-7b</code></td></tr>
<tr><td><code>model_name</code></td><td>String</td><td>Name of the scanned model.</td><td>meta-llama or Llama-2-7b</td></tr>
<tr><td><code>model_version</code></td><td>String</td><td>Revision or version identifier of the scanned model.</td><td>main</td></tr>
<tr><td><code>model_author</code></td><td>String</td><td>Author or organization that published the model.</td><td>meta-llama</td></tr>
<tr><td><code>model_formats</code></td><td>List&lt;String&gt;</td><td>File formats identified in the scanned model.</td><td><code>["pickle","safetensors"]</code></td></tr>
<tr><td><code>violations</code></td><td>List&lt;ViolationItem&gt;</td><td>One entry for each security violation found during the scan. Not present when the scan passes without violations.Each object uses the <a href="#scan-log-fields">Violation Log Fields</a> schema.</td><td><a href="#scan-log-fields">Violation Log Fields</a></td></tr>
</tbody>
</table>

## Violation Log Fields

The `violations` field in the scan log contains an array of violation objects. The following fields describe each violation.

<table>
<thead><tr><th width="168">Field</th><th width="112">Datatype</th><th width="278">Description</th><th width="208">Example</th></tr></thead>
<tbody>
<tr><td><code>rule_name</code></td><td>String</td><td>Name of the rule that was violated.</td><td>No unsafe pickle operators</td></tr>
<tr><td><code>threat</code></td><td>Enum</td><td>Threat category code, PAIT taxonomy.</td><td><code>PAIT-PKL-100</code></td></tr>
<tr><td><code>threat_description</code></td><td>String</td><td>Plain-language description of the threat category.</td><td>Pickle model arbitrary code execution at load time</td></tr>
<tr><td><code>rule_instance_state</code></td><td>Enum</td><td>Whether the rule blocks or only warns: <code>DISABLED</code>, <code>ALLOWING</code>, <code>BLOCKING</code>.</td><td><code>BLOCKING</code></td></tr>
<tr><td><code>description</code></td><td>String</td><td>Plain-language details of the specific violation instance.</td><td><em>model.pkl</em> uses operator '<em>exec</em>' which is unsafe.</td></tr>
<tr><td><code>file_path</code></td><td>String</td><td>Path to the file containing the violation. Not set for violations that apply to the model as a whole.</td><td><code>model.pkl</code></td></tr>
<tr><td><code>operator</code></td><td>String</td><td>The unsafe operator or callable detected.</td><td><code>exec</code></td></tr>
<tr><td><code>module</code></td><td>String</td><td>Module or framework associated with the violation.</td><td><code>pickle</code></td></tr>
<tr><td><code>violation_uuid</code></td><td>String</td><td>Unique ID of the violation.</td><td><code>b1d4e2a0-1111-4c22-9a33-aaaa11112222</code></td></tr>
</tbody>
</table>
