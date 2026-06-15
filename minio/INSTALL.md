# MinIO

In-cluster S3-compatible object store. Thanos uses it to persist TSDB blocks beyond Prometheus's local retention window.

## Setup

```bash
# Copy the template and fill in credentials + domain
cp values.yaml.template values.yaml
# Edit values.yaml: set rootUser, rootPassword, and YOUR_DOMAIN
```

```bash
helm repo add minio https://charts.min.io/ && helm repo update

helm install minio minio/minio \
  --namespace minio \
  --create-namespace \
  --values minio/values.yaml \
  --wait
```

## Verify

```bash
kubectl get pods -n minio
kubectl get pvc -n minio   # should show Bound
```

## Create the Thanos bucket

The `values.yaml.template` includes a `buckets` entry that creates the `thanos` bucket automatically on startup. Verify it was created:

```bash
# Port-forward the console and log in with your rootUser/rootPassword
kubectl port-forward -n minio svc/minio-console 9001:9001
# Open http://localhost:9001 → Buckets
```

## Note on ingress

`consoleIngress` (UI) is exposed through your ingress controller.
`ingress` (S3 API, port 9000) is intentionally disabled — Thanos reaches MinIO via:
`minio.minio.svc.cluster.local:9000`
