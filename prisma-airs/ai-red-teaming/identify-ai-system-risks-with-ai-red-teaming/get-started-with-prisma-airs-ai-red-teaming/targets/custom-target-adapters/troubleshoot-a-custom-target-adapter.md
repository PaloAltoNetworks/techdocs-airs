---
description: Diagnose and resolve common issues with custom target adapters using the Validate run output, scan results, and adapter sidecar logs.
source_url: https://docs.paloaltonetworks.com/prisma-airs/ai-red-teaming/identify-ai-system-risks-with-ai-red-teaming/get-started-with-prisma-airs-ai-red-teaming/targets/custom-target-adapters/troubleshoot-a-custom-target-adapter
source_modified: Tue Nov 10 21:23:04 PST 2026
pan_tags:
  - pan:productcategory/prisma-airs
  - pan:informationtype/ai-red-teaming
  - pan:book-type/panw-blue-theme
  - pan:book-name/prisma-airs-ai-red-teaming
tags:
  - productcategory-prisma-airs
  - informationtype-ai-red-teaming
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

# Troubleshoot a Custom Target Adapter

<a href="https://docs.paloaltonetworks.com/content/dam/techdocs/en_US/pdf/prisma-airs/ai-red-teaming.pdf" class="button secondary" data-icon="file-pdf">Download PDF</a>

{% columns %}
{% column width="50%" %}
<img src="../../../../../.gitbook/assets/integration-gears.svg" alt="" data-size="line"> **Where Can I Use This?**

* Prisma AIRS (AI Red Teaming)
{% endcolumn %}

{% column width="50%" %}
<img src="../../../../../.gitbook/assets/approved-check.svg" alt="" data-size="line"> **What Do I Need?**

<i class="fa-clone">:clone:</i> AI Red Teaming License

<i class="fa-clone">:clone:</i> [Network Channel client](../../network-channels/README.md) v1.4.0 or later

<i class="fa-clone">:clone:</i> [Adapter sidecar enabled](set-up-prerequisites-for-custom-target-adapters.md)
{% endcolumn %}
{% endcolumns %}

Select **Validate** in the adapter editor (**AI Red Teaming** > **Custom Adapters** > **Create Adapter**) to view your script's `print()` output while iterating. For scan issues, check the adapter sidecar container logs on your cluster.

The following table lists common symptoms, their causes, and the steps to resolve them.

<table>
<thead><tr><th width="192">Symptom</th><th width="191">Cause</th><th width="383">Action</th></tr></thead>
<tbody>
<tr><td>Validation fails with "must define <code>call_target</code> or both <code>pre_process</code> and <code>post_process</code>".</td><td>The script does not implement a complete function pattern.</td><td><p>Define either <a href="adapter-contract/adapter-contract-functions.md#post_processcontext-raw_response"><code>call_target()</code></a> or the <a href="adapter-contract/adapter-contract-functions.md"><code>pre_process()</code></a>/<a href="adapter-contract/adapter-contract-functions.md#pre_processcontext-inference_input"><code>post_process()</code></a> pair. Do not define only one of the pre/post pair. If both patterns exist in the same script, <a href="adapter-contract/adapter-contract-functions.md#post_processcontext-raw_response"><code>call_target()</code></a> takes precedence and the pre/post functions are not called.</p></td></tr>
<tr><td>Scan results show <code>adapter_error</code>.</td><td>The script contains an unhandled exception or a function returns the wrong type.</td><td><p>Run <strong>Validate Adapter</strong> in the <a href="test-and-validate-a-custom-target-adapter.md">adapter editor</a> and inspect the traceback and stdout output. Ensure each function returns the correct <a href="adapter-contract/adapter-contract-return-types.md"><code>*Result</code></a>: <code>PreProcessResult</code>, <code>PostProcessResult</code>, <code>CallTargetResult</code>, <code>AuthResult</code>, or <code>SessionPreProcessResult</code>.</p></td></tr>
<tr><td>Authentication failures repeat.</td><td><code>authenticate()</code> returns a bad or short-lived token, or the target rejects it.</td><td><ul><li>Confirm that the values in <a href="adapter-contract/adapter-contract-input-parameters.md"><code>context.secrets</code></a> are correct for this adapter or the target's overrides.</li><li>Set a realistic <code>ttl</code> in <a href="adapter-contract/adapter-contract-return-types.md#calltargetresult"><code>AuthResult</code></a>, slightly less than the token's actual expiry, to account for clock skew.</li><li>Signal <a href="adapter-contract/adapter-contract-error-signals.md"><code>raise_auth_error</code></a> on 401 responses so AI Red Teaming triggers re-authentication.</li></ul></td></tr>
<tr><td>Adapter shows as "<em>unreachable</em>" or Network Channel errors appear.</td><td>The adapter sidecar is not enabled or the Network Channel client version is outdated or offline.</td><td><ul><li>Confirm that <a href="set-up-prerequisites-for-custom-target-adapters.md"><code>adapterSidecar.enabled: true</code></a> is set in your chart values and the pod has restarted with the sidecar container running.</li><li>Verify that the <a href="../../network-channels/README.md">Network Channel</a> client is running v1.4.0 or later. Upgrade the chart if it is older.</li><li>Check the <a href="../../network-channels/README.md">Network Channel</a> status in AI Red Teaming to confirm it is online.</li></ul></td></tr>
<tr><td>The reply in scan results is blank.</td><td>The <code>output</code> is not extracted correctly.</td><td><p>Add <code>print(raw_response.json_body)</code> inside <code>post_process()</code> and run <strong>Validate Target</strong> to inspect the response structure. Correct the extraction path to match the key your target returns.</p></td></tr>
<tr><td>A required library is unavailable.</td><td>The adapter runtime bundles only the Python standard library, <code>httpx</code>, and <code>websockets</code>.</td><td><p>Use <a href="adapter-contract/adapter-contract-input-parameters.md"><code>context.http</code></a> and the standard library where possible, or contact AI Red Teaming to request the package.</p></td></tr>
</tbody>
</table>
