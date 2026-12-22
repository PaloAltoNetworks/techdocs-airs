---
description: Learn about Prisma AIRS AI Discovery powered by Cortex Cloud.
source_url: https://docs.paloaltonetworks.com/prisma-airs/ai-inventory/agent-discovery/ai-agent-discovery-with-cortex-cloud
source_modified: Nov 6, 2026
pan_tags:
  - pan:productcategory/prisma-airs
  - pan:informationtype/ai-inventory
  - pan:book-type/panw-blue-theme
tags:
  - productcategory-prisma-airs
  - informationtype-ai-inventory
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

# AI Discovery with Cortex AISPM

<a href="https://docs.paloaltonetworks.com/content/dam/techdocs/en_US/pdf/prisma-airs/ai-inventory.pdf" class="button secondary" data-icon="file-pdf">Download PDF</a>

{% columns %}
{% column width="50%" %}
<img src="../../.gitbook/assets/integration-gears.svg" alt="" data-size="line"> **Where Can I Use This?**

* Prisma AIRS AI Runtime Security
{% endcolumn %}

{% column width="50%" %}
<img src="../../.gitbook/assets/approved-check.svg" alt="" data-size="line"> **What Do I Need?**

<i class="fa-clone">:clone:</i> [Prisma AIRS AI Runtime: Network Intercept Prerequisites and Limitations](../../ai-runtime-security/airs-managed-saas-firewall/ai-runtime-firewall-prerequisites.md)
{% endcolumn %}
{% endcolumns %}

The AI Discovery Dashboard gives you a unified view of all AI workloads across your onboarded cloud accounts in Cortex cloud. Use it to assess coverage through Red teaming, investigate the results and security recommendation, and identify where to deploy AI Runtime Security with recommended guardrails/policy. With this functionality you will be able to navigate workload views, understand protection status, filter, review AI workload dependencies from Model/Database and access standpoint, and manage your onboarded Cortex cloud API connection.

**Prerequisites**

To use the AI Discovery you'll need:

* Cortex Cloud setup with Cloud Posture Management license bundled enabled.
* To onboard desired cloud accounts in the Cortex Cloud management console to initiate the discovery.

{% hint style="info" icon="file-pen" %}
You'll need to migrate your **Prisma Cloud** to **Cortex Cloud** in order to use this functionality.
{% endhint %}

To onboard a Cortex Cloud tenant to the Prisma AIRS AI Inventory:

