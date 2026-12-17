# helm-charts-hub

[English](README.md) · [Українська](README.uk.md)

[![CI](https://github.com/txltedxgod/helm-charts-hub/actions/workflows/ci.yml/badge.svg)](https://github.com/txltedxgod/helm-charts-hub/actions/workflows/ci.yml)
![License: MIT](https://img.shields.io/badge/License-MIT-3DA639.svg)

| Чарт | Версія | Версія застосунку | Опис |

## Ключові особливості

- **Чітка структура на -** — основні компоненти зосереджені в `charts/ (generic-microservice, redis-ha)`.
- **Автоматична перевірка** — локальні тести та GitHub Actions CI.

---

## Архітектура

```mermaid
flowchart LR
    CFG[Шаблони та змінні] --> TOOL[IaC / Валідація CLI]
    TOOL --> INFRA[Цільове середовище]
```

## Структура проєкту

```text
charts/ (generic-microservice, redis-ha)
```

## Швидкий старт

```bash
helm lint charts/generic-microservice charts/redis-ha
```

## Тестування

```bash
helm template test-app charts/generic-microservice
```

## Ліцензія

[MIT](LICENSE)
