<div align="center">

# ☸️ ShopSphere GitOps

### Kubernetes Delivery · Helm · Argo CD · Prometheus · Grafana

Declarative Kubernetes delivery configuration for the ShopSphere e-commerce platform, managed through **Helm and Argo CD**. This repository stores the desired state for the application and its monitoring resources so changes can be reviewed, version-controlled, and reconciled by Argo CD.

<p>
  <img src="https://img.shields.io/badge/Kubernetes-Orchestration-326CE5?style=for-the-badge&logo=kubernetes&logoColor=white" alt="Kubernetes">
  <img src="https://img.shields.io/badge/Helm-Package_Manager-0F1689?style=for-the-badge&logo=helm&logoColor=white" alt="Helm">
  <img src="https://img.shields.io/badge/Argo_CD-GitOps-EF7B4D?style=for-the-badge&logo=argo&logoColor=white" alt="Argo CD">
  <img src="https://img.shields.io/badge/Prometheus-Monitoring-E6522C?style=for-the-badge&logo=prometheus&logoColor=white" alt="Prometheus">
  <img src="https://img.shields.io/badge/Grafana-Dashboards-F46800?style=for-the-badge&logo=grafana&logoColor=white" alt="Grafana">
</p>

[Application Repository](https://github.com/malay-ranjan-panigrahi/shopsphere) ·
[Infrastructure Repository](https://github.com/malay-ranjan-panigrahi/shopsphere-infra) ·
[GitOps Repository](https://github.com/malay-ranjan-panigrahi/shopsphere-gitops)

</div>

---

## 📚 Table of Contents

- [🔎 Overview](#-overview)
- [🏗️ GitOps Architecture](#️-gitops-architecture)
- [🗂️ Repository Structure](#️-repository-structure)
- [📦 ShopSphere Helm Chart](#-shopsphere-helm-chart)
- [⚙️ Application Configuration](#️-application-configuration)
- [🔁 Argo CD Applications](#-argo-cd-applications)
- [📊 Monitoring Stack](#-monitoring-stack)
- [🚀 Deployment Guide](#-deployment-guide)
- [🔐 Security and Operational Notes](#-security-and-operational-notes)
- [🛠️ Troubleshooting](#️-troubleshooting)
- [👤 Maintainer](#-maintainer)

---

## 🔎 Overview

This repository is the **GitOps source of truth** for deploying and managing ShopSphere Kubernetes resources.

It contains three main configuration areas:

| Area                         | Purpose                                              |
| :--------------------------- | :--------------------------------------------------- |
| `apps/shopsphere/shopsphere` | Helm chart and values for the ShopSphere application |
| `argocd/`                    | Argo CD Application definitions                      |
| `apps/monitoring-resources/` | Grafana dashboard ConfigMap resources                |

Argo CD watches the configured Git repositories and reconciles the Kubernetes cluster with the declared configuration. Application and monitoring configuration are managed independently through separate Argo CD Applications.

> [!IMPORTANT]
> This repository defines desired Kubernetes state. A successful Git push does not by itself prove that Argo CD has synchronized the resources or that workloads are healthy. A reachable cluster, a configured Argo CD installation, valid image references, and required secrets are prerequisites.

---

## 🏗️ GitOps Architecture

### Repository-driven deployment flow

```mermaid
flowchart TD
    DEV[Developer / CI Pipeline] --> APP[ShopSphere Application Repository]
    APP --> CI[Jenkins CI Pipeline]
    CI --> IMG[Container Images]
    CI -->|Update image tags| GIT[ShopSphere GitOps Repository]
    GIT --> ARGO[Argo CD]
    ARGO --> HELM[Helm Chart]
    HELM --> K8S[Kubernetes Cluster]
    GIT --> MONAPP[Monitoring Argo CD Application]
    MONAPP --> PROM[Prometheus Stack]
    GIT --> DASH[Grafana Dashboard ConfigMap]
    DASH --> GRAF[Grafana]
```

### Reconciliation model

1. The desired application configuration is stored in Git.
2. Jenkins can update the image tags in the Helm values file after a successful image publication.
3. Argo CD monitors the configured Git source.
4. Argo CD applies the desired state to the target Kubernetes namespace.
5. Automated synchronization, pruning, and self-healing are enabled in the ShopSphere and monitoring Applications.

This keeps deployment configuration reviewable and version-controlled rather than relying on manual changes made directly to the cluster.

---

## 🗂️ Repository Structure

```text
shopsphere-gitops/
├── argocd/
│   ├── shopsphere-application.yaml
│   ├── monitoring-application.yaml
│   └── monitoring-resources-application.yaml
│
└── apps/
    ├── shopsphere/
    │   └── shopsphere/
    │       ├── Chart.yaml
    │       ├── values.yaml
    │       ├── .helmignore
    │       └── templates/
    │           ├── _helpers.tpl
    │           ├── backend-configmap.yaml
    │           ├── backend-deployment.yaml
    │           ├── backend-service.yaml
    │           ├── frontend-configmap.yaml
    │           ├── frontend-deployment.yaml
    │           ├── frontend-service.yaml
    │           ├── hpa.yaml
    │           ├── ingress.yaml
    │           ├── limitrange.yaml
    │           ├── networkpolicy.yaml
    │           ├── pdb.yaml
    │           ├── postgres-service.yaml
    │           ├── postgres-statefulset.yaml
    │           ├── resourcequota.yaml
    │           └── serviceaccount.yaml
    │
    └── monitoring-resources/
        └── shopsphere-dashboard.yaml
```

---

## 📦 ShopSphere Helm Chart

The application chart is located at:

```text
apps/shopsphere/shopsphere/
```

The chart templates define the Kubernetes resources for the application and its supporting components.

| Template                    | Responsibility                         |
| :-------------------------- | :------------------------------------- |
| `backend-deployment.yaml`   | FastAPI backend Deployment             |
| `backend-service.yaml`      | Internal backend Service               |
| `backend-configmap.yaml`    | Backend non-secret configuration       |
| `frontend-deployment.yaml`  | Frontend Deployment                    |
| `frontend-service.yaml`     | Frontend Service                       |
| `frontend-configmap.yaml`   | Frontend non-secret configuration      |
| `postgres-statefulset.yaml` | PostgreSQL StatefulSet                 |
| `postgres-service.yaml`     | PostgreSQL Service                     |
| `hpa.yaml`                  | Horizontal Pod Autoscaler resources    |
| `ingress.yaml`              | Ingress routing configuration          |
| `networkpolicy.yaml`        | Pod network policy                     |
| `pdb.yaml`                  | PodDisruptionBudget                    |
| `limitrange.yaml`           | Namespace default resource constraints |
| `resourcequota.yaml`        | Namespace resource quota               |
| `serviceaccount.yaml`       | ServiceAccount resource                |
| `_helpers.tpl`              | Shared Helm template helpers           |

The exact rendered Kubernetes manifests depend on the chart templates and the values supplied to Helm.

---

## ⚙️ Application Configuration

The primary configuration file is:

```text
apps/shopsphere/shopsphere/values.yaml
```

### Image configuration

The current values file references these image repositories and tags:

| Component | Image repository                              | Configured tag |
| :-------- | :-------------------------------------------- | :------------- |
| Backend   | `public.ecr.aws/y3w0h4r5/shopsphere-backend`  | `15`           |
| Frontend  | `public.ecr.aws/y3w0h4r5/shopsphere-frontend` | `15`           |

These are the image references currently recorded in Git. The referenced images must exist and be pullable by the Kubernetes cluster for the workloads to start.

### Replica and autoscaling configuration

| Component | Initial replica count | HPA minimum | HPA maximum | CPU target |
| :-------- | --------------------: | ----------: | ----------: | ---------: |
| Backend   |                     2 |           2 |           5 |        70% |
| Frontend  |                     2 |           2 |           5 |        70% |

The chart values enable autoscaling for both backend and frontend.

### Container ports and Services

| Component  | Container port | Service type            | Service port |
| :--------- | -------------: | :---------------------- | -----------: |
| Backend    |           8000 | ClusterIP               |         8000 |
| Frontend   |           8080 | ClusterIP               |           80 |
| PostgreSQL |           5432 | Defined by chart values |         5432 |

### Resource requests and limits

The current values define the following resources:

| Component  | CPU request | Memory request | CPU limit | Memory limit |
| :--------- | ----------: | -------------: | --------: | -----------: |
| Backend    |        100m |          128Mi |      500m |        512Mi |
| Frontend   |         50m |           64Mi |      250m |        256Mi |
| PostgreSQL |        100m |          256Mi |      500m |        512Mi |

### Health probes

| Component | Probe     | Path         |
| :-------- | :-------- | :----------- |
| Backend   | Startup   | `/health`    |
| Backend   | Readiness | `/health/db` |
| Backend   | Liveness  | `/health`    |
| Frontend  | Readiness | `/`          |
| Frontend  | Liveness  | `/`          |

### PostgreSQL values

The current chart values specify:

- Image: `postgres:16-alpine`
- Storage request: `2Gi`
- Storage class: `standard`
- Port: `5432`

Storage provisioning depends on the target cluster's StorageClass and persistent volume support.

---

## 🔁 Argo CD Applications

Three Argo CD Application manifests are maintained in `argocd/`.

### 1. ShopSphere application

File:

```text
argocd/shopsphere-application.yaml
```

| Setting               | Configured value             |
| :-------------------- | :--------------------------- |
| Application name      | `shopsphere`                 |
| Argo CD namespace     | `argocd`                     |
| Source repository     | This GitOps repository       |
| Source path           | `apps/shopsphere/shopsphere` |
| Target revision       | `main`                       |
| Destination namespace | `shopsphere`                 |
| Sync                  | Automated                    |
| Prune                 | Enabled                      |
| Self-heal             | Enabled                      |

The Application uses the Helm chart in this repository. It ignores Deployment replica differences so that the Horizontal Pod Autoscaler can manage replica counts without Argo CD continuously reverting them.

The manifest sets `CreateNamespace=false`, so the `shopsphere` namespace must already exist before synchronization.

### 2. Monitoring stack

File:

```text
argocd/monitoring-application.yaml
```

This Application deploys the Prometheus Community `kube-prometheus-stack` Helm chart.

| Setting               | Configured value        |
| :-------------------- | :---------------------- |
| Application name      | `monitoring`            |
| Helm chart            | `kube-prometheus-stack` |
| Chart version         | `96.13.1`               |
| Release name          | `monitoring`            |
| Destination namespace | `monitoring`            |
| Namespace creation    | Enabled                 |
| Sync                  | Automated               |
| Prune                 | Enabled                 |
| Self-heal             | Enabled                 |

Selected values in the manifest:

- Alertmanager is disabled.
- Prometheus is configured with one replica.
- Prometheus retention is set to 3 days and a retention size of 2GB.
- Grafana is enabled.
- Grafana dashboard sidecar discovery is enabled using the `grafana_dashboard` label with label value `1`.
- Prometheus, Grafana, Prometheus Operator, kube-state-metrics, and node-exporter have resource requests and limits configured.
- Prometheus storage is configured with an empty `storageSpec`, so persistent storage is not defined by this manifest.

Grafana is configured to read administrator credentials from an existing Kubernetes Secret named `grafana-admin-credentials`. That Secret is a deployment prerequisite and is intentionally not stored in this repository.

### 3. Monitoring resources

File:

```text
argocd/monitoring-resources-application.yaml
```

This Application syncs the repository path:

```text
apps/monitoring-resources
```

It deploys resources into the `monitoring` namespace and uses automated sync, pruning, and self-healing. Namespace creation is disabled because the monitoring Application is responsible for creating the namespace.

---

## 📊 Monitoring Stack

The monitoring resources are designed around Prometheus and Grafana.

### Prometheus

Prometheus is installed through the `kube-prometheus-stack` Helm chart referenced by the monitoring Argo CD Application.

The configured stack includes Prometheus and Kubernetes metric components such as kube-state-metrics and node-exporter.

### Grafana dashboard provisioning

The dashboard ConfigMap is stored at:

```text
apps/monitoring-resources/shopsphere-dashboard.yaml
```

The ConfigMap uses the label:

```yaml
grafana_dashboard: "1"
```

The Grafana dashboard sidecar is configured to discover ConfigMaps with that label across namespaces.

The dashboard configuration includes panels intended to display:

- Cluster CPU usage
- Cluster memory usage
- Pod CPU usage
- Pod memory usage
- Pod container restart counts
- Running pod count

### Monitoring scope

The committed dashboard is focused on Kubernetes cluster and workload metrics. The current ShopSphere backend source does not include an explicitly configured FastAPI Prometheus instrumentation endpoint, so these resources should not be described as complete application-level HTTP monitoring.

> [!NOTE]
> Monitoring YAML being present in Git does not mean the stack has been deployed. The target cluster, Argo CD, required metric sources, and the `grafana-admin-credentials` Secret must be available.

---

## 🚀 Deployment Guide

### Prerequisites

Before syncing the applications, ensure that:

- A Kubernetes cluster is available and reachable.
- Argo CD is installed in the cluster.
- The `argocd` namespace exists.
- The `shopsphere` namespace exists, because its Application has `CreateNamespace=false`.
- The cluster can pull the backend and frontend image references in `values.yaml`.
- The required application configuration and secrets are supplied securely.
- The monitoring administrator Secret is created before deploying the monitoring stack.
- The cluster has a suitable StorageClass if PostgreSQL persistent storage is expected.

### Step 1 — Clone this repository

```bash
git clone https://github.com/malay-ranjan-panigrahi/shopsphere-gitops.git
cd shopsphere-gitops
```

### Step 2 — Review the Helm values

Review the application values before syncing:

```bash
cat apps/shopsphere/shopsphere/values.yaml
```

Update image repositories and tags only to images that have actually been published and are accessible to the cluster.

### Step 3 — Create the ShopSphere namespace

The ShopSphere Argo CD Application does not create its destination namespace:

```bash
kubectl create namespace shopsphere
```

If the namespace already exists, do not recreate it.

### Step 4 — Create the Grafana administrator Secret

The monitoring chart references a Secret named `grafana-admin-credentials` in the `monitoring` namespace.

Create the namespace first if it does not already exist:

```bash
kubectl create namespace monitoring
```

Then create the Secret without putting credentials into Git:

```bash
kubectl -n monitoring create secret generic grafana-admin-credentials \
  --from-literal=admin-user='<GRAFANA_ADMIN_USER>' \
  --from-literal=admin-password='<STRONG_GRAFANA_PASSWORD>'
```

Replace the placeholders with secure values. Do not commit the command with real credentials or store the values in this repository.

### Step 5 — Register the Argo CD Applications

Apply the ShopSphere Application:

```bash
kubectl apply -f argocd/shopsphere-application.yaml
```

Apply the monitoring stack Application:

```bash
kubectl apply -f argocd/monitoring-application.yaml
```

Apply the monitoring resources Application:

```bash
kubectl apply -f argocd/monitoring-resources-application.yaml
```

Argo CD will then reconcile each Application according to its sync policy.

### Step 6 — Review synchronization status

```bash
kubectl get applications -n argocd
```

Review the target namespaces:

```bash
kubectl get pods -n shopsphere
kubectl get pods -n monitoring
```

These commands are for deployment-time verification; they do not replace reviewing Argo CD Application health and synchronization status.

---

## 🔐 Security and Operational Notes

- Do not commit Kubernetes Secret manifests containing real credentials.
- Keep Grafana administrator credentials outside Git and create the required Secret securely.
- Use least-privilege service accounts and IAM permissions.
- Confirm that container image tags refer to published, accessible images.
- Review resource requests and limits against the capacity of the target cluster.
- Confirm that the target cluster supports the requested storage class and persistent volume provisioning.
- Review Argo CD diffs before synchronizing significant changes.
- Remember that automated pruning can delete resources removed from the Git source.
- Keep production-specific values and secrets separate from non-production configuration.

---

## 🛠️ Troubleshooting

<details>
<summary><strong>Argo CD Application is OutOfSync</strong></summary>

Review the Application diff and sync status in Argo CD. Confirm that the repository URL, target revision, and source path are correct.

```bash
kubectl get applications -n argocd
```

</details>

<details>
<summary><strong>Pods show ImagePullBackOff</strong></summary>

Confirm that the image repository and tag in `values.yaml` exist and that the cluster can authenticate to and pull from the registry.

```bash
kubectl get pods -n shopsphere
kubectl describe pod <POD_NAME> -n shopsphere
```

</details>

<details>
<summary><strong>Grafana cannot load administrator credentials</strong></summary>

Confirm that the Secret exists in the `monitoring` namespace and that its key names match the chart configuration.

```bash
kubectl get secret grafana-admin-credentials -n monitoring
```

Do not print secret values into terminal logs or share them in issue reports.

</details>

<details>
<summary><strong>Grafana dashboard is not appearing</strong></summary>

Confirm that the dashboard ConfigMap is present in the monitoring namespace and has the label expected by the Grafana sidecar:

```bash
kubectl get configmaps -n monitoring --show-labels
```

Also confirm that the Grafana dashboard sidecar is enabled and can discover ConfigMaps across namespaces.

</details>

<details>
<summary><strong>Persistent volume is not binding</strong></summary>

Check whether the cluster has the StorageClass configured in the chart values and inspect the PersistentVolumeClaim events:

```bash
kubectl get storageclass
kubectl get pvc -n shopsphere
```

</details>

---

## 👤 Maintainer

<div align="center">

**Malay Ranjan Panigrahi**

[GitHub Profile](https://github.com/malay-ranjan-panigrahi) ·
[ShopSphere Application](https://github.com/malay-ranjan-panigrahi/shopsphere) ·
[ShopSphere Infrastructure](https://github.com/malay-ranjan-panigrahi/shopsphere-infra)

<br>

_Declarative Deployments · Kubernetes · Helm · Argo CD · Observability_

</div>
