---
description: Set up Panorama as an offline license server and assign Air-Gap license profiles to P-Nodes and S-Nodes in your HSF deployment.
source_url: https://docs.paloaltonetworks.com/prisma-airs/ai-runtime-security/airs-vm-firewall/licensing-of-a-hsf-cluster/configure-offline-licensing-for-hsf-cluster
source_modified: Nov 20, 2026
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

# Configure Offline Licensing for an HSF Cluster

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

Configure offline licensing when your HSF cluster nodes can't reach the Customer Support Portal directly during deployment. Panorama acts as a local license server, distributing licenses from Air-Gap profiles to each cluster node at bootstrap time.

{% stepper %}
{% step %}
Prepare offline license profiles in Customer Support Portal.

1. Log in to the [Customer Support Portal](https://support.paloaltonetworks.com/Support/Index) and confirm the credit pool shows **Eligible for Air-Gap licenses: Yes**.

   <figure><img src="../../../.gitbook/assets/hsf-offline-licensing1.png" alt=""></figure>
2. Create your [HSF deployment profile](../universal-image-for-prisma-airs.md) or open an existing one.

   <div data-gb-custom-block data-tag="hint" data-style="info" data-icon="file-pen" class="hint hint-info"><ul><li>Enable the <strong>Offline NGFWs</strong> checkbox on the deployment profile.</li><li>Choose the precise vCPU count for P-Nodes and S-Nodes. Oversubscribing or undersubscribing vCPUs prevents offline licensing from functioning correctly.</li><li>Create separate authentication codes for P-Nodes and S-Nodes sized to match their respective vCPU counts.</li><li>Verify your HSF subscription is valid to avoid service disruption. When you generate authentication codes, the firewall count must align with the sum of P-Nodes and S-Nodes in your deployment. You can over-provision for upcoming expansions or autoscaling requirements, but the license count must never be less than the total number of nodes active in the cluster.</li><li>For deployments leveraging autoscaling, the S-Node license profile must be sized to accommodate the maximum node capacity defined in your configuration.</li></ul></div>

   <figure><img src="../../../.gitbook/assets/hsf-offline-licensing2.png" alt=""></figure>
3. Download the Panorama Air-Gap License JSON file for every deployment profile from your active credit pool.

   <div data-gb-custom-block data-tag="hint" data-style="info" data-icon="file-pen" class="hint hint-info"><p>Ensure the JSON file content accurately reflects the firewall count and vCPU configuration. If discrepancies exist, re-download the file. Deployment profile updates are instantaneous on the Customer Support Portal, but license provisioning may require additional time to complete. Files downloaded immediately after a change might be incomplete or contain stale data.</p></div>

   <figure><img src="../../../.gitbook/assets/hsf-offline-licensing3.png" alt=""></figure>
{% endstep %}

{% step %}
Install the Software Firewall License plugin on Panorama if it is not already installed.
{% endstep %}

{% step %}
Upload the Air-Gap License JSON to Panorama.

1. In Panorama, select **Panorama** > **Plugins** > **SW Firewall License** > **Offline License**.
2. Select **Enable Offline License**.
3. Click **Add**.
4. In **Name**, enter a name for the license profile.
5. Click **Browse** and select the Air-Gap License JSON file you downloaded from the Customer Support Portal.

   <figure><img src="../../../.gitbook/assets/hsf-offline-licensing4.png" alt=""></figure>
6. Click **OK** and commit the change.
7. Repeat the preceding substeps for the second license profile (for the other node type).
{% endstep %}

{% step %}
Configure the HSF deployment to use offline licensing.

1. In Panorama, select **Panorama** > **Plugins** > **SWFW Orchestration** > **Deployments**.
2. Create a new [HSF deployment](../deploy-the-hsf-cluster.md) or open an existing one.
3. In the **Bootstrap Cluster** section, for **Licensing Type**, choose **Offline**.
4. For **P-Node Offline License Profile**, choose the P-Node license profile you created in the previous step.
5. For **S-Node Offline License Profile**, choose the S-Node license profile you created in the previous step.

   <div data-gb-custom-block data-tag="hint" data-style="info" data-icon="file-pen" class="hint hint-info"><p>The offline license profile selection cannot be changed after deployment. Verify that the correct profiles are selected before you deploy.</p></div>

   <figure><img src="../../../.gitbook/assets/hsf-offline-licensing5.png" alt=""></figure>
6. Complete any remaining deployment configuration and click **Deploy**.
{% endstep %}

{% step %}
Commit and deploy your configuration changes.

1. Click **Commit**, then **Commit and Push** to push configuration changes to Panorama and your managed cluster nodes.

   <figure><img src="../../../.gitbook/assets/hsf-offline-licensing6.png" alt=""></figure>
2. After deployment, click **Show Devices** in the License Manager to verify that all P-Nodes and S-Nodes show a valid license status.
3. Click **Offline License** > **View Details** to view the details of the uploaded offline license.

   <figure><img src="../../../.gitbook/assets/hsf-offline-licensing7.png" alt=""></figure>
{% endstep %}
{% endstepper %}
