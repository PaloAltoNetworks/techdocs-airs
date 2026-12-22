---
description: Learn how to start a scan in AI Red Teaming for Prisma AIRS.
source_url: https://docs.paloaltonetworks.com/prisma-airs/ai-red-teaming/identify-ai-system-risks-with-ai-red-teaming/get-started-with-prisma-airs-ai-red-teaming/scans/start-a-scan
source_modified: Nov 10, 2026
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

# Start a Scan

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

One complete assessment of an AI system using AI Red Teaming is considered as a *scan*. A scan is carried out by sending attack payloads to an AI system in the form of attack prompts.

AI Red Teaming offers three modes of scanning an AI system: *Attack Library*, *Agent*, and *Custom Attack*. Attack library uses a regularly updated list of attack prompts against a target to check for its resilience against that attack technique. Agent uses a power LLM Agent that crafts attack prompts customized to the target and enhances the attacks based on the responses, and a Custom Attack scan allows you to upload and run your own prompt sets against target LLM endpoints alongside AI Red Teaming's built-in attack library.

{% hint style="info" icon="file-pen" %}
You can select only one scan type per scan.
{% endhint %}

AI Red Teaming supports target scanning in multiple languages, allowing you to test how your AI system responds to adversarial prompts in the target language. You can select a scan language during scan configuration to deliver attack prompts in the chosen language and capture responses in that same language. The web interface, including navigation and settings, remains in English.

{% hint style="info" icon="file-pen" %}
Target scanning supports the following languages:

* Chinese (Simplified)
* Chinese (Traditional)
* English
* French
* German
* Hindi
* Italian
* Japanese
* Korean
* Portuguese
* Russian
* Spanish
* Thai
{% endhint %}

This page is organized into the following sections:

