# Kubernetes Metrics Pipeline

A production-grade observability stack on Kubernetes — Prometheus for scraping, Thanos for long-term storage, MinIO as the S3 backend, and Grafana for dashboards. No cloud provider required.

## Architecture

![Architecture Diagram](kubernetes-metrics-pipeline.jpg)

### Why each component exists

| Component | Role | Why not just Prometheus? |
|---|---|---|
| **Prometheus** | Scrapes and stores metrics locally | Short retention (2h) — pods are ephemeral |
| **Thanos Sidecar** | Ships TSDB blocks to object storage | Bridges Prometheus and long-term storage |
| **MinIO** | S3-compatible object store | No cloud account needed — runs in-cluster |
| **Thanos Store Gateway** | Reads historical blocks from MinIO | Prometheus only sees its local 2h window |
| **Thanos Query** | Fan-out query layer | Merges recent (sidecar) + historical (store gateway) seamlessly |
| **Thanos Compactor** | Downsamples + merges old blocks | Keeps MinIO storage lean over time |
| **Grafana** | Dashboards | Queries Thanos Query for the full time range |

## Stack

| Component | Chart / Image | Namespace |
|---|---|---|
| MinIO | `minio/minio` | `minio` |
| kube-prometheus-stack | `prometheus-community/kube-prometheus-stack` | `monitoring` |
| Thanos Query | `quay.io/thanos/thanos:v0.35.1` | `thanos` |
| Thanos Store Gateway | `quay.io/thanos/thanos:v0.35.1` | `thanos` |
| Thanos Compactor | `quay.io/thanos/thanos:v0.35.1` | `thanos` |

> Thanos uses the official `quay.io/thanos/thanos` image directly rather than the Bitnami Helm chart,
> which was deprecated from Docker Hub in August 2025.

## Prerequisites

- Kubernetes cluster (tested on k3s v1.33, works on any distribution)
- Helm 3
- kubectl
- A storage class that supports `ReadWriteOnce` (k3s ships `local-path` by default)
- An ingress controller for Grafana access (Traefik, ingress-nginx, etc.) — optional

## Directory Structure

```
.
├── minio/
│   ├── values.yaml.template    # Copy to values.yaml and fill in credentials
│   └── INSTALL.md
├── monitoring/
│   ├── values.yaml.template    # Copy to values.yaml and fill in domain/password
│   ├── dashboards/
│   │   └── app-metrics-example.yaml   # Example Grafana dashboard ConfigMap
│   └── INSTALL.md
├── thanos/
│   ├── query.yaml
│   ├── storegateway.yaml
│   ├── compactor.yaml
│   ├── objstore-secret.yaml.template  # Manual secret creation (no Vault needed)
│   └── INSTALL.md
└── examples/
    └── servicemonitor.yaml     # How to add Prometheus scraping to any app
```

## Install Order

Dependencies flow in one direction — install in this sequence:

```
1. MinIO          →  provides S3-compatible storage
2. monitoring     →  Prometheus scrapes cluster; sidecar ships blocks to MinIO
3. thanos         →  Query + Store Gateway + Compactor connect the pieces
```

See each component's `INSTALL.md` for exact commands.

## Instrumenting Your Own App

Once the pipeline is running, adding Prometheus metrics to any app takes two steps:

1. Expose a `/metrics` endpoint from your app (use a Prometheus client library, or add an exporter sidecar)
2. Apply a `ServiceMonitor` pointing to your service — see `examples/servicemonitor.yaml`

Grafana will start showing your app's metrics immediately once Prometheus picks up the ServiceMonitor.
