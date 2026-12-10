---
layout: helm-home
permalink: /index.html
title: Monitor Kubernetes on OCI
description: See cluster topology, investigate logs and events, and track resource usage with OCI Log Analytics and OCI Monitoring.
overview:
  image: cluster-view.png
  alt: OCI Log Analytics cluster view showing namespace topology, events, CPU, and memory
  caption: Cluster topology in OCI Log Analytics
dashboards:
  - title: Cluster health at a glance
    image: kubernetes-cluster-summary-dashboard.png
    alt: Kubernetes cluster summary dashboard showing node, pod, and deployment status
    description: Review node status, deployment health, container logs, and warning events across clusters.
  - title: Investigate workloads
    image: kubernetes-workloads-dashboard.png
    alt: Kubernetes workloads dashboard in OCI Log Analytics
    description: Inspect workload health and use events and logs to investigate issues.
---

## Get started with Helm

Add the repository and find the available chart version.

```bash
helm repo add oci-onm {{ site.github.url }}
helm repo update
helm search repo oci-onm/oci-onm
```

Follow the [installation guide]({{ site.github.repository_url }}/blob/main/README.md#installation-instructions) to configure OCI access and provide your cluster values before installing the chart.

[Helm repository index](./index.yaml)
