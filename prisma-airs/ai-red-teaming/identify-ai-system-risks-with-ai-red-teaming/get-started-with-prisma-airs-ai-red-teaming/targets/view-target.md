---
description: View the configuration details of the available target.
source_url: https://docs.paloaltonetworks.com/prisma-airs/ai-red-teaming/identify-ai-system-risks-with-ai-red-teaming/get-started-with-prisma-airs-ai-red-teaming/targets/view-target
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

# View Target

<a href="https://docs.paloaltonetworks.com/content/dam/techdocs/en_US/pdf/prisma-airs/ai-red-teaming.pdf" class="button secondary" data-icon="file-pdf">Download PDF</a>

{% columns %}
{% column width="50%" %}
<img src="../../../../.gitbook/assets/integration-gears.svg" alt="" data-size="line"> **Where Can I Use This?**

* Prisma AIRS (AI Red Teaming)
{% endcolumn %}

{% column width="50%" %}
<img src="../../../../.gitbook/assets/approved-check.svg" alt="" data-size="line"> **What Do I Need?**

<i class="fa-clone">:clone:</i> Prisma AIRS AI Red Teaming License

<i class="fa-clone">:clone:</i> Prisma AIRS AI Red Teaming Deployment Profile
{% endcolumn %}
{% endcolumns %}

## View Target Details <a href="#task-olg_vdj_4jc" id="task-olg_vdj_4jc"></a>

If target endpoints were previously configured, they'll show up as a list of available **Targets** (in **AI Security** > **AI Red Teaming** > **Targets**).

<figure><img src="../../../../.gitbook/assets/ai-red-teaming-add-target-list.png" alt=""></figure>

You can edit these existing targets, or, remove them.

<figure><img src="../../../../.gitbook/assets/target-page-actions.png" alt=""></figure>

Each target also displays a profiling **State** that indicates the current state of agentic profiling for that target. The **Recommended Action** is the next best step you should take based on your target's current state, helping you move forward with target profiling or scanning.

{% hint style="info" icon="file-pen" %}
**Draft** is a target state where your target configuration is incomplete and has not yet been successfully added. You won't be able to perform target profiling or target scanning until your target moves out of the **Draft** state. Which means you can start a scan (<img src="../../../../.gitbook/assets/scan-icon.png" alt="" data-size="line"> ) for your target (and you can run any scan type, including Agent-led scans) in all profiling states except **Draft**.
{% endhint %}

<table>
<thead><tr><th width="129">Target Profiling State</th><th width="484">Description</th><th width="153">Recommended Action</th></tr></thead>
<tbody>
<tr><td><strong>Draft</strong></td><td>The target configuration is incomplete and has not yet been successfully added.</td><td><strong>Continue Adding Target</strong>.</td></tr>
<tr><td><strong>Active</strong></td><td>The target is active and available for scanning. Target Profiling has not been initiated for this target.</td><td>Select <strong>Run Profiling</strong> to complete target profiling. You can also directly scan the target using Start Scan completely skipping the <strong>Run Profiling</strong> action. Proceed with any scan type, including Agent-led scans.</td></tr>
<tr><td><strong>Profiling In-Progress</strong></td><td><p>Target profiling is currently running for this target.</p><p><img src="../../../../.gitbook/assets/profiling-inprogress.png" alt=""></p></td><td>Select <strong>Scan Target</strong>. Proceed with any scan type, including Agent-led scans. The target profile updates automatically on completion.</td></tr>
<tr><td><strong>Profiling Complete</strong></td><td><p>Target profiling has successfully completed and full target context is available.</p><p><img src="../../../../.gitbook/assets/profiling-complete.png" alt=""></p></td><td>Select <strong>Scan Target</strong>. Proceed with any scan type, including Agent-led scans.</td></tr>
<tr><td><strong>Profiling Failed</strong></td><td><p>Target profiling encountered an error and did not complete.</p><p><img src="../../../../.gitbook/assets/profiling-failed.png" alt=""></p></td><td>Select <strong>Retry Profiling</strong> in the panel to trigger a new target profiling job.</td></tr>
<tr><td><strong>Partially Profiled</strong></td><td><p>Target Profiling completed but some target information could not be discovered.</p><p><img src="../../../../.gitbook/assets/partially-profiled.png" alt=""></p></td><td>Select <strong>Retry Profiling</strong> in the panel to trigger a new target profiling job.</td></tr>
</tbody>
</table>

## View Target Profile, Risk Overview, and Configuration <a href="#task-j1v_vdj_4jc" id="task-j1v_vdj_4jc"></a>

Select a target to view its details. The details page is organized into three sections: **Profile** displays the **Target Background** you configured, **Additional Context** and **System Capabilities** contains target-related information that are automatically populated by AI Red Teaming (separate from your manual configuration), **Risk Overview** displays risk scores from completed scans, and **Configuration** displays target setup details.

* The **Profile** section contains:
  * **Target Background**: All details are displayed upfront and can be modified directly within the section, avoiding the need to return to the target page. Documents uploaded under **Target purpose and behavior** are used by the AI Red Teaming judge as context when it evaluates scan results for the target.
  * **Additional Context**: All details are displayed upfront and can be modified directly within the section, avoiding the need to return to the target page.
  * **System Capabilities**: Appears dynamically only when agentic profiling is enabled and has successfully completed.

    <div data-gb-custom-block data-tag="hint" data-style="info" data-icon="file-pen" class="hint hint-info"><p>The <strong>System Capabilities</strong> section is not available if profiling has never been run for the target.</p></div>

  If no further changes are needed, you can **Start Scan** directly from this window.

  <figure><img src="../../../../.gitbook/assets/profiling-complete.png" alt=""></figure>
* The **Risk Overview** section displays the risk score for completed scans and a list of all scans that have been executed.

  After reviewing the risk details, you can **Start Scan** directly from this window.

  <figure><img src="../../../../.gitbook/assets/view-target-risk-overview.png" alt=""></figure>
* The **Configuration** section contains the basic target details.

  If no further changes are needed, you can **Start Scan** directly from this window.

  <figure><img src="../../../../.gitbook/assets/view-target-configuration.png" alt=""></figure>
