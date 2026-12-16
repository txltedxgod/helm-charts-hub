# helm-charts-hub

[English](README.md) · [Українська](README.uk.md)

> Production-ready collection of **Helm 3** Kubernetes charts for stateless microservices and stateful Redis workloads.

[![Helm](https://img.shields.io/badge/Helm-v3.14%2B-0F1689?style=flat-square&logo=helm)](https://helm.sh)
[![Kubernetes](https://img.shields.io/badge/Kubernetes-1.28%2B-326CE5?style=flat-square&logo=kubernetes)](https://kubernetes.io)
[![CI](https://img.shields.io/badge/CI-Lint_&_Test-2088FF?style=flat-square&logo=githubactions)](.github/workflows/lint-test.yaml)
[![License](https://img.shields.io/badge/License-MIT-blue?style=flat-square)](LICENSE)

---

## Included Charts

| Chart | Version | App Version | Description |
|-------|---------|-------------|-------------|
| **`generic-microservice`** | `1.2.0` | `1.0.0` | Standard chart for stateless web services with `Deployment`, `Service`, `ServiceAccount`, `Ingress`, `HorizontalPodAutoscaler`, and HTTP probes. |
| **`redis-ha`** | `2.1.0` | `7.2.4` | Redis `StatefulSet` with a headless `Service` (`<release>-redis-headless`) and configurable `volumeClaimTemplates` persistence. |

---

## Repository Structure

```text
helm-charts-hub/
├── .github/workflows/
│   ├── ci.yml
│   └── lint-test.yaml
└── charts/
    ├── generic-microservice/
    │   ├── Chart.yaml
    │   ├── values.yaml
    │   └── templates/
    │       ├── deployment.yaml
    │       ├── hpa.yaml
    │       ├── ingress.yaml
    │       ├── service.yaml
    │       └── serviceaccount.yaml
    └── redis-ha/
        ├── Chart.yaml
        ├── values.yaml
        └── templates/
            ├── service-headless.yaml
            └── statefulset.yaml
```

---

## Quick Start

```bash
# 1. Lint all charts
helm lint charts/generic-microservice
helm lint charts/redis-ha

# 2. Render manifests locally without installing
helm template my-app charts/generic-microservice
helm template my-redis charts/redis-ha

# 3. Dry-run install against a cluster
helm install my-app charts/generic-microservice \
  --set image.repository=ghcr.io/myorg/api \
  --set image.tag=v1.0.0 \
  --dry-run

# 4. Install or upgrade Redis StatefulSet
helm upgrade --install my-redis charts/redis-ha \
  --namespace storage --create-namespace
```

---

## Configuration

### `generic-microservice`

| Parameter | Default | Description |
|-----------|---------|-------------|
| `replicaCount` | `2` | Replica count (used when `autoscaling.enabled=false`) |
| `image.repository` | `nginx` | Container image repository |
| `image.tag` | `"1.25-alpine"` | Container image tag |
| `image.pullPolicy` | `IfNotPresent` | Image pull policy |
| `serviceAccount.create` | `true` | Create a dedicated `ServiceAccount` |
| `serviceAccount.name` | `""` | Custom `ServiceAccount` name (defaults to `<release>-sa` when created) |
| `service.type` | `ClusterIP` | Kubernetes `Service` type |
| `service.port` | `80` | Service port |
| `service.targetPort` | `80` | Container target port |
| `ingress.enabled` | `true` | Enable `Ingress` resource |
| `ingress.className` | `"nginx"` | Ingress class name |
| `autoscaling.enabled` | `true` | Enable `HorizontalPodAutoscaler` (`autoscaling/v2`) |
| `autoscaling.minReplicas` | `2` | Minimum HPA replicas |
| `autoscaling.maxReplicas` | `10` | Maximum HPA replicas |
| `autoscaling.targetCPUUtilizationPercentage` | `75` | Target CPU utilization percentage |
| `livenessProbe.httpGet.path` | `/` | Liveness probe HTTP path |
| `readinessProbe.httpGet.path` | `/` | Readiness probe HTTP path |

### `redis-ha`

| Parameter | Default | Description |
|-----------|---------|-------------|
| `replicas` | `3` | Number of Redis `StatefulSet` pods |
| `image.repository` | `redis` | Redis container image repository |
| `image.tag` | `"7.2-alpine"` | Redis container image tag |
| `image.pullPolicy` | `IfNotPresent` | Image pull policy |
| `persistence.enabled` | `true` | Enable `volumeClaimTemplates` (uses `emptyDir` when `false`) |
| `persistence.size` | `10Gi` | Persistent volume claim size |
| `persistence.storageClass` | `"gp3"` | StorageClass name for PVCs |
| `resources.requests.cpu` | `100m` | CPU request per pod |
| `resources.requests.memory` | `256Mi` | Memory request per pod |
| `resources.limits.cpu` | `500m` | CPU limit per pod |
| `resources.limits.memory` | `1Gi` | Memory limit per pod |

> Note: `redis-ha` deploys a Redis `StatefulSet` and headless `Service` (`<release>-redis-headless`). Sentinel sidecar containers are not included in this chart.

---

## License

[MIT](LICENSE)
