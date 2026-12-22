---
description: Use the AI Red Teaming adapter editor to iterate on your adapter script and validate it end-to-end before activating it for use by targets.
source_url: https://docs.paloaltonetworks.com/prisma-airs/ai-red-teaming/identify-ai-system-risks-with-ai-red-teaming/get-started-with-prisma-airs-ai-red-teaming/targets/custom-target-adapters/test-and-validate-a-custom-target-adapter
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

# Test and Validate a Custom Target Adapter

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

You author and validate an adapter code in the AI Red Teaming web interface before attaching it to any target. Validation runs end-to-end. It loads your code and round-trips a real test prompt through the Network Channel to your target, exactly as a scan would.

Start from the built-in template in the Adapter Code and fill in your variables and secrets.

{% stepper %}
{% step %}
Navigate to **AI Red Teaming** > **Custom Adapters** and select **Create Adapter**. The adapter editor opens with a built-in Python template.
{% endstep %}

{% step %}
Define your Adapter name, supported modalities, execution logic, and adapter credentials.

1. Enter your **Adapter Name**.
2. (`Mandatory`) In the **Supported Modality** section, select the [modalities](../../scans/scan-modalities.md) that your adapter supports.

   You must select at least one modality. The available options are:
   * **Text**—Select to deliver text-based attacks to the target. This option is selected by default.
   * **Files**—Select to include file-based attacks (PDF and Markdown).
   * **Audio**—Select to enable audio-based attacks for voice-enabled targets.
   * **Images**—Select to include image-based attacks (PNG).
3. Write or paste your adapter code in the editor. Implement the required functions following the patterns in [Build a Custom Target Adapter](build-a-custom-target-adapter.md).
4. Configure your adapter variables.
   1. Add each key and value that your script reads using `context.vars`, and mark each as a **Variable**.
   2. Add each key and value that your script reads using `context.secrets`, and mark each as a **Secret**.

<figure><img src="../../../../../.gitbook/assets/create-adapter.png" alt=""></figure>
{% endstep %}

{% step %}
Select a Network Channel for testing and **Validate Adapter** to run an end-to-end test.

AI Red Teaming loads your script and sends a real test prompt through the Network Channel to your target. The result and your script's `print()` (log output) are displayed. A Validate run does not save your adapter script or settings.

{% hint style="success" icon="lightbulb" %}
Use `print()` statements in your script while iterating. The output appears during Validate runs but not during scans. For deeper debugging during a scan, check the adapter sidecar container logs on your cluster.
{% endhint %}
{% endstep %}

{% step %}
Edit the Adapter Code and Run Validate Adapter until the adapter produces the expected output.
{% endstep %}

{% step %}
Select **Save as Draft** to save without validating if you need to step away mid-edit.

{% hint style="info" icon="file-pen" %}
A Network Channel is not required for a draft.
{% endhint %}
{% endstep %}

{% step %}
Select **Create Adapter** to validate end-to-end and, on success, mark the adapter **active** and usable by targets.

{% hint style="info" icon="file-pen" %}
A Network Channel is required to activate an adapter.
{% endhint %}
{% endstep %}

{% step %}
After adding an adapter successfully, you can add a target using the created adapter or view all your adapters.
{% endstep %}

{% step %}
You can also edit an existing adapter settings.

The **Edit Adapter** page includes the same **Supported Modality** options, so you can change the modalities that the adapter supports.

<figure><img src="../../../../../.gitbook/assets/edit-adapter.png" alt=""></figure>

<figure><img src="../../../../../.gitbook/assets/adapter-successfully-edited.png" alt=""></figure>
{% endstep %}

{% step %}
[Attach a custom adapter to a target](../connection-methods/attach-a-custom-target-adapter-to-a-target.md).
{% endstep %}
{% endstepper %}
