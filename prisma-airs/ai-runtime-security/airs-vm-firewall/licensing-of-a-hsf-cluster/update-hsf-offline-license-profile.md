---
description: Update an existing offline license profile to apply capacity changes, subscription updates, or vCPU adjustments to your HSF cluster.
source_url: https://docs.paloaltonetworks.com/prisma-airs/ai-runtime-security/airs-vm-firewall/licensing-of-a-hsf-cluster/update-hsf-offline-license-profile
source_modified: Fri Nov 20 09:12:20 PST 2026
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

# Update the HSF Offline License Profile

<a href="https://docs.paloaltonetworks.com/content/dam/techdocs/en_US/pdf/prisma-airs/prisma-airs-ai-runtime-security.pdf" class="button secondary" data-icon="file-pdf">Download PDF</a>

{% columns %}
{% column width="50%" %}
<img src="../../../.gitbook/assets/integration-gears.svg" alt="" data-size="line"> **Where Can I Use This?**

* Prisma AIRS
{% endcolumn %}

{% column width="50%" %}
<img src="../../../.gitbook/assets/approved-check.svg" alt="" data-size="line"> **What Do I Need?**

<i class="fa-clone">:clone:</i> Software NGFW Credits

<i class="fa-clone">:clone:</i> HSF subscription license

<i class="fa-clone">:clone:</i> Software Firewall License plugin installed on Panorama

<i class="fa-clone">:clone:</i> Software Firewall Orchestration plugin installed on Panorama

<i class="fa-clone">:clone:</i> Customer Support Portal deployment profile with Air Gap licensing enabled

<i class="fa-clone">:clone:</i> Panorama Air-Gap License JSON file
{% endcolumn %}
{% endcolumns %}

Use this procedure to update an offline license profile after you change the number of vCPUs, increase the node count, or add subscriptions in the Customer Support Portal. You update the deployment profile in Customer Support Portal first, download a new Air-Gap License JSON file, and then apply the changes in both the Software Firewall License plugin and the Software Firewall Orchestration plugin on Panorama.

{% stepper %}
{% step %}
Update the deployment profile in Customer Support Portal.

1. Log in to the Customer Support Portal and open the deployment profile associated with the license profile you want to update.
2. Make your changes — for example, update the number of vCPUs, increase the number of firewalls, or add a subscription — in the deployment profile.
3. Download the updated Panorama Air-Gap License JSON file.
{% endstep %}

{% step %}
Update the license profile in the Software Firewall License plugin.

1. In Panorama, select **Panorama** > **Plugins** > **SW Firewall License** > **Offline License**.
2. Select the offline license profile used by your HSF cluster.
3. Click **Edit**.
4. Click **Browse** and select the updated Air-Gap License JSON file you downloaded in the previous step.
5. Click **OK** and commit the change to Panorama.
{% endstep %}

{% step %}
Update the desired firewall or vCPU count in the orchestration plugin.

1. In Panorama, select **Panorama** > **Plugins** > **SWFW Orchestration** > **Deployments**.
2. Open the HSF deployment and update the vCPU count to match the new value from your Customer Support Portal profile.
3. Commit the changes to Panorama, then click **Update Deployment** to apply the changes to the cluster.

   <div data-gb-custom-block data-tag="hint" data-style="info" data-icon="file-pen" class="hint hint-info"><p>If you modify a subscription in the Customer Support Portal, execute <code>request license fetch &lt;authcode&gt;</code> on individual nodes to retrieve the updated licenses.</p></div>
{% endstep %}
{% endstepper %}
