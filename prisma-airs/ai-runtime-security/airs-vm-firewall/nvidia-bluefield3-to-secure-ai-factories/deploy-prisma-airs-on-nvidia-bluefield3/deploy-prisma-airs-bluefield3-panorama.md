---
description: Configure DPU traffic steering rules for your NVIDIA BlueField-3 embedded Prisma AIRS firewalls using the VM-Series plugin in Panorama.
source_url: https://docs.paloaltonetworks.com/prisma-airs/ai-runtime-security/airs-vm-firewall/nvidia-bluefield3-to-secure-ai-factories/deploy-prisma-airs-on-nvidia-bluefield3/deploy-prisma-airs-bluefield3-panorama
source_modified: Fri Nov 20 09:12:20 PST 2026
hidden: true
pan_tags:
  - pan:productcategory/prisma-airs
  - pan:informationtype/ai-runtime-security
  - pan:book-type/panw-blue-theme
tags:
  - productcategory-prisma-airs
  - informationtype-ai-runtime-security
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

# Panorama

<a href="https://docs.paloaltonetworks.com/content/dam/techdocs/en_US/pdf/prisma-airs/prisma-airs-ai-runtime-security.pdf" class="button secondary" data-icon="file-pdf">Download PDF</a>

{% stepper %}
{% step %}
Access the VM-Series Plugin to configure DPU steering.

1. From the Panorama web interface, select **Panorama** > **Plugins**.
2. Locate the **VM-Series Plugin** and ensure it is installed and enabled.
{% endstep %}

{% step %}
Define a new traffic steering rule.

This rule instructs the DPU's OVS-DOCA to direct traffic matching the defined 5-tuple criteria to the Prisma AIRS firewall for inspection.

1. Select **Device** > **Template** > **VM-Series Plugin** > **Nvidia**.
2. On the **DPU Steering** page, select **Add Rule**.

   <figure><img src="../../../../.gitbook/assets/nvidiabf32.png" alt=""></figure>
3. For Standalone firewall Select **VM-Series Plugin > Nvidia**.
4. On the DPU Steering page, select **Add Rule**.

   <figure><img src="../../../../.gitbook/assets/nvidiabf33.png" alt=""></figure>
5. Enter a descriptive **Name**, such as `Inspect_AI_Traffic`.
6. Set the **Priority**.
7. For **Action**, select **Inspect**.
8. Specify the traffic criteria:
   * For **Protocol**, select **tcp**.
   * For **Source Subnet**, enter `10.1.1.0/24`.
   * For **Destination Subnet**, enter `10.2.0.0/24`.
   * For **Destination Port**, enter `443`.
9. Select **OK** to save the rule.

   <div data-gb-custom-block data-tag="hint" data-style="info" data-icon="file-pen" class="hint hint-info"><p>You can configure up to 1,000 rules.</p></div>
{% endstep %}

{% step %}
Commit the changes to the DPU-embedded firewalls.

Committing the configuration applies the defined steering rules and failure mode settings from Panorama to your managed DPU-embedded firewalls.

1. Select **Commit** at the top right of the Panorama interface.
2. Review the changes and select **Commit** again in the confirmation dialog.
{% endstep %}
{% endstepper %}
