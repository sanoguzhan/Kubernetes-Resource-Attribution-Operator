# Krato — Kubernetes Resource Attribution Operator

[![Go Version](https://img.shields.io/badge/go-1.26-blue)](https://golang.org)
[![License](https://img.shields.io/badge/license-Apache%202.0-blue)](LICENSE)

Krato is a Kubernetes-native operator that attributes infrastructure resource consumption (CPU, memory) to logical application owners — teams, services, namespaces, or GitOps applications.

It connects cluster telemetry with ownership models, making resource usage transparent and actionable directly inside the Kubernetes control plane.

---

## Overview

Kubernetes exposes raw metrics per pod or node, but organizations struggle to answer higher-level questions:

- Which team is consuming the most CPU?
- Which deployment increased cluster usage after a rollout?
- Which services are over-provisioned?

Krato answers these by introducing a `ResourceAttribution` Custom Resource that maps workloads to logical owners and periodically aggregates their resource usage.

---

## Architecture

```
User applies ResourceAttribution CR
           │
           ▼
Controller reconciles (on change)
           │
           └── Validate spec, set Ready condition

Collector loop (every --collect-interval, leader only)
           │
           ├── List all ResourceAttributions, group them by metrics backend
           │
           ├── List pods matching each spec.selector
           │
           ├── Query each backend once for all those pods (requests / metrics-server / prometheus)
           │
           ├── Group pods by workload owner (Deployment / StatefulSet / Job — future)
           │
           ├── Apply pricing (noop / AWS EC2 — future)
           │
           └── Export totals as krato_attribution_* gauges on /metrics

Prometheus scrapes /metrics and stores the history
```

### Internal Packages

```
internal/
├── controller/         # Validates ResourceAttributions, sets the Ready condition
├── collector/          # Loop that collects usage for all attributions every --collect-interval
├── source/             # Pluggable usage backends, queried in bulk
│   ├── source.go       # Source interface and backend selection
│   ├── requests.go     # Fallback: pod spec resource requests
│   ├── metricserver.go # Kubernetes metrics-server backend
│   └── prometheus.go   # Prometheus backend
├── metrics/            # Exported krato_attribution_* Prometheus gauges
├── attribution/        # Engine: groups pods by workload, applies pricing
│   └── engine.go
└── pricing/            # Pluggable pricing backends
    ├── provider.go     # PricingProvider interface
    ├── noop.go         # Returns $0 (default)
    └── aws.go          # AWS EC2 pricing API (future)
```

---

## Custom Resource

### ResourceAttribution

Defines a logical ownership boundary and holds attribution results.

```yaml
apiVersion: attribution.krato.io/v1alpha1
kind: ResourceAttribution
metadata:
  name: payments-team
spec:
  selector:
    matchLabels:
      team: payments
  namespace: payments          # optional — omit for all namespaces
```

After reconciliation, the status reports whether the spec is valid:

```yaml
status:
  conditions:
    - type: Ready
      status: "True"
      reason: Configured
      message: "Spec is valid; usage is collected by the collector loop"
```

Usage is not written to the status. It is exported as Prometheus metrics (see [Exported Metrics](#exported-metrics)).

---

## Spec Fields

| Field | Type | Required | Default | Description |
|---|---|---|---|---|
| `selector` | `LabelSelector` | yes | — | Matches pods to attribute |
| `namespace` | `string` | no | all | Scope to a specific namespace |

---

## Exported Metrics

Served on the manager's `/metrics` endpoint, labelled by `namespace` and `attribution`:

| Metric | Description |
|---|---|
| `krato_attribution_cpu_cores` | CPU of the selected pods, in cores |
| `krato_attribution_memory_bytes` | Memory of the selected pods, in bytes |
| `krato_attribution_pods` | Running or pending pods selected |

With the `request` backend the values are requested resources; with `metrics-server` and `prometheus` they are actual usage. A series disappears when its ResourceAttribution is deleted or its collection fails.

### Grafana Dashboard

The chart ships a dashboard, **Krato / Resource Attribution**, with totals, CPU/memory/pods over time per attribution, and a table of average and peak usage for the selected time range. It is a ConfigMap labelled `grafana_dashboard: "1"`, which Grafana's dashboard sidecar picks up.

To install the operator together with Prometheus (30 days of persistent history) and Grafana:

```bash
helm upgrade --install krato charts/krato -n krato-system --create-namespace \
  --set kube-prometheus-stack.enabled=true \
  --set metrics.enable=true \
  --set prometheus.enable=true

kubectl -n krato-system get secret krato-grafana -o jsonpath='{.data.admin-password}' | base64 -d
kubectl -n krato-system port-forward svc/krato-grafana 3000:80
```

Then open http://localhost:3000 and log in as `admin`. For a Grafana of your own, set `grafanaDashboard.enable=true` if it runs the dashboard sidecar, or import [`charts/krato/dashboards/krato-attribution.json`](charts/krato/dashboards/krato-attribution.json).

---

## Configuration Flags

| Flag | Default | Description |
|---|---|---|
| `--metrics-bind-address` | `:8080` | Prometheus metrics endpoint |
| `--health-probe-bind-address` | `:8081` | Liveness/readiness probe endpoint |
| `--leader-elect` | `false` | Enable leader election for HA |
| `--max-concurrent-reconciles` | `1` | Concurrent reconcilers per controller |
| `--collect-interval` | `30s` | How often usage is collected for all ResourceAttributions; match it to the Prometheus scrape interval |
| `--metrics-backend` | `none` | Metrics source: `none`, `metrics-server`, `prometheus` |
| `--metrics-backend-address` | `""` | Endpoint for prometheus or custom backend |

---

## Metrics Backends

| Backend | Flag value | Accuracy | Requirement |
|---|---|---|---|
| Pod spec requests | `none` | Requested capacity | Always available |
| Kubernetes metrics-server | `metrics-server` | Actual usage | metrics-server installed |
| Prometheus | `prometheus` | Actual usage | `--metrics-backend-address` required |

---

## Getting Started

### Prerequisites

- Go 1.26+
- kubectl
- kubebuilder v4
- A running Kubernetes cluster (local: kind or minikube)

### Local Development

```bash
# Clone the repo
git clone https://github.com/sanoguzhan/krato
cd krato

# Install CRDs into the cluster
make install

# Run the operator locally (uses current kubeconfig)
make run

# Apply a sample CR
kubectl apply -f config/samples/attribution_v1alpha1_resourceattribution.yaml

# Watch status updates
kubectl get resourceattribution payments-team -w
```

### Full Dev Environment (Prometheus + Grafana)

The [Taskfile](Taskfile.yml) runs Krato with Prometheus, Grafana and a demo workload in a local kind cluster. It needs Docker, [kind](https://kind.sigs.k8s.io/), Helm and [Task](https://taskfile.dev/).

```bash
task dev:up        # kind cluster + Krato + Prometheus + Grafana + demo workload
task dev:grafana   # Grafana on http://localhost:3000, prints the admin password
task dev:reload    # rebuild and restart the operator after a code change
task dev:run       # or run the operator from your machine (metrics on :8080)
task dev:down      # delete the cluster
```

The tasks use their own kubeconfig, `bin/krato-dev.kubeconfig`, and never your current kubectl context. Run `task` to list all tasks.

### Build and Deploy

```bash
export IMG=ghcr.io/sanoguzhan/krato:latest

make docker-build docker-push IMG=$IMG
make deploy IMG=$IMG
```

---

## Development

```bash
# Regenerate CRDs and RBAC from types and markers
make manifests

# Regenerate DeepCopy methods
make generate

# Run linter
make lint

# Run unit tests
make test

# Run end-to-end tests (requires kind cluster)
make test-e2e
```

---

## Roadmap

| Feature | Status |
|---|---|
| CPU + memory aggregation via pod requests | Done |
| Label-based ownership | Done |
| Kubernetes metrics-server backend | Done |
| Prometheus backend | Done |
| Background collector with batched backend queries | Done |
| Prometheus metrics export (`krato_attribution_*`) | Done |
| Grafana dashboard | Done |
| Persistent history (bundled kube-prometheus-stack, optional) | Done |
| Workload grouping (Deployment / StatefulSet / Job) | Planned |
| AWS EC2 cost estimation | Planned |
| Budget policies per attribution | Planned |
| Storage (PVC) attribution | Planned |
| Network ingress/egress attribution | Planned |
| Multi-cluster aggregation | Planned |

---

## License

Apache 2.0 — see [LICENSE](LICENSE).
