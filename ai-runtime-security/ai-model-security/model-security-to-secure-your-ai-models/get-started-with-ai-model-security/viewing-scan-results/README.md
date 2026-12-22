---
description: Retrieve and analyze model scan results through the CLI, Strata Cloud Manager, or Strata Logging Service.
source_url: https://docs.paloaltonetworks.com/ai-runtime-security/ai-model-security/model-security-to-secure-your-ai-models/get-started-with-ai-model-security/viewing-scan-results
source_modified: Tue Sep 01 00:57:11 PDT 2026
hidden: true
pan_tags:
  - pan:productcategory/prisma-airs
  - pan:informationtype/ai-supply-chain-security
  - pan:book-type/panw-blue-theme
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

# Viewing Scan Results

<a href="https://docs.paloaltonetworks.com/content/dam/techdocs/en_US/pdf/ai-runtime-security/ai-model-security.pdf" class="button secondary" data-icon="file-pdf">Download PDF</a>

{% columns %}
{% column width="50%" %}
<img src="../../../../.gitbook/assets/integration-gears.svg" alt="" data-size="line"> **Where Can I Use This?**

* Prisma AIRS (AI Model Security)
{% endcolumn %}

{% column width="50%" %}
<img src="../../../../.gitbook/assets/approved-check.svg" alt="" data-size="line"> **What Do I Need?**

<i class="fa-clone">:clone:</i> Prisma AIRS AI Model Security License
{% endcolumn %}
{% endcolumns %}

The `scan` command displays results directly, showing the overall verdict and key findings. For deeper analysis, you can retrieve detailed results using the scan ID.

After a model is scanned, it will either pass or fail the scan based on the security checks performed by AI Model Security. If the model passes the scan, it will be downloaded as usual. If the model fails the scan, it will fail to download and return a 403 error as well as a Universally Unique Identifier (UUID) that can be used to view the scan results.

Scan results are also automatically recorded in Strata Logging Service when it is enabled on your tenant, providing a centralized audit trail for all model security activity without requiring per-scan configuration.

{% tabs %}
{% tab title="Using CLI" %}
Scan provide immediate results with options to retrieve detailed findings later using scan ID, view scan history, and access enhanced analysis through the CLI.

## Retrieving a Specific Scan (CLI/SDK)

After a scan completes, note the scan ID from the output. Retrieve the full results at any time.

**Retrieve Scan Results using CLI**

{% code overflow="wrap" %}
```
model-security get-scan --uuid "87654321-4321-4321-4321-210987654321"
```
{% endcode %}

**Retrieve Scan Results using Python SDK**

{% code overflow="wrap" %}
```
scan_result = client.get_scan(uuid="87654321-4321-4321-4321-210987654321")

print(f"Scan Status: {scan_result.eval_outcome}")
print(f"Model URI: {scan_result.model_uri}")
print(f"Created: {scan_result.created_at}")
```
{% endcode %}

## View Scan Summary (CLI/SDK) <a href="#view-scan-summary-cli-sdk" id="view-scan-summary-cli-sdk"></a>

View a summary of recent scans to track your security assessments.

**View Scan Summary using CLI**

{% code overflow="wrap" %}
```
model-security list-scans \
    --security-group-uuid "12345678-1234-1234-1234-123456789012" \
    --source-types "HUGGING_FACE" \
    --source-types "S3" \
    --eval-outcomes "ALLOWED" \
    --eval-outcomes "BLOCKED" \
    --start-time "2025-01-01 T00:00:00" \
    --end-time "2025-12-31 T23:59:59" \
    --labels-query "env:production AND team:ml-platform" \
    --search-query "sentiment" \
    --sort-order "asc" \
    --limit 50
```
{% endcode %}

**View Scan Summary using Python SDK**

{% code overflow="wrap" %}
```
from datetime import datetime, timezone

scans = client.list_scans(
    security_group_uuid="12345678-1234-1234-1234-123456789012",
    source_types=["HUGGING_FACE", "S3"],
    eval_outcomes=["ALLOWED", "BLOCKED"],
    start_time=datetime(2025, 1, 1, tzinfo=timezone.utc),
    end_time=datetime(2025, 12, 31, 23, 59, 59, tzinfo=timezone.utc),
    labels_query="env:production AND team:ml-platform",
    search_query="sentiment",
    sort_order="asc",
    limit=50
)
```
{% endcode %}

You can also filter scans by source type, evaluation outcome, or time range.

**Filter Scans by source type, evaluation outcome, or time range using CLI**

{% code overflow="wrap" %}
```
model-security list-scans \
    --source-types "HUGGING_FACE" \
    --source-types "S3" \
    --eval-outcomes "ALLOWED" \
    --eval-outcomes "BLOCKED" \
    --start-time "2025-01-01T00:00:00" \
    --end-time "2025-12-31T23:59:59" \
    --limit 50
```
{% endcode %}

**Filter Scans by source type, evaluation outcome, or time range using Python SDK**

{% code overflow="wrap" %}
```
from datetime import datetime, timezone

scans = client.list_scans(
    source_types=["HUGGING_FACE", "S3"],
    eval_outcomes=["ALLOWED", "BLOCKED"],
    start_time=datetime(2025, 1, 1, tzinfo=timezone.utc),
    end_time=datetime(2025, 12, 31, 23, 59, 59, tzinfo=timezone.utc),
    limit=50
  )
```
{% endcode %}
{% endtab %}

{% tab title="Strata Cloud Manager" %}
Scan provide immediate results with options to retrieve detailed findings later using scan ID, view scan history, and access enhanced analysis through the Strata Cloud Manager.

Although the CLI delivers complete results, the AI Model Security web interface provides additional tools for analyzing scan findings.

1. Log in to [Strata Cloud Manager](https://stratacloudmanager.paloaltonetworks.com/).
2. Navigate to the **AI Security** > **AI Model Security** > **Scans**.

   <figure><img src="../../../../.gitbook/assets/scan-main-page.png" alt=""></figure>
3. Locate your scan by ID or filter the scan list. Review detailed findings for each rule evaluation. Export results or share them with your team.

   Following is an example scan result that is **Allowed**. After locating the specific scan, select **Overview** to review the evaluation details.

   <figure><img src="../../../../.gitbook/assets/scan-outcome-allowed.png" alt=""></figure>

   Following is an example scan result that is **Blocked**. After locating the specific scan, select **Overview** to review the evaluation details.

   <figure><img src="../../../../.gitbook/assets/scan-outcome-blocked.png" alt=""></figure>

   Select **Files** to review the complete file structure of the model that was scanned, including file-level violation detail.

   <figure><img src="../../../../.gitbook/assets/scan-file-level-violation-details.png" alt=""></figure>

   Select **JSON** of the specific Scan, to review the details of the scan, its violations (if any), and rule evaluations and get instructions for retrieving that JSON locally.

   <figure><img src="../../../../.gitbook/assets/scan-outcome-blocked-json.png" alt=""></figure>

The Strata Cloud Manager displays rule violations visually, identifies the specific files or model components that caused findings, and offers remediation guidance.
{% endtab %}

{% tab title="Strata Logging Service" %}
Each model scan automatically generates a log entry in Strata Logging Service, capturing the scan outcome, model details, and any security violations found.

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
<thead><tr><th width="153">Field</th><th width="102">Datatype</th><th width="254">Description</th><th width="191">Example</th></tr></thead>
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
<thead><tr><th width="153">Field</th><th width="102">Datatype</th><th width="254">Description</th><th width="191">Example</th></tr></thead>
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
{% endtab %}
{% endtabs %}
