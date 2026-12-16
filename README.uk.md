# helm-charts-hub

[English](README.md) · [Українська](README.uk.md)

> Колекція **Helm 3** чартів для Kubernetes: веб-сервіси без стану (`generic-microservice`) та Redis `StatefulSet` (`redis-ha`).

[![Helm](https://img.shields.io/badge/Helm-v3.14%2B-0F1689?style=flat-square&logo=helm)](https://helm.sh)
[![Kubernetes](https://img.shields.io/badge/Kubernetes-1.28%2B-326CE5?style=flat-square&logo=kubernetes)](https://kubernetes.io)
[![CI](https://img.shields.io/badge/CI-Lint_&_Test-2088FF?style=flat-square&logo=githubactions)](.github/workflows/lint-test.yaml)
[![License](https://img.shields.io/badge/License-MIT-blue?style=flat-square)](LICENSE)

---

## Чарти в репозиторії

| Чарт | Версія | Версія застосунку | Опис |
|------|--------|-------------------|------|
| **`generic-microservice`** | `1.2.0` | `1.0.0` | Універсальний чарт для веб-сервісів: `Deployment`, `Service`, `ServiceAccount`, `Ingress`, `HorizontalPodAutoscaler` та HTTP-проби. |
| **`redis-ha`** | `2.1.0` | `7.2.4` | Redis `StatefulSet` з headless `Service` (`<release>-redis-headless`) та підтримкою `volumeClaimTemplates`. |

---

## Структура репозиторію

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

## Швидкий старт

```bash
# 1. Перевірка синтаксису та структури чартів
helm lint charts/generic-microservice
helm lint charts/redis-ha

# 2. Локальний рендеринг маніфестів без встановлення
helm template my-app charts/generic-microservice
helm template my-redis charts/redis-ha

# 3. Пробне встановлення (--dry-run) у кластер
helm install my-app charts/generic-microservice \
  --set image.repository=ghcr.io/myorg/api \
  --set image.tag=v1.0.0 \
  --dry-run

# 4. Встановлення або оновлення Redis StatefulSet
helm upgrade --install my-redis charts/redis-ha \
  --namespace storage --create-namespace
```

---

## Конфігурація

### `generic-microservice`

| Параметр | За замовчуванням | Опис |
|----------|------------------|------|
| `replicaCount` | `2` | Кількість реплік (коли `autoscaling.enabled=false`) |
| `image.repository` | `nginx` | Репозиторій контейнерного образу |
| `image.tag` | `"1.25-alpine"` | Тег образу |
| `image.pullPolicy` | `IfNotPresent` | Політика завантаження образу |
| `serviceAccount.create` | `true` | Створювати окремий `ServiceAccount` |
| `serviceAccount.name` | `""` | Назва `ServiceAccount` (за замовчуванням `<release>-sa`) |
| `service.type` | `ClusterIP` | Тип `Service` у Kubernetes |
| `service.port` | `80` | Порт сервісу |
| `service.targetPort` | `80` | Цільовий порт контейнера |
| `ingress.enabled` | `true` | Увімкнути `Ingress` |
| `ingress.className` | `"nginx"` | Клас Ingress-контролера |
| `autoscaling.enabled` | `true` | Увімкнути `HorizontalPodAutoscaler` (`autoscaling/v2`) |
| `autoscaling.minReplicas` | `2` | Мінімальна кількість реплік HPA |
| `autoscaling.maxReplicas` | `10` | Максимальна кількість реплік HPA |
| `autoscaling.targetCPUUtilizationPercentage` | `75` | Цільове завантаження CPU (%) |
| `livenessProbe.httpGet.path` | `/` | HTTP-шлях для liveness-проби |
| `readinessProbe.httpGet.path` | `/` | HTTP-шлях для readiness-проби |

### `redis-ha`

| Параметр | За замовчуванням | Опис |
|----------|------------------|------|
| `replicas` | `3` | Кількість подів Redis `StatefulSet` |
| `image.repository` | `redis` | Репозиторій образу Redis |
| `image.tag` | `"7.2-alpine"` | Тег образу Redis |
| `image.pullPolicy` | `IfNotPresent` | Політика завантаження образу |
| `persistence.enabled` | `true` | Увімкнути `volumeClaimTemplates` (інакше `emptyDir`) |
| `persistence.size` | `10Gi` | Розмір тому для збереження даних |
| `persistence.storageClass` | `"gp3"` | Назва `StorageClass` для PVC |
| `resources.requests.cpu` | `100m` | Запит CPU на под |
| `resources.requests.memory` | `256Mi` | Запит пам'яті на под |
| `resources.limits.cpu` | `500m` | Ліміт CPU на под |
| `resources.limits.memory` | `1Gi` | Ліміт пам'яті на под |

> Примітка: чарт `redis-ha` розгортає Redis `StatefulSet` та headless `Service` (`<release>-redis-headless`). Контейнери Sentinel до цього чарту не входять.

---

## Ліцензія

[MIT](LICENSE)
