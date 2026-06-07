# CLAUDE.md — Istio in Action

## Project Overview

Hands-on demo of **Istio** service mesh capabilities on a local Minikube cluster. Uses simple Python microservices (frontend + backend) to showcase traffic management, security, observability, and resilience features.

## Tech Stack

- **Apps**: Python/Flask (frontend, backend)
- **Platform**: Minikube (profile: `istio-demo`)
- **Tool**: Istio service mesh (istioctl)
- **Dashboards**: Kiali, Grafana, Jaeger, Prometheus
- **Container**: Docker (images built inside Minikube's Docker daemon)

## Project Structure

```
apps/                  # Application source code
  frontend/            # Public-facing Flask app
  backend/             # Internal API (v1 and v2 via env toggle)
istio/                 # Istio custom resources
  gateway.yaml                 # Ingress gateway
  destination-rule.yaml        # Subsets (v1, v2)
  traffic-v1-only.yaml         # 100% to v1
  traffic-50-50.yaml           # 50/50 split
  traffic-canary.yaml          # 90/10 canary
  traffic-header-routing.yaml  # Header-based routing
  fault-injection.yaml         # Delay/abort injection
  retry-policy.yaml            # Automatic retries
  circuit-breaker.yaml         # Circuit breaker pattern
  peer-authentication.yaml     # mTLS enforcement
  authorization-policy.yaml    # Service-level authz
k8s/                   # Base Kubernetes manifests (frontend, backend v1/v2, services)
scripts/               # Numbered automation scripts (01–05 + open-dashboards)
```

## Scripts Convention

All scripts are in `scripts/` and numbered sequentially:
- `01-install-prerequisites.sh` — Installs minikube, kubectl, istioctl via Homebrew
- `02-start-cluster.sh` — Creates Minikube cluster and installs Istio
- `03-deploy-app.sh` — Builds images, enables sidecar injection, deploys app
- `04-demo-scenarios.sh` — Interactive walkthrough of Istio features
- `05-teardown.sh` — Destroys cluster (has confirmation prompt)
- `open-dashboards.sh` — Opens Kiali, Grafana, Jaeger, Prometheus

Scripts use `#!/usr/bin/env bash` and `set -euo pipefail`.

## Key Concepts

- **Traffic splitting** via VirtualService weight rules (v1-only, 50-50, canary, header-based)
- **Resilience**: fault injection (delays + aborts), retries, circuit breakers
- **Security**: mTLS via PeerAuthentication, service AuthorizationPolicy
- The backend simulates delays via `SIMULATE_DELAY` env var for resilience testing
- Backend v1 vs v2 is controlled by `APP_VERSION` env var

## Conventions

- All Kubernetes resources use the `istio-demo` namespace
- Namespace has `istio-injection: enabled` label for automatic sidecar injection
- Emoji prefixes in script output for readability (⛵, ✅, 🗑️)
- Docker images are built locally in Minikube's Docker daemon (no registry push)
