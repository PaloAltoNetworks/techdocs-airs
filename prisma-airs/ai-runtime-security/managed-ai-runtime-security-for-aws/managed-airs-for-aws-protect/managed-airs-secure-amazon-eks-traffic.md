---
description: Secure AI container traffic in your Amazon EKS environment by deploying Managed AIRS for AWS.
source_url: https://docs.paloaltonetworks.com/prisma-airs/ai-runtime-security/managed-ai-runtime-security-for-aws/managed-airs-for-aws-protect/managed-airs-secure-amazon-eks-traffic
source_modified: Nov 20, 2026
pan_tags:
  - pan:productcategory/prisma-airs
  - pan:book-type/panw-blue-theme
tags:
  - productcategory-prisma-airs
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

# Secure Amazon EKS Traffic

<a href="https://docs.paloaltonetworks.com/content/dam/techdocs/en_US/pdf/prisma-airs/prisma-airs-ai-runtime-security.pdf" class="button secondary" data-icon="file-pdf">Download PDF</a>

The following are the steps below to extract, configure, deploy, validate, and activate the PAN CNI Helm chart on your EKS cluster.

{% stepper %}
{% step %}
Download the Helm charts from the **Resource** page under the **Managed AIRS** section.

<figure><img src="../../../.gitbook/assets/download-helm-mairs.png" alt=""></figure>
{% endstep %}

{% step %}
Extract the helm chart.

{% code overflow="wrap" %}
```
tar xzf fw-QBTNNHYZT-helm-chart.tgz
ls helm-chart/
```
{% endcode %}

Expected Output:

{% code overflow="wrap" %}
```
Chart.yaml  crds  plugin-serviceaccount.yaml  templates  values.yaml
```
{% endcode %}
{% endstep %}

{% step %}
Locate and open the `values.yaml` file within the downloaded Helm folder structure.
{% endstep %}

{% step %}
Edit the `values.yaml` file to match your firewall deployment.

{% code overflow="wrap" %}
```
vi helm-chart/values.yaml
```
{% endcode %}

In `values.yaml`, populate the `endpoints` field as a list — one entry per Availability Zone where your EKS cluster has active nodes. Each entry requires two fields: `address` (the private IP of the GWLBE ENI in that Availability Zone) and `zone` (the exact Availability Zone name matching where your nodes run).

Single Availability Zone deployment:

{% code overflow="wrap" %}
```
endpoints:
  - address: 10.2.23.80
    zone: us-west-2b
```
{% endcode %}

Multi-Availability Zone deployment (one GWLBE ENI per Availability Zone):

{% code overflow="wrap" %}
```
endpoints:
  - address: 10.2.23.80
    zone: us-west-2b
  - address: 10.2.15.42
    zone: us-west-2a
  - address: 10.2.31.19
    zone: us-west-2c
```
{% endcode %}

Verify before you **Save**.

{% code overflow="wrap" %}
```
cat helm-chart/values.yaml
```
{% endcode %}
{% endstep %}

{% step %}
Install PAN CNI.

{% code overflow="wrap" %}
```
helm upgrade --install pan-cni ./helm-chart \
  --namespace kube-system \
  --values ./helm-chart/values.yaml \
  --wait \
  --timeout 300s
```
{% endcode %}
{% endstep %}

{% step %}
Validate the installation.

{% code overflow="wrap" %}
```
# Helm release
helm list -n kube-system

NAME     NAMESPACE    REVISION  UPDATED                   STATUS    CHART                      APP VERSION
pan-cni  kube-system  3         2026-08-20 05:19:45 PDT   deployed  ai-runtime-security-0.1.0  11.2.2

# PAN CNI pod
kubectl get pods -n kube-system -l k8s-app=pan-cni

NAME            READY   STATUS    RESTARTS   AGE
pan-cni-dddnk   1/1     Running   0          24m

# EndpointSlice — confirms GWLBE ENI IP
kubectl get endpointslices -n kube-system | grep pan

pan-ngfw-svc-endpoints   IPv4   6080   10.0.0.59   40h

# Service
kubectl get svc -n kube-system | grep pan

pan-ngfw-svc   ClusterIP   172.20.157.197   <none>   6080/UDP   40h

# Service account
kubectl get serviceaccounts -n kube-system | grep pan

pan-cni-sa   40h

# CNI binary on node
kubectl exec -n kube-system \
  $(kubectl get pods -n kube-system -l k8s-app=pan-cni \
    -o jsonpath='{.items[0].metadata.name}') \
  -- ls /host/opt/cni/bin/ | grep pan

pan-cni
pan-cni-runfw.sh

# CNI chained in node config — pan-cni appended after aws-cni
kubectl exec -n kube-system \
  $(kubectl get pods -n kube-system -l k8s-app=pan-cni \
    -o jsonpath='{.items[0].metadata.name}') \
  -- cat /host/etc/cni/net.d/10-aws.conflist

The output confirms PAN CNI is chained as the last plugin in the AWS CNI conflist. Key fields to verify:
"name"               → "pan-cni"
"mode"               → "service"
"dpservicename"      → "pan-ngfw-svc"
"firewall"           → ["pan-fw"]
"security_namespaces"→ ["kube-system"]
"exclude_namespaces" → []
```
{% endcode %}
{% endstep %}

{% step %}
Annotate the application namespace.

Annotate the namespace so that PAN CNI intercepts all pod traffic within it and redirects it to the firewall for inspection. The annotation value pa `n-fw` must match the `firewall` field in the `pan-cni-config` ConfigMap.

{% code overflow="wrap" %}
```
# Annotate namespace so PAN CNI intercepts all pod traffic in it
kubectl annotate namespace cngfw-traffic \
  paloaltonetworks.com/firewall=pan-fw

# Verify
kubectl describe namespace cngfw-traffic | grep paloaltonetworks
```
{% endcode %}

Expected Output:

{% code overflow="wrap" %}
```
Annotations: paloaltonetworks.com/firewall=pan-fw
```
{% endcode %}
{% endstep %}

{% step %}
**Restart** application pods.

Pods that were running before the annotation was applied retain their original routing and will not be intercepted by PAN CNI. Restarting the pods ensures all traffic is redirected through the firewall.

{% code overflow="wrap" %}
```
# Pods running before annotation must be restarted
kubectl rollout restart deployment -n cngfw-traffic

# Watch pods come back up
kubectl get pods -n cngfw-traffic -w
```
{% endcode %}
{% endstep %}
{% endstepper %}