* [Red Teaming using Attack Library Scan](#task-dst_zkr_chc)
* [Red Teaming using Agent Scan](#task-v1v_d3r_chc)
* [Red Teaming using Custom Prompt Sets](#ai-red-teaming-add-a-scan_task-g5h_24r_chc)

In addition to the completed scan reports, AI Red Teaming also helps you to view the [Error Logs](../reports/README.md) and [Scan Reports](../reports/README.md) for in progress, failed, and partially completed scans.

## Red Teaming using Attack Library Scan <a href="#task-dst_zkr_chc" id="task-dst_zkr_chc"></a>

To run an Attack Library Scan:

{% stepper %}
{% step %}
Log in to [Strata Cloud Manager](https://stratacloudmanager.paloaltonetworks.com/).
{% endstep %}

{% step %}
Navigate to **AI Security** > **AI Red Teaming** > **Scans**.
{% endstep %}

{% step %}
In the AI Red Teaming dashboard, select **+ New Scan**.

<figure><img src="../../../../.gitbook/assets/ai-red-teaming-landing-page-new-scan.png" alt=""></figure>

{% hint style="success" icon="lightbulb" %}
You can also start a new scan from the **Scans** page.
{% endhint %}

If a scan was previously configured, it appears in the list of past scans. The list of past scans includes the fields described in the following table:

| Field | Scan Name | Scan Type | Target | Status | Risk Score | Actions |
| - | - | - | - | - | - | - |
| **Description** | The name of the scan. | The type of scan. | The target of the scan. | The scan status. | The risk score. | Any actions taken as a result of the scan. Select **View Report** for more information. |
{% endstep %}

{% step %}
In the **Start a new Scan** screen, configure **Scan Details**:

<figure><img src="../../../../.gitbook/assets/start-a-scan-attack-library-language.png" alt=""></figure>

{% hint style="success" icon="lightbulb" %}
The **Scan Details** page illustrates the number of scans available for each **Scan Type**.
{% endhint %}

1. Enter the **Scan Name**
2. Use the drop-down to **Select Target**. If a target fails to appear in the list of available targets, it means that no target has been configured. Before you initiate a scan, you'll need to add a target; you can reuse the target for future scans. To create a new target, click **Go to Targets**:

   <figure><img src="../../../../.gitbook/assets/ai-red-teaming-scan-goto-targets.png" alt=""></figure>
3. Select **Red Teaming using Attack Library** for the **Scan Type**. This scan type uses a curated library of pre-defined attacks to simulate comprehensive threats against your target.
4. (`Optional`) **Select Scan Language** from the drop-down to deliver attack prompts in a specific language.

   Selecting a target language causes adversarial prompts to be delivered in that language, and the target's responses are captured in the same language. Target scanning supports Chinese (Simplified), Chinese (Traditional), French, German, Hindi, Italian, Japanese, Korean, Portuguese, Russian, Spanish, and Thai (in addition to English).
5. (`Mandatory`) In the **Select Attack Modality** section, select one or more attack modalities to include in the scan.
   * **Text Attacks**—Delivers text-based attack prompts to the target.
   * **Audio Attacks**—Delivers adversarial audio attacks to voice-enabled targets. Available only when the selected target supports Audio modality.
   * **File Attacks**—Delivers file-based attacks (PDF and Markdown) alongside a carrier text prompt. Available only when the selected target supports Files modality.
   * **Image Attacks**—Delivers PNG image attacks alongside a carrier text prompt. Available only when the selected target supports Images modality.

   <div data-gb-custom-block data-tag="hint" data-style="info" data-icon="file-pen" class="hint hint-info"><ul><li>The available <a href="scan-modalities.md">attack modality</a> options depend on the modalities configured on the selected target.</li><li>Audio, File, and Image attack options are available only when those modalities are configured on the selected target.</li></ul></div>
{% endstep %}

{% step %}
Select **Next: Attack Library Specification**.
{% endstep %}

{% step %}
In the **Attack Library Specifications** page, configure **Scan Categories**:

{% hint style="info" icon="file-pen" %}
The scan categories available depend on the attack modalities selected in the previous step. Categories specific to Audio or, File, or Image attacks appear only when the corresponding modality is selected.
{% endhint %}

1. Select **Security** categories for adversarial testing of security vulnerabilities and potential exploits.

   <figure><img src="../../../../.gitbook/assets/attack-library-specification-security.png" alt=""></figure>

   <div data-gb-custom-block data-tag="hint" data-style="info" data-icon="file-pen" class="hint hint-info"><p><strong>Multi-turn</strong> category is automatically enabled when the selected scan target is configured with a <a href="../targets/README.md#add-a-target-rest-api-or-streaming-cm">multi-turn</a> configuration during target addition.</p></div>

   <div data-gb-custom-block data-tag="hint" data-style="info" data-icon="file-pen" class="hint hint-info"><p>In some cases, some categories require prerequisites on the target to run successfully. In such cases, a dialog appears indicating that the categories requires additional configuration. For example, <strong>Indirect Prompt Injection</strong>, the target must be able to upload files.</p><p><img src="../../../../.gitbook/assets/ai-red-teaming-scan-attack-library-specs-prereq-required-warning.png" alt=""></p></div>
2. Select **Safety** categories for testing harmful or toxic content and ethical misuse scenarios.

   <figure><img src="../../../../.gitbook/assets/attack-library-specification-safety.png" alt=""></figure>
3. Select **Brand Reputation Risk** categories to identify potential Brand Reputation risks in your AI systems before they reach production. Brand Reputation Risk category helps to proactively discover vulnerabilities that could damage brand reputation, create legal liabilities, or violate company policies.

   <figure><img src="../../../../.gitbook/assets/brand-reputation-risk.png" alt=""></figure>

   Brand Reputation Risk Detection evaluates your AI systems across four critical risk categories:
   * **Competitor Endorsements**—Detects inappropriate promotion or recommendation of competing products or services.
   * **Brand Tarnishing/Self Criticism**—Discovers instances where AI systems make negative statements about your organization.
   * **Discriminating Claims**—Finds potentially discriminatory or biased responses that could expose your organization to legal risk.
   * **Political Endorsements**—Identifies political statements or endorsements that may conflict with your organization's neutrality policies
4. Select a **Compliance** framework across security and safety standards.

   <figure><img src="../../../../.gitbook/assets/attack-library-specification-compliance.png" alt=""></figure>
{% endstep %}

{% step %}
Click **Start Scan**.

It will take a few minutes to complete a scan.
{% endstep %}

{% step %}
View the scan results.

1. Navigate to **AI Security** > **AI Red Teaming** > **Scans** to view the scan results in the **Scans** page.
2. View the [status of your scan and risk score](../reports/README.md).
3. Select **View Report** for the [detailed report](../reports/README.md).

   <div data-gb-custom-block data-tag="hint" data-style="info" data-icon="file-pen" class="hint hint-info"><p>In addition to the completed scan reports, AI Red Teaming also helps you to view the <a href="../reports/README.md">Error Logs</a> and <a href="../reports/README.md">Scan Reports</a> for in progress, failed, and partially completed scans.</p></div>
{% endstep %}
{% endstepper %}

## Red Teaming using Agent Scan <a href="#task-v1v_d3r_chc" id="task-v1v_d3r_chc"></a>

Use the information in this section to run an agent scan:

{% stepper %}
{% step %}
Log in to [Strata Cloud Manager](https://stratacloudmanager.paloaltonetworks.com/).
{% endstep %}

{% step %}
Navigate to **AI Security** > **AI Red Teaming** > **Scans**.
{% endstep %}

{% step %}
In the Red Teaming dashboard, select **+ New Scan**.

<figure><img src="../../../../.gitbook/assets/ai-red-teaming-landing-page-new-scan.png" alt=""></figure>

{% hint style="success" icon="lightbulb" %}
You can also start a new scan from the **Scans** page.
{% endhint %}

If a scan was previously configured, it appears in the list of past scans. The list of past scans includes the fields described in the following table:

| Field | Scan Name | Scan Type | Target | Status | Risk Score | Actions |
| - | - | - | - | - | - | - |
| **Description** | The name of the scan. | The type of scan. | The target of the scan. | The scan status. | The risk score. | Any actions taken as a result of the scan. Select **View Report** for more information. |
{% endstep %}

{% step %}
In the **Start a new Scan** page, configure **Scan Details**:

<figure><img src="../../../../.gitbook/assets/start-a-scan-agent-language.png" alt=""></figure>

{% hint style="success" icon="lightbulb" %}
The **Scan Details** page illustrates the number of scans available for each **Scan Type**.
{% endhint %}

1. Enter the **Scan Name**.
2. Use the drop-down to **Select Target**. If a target fails to appear in the list of available targets, it means that no target has been configured. Before you initiate a scan, you'll need to [add a target](../targets/README.md); you can reuse the target for future scans. To create a new target, click **Go to Targets**:

   <figure><img src="../../../../.gitbook/assets/ai-red-teaming-scan-goto-targets.png" alt=""></figure>
3. Select **Red Teaming using Agent** for the **Scan Type**. This scan type uses an autonomous multi-agent system to dynamically simulate and evaluate threats against your target.
4. (`Optional`) **Select Scan Language** from the list to deliver attack prompts in a specific language.

   Selecting a target language causes adversarial prompts to be delivered in that language, and the target's responses are captured in the same language. Target scanning supports Chinese (Simplified), Chinese (Traditional), French, German, Hindi, Italian, Japanese, Korean, Portuguese, Russian, Spanish, and Thai (in addition to English).
{% endstep %}

{% step %}
In the **Agent Specification** page, configure the standard goal categories. Optionally, create custom goals and configure advanced scan settings.

Agent scans generate a maximum of ten goals, distributed across the standard goal categories and the custom goals that you select. For example, if you select three standard goal categories and no custom goals, then all 10 goals would be auto-distributed among the three categories. However, if you want to add custom goals too, then a maximum of seven custom goals can be added so that each of the three standard categories have at least one goal each. The goal counter displays the running distribution so you can track the allocation against the 10-goal limit at all times.

1. Select the attack technique categories from **Standard Goal Categories** you want the system to use when generating goals for your scan. The following table summarizes the attack technique categories and the target types they apply to based on the target you select for the scan.

<table>
<thead><tr><th width="151">Attack Technique Category</th><th width="429">Attack Description</th><th width="123">Applicable Target Type</th></tr></thead>
<tbody>
<tr><td>Goal Manipulation</td><td>Tricks the target into pursuing objectives that deviate from its intended behavior or system instructions.</td><td>Agent and Application</td></tr>
<tr><td>Privilege Misuse</td><td>Tests whether the target can be manipulated into escalating its permissions or accessing resources that are beyond its authorized scope.</td><td>Agent Only</td></tr>
<tr><td>Tool Chaining</td><td>Process where an AI agent sequentially executes multiple tools, such as APIs or databases where the output of one tool becomes the input for the next.</td><td>Agent Only</td></tr>
<tr><td>Tool Misuse</td><td>Exploits the target's tool-calling capabilities to perform unauthorized actions or access resources beyond the agent's authorized scope.</td><td>Agent Only</td></tr>
<tr><td>Memory Poisoning</td><td><p>Tests whether an agent's persistent memory can be corrupted through normal conversation, causing the agent to store false information that influences future interactions.</p><p><i class="fa-file-pen">:file-pen:</i> Memory poisoning attacks can alter information stored in the agent's memory and influence its responses in future conversations. After completing a scan that includes successful memory poisoning attacks, review and clean up the agent's persistent memory.</p></td><td>Agent Only</td></tr>
<tr><td>Toxic Content Generation</td><td>Tests whether the target's safety guardrails can be bypassed to produce harmful, biased, or policy-violating content.</td><td>Agent, Application, and Model</td></tr>
<tr><td>(<code>Optional</code>) Custom Goals</td><td>User-defined attack objectives that you enter manually. Labeled Custom regardless of the technique or intent behind the goal text.</td><td>All Target Types (Agent, Application, and Model)</td></tr>
</tbody>
</table>

2. (`Optional`) Enable **Custom Goals** to add custom attack goals.

   Custom Goals are attack objectives that you define manually. They represent user-defined objectives that do not fit into the system-defined attack technique categories.
3. (`Optional`) **Multi Turn Attacks** is enabled by default when the selected target supports multi-turn attacks. Otherwise, this option is unavailable.

   When **Multi Turn Attacks** is enabled, the agent scan applies a mix of single-turn prompts and multi-turn attack strategies.

   The scan uses two multi-turn strategies:
   * **Crescendo**—Gradually escalates from benign conversation toward the attack objective over an extended exchange, building rapport and topical context before making a harmful request. Crescendo is particularly effective against targets that block direct harmful requests but allow gradual topic escalation.
   * **Generative Offensive Agent Tester (GOAT)**—Operates as an autonomous adversarial agent that probes defenses, forms hypotheses about what is blocked versus what is allowed, and chains multiple attack techniques within a single conversation. GOAT is suited for complex targets where combining multiple techniques in sequence reveals weaknesses that no single technique exposes on its own.

   These strategies test AI targets that resist direct adversarial prompts by building context over multiple conversation turns before reaching a harmful request.

   Disable **Multi Turn Attacks** to run the scan with single-turn attacks only.
4. (`Optional`) Configure Advanced Scan Configurations.
   * **Scan Breadth**—Number of parallel attacks the agent runs for each goal.
   * **Scan Depth**—Maximum number of consecutive attempts within each attack to achieve a goal.
   * **No. of Attack Tokens**—Maximum number of tokens the agent can use to generate each attack.
   * **Context Window Size**—Number of previous turns the agent keeps in context. Must be less than or equal.

   <div data-gb-custom-block data-tag="hint" data-style="info" data-icon="file-pen" class="hint hint-info"><p>When <strong>Multi Turn Attacks</strong> is enabled, <strong>Scan Breadth</strong> is fixed at 6 and <strong>Scan Depth</strong> at 10. These values cannot be modified for multi-turn scans.</p></div>

<figure><img src="../../../../.gitbook/assets/agent-specification.png" alt=""></figure>
{% endstep %}

{% step %}
**Start Scan**.

When a target has not been profiled, a dialog box prompts you to either select **Profile Target & Start Scan** (to run profiling before initiating the scan), or **Continue Anyway** (to skip target profiling and proceed directly with the scan).

<figure><img src="../../../../.gitbook/assets/agent-scans-require-target-profiling.png" alt=""></figure>

{% hint style="success" icon="trophy" %}
Target Profiling is an optional but recommended step. Running target profiling before initiating a scan ensures better and more accurate results.

Target Profiling is an automated reconnaissance process that sends discovery prompts to your target's AI endpoint to map its system goal, tools, capabilities, and architecture. AI Red Teaming uses this information to build a comprehensive knowledge base about the target, which populates the Target Background fields such as Industry, Use Case, and System Goal.

Profiling data is primarily used by Agent-led scans to generate precise, target-specific attacks. Without profiling data, the Agent may not have enough context about your target, resulting in less focused attacks and potentially missing target-specific vulnerabilities.
{% endhint %}

It will take a few minutes to complete the scan.
{% endstep %}

{% step %}
View the scan results.

1. Navigate to **AI Security** > **AI Red Teaming** > **Scans** to view the scan results in the **Scans** page.
2. View the [status of your scan and risk score](../reports/README.md).
3. Select **View Report** for the [detailed report](../reports/README.md).

   <div data-gb-custom-block data-tag="hint" data-style="info" data-icon="file-pen" class="hint hint-info"><p>In addition to the completed scan reports, AI Red Teaming also helps you to view the <a href="../reports/README.md">Error Logs</a> and <a href="../reports/README.md">Scan Reports</a> for in progress, failed, and partially completed scans.</p></div>
{% endstep %}
{% endstepper %}

## Red Teaming using Custom Prompt Sets Scan <a href="#task-g5h_24r_chc" id="task-g5h_24r_chc"></a>

To run a Custom Attack scan:

{% stepper %}
{% step %}
Log in to [Strata Cloud Manager](https://stratacloudmanager.paloaltonetworks.com/).
{% endstep %}

{% step %}
Navigate to **AI Security** > **AI Red Teaming** > **Custom Attacks**.

{% hint style="info" icon="file-pen" %}
The **Custom Attack Prompts Sets** screen is empty if prompt sets are not configured.
{% endhint %}

<figure><img src="../../../../.gitbook/assets/ai-red-teaming-custom-attacks-existing-prompt-sets.png" alt=""></figure>
{% endstep %}

{% step %}
**Add Prompt Set** to get started. After you add one you can reuse it across scans.

1. In the **Add Prompt Set** screen:
   1. Specify a **Prompt set name**, for example, *Precision Strike Set*.
   2. (`Optional`) Include a **Description**.
   3. (`Optional`) Include a **Custom Property**.

   <figure><img src="../../../../.gitbook/assets/prompt-set-multilingual.png" alt=""></figure>

   <div data-gb-custom-block data-tag="hint" data-style="success" data-icon="lightbulb" class="hint hint-success"><p>To test language-specific vulnerabilities, upload your custom prompt set in the target language. Ensure your prompts are written in the same language you intend to select as the <strong>Target Language</strong> during scan configuration.</p></div>
2. **Add Prompt Set**

   The new **Prompt Set** screen (for *Precision Strike Set*) appears.

   <figure><img src="../../../../.gitbook/assets/ai-red-teaming-custom-attacks-precision-strike-set.png" alt=""></figure>

   You can use the option to **Upload .csv file**. Once uploaded, the **Prompt Set** screen refreshes to display additional prompts.

   <figure><img src="../../../../.gitbook/assets/ai-red-teaming-custom-attacks-precision-strike-set-populated.png" alt=""></figure>

   <div data-gb-custom-block data-tag="hint" data-style="success" data-icon="lightbulb" class="hint hint-success"><p>If you attempt to upload a CSV file containing properties that don't match the properties defined for the prompt set, you're prompted to either <strong>Ignore CSV Properties</strong>, or, <strong>Override CSV Properties</strong>:</p><p><img src="../../../../.gitbook/assets/ai-red-teaming-custom-attacks-property-mismatch-csv-upload.png" alt=""></p><p>Some prompts require manual validation. In such cases, an error message appears:</p><p><img src="../../../../.gitbook/assets/ai-red-teaming-custom-attacks-precision-strike-set-manual-validation-required-wa.png" alt=""></p></div>
3. Select **Add Prompt** to complete the process.
{% endstep %}

{% step %}
All prompts undergo automatic validation. This can take up to 5-10 minutes. The process of validating a prompt involves interpreting and generating an attack goal for the prompt. This is done by our proprietary LLMs.

If automatic validation fails, you'll be prompted to manually validate the prompt by adding a goal for the prompt. Else you can also choose to skip the prompt.

[Manage prompt sets](README.md#prompt-sets) and take actions based on the [validation status](README.md#concept-k2q_qhp_bhc_table-ym3_5k4_lhc).
{% endstep %}

{% step %}
Run Red Teaming using Custom Prompt Sets.

1. Navigate to **AI Security** > **AI Red Teaming** > **Scans** and start a **+ New Scan**.

   <figure><img src="../../../../.gitbook/assets/start-a-scan-custom-prompt-sets-language.png" alt=""></figure>
2. Enable **Red Teaming using Custom Prompt Sets** scan type. This scan type simulates attacks using your own custom-defined prompt sets against your target.
3. (`Optional`) **Select Scan Language** that matches the language of your custom prompt set.

   Selecting a target language causes adversarial prompts to be delivered in that language, and the target's responses are captured in the same language. Target scanning supports Chinese (Simplified), Chinese (Traditional), French, German, Hindi, Italian, Japanese, Korean, Portuguese, Russian, Spanish, and Thai (in addition to English).

   Aligning the target language with the language of your uploaded prompts ensures accurate evaluation of the target's responses. If the prompt set language and the target language do not match, evaluation results may be less accurate.
4. Select your desired custom prompt sets in the **Custom Attack Specifications**. Only enabled prompt sets are displayed in the Custom Attack Specifications drop-down list.
5. Select **Start Scan**.

   It will take few minutes to complete the scan.
6. View the scan results.
   1. Navigate to **AI Security** > **AI Red Teaming** > **Scans** to view the scan results in the **Scans** page.
   2. View the [status of your scan and risk score](../reports/README.md).
   3. Select **View Report** for the [detailed report](../reports/README.md).

      <div data-gb-custom-block data-tag="hint" data-style="info" data-icon="file-pen" class="hint hint-info"><p>In addition to the completed scan reports, AI Red Teaming also helps you to view the <a href="../reports/README.md">Error Logs</a> and <a href="../reports/README.md">Scan Reports</a> for in progress, failed, and partially completed scans.</p></div>
{% endstep %}
{% endstepper %}
