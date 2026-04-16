# FluxScale

**Production-Grade Microservices & DevOps Platform**

---

## What is this?

FluxScale is something I built to go deep — not another tutorial project where you deploy a hello-world app and call it done.

The goal was to build a platform that actually resembles what you'd find inside a mid-sized tech company: multiple services talking to each other, async messaging via Kafka, GitOps deployments, full observability, and documented failure scenarios with real debug playbooks.

Everything here is intentional. If a design decision was made, there's a reason for it — documented either in the code comments or in `docs/decisions/`.

---

## The system at a glance

Four microservices sit behind an ALB ingress:

- **auth-service** — issues and validates JWT tokens. Everything authenticated goes through here first.
- **order-service** — accepts orders via REST, publishes events to Kafka.
- **inventory-service** — handles stock reads with caching.
- **worker-service** — consumes Kafka events asynchronously, processes orders in the background.

The infrastructure underneath: EKS on spot instances (single AZ for cost), ArgoCD watching `main` for GitOps deployments, Prometheus + Grafana + Loki for observability, and AWS Secrets Manager via IRSA so no credentials ever touch a pod.

```
Internet → ALB → Ingress
                  ├── auth-service
                  ├── order-service ──→ Kafka ──→ worker-service
                  └── inventory-service
```

Full architecture: [docs/architecture/overview.md](docs/architecture/overview.md)

---

## Tech stack

| Layer | What | Why |
|---|---|---|
| Orchestration | Kubernetes (EKS, spot nodes) | Industry standard, cost-aware |
| GitOps | ArgoCD | Merge to main = auto deploy. Full audit trail. |
| Messaging | Kafka via Strimzi operator | Async decoupling, replay capable |
| Observability | Prometheus + Grafana + Loki + Jaeger | Metrics, logs, traces — the full picture |
| IaC | Terraform (modular) | Reproducible, versioned infra |
| CI/CD | GitHub Actions | Native to the repo |
| Secrets | AWS Secrets Manager + IRSA | Zero credentials inside pods |
| Services | Python + FastAPI | Async, typed, auto-documented |
| Local dev | kind (Kubernetes in Docker) | Free, fast, closest to real k8s |

---

## Repository layout

```
FluxScale/
├── infra/                  # Terraform — VPC, EKS, ECR, IAM
│   ├── modules/            # Reusable modules, one per resource type
│   └── env/dev/            # Dev environment wires the modules together
│
├── services/               # All microservice code
│   ├── auth-service/       # JWT issuance and validation
│   ├── order-service/      # Order REST API + Kafka producer
│   ├── inventory-service/  # Stock reads with cache
│   └── worker-service/     # Kafka consumer + async processing
│
├── k8s/                    # Kubernetes manifests
│   ├── base/               # Raw manifests, no env-specific values
│   └── overlays/dev/       # Kustomize patches for dev
│
├── cicd/                   # GitHub Actions workflow YAML
├── argocd/                 # ArgoCD Application manifests
│
├── observability/
│   ├── prometheus/         # Alert rules and scrape configs
│   ├── grafana/            # Dashboard JSON exports
│   ├── loki/               # Log aggregation config
│   └── jaeger/             # Distributed tracing
│
├── load-test/              # k6 load test scripts
│
├── scripts/
│   ├── failure-simulation/ # Scripts that intentionally break things
│   └── cluster-management/ # Start, stop, teardown the cluster
│
└── docs/
    ├── architecture/       # System diagrams and overviews
    ├── decisions/          # ADRs — why things were built the way they were
    └── runbooks/           # How to debug specific failure scenarios
```

---

## Running locally

You need: `docker`, `kind`, `kubectl`, `helm`. Nothing else.

```bash
git clone https://github.com/AYUSHMOHANJHA/FluxScale.git
cd FluxScale

# Spin up a 3-node local cluster (control plane + 2 workers)
kind create cluster --config k8s/kind-config.yaml

# Verify nodes are ready
kubectl get nodes

# Deploy all services
kubectl apply -f k8s/base/
```

Full guide with troubleshooting: [docs/runbooks/local-setup.md](docs/runbooks/local-setup.md)

---

## Deploying to AWS

Costs roughly $20–25 for the full build. Spot instances + single AZ keeps it low.
There's a teardown script — run it at end of day to stop the billing.

```bash
cd infra/env/dev
terraform init
terraform apply
```

Step-by-step: [docs/runbooks/aws-deploy.md](docs/runbooks/aws-deploy.md)
Stop billing: [scripts/cluster-management/teardown.sh](scripts/cluster-management/teardown.sh)

---

## Failure simulations

This is the part that makes the project actually useful for learning production systems.

Each scenario below has a script that triggers the failure and a runbook that walks through how to diagnose and fix it — the same way you would during an actual incident.

| Scenario | Trigger | Debug runbook |
|---|---|---|
| Latency spike | `scripts/failure-simulation/latency.sh` | [docs/runbooks/debug-latency.md](docs/runbooks/debug-latency.md) |
| Pod CrashLoopBackOff | `scripts/failure-simulation/crashloop.sh` | [docs/runbooks/debug-crashloop.md](docs/runbooks/debug-crashloop.md) |
| Kafka consumer lag | `scripts/failure-simulation/kafka-lag.sh` | [docs/runbooks/debug-kafka-lag.md](docs/runbooks/debug-kafka-lag.md) |
| OOMKilled pod | `scripts/failure-simulation/oom.sh` | [docs/runbooks/debug-oom.md](docs/runbooks/debug-oom.md) |
| Node failure | `scripts/failure-simulation/node-drain.sh` | [docs/runbooks/debug-node-failure.md](docs/runbooks/debug-node-failure.md) |
| DDoS simulation | `load-test/ddos.js` | [docs/runbooks/debug-ddos.md](docs/runbooks/debug-ddos.md) |

---

## Branch strategy

```
feature/* ──→ dev ──→ main
                       ↓
                  ArgoCD syncs cluster
```

`main` is always deployable. ArgoCD watches it — anything that merges there goes to the cluster automatically. Branch protection enforces PRs and blocks force pushes.

Commit format: `feat(scope): what and why` — every commit message explains the decision, not just the action.

---

## Architecture decisions

Major decisions are documented as ADRs in `docs/decisions/`. Worth reading if you want to understand why something was built a specific way rather than the obvious alternative.

- [ADR 001 — FastAPI over Flask](docs/decisions/001-why-fastapi-not-flask.md)
- [ADR 002 — Strimzi over MSK](docs/decisions/002-why-strimzi-not-msk.md)
- [ADR 003 — Spot instances strategy](docs/decisions/003-spot-instance-strategy.md)

---

## Cost breakdown

| Resource | Type | Est. cost |
|---|---|---|
| EKS cluster | Control plane | ~$0.10/hr |
| Worker nodes | t3.medium spot x2 | ~$0.02/hr |
| ECR | Image storage | ~$0.01/GB |
| ALB | Load balancer | ~$0.02/hr |
| Total (8hr day) | | ~$3–4/day |

Teardown script kills everything when you're done. Total for the full 10-day build: ~$20–25.

---

## About

Built by **Ayush Mohan Jha** — Senior DevOps / Platform Engineer with 6 years across IBM, American Express, and Kaleyra.

[LinkedIn](https://linkedin.com/in/ayushmohanjha) · [ayushjha171@gmail.com](mailto:ayushjha171@gmail.com)
