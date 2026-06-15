# Thanos (Query + Store Gateway + Compactor)

These plain manifests use the official `quay.io/thanos/thanos` image.
The Thanos sidecar runs inside the Prometheus pod — it's configured in `../monitoring/values.yaml.template`.

> The Bitnami Thanos Helm chart is no longer usable — Bitnami deprecated free Docker Hub images in August 2025.

## Component roles

| Component | What it does |
|---|---|
| **Sidecar** | Runs in the Prometheus pod. Uploads TSDB blocks to MinIO every 2h. |
| **Store Gateway** | Reads historical blocks from MinIO. Exposes them via gRPC StoreAPI. |
| **Query** | Fan-out query layer. Merges data from sidecar (recent) + Store Gateway (historical). Grafana queries this. |
| **Compactor** | Merges overlapping blocks and downsamples old data to keep MinIO lean. |

## Prerequisites

The `thanos-objstore` secret must exist in both `monitoring` and `thanos` namespaces before applying.

**Option A — manual secret:**
```bash
kubectl create namespace thanos

# Fill in credentials in objstore-secret.yaml.template, then:
kubectl apply -f thanos/objstore-secret.yaml -n monitoring
kubectl apply -f thanos/objstore-secret.yaml -n thanos
```

**Option B — kubectl create secret:**
```bash
kubectl create namespace thanos

for ns in monitoring thanos; do
  kubectl create secret generic thanos-objstore \
    --namespace $ns \
    --from-literal=objstore.yml='
type: S3
config:
  bucket: thanos
  endpoint: minio.minio.svc.cluster.local:9000
  access_key: YOUR_MINIO_ROOT_USER
  secret_key: YOUR_MINIO_ROOT_PASSWORD
  insecure: true
'
done
```

## Install

```bash
kubectl apply -f thanos/query.yaml
kubectl apply -f thanos/storegateway.yaml
kubectl apply -f thanos/compactor.yaml
```

## Verify

```bash
kubectl get pods -n thanos

# Check Query sees both store endpoints
kubectl port-forward -n thanos svc/thanos-query 9090:9090
# Open http://localhost:9090 → Stores tab
# Should show: sidecar (monitoring ns) + storegateway (thanos ns), both UP

# Confirm Store Gateway is reading MinIO blocks
kubectl logs -n thanos -l app=thanos-storegateway --tail=20

# Compactor exits after each cycle — Completed status is expected
kubectl get pods -n thanos -l app=thanos-compactor
```

## Upgrade

Edit the `image:` tag in each manifest, then re-apply:

```bash
kubectl apply -f thanos/query.yaml
kubectl apply -f thanos/storegateway.yaml
kubectl apply -f thanos/compactor.yaml
```
