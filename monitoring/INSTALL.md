# kube-prometheus-stack (Prometheus + Grafana + Thanos sidecar)

Deploys the full monitoring stack in one Helm release. The Thanos sidecar runs inside the Prometheus pod and continuously ships TSDB blocks to MinIO.

## Prerequisites

- MinIO must be running and the `thanos` bucket must exist
- The `thanos-objstore` secret must exist in the `monitoring` namespace before install

## Create the objstore secret

```bash
kubectl create namespace monitoring

kubectl create secret generic thanos-objstore \
  --namespace monitoring \
  --from-literal=objstore.yml='
type: S3
config:
  bucket: thanos
  endpoint: minio.minio.svc.cluster.local:9000
  access_key: YOUR_MINIO_ROOT_USER
  secret_key: YOUR_MINIO_ROOT_PASSWORD
  insecure: true
'
```

## Setup

```bash
cp values.yaml.template values.yaml
# Edit values.yaml: set adminPassword, YOUR_DOMAIN
```

```bash
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts && helm repo update

helm install kube-prometheus-stack prometheus-community/kube-prometheus-stack \
  --namespace monitoring \
  --create-namespace \
  --values monitoring/values.yaml \
  --wait --timeout 10m
```

## Upgrade

```bash
helm upgrade kube-prometheus-stack prometheus-community/kube-prometheus-stack \
  --namespace monitoring \
  --values monitoring/values.yaml
```

## Verify

```bash
kubectl get pods -n monitoring

# Confirm Thanos sidecar is shipping blocks to MinIO
kubectl logs -n monitoring -l app.kubernetes.io/name=prometheus --container thanos-sidecar --tail=20
```

Grafana will be available at `https://grafana.YOUR_DOMAIN`. Log in with `admin` and the password set in `values.yaml`.

## Dashboards

Any ConfigMap in any namespace with label `grafana_dashboard: "1"` is automatically loaded by the Grafana sidecar. See `dashboards/app-metrics-example.yaml` for a working example.
