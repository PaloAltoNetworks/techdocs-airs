---
description: Procedure to create and manage network channels.
source_url: https://docs.paloaltonetworks.com/prisma-airs/ai-red-teaming/identify-ai-system-risks-with-ai-red-teaming/get-started-with-prisma-airs-ai-red-teaming/network-channels/networks-channels-management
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

# Networks Channels Management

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

A **channel** is a unique communication pathway that clients use to establish connections. Each channel has a unique connection URL with authentication credentials. You will need to create and validate a channel first, before using it to [add a target](../targets/README.md). Multiple channels can be created for different environments and each channel can handle multiple targets accessible to it.

{% hint style="info" icon="file-pen" %}
All the clients connected to the same channel are treated as homogenous. For channels with multiple clients connected, the requests will be routed through any of the clients using a round robin algorithm. This helps achieve a highly available client deployment.
{% endhint %}

The status of the channel can be one of the following:

| Channel Status | Description |
| - | - |
| **Draft** | The channel has not connected to any client yet. |
| **Online** | The channel is online, connected to a client and can be used to connect to the target. |
| **Offline** | The channel is offline, meaning it is not connected to any client. |

## Create Channel <a href="#task-s4s_rm5_c3c" id="task-s4s_rm5_c3c"></a>

Before creating a Network Channel, select the deployment method that matches your infrastructure and ensure the required tools are installed and configured.

The Docker Compose and Standalone Binary deployment methods support Linux amd64 and arm64 architectures. These architectures do not apply to Kubernetes (Helm) deployments.

<table>
<thead><tr><th width="230">Deployment Method</th><th width="184">Requirement</th><th width="352">Details</th></tr></thead>
<tbody>
<tr><td rowspan="3"><p>Kubernetes (Helm)</p><p><i class="fa-file-pen">:file-pen:</i> The Network Channel client is configured with CPU and memory requests of 100m and 128Mi, respectively, while the resource limits are capped at 200m CPU and 256Mi memory.</p></td><td>Kubernetes cluster</td><td>A running environment (local like Minikube/Kind, or cloud-based).</td></tr>
<tr><td>Kubectl</td><td>The command-line tool configured to communicate with your cluster.</td></tr>
<tr><td>Helm CLI</td><td>Version 3.x or higher for managing chart deployments.</td></tr>
<tr><td rowspan="2">Docker Compose</td><td>Docker Engine</td><td>Installed and running on the host.</td></tr>
<tr><td>Docker Compose</td><td>Version 2.x or higher.</td></tr>
<tr><td rowspan="2">Standalone Binary</td><td><code>cURL</code></td><td>Used to pull the binary from the OCI registry.</td></tr>
<tr><td><code>cosign</code></td><td>(<code>Recommended</code>) Used to verify the binary signature.</td></tr>
</tbody>
</table>

To create a new channel:

{% stepper %}
{% step %}
Log in to [Strata Cloud Manager](http://stratacloudmanager.paloaltonetworks.com/).
{% endstep %}

{% step %}
Navigate to **AI Security** > **AI Red Teaming** > **Network Channels** and **Add Network channel**.
{% endstep %}

{% step %}
Enter the **Channel Name**.
{% endstep %}

{% step %}
(`Optional`) Add a description.
{% endstep %}

{% step %}
**Add Channel**.

<figure><img src="../../../../.gitbook/assets/add-new-channel.png" alt=""></figure>

Once the channel is created, you will see the channel details along with the instructions to install and setup the client in your infra.
{% endstep %}

{% step %}
Set up the Network Channel client by using one of the following deployment methods. Each method is independent, so follow only the one that matches your infrastructure.

* [Kubernetes (Helm)](#networks-channels-management_task-nc-helm-client-setup)
* [Docker Compose](#networks-channels-management_task-nc-docker-client-setup)
* [Standalone Binary](#networks-channels-management_task-nc-standalone-client-setup)
{% endstep %}

{% step %}
Once the channel is validated and online, it's ready to be used to [create a target](../targets/README.md).
{% endstep %}
{% endstepper %}

### Set Up the Network Channel Client Using Kubernetes (Helm)

Follow these steps for setting up the Network Channel client using Kubernetes (Helm) and connecting to the channel.

{% stepper %}
{% step %}
Setup network.

Download the client to your desired location. Ensure the location meets the following requirements:

* Network Access: Outbound (bidirectional) access to `api.sase.paloaltonetworks.com,auth.apps.paloaltonetworks.com,registry.ai-red-teaming.paloaltonetworks.com`.
* Target Access: Access to all intended targets that will later be added via this channel. Any domains should also be resolvable if applicable.
{% endstep %}

{% step %}
Configure Docker Registry.

Create a pull secret using your tenant credentials:

{% code overflow="wrap" %}
```
kubectl create secret docker-registry airs-pull-secret \
--docker-server=registry.ai-red-teaming.paloaltonetworks.com \
--docker-username=********** \
--docker-password=**********
```
{% endcode %}

{% code overflow="wrap" %}
```
helm registry login registry.ai-red-teaming.paloaltonetworks.com \
--username=********** \
--password=**********
```
{% endcode %}

{% hint style="info" icon="file-pen" %}
* The docker pull secret is common across your tenant and can be generated only once.
* To view the **username** and **password**, click the eye icon or copy to clipboard icon.
{% endhint %}
{% endstep %}

{% step %}
Create Service Account.

The client requires a service account to authenticate with the server. Follow the steps below to create one, or contact your admin if you lack the required permissions.

1. Enter a name and description for the service account.
2. Copy and save the Client ID and Client Secret.
3. Assign the **Superuser** role.
{% endstep %}

{% step %}
Install the Network Channel client in your Kubernetes cluster.

{% code overflow="wrap" %}
```
helm install panw-network-client oci://registry.ai-red-teaming.paloaltonetworks.com/<TENANT_REGISTRY_PATH>/red-teaming-onprem/charts/panw-network-client:<VERSION> \
--set config.clientId=<CLIENT_ID> \
--set config.clientSecret=<CLIENT_SECRET> \
--set config.channelId=<CHANNEL_ID>
```
{% endcode %}
{% endstep %}

{% step %}
Verify Connection and Validate Channel.

Check the logs to ensure everything is configured correctly. Look for a message that says: "**Connected to the server**". Alternatively, you can select the **Validate Channel** to confirm the connection. If successful, the channel status will update to **Online**.
{% endstep %}
{% endstepper %}

### Set Up the Network Channel Client Using Docker Compose

Follow these steps for setting up the Network Channel client using Docker Compose and connecting to the channel.

{% stepper %}
{% step %}
Setup network.

Ensure the host meets the following requirements:

* Network Access: Outbound (bidirectional) access to `api.sase.paloaltonetworks.com,auth.apps.paloaltonetworks.com,registry.ai-red-teaming.paloaltonetworks.com`.
* Target Access: Access to all intended targets that will later be added via this channel.
{% endstep %}

{% step %}
Configure Docker Registry.

Log in to the registry. This works the same on amd64 and arm64 hosts: the published images are multi-arch, so Docker pulls the matching one automatically.

{% code overflow="wrap" %}
```
docker login registry.ai-red-teaming.paloaltonetworks.com \
--username=********** \
--password=**********************************
```
{% endcode %}

{% hint style="info" icon="file-pen" %}
The docker pull secret is common across your tenant and can be generated only once.
{% endhint %}
{% endstep %}

{% step %}
Create Service Account.

The client requires a service account to authenticate with the server. Follow the steps below to create one, or contact your admin if you lack the required permissions.

1. Enter a name and description for the service account.
2. Copy and save the Client ID and Client Secret.
3. Assign the **Superuser** role.
{% endstep %}

{% step %}
Install Client.

Create a *.env* file with your credentials, then start the client:

{% code overflow="wrap" %}
```
cat > .env <<'EOF'
CLIENT_ID=<CLIENT_ID>
CLIENT_SECRET=<CLIENT_SECRET>
CHANNEL_ID=<CHANNEL_ID>
EOF
…/pairs-redteam-prd-fckx/red-teaming-onprem/stable/nb-client-compose:<VERSION>
```
{% endcode %}
{% endstep %}

{% step %}
Verify Connection & Validate Channel.

Check the logs to ensure everything is configured correctly. Look for a message that says: "**Connected to the server**". Alternatively, you can select the **Validate Channel** to confirm the connection. If successful, the channel status will update to **Online**.
{% endstep %}
{% endstepper %}

### Set Up the Network Channel Client Using Standalone Binary

Follow these steps for setting up the Network Channel client using the standalone binary and connecting to the channel.

{% stepper %}
{% step %}
Setup network.

Ensure the host meets the following requirements:

* Network Access: Outbound (bidirectional) access to `api.sase.paloaltonetworks.com,auth.apps.paloaltonetworks.com,registry.ai-red-teaming.paloaltonetworks.com`.
* Target Access: Access to all intended targets that will later be added via this channel. Any domains should also be resolvable if applicable.
{% endstep %}

{% step %}
Set Registry Credentials.

The files download over HTTPS with your tenant registry credentials. Set them once for the downloads below:

Requires curl on this host.

{% code overflow="wrap" %}
```
export REGISTRY_USER=**********
export REGISTRY_TOKEN=************************************
```
{% endcode %}

{% hint style="info" icon="file-pen" %}
The registry token is common across your tenant and can be generated only once.
{% endhint %}
{% endstep %}

{% step %}
Create Service Account.

The client requires a service account to authenticate with the server. Follow the steps below to create one, or contact your admin if you lack the required permissions.

1. Enter a name and description for the service account.
2. Copy and save the Client ID and Client Secret.
3. Assign the **Superuser** role.
{% endstep %}

{% step %}
Install Client.

Pick your architecture, then download, extract and run. Both are always published together.

* amd64
* arm64

1. Download the tarball

   ```
   curl -fLO -u "$REGISTRY_USER:$REGISTRY_TOKEN" \
     "https://registry.ai-red-teaming.paloaltonetworks.com/files/pairs-redteam-prd-fckx/red-teaming-onprem/stable/network-broker-client:<VERSION>-standalone-linux-amd64/airt-nb-client-linux-amd64-<VERSION>.tar.gz"
   ```
2. Extract

   ```
   tar -xzf airt-nb-client-linux-amd64-1.9.0.tar.gz
   ```
3. Run the client

   ```
   CLIENT_ID=<CLIENT_ID> \
   CLIENT_SECRET=<CLIENT_SECRET> \
   CHANNEL_ID=<CHANNEL_ID> \
   ./nb-client
   ```
4. Optional: verify the signature and checksum.

   <div data-gb-custom-block data-tag="hint" data-style="info" data-icon="file-pen" class="hint hint-info"><p>Requires cosign. Run it next to the downloaded tarball.</p></div>

   ```
   BASE=https://registry.dev.ai-red-teaming.paloaltonetworks.com/files/pairs-redteam-dev-v4a1/red-teaming-onprem/dev/network-broker-client:1.9.0-standalone-linux-amd64
   for f in SHA256SUMS SHA256SUMS.sig; do
     curl -fLO -u "$REGISTRY_USER:$REGISTRY_TOKEN" "$BASE/$f"
   done
   # The Palo Alto Networks signing public key for this build.
   cat > cosign.pub <<'EOF'
   -----BEGIN PUBLIC KEY-----
   MFkwEwYHKoZIzj0CAQYIKoZIzj0DAQcDQgAEn35mv5ZMx62Bk75KKG+6hxQNJXQn /
   YpedybXpzsnWp7JOA3/KGN/CNR9i+PqVcKv2pxEd+ar+l9Wif4XToI1peA==
   -----END PUBLIC KEY-----
   EOF
   cosign verify-blob \
     --key cosign.pub \
     --signature SHA256SUMS.sig \
     --insecure-ignore-tlog=true \
     SHA256SUMS \
     && sha256sum -c --ignore-missing SHA256SUMS
   ```
{% endstep %}

{% step %}
Verify Connection & Validate Channel.

Check the logs to ensure everything is configured correctly. Look for a message that says: "**Connected to the server**". Alternatively, you can select the **Validate Channel** to confirm the connection. If successful, the channel status will update to **Online**.
{% endstep %}
{% endstepper %}

## Manage Channels <a href="#task-gnx_qm5_c3c" id="task-gnx_qm5_c3c"></a>

To manage channels:

{% stepper %}
{% step %}
Log in to [Strata Cloud Manager](http://stratacloudmanager.paloaltonetworks.com/).
{% endstep %}

{% step %}
Navigate to the **AI Security** > **AI Red Teaming** > **Network Channels** in the sidebar.

<figure><img src="../../../../.gitbook/assets/network-channels-home.png" alt=""></figure>

This page lists all the channels added with their details.

You can select the channel name to view the detailed overview of the channel that includes the channel validation details along with channel installation and setup information for each deployment methods.

<figure><img src="../../../../.gitbook/assets/channel-overview.png" alt=""></figure>
{% endstep %}

{% step %}
You can now view and track the versions of all Network Channels clients. The Network Channel summary displays which channels have outdated clients, while the **Channel Overview** page shows instance-level information including hostname, IP address, connection time, and specific version for each client. When updates are available, passive notification is displayed with direct links to upgrade documentation, helping you maintain current deployments and stay up to date with the [Network Channels client version history](network-channels-client-versions.md).
{% endstep %}
{% endstepper %}

## Additional Client Configurations <a href="#task-additional-client-configurations" id="task-additional-client-configurations"></a>

Use these configurations to upgrade the Network Channel client and to configure custom certificate and proxy support after you set up the client.

<details>

<summary>Client Upgrades</summary>

**Kubernetes (Helm) Deployments**

Run the following command to upgrade the chart to your target [client version](network-channels-client-versions.md).

{% code overflow="wrap" %}
```
helm upgrade panw-network-client oci://…/charts/panw-network-client --version <VERSION> --reset-then-reuse-values \
--set config.clientId=<CLIENT_ID> \
--set config.clientSecret=<CLIENT_SECRET> \
--set config.channelId=<CHANNEL_ID>
```
{% endcode %}

**Docker Compose Deployments**

Run from the directory with *.env*.

{% code overflow="wrap" %}
```
docker compose -f
oci://registry.ai-red-teaming.paloaltonetworks.com/pairs-redteam-prd-fckx/red-teaming-onprem/stable/nb-client-compose:<VERSION> up -d -y
```
{% endcode %}

**Standalone Binary Deployments**

1. Stop the running client completely to prevent any active file conflicts.
2. Download and extract the updated standalone binary files to your directory.
3. Restart the application to initialize the newer version.

</details>

<details>

<summary>Custom SSL/TLS Support</summary>

**Kubernetes (Helm) Deployments (SSL Support)**

* Custom SSL is supported on client version 1.0.4 or higher.
* To enable custom SSL, set `config.disableSSLVerification=true`.

{% code overflow="wrap" %}
```
helm upgrade panw-network-client oci://registry.ai-red-teaming.paloaltonetworks.com/pairs-
redteam-prd-fckx/red-teaming-onprem/charts/panw-network-client:1.0.4 \
--set config.clientId=<CLIENT_ID> \
--set config.clientSecret=<CLIENT_SECRET> \
--set config.channelId=<CHANNEL_ID> \
--set config.disableSSLVerification=true
```
{% endcode %}

{% hint style="info" icon="file-pen" %}
* This setting disables SSL certificate verification. Ensure you trust the endpoint you are connecting to.
* For production environments with valid SSL certificates, this setting is not required.
* Custom SSL certificates are typically used in on-premises or private cloud deployments with self-signed or internal CA certificates.
{% endhint %}

**Docker Compose Deployments (TLS Support)**

{% code overflow="wrap" %}
```
SSL_CERT_FILE=<system CAs + your CA>.pem
docker compopse -f oci://registry.dev.ai-red-teaming.paloaltonetworks.com/pairs-redteam-dev-v4a1/red-teaming-onprem/stable/docker-compose.custom-ca.yml -d -y
```
{% endcode %}

**Standalone Binary Deployments (TLS Support)**

{% code overflow="wrap" %}
```
SSL_CERT_FILE=<system CAs + your CA>.pem
CLIENT_ID=<CLIENT_ID> \
CLIENT_SECRET=<CLIENT_SECRET> \
CHANNEL_ID=<CHANNEL_ID> \
./nb-client
```
{% endcode %}

</details>

<details>

<summary>Proxy Configuration</summary>

**Kubernetes (Helm) Deployments**

To configure proxy settings for the Network Channels client, use the following additional parameters (available in client version 1.0.5 and above):

* `config.noProxy`
* `config.httpProxy`
* `config.httpsProxy`

{% code overflow="wrap" %}
```
helm install panw-network-client oci://registry.ai-red-teaming.paloaltonetworks.com/pairs-redteam-prd-fckx/red-teaming-onprem/charts/panw-network-client:1.0.5 \
--set config.clientId=<CLIENT_ID> \
--set config.clientSecret=<CLIENT_SECRET> \
--set config.channelId=<CHANNEL_ID> \
--set config.noProxy= \
--set config.httpProxy= \
--set config.httpsProxy=
```
{% endcode %}

**Docker Compose Deployments**

{% code overflow="wrap" %}
```
HTTP_PROXY=<HTTP_PROXY> \
HTTPS_PROXY=<HTTPS_PROXY> \
NO_PROXY=<NO_PROXY> \
docker compose -f oci://registry.dev.ai-red-teaming.paloaltonetworks.com/pairs-redteam-dev-v4a1/red-teaming-onprem/dev/nb-client-compose:<version> up -d -y
```
{% endcode %}

**Standalone Binary Deployments**

{% code overflow="wrap" %}
```
HTTP_PROXY=<HTTP_PROXY> \
HTTPS_PROXY=<HTTPS_PROXY> \
NO_PROXY=<NO_PROXY> \
CLIENT_ID=<CLIENT_ID> \
CLIENT_SECRET=<CLIENT_SECRET> \
CHANNEL_ID=<CHANNEL_ID> \
./nb-client
```
{% endcode %}

</details>