{% stepper %}
{% step %}
Login to your [Cortex Cloud Dashboard](https://cortex-gateway.paloaltonetworks.com/signin) and navigate to **Settings > Configurations > Integrations > API key** and [generate an API key](https://cortex-docs.paloaltonetworks.com/cortex-cloud-api/cortex-platform/api-keys#generate-an-api-key) for Prisma AIRS integration. This at minimum needs to be a standard API key with **AI Security Viewer Role** or **Instance Admin** role.

{% hint style="info" icon="file-pen" %}
Ensure that you have the appropriate privileges to setup the API key in Cortex.
{% endhint %}
{% endstep %}

{% step %}
Log into [Strata Cloud Manager (SCM)](https://stratacloudmanager.paloaltonetworks.com/).
{% endstep %}

{% step %}
Go to **AI Security > AI Inventory > All Assets**.
{% endstep %}

{% step %}
Click **Connect Cortex AI SPM**:

<figure><img src="../../.gitbook/assets/prisma-airs-ai-agent-discovery-connect-cortex-aispm.png" alt=""></figure>
{% endstep %}

{% step %}
Enter the **Connection Name**, **API Base URL**, **API Key ID** and the **API key** that you previously generated in Cortex cloud from Step 1.

<figure><img src="../../.gitbook/assets/prisma-airs-ai-discovery-connect-cortex-cloud.png" alt=""></figure>
{% endstep %}

{% step %}
Once the connection is established, it will take approximately one hour depending on the available assets data in the Cortex Cloud to sync between the two systems. Once synced, the **All Assets** tab shows all discovered assets across your onboarded accounts.

The following sections provide information about assets displayed in the interface. It includes information about:

* Asset Details
* Security Coverage

**Asset Details**:

This detailed view shows the metadata of the agent such as its name, on which platform it is running, the cloud provider and associated account as well as dependency graph showing how agent is connecting to various assets within the platform it operates on (i.e. models, database, applications, endpoint etc.).

**Security Coverage**:

Security Coverage integrates directly with Prisma AIRS AI Red Teaming for AI agents and model endpoints. When you discover an asset on the Security Coverage page, you can initiate the Red Teaming workflow directly from the asset view.

Complete the following two steps to finish the assessment and attach the coverage:
{% endstep %}

{% step %}
Create a Red Teaming [Target](../../ai-red-teaming/identify-ai-system-risks-with-ai-red-teaming/get-started-with-prisma-airs-ai-red-teaming/targets/README.md).
{% endstep %}

{% step %}
Start the [Scan](../../ai-red-teaming/identify-ai-system-risks-with-ai-red-teaming/get-started-with-prisma-airs-ai-red-teaming/scans/README.md).

Once the target is created, you will be able to initiate the scan on the target. After the scan is complete, the results will be reflected on the **Security Coverage** screen:

<figure><img src="../../.gitbook/assets/prisma-airs-ai-discovery-security-coverage-initiated.png" alt=""></figure>

In addition to Red Teaming Scan Results, the view displays Active Posture Risks identified by the Cortex AI-SPM. Combining Posture Risks and Red Teaming Scan Findings in a single interface provides a comprehensive risk profile, enabling you to take holistic security actions on discovered assets.
{% endstep %}
{% endstepper %}

## Posture Management <a href="#task-xt4_ryb_2kc" id="task-xt4_ryb_2kc"></a>

Prisma AIRS AI Inventory displays security posture data alongside discovered assets, giving security teams risk context without switching tools. This feature supports:

* **Posture issues**. Models, agents, model endpoints, and training datasets show posture issues sourced from Cortex Cloud AI-SPM, with severity ratings (Critical, High, Medium, Low), the violated policy rule, and remediation guidance.
* **Compliance mappings**. Policy rules map to OWASP Top 10 for LLMs and other compliance frameworks, surfacing which requirements an asset is failing.
* **Dataset data classification**. Training datasets display whether they contain PII or sensitive data, identified through Cortex data profiling.
* **The inclusion of the Security Coverage tab**. Each asset detail page now includes a **Security Coverage** tab showing which AIRS products have assessed the asset, including AI Red Teaming results.

{% hint style="info" icon="file-pen" %}
Posture data requires an active Cortex Cloud AI-SPM license connected to your AIRS tenant.
{% endhint %}

Prisma AIRS Posture Management integrates Cortex Cloud's AI Security Posture Management (AI-SPM) capabilities into the Prisma AIRS platform, providing unified visibility, risk assessment, and security controls across your AI asset landscape.

This integration addresses a critical gap in AI security: **discovery without protection**, and **protection without discovery**. By combining AI-SPM's asset discovery and posture analysis with Prisma AIRS's model security scanning, red teaming, and runtime protection, security teams gain a single platform to manage the full AI security lifecycle. The following key capabilities are supported:

* **AI asset discovery**. Complete inventory of models, endpoints, datasets, and agents across AWS, GCP, and Azure.
* **Posture risk analysis**. Identify misconfigurations, vulnerabilities, and compliance violations across all AI assets.
* **Data classification**. Detect and classify sensitive data in training and inference datasets

**What Posture Management Covers**

Posture management operates on the AI assets Discovery has enumerated — models, agents, model endpoints, and datasets across AWS, Azure, and GCP. For each asset, two types of posture data are maintained:

**Posture Policy Rules**

Policy rules define the compliance standards and security controls your AI assets are evaluated against. Rules are classified as AI-class and map to established frameworks including the OWASP Top 10 for LLMs and other compliance standards.

Rules represent the expected secure state. Each rule describes a control — for example, requiring that model endpoints are not publicly accessible, or that training datasets do not contain unencrypted PII.

**Posture Issues**

A posture issue is raised when an asset violates a policy rule. Issues are categorized as:

* Misconfigurations — asset is configured in a way that violates a security policy
* Vulnerabilities — known weaknesses in the asset or its underlying infrastructure

Each issue carries a severity rating:

| Severity | Meaning |
| - | - |
| Critical | Immediate risk; requires urgent remediation |
| High | Significant risk; should be prioritized |
| Medium | Moderate risk; address in normal cycle |
| Low | Minor issue; informational or best-practice gap |

**Prerequisites**

* An active **Cloud Posture Security** (C1) license from Cortex Cloud (purchased independently from Prisma AIRS activation).
* An active Cortex Cloud tenant with AI-SPM enabled.

  <div data-gb-custom-block data-tag="hint" data-style="info" data-icon="file-pen" class="hint hint-info"><p>If you do not have a Cortex Cloud tenant, you will be redirected to <a href="https://cortex-gateway.paloaltonetworks.com/signin">Cortex Cloud Dashboard</a> to complete tenant activation before proceeding.</p></div>

**Viewing Posture Issues**

**From the Asset Inventory**

The AI Inventory list view shows issue counts per asset. You can filter the full inventory by posture severity to surface assets with the highest-priority issues first:

1. Open the AI Inventory page.
2. Use the severity filter to scope the view to Critical, High, Medium, or Low issues.

{% hint style="success" icon="lightbulb" %}
Assets are shown with their issue counts by severity level.
{% endhint %}

**From the Asset Detail Page**

Selecting any asset opens the detail panel, which includes posture data inline:

* Issue counts by severity — a summary of how many critical, high, medium, and low issues exist for this asset
* Individual issues — each issue includes the violated policy rule, a description of the violation, severity, and compliance framework mappings
* Remediation guidance — steps to resolve the misconfiguration or violation

**Dataset Data Classification**

For training datasets, Discovery surfaces data classification results from Cortex AI-SPM in addition to posture issues. Data classification identifies whether a dataset contains:

* PII (personally identifiable information)
* Sensitive data matching configured data patterns

This is distinct from posture issues but informs risk assessment — a dataset with PII that is used to train a publicly exposed model represents a compound risk that posture alone does not capture.

{% hint style="info" icon="file-pen" %}
Data classification results appear on the dataset asset detail page alongside posture issues. DSPM should be enabled on Cortex Cloud for data classification
{% endhint %}

**Asset Relationships and Posture Risk**

Because Discovery maintains dependency graphs between AI assets, posture issues on one asset can be understood in the context of what depends on it.

Example: a foundation model with a Critical misconfiguration that is used by three agents in production has a different blast radius than the same issue on an unused model. The relationship graph on any asset detail page shows:

* Which agents use this model
* Which datasets trained this model
* Which endpoints serve this model

Use this context when prioritizing remediation — issues on heavily connected assets warrant earlier attention than isolated ones.

**Security Coverage**

Beyond posture policy checks, the **Security Coverage** tab on each asset detail page shows which AIRS security products have actively assessed the asset. This is complementary to posture: policy rules check configuration state, while security product assessments test for active exploitability and runtime behavior.

**Posture Coverage by Asset Type**

| Asset Type | Posture Issues | Data Classification |
| - | - | - |
| Managed cloud models | Yes | No |
| Custom/self-hosted models | No | No |
| Managed agents | Yes | No |
| Self-hosted agents | No | No |
| Model endpoints | Yes | No |
| Training datasets | Yes | Yes |

## View Security Coverage and Link AI Red Teaming Scans <a href="#task-sc1_rt1_2kc" id="task-sc1_rt1_2kc"></a>

Prisma AIRS integrates **AI Inventory** with **AI Red Teaming** to provide proactive assessment metrics alongside discovered assets. This integration correlates attack simulations with discovered inventory, enabling visibility into attack vulnerabilities, risk scores, and posture coverage without leaving the asset view.

**Automatic Target Correlation**

If a discovered asset matches an existing AI Red Teaming target (matched via name, endpoint URI, or deployment metadata), the platform automatically links them:

* The **Security Coverage** tab automatically populates the **AI Red Teaming Scan** status, target details, and the most recent assessment summary.
* If no prior scan has been run, the linked target appears with the option to initiate a scan immediately.

**Manually Link or Change a Target**

When an asset is not automatically matched, or if you want to associate it with an alternative target profile:

1. In Strata Cloud Manager, navigate to **AI Security** > **AI Inventory** > **All Assets** (or select **AI Agents**, **Models**, or **Model Endpoints**).
2. Click the asset row to open the asset details pane, or hover over the shield icon in the **Security Coverage** column and select **View Security Coverage details**.

   <figure><img src="../../.gitbook/assets/all-assets-inventory.png" alt=""></figure>
3. Click the **Security Coverage** tab.

   <figure><img src="../../.gitbook/assets/security-coverage-redteam.png" alt=""></figure>
4. Under the **AI Red Teaming Scan** section:
   * To link an existing target, click **Manually link a Target**.
   * To create a new target from scratch, click **Create A Target**.

   <div data-gb-custom-block data-tag="hint" data-style="info" data-icon="file-pen" class="hint hint-info"><p>If the target is a match to a Discovered asset and the system is able to correlate, it will automatically link. You can still unlink and manually attach another target.</p></div>
5. In the **Select A Target** modal, search for or select the desired target. The table displays:
   * **Target Name**
   * **Scan Type** (for example, *Attack Library*)
   * **Scan Status** (*Completed*, *In Progress*, *Failed*)
   * **Risk Score**
   * **Last Action** timestamp
6. Click **Confirm, link target**.

{% hint style="info" icon="file-pen" %}
To disconnect or replace a target, click **Unlink Target** or select **Want to change the target?** next to the target details header.
{% endhint %}

**View High-Level Scan Results and Deep Linking**

Once linked to a scanned target, the **Security Coverage** tab presents the **Scan Result Summary** from the latest assessment:

* **Overall Attack Success Rate:** Displays the percentage gauge of attacks that were successfully executed against the asset.
* **Risk Assessment:** A score on a 0–100 scale categorized across severity thresholds (*0–39 Low*, *40–69 Medium*, *70–100 High*).
* **Attacks by Severity:** A breakdown chart illustrating total executed attacks categorized into **Critical**, **High**, **Medium**, and **Low**.
* **AI Summary:** An automated narrative summarizing test parameters, discovered vulnerabilities (such as security data exposure, jailbreaks, prompt injection), and risk context.
* **Start A Scan:** Launch a new on-demand Red Teaming scan directly against the asset.
* **View Full Report:** Deep link that opens the dedicated AI Red Teaming assessment report to inspect individual attack payloads, prompt traces, and remediation recommendations.

## Troubleshooting <a href="#task-c3v_b1m_dlc" id="task-c3v_b1m_dlc"></a>

**Assets are not appearing after connecting my tenant.**

Check that your Cloud Account Status in Cortex Cloud Tenant Console status shows as Connected status in Settings > Cloud Accounts. If any show Disconnected or Warning, resolve the issue in Cortex Cloud first. Initial ingestion may take up to one hour after first connecting a Cortex Cloud tenant with SCM.

**A risk I resolved still shows in Prisma AIRS.**

Risk status refreshes on a regular sync cycle from Cortex Cloud. After resolving a finding, allow until the next sync window for the updated status to appear in SCM.

**Frequently Asked Questions**

Q: Where does the posture policy rule set come from?

Rules are defined and maintained in Cortex Cloud AI-SPM as AI-class policies. They include mappings to OWASP Top 10 for LLMs and other compliance frameworks. You manage which policies are active and their enforcement configuration within Cortex.

Q: Can I create custom posture policies?

Policy rule management is handled in Cortex Cloud AI-SPM. Changes made there are reflected in the AIRS AI Inventory on the next sync cycle.

Q: How often does posture data refresh?

Cortex posture data syncs on a batch schedule (approximately twice daily). Issues resolved in Cortex will be reflected in the AIRS inventory after the next sync.

Q: An asset shows issues but I've already remediated them in my cloud provider. Why does the inventory still show them?

Posture state is derived from what Cortex has last scanned. The issues will clear after Cortex re-evaluates the asset and the updated state syncs to AIRS. If issues persist beyond two sync cycles after remediation, verify that the change is reflected in Cortex directly.

Q: Can I see a history of posture issues for an asset — not just the current state?

Current inventory views reflect the latest known posture state. Historical issue tracking is managed within Cortex Cloud AI-SPM.
