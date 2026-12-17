# helm-charts-hub

[English](README.md) · [Українська](README.uk.md)

[![CI](https://github.com/txltedxgod/helm-charts-hub/actions/workflows/ci.yml/badge.svg)](https://github.com/txltedxgod/helm-charts-hub/actions/workflows/ci.yml)
![License: MIT](https://img.shields.io/badge/License-MIT-3DA639.svg)

| Chart | Version | App Version | Description |

## Highlights

- **Focused - codebase** — structured around `charts/ (generic-microservice, redis-ha)`.
- **Automated verification** — includes local checks and GitHub Actions CI.

---

## Architecture

```mermaid
flowchart LR
    CFG[Templates & Variables] --> TOOL[IaC / Validation CLI]
    TOOL --> INFRA[Target Environment]
```

## Project layout

```text
charts/ (generic-microservice, redis-ha)
```

## Quick start

```bash
helm lint charts/generic-microservice charts/redis-ha
```

## Testing

```bash
helm template test-app charts/generic-microservice
```

## License

[MIT](LICENSE)
