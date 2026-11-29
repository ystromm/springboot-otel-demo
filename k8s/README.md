# Deploy to Minikube

The manifest deploys services `a` and `b`, PostgreSQL, and a single-node Kafka broker into the `springboot-otel-demo` namespace. It also defines an OpenTelemetry `Instrumentation` resource for Java and opts both application pods into Operator auto-instrumentation. The application images are built directly into Minikube, so no remote registry is required.

## 1. Start Minikube

Kafka and both JVM services need more resources than Minikube's smallest defaults. For example:

```sh
minikube config set rootless true
minikube start --driver=podman --container-runtime=containerd --cpus=4 --memory=6144
minikube start --cpus=4 --memory=6144
```

## 2. Install cert-manager

```sh
kubectl apply -k k8s/cert-manager
kubectl wait --for=condition=Available deployment/cert-manager -n cert-manager --timeout=180s
kubectl wait --for=condition=Available deployment/cert-manager-cainjector -n cert-manager --timeout=180s
kubectl wait --for=condition=Available deployment/cert-manager-webhook -n cert-manager --timeout=180s
```

This applies the pinned upstream cert-manager release from [k8s/cert-manager/kustomization.yaml](cert-manager/kustomization.yaml). cert-manager is cluster-scoped infrastructure, so it is installed separately from the application namespace and should not be placed in `k8s/minikube.yaml`.

## 3. Install the OpenTelemetry Operator

```sh
kubectl apply -f https://github.com/open-telemetry/opentelemetry-operator/releases/latest/download/opentelemetry-operator.yaml
```

Install the [OpenTelemetry Operator](https://opentelemetry.io/docs/platforms/kubernetes/operator/) in the cluster before applying this application's manifest. The Operator and its `Instrumentation` CRD are prerequisites; `k8s/minikube.yaml` creates the namespace-scoped Instrumentation resource, but does not install the Operator itself.

Confirm the CRD is available:

```sh
kubectl get crd instrumentations.opentelemetry.io
```

## 4. Build the application images

Run from the repository root:

```sh
minikube image build -t springboot-otel-demo-a:local ./a
minikube image build -t springboot-otel-demo-b:local ./b
```

## 5. Configure Grafana Cloud OTLP authentication (optional)

The manifest points OTLP at the Grafana Cloud endpoint from `docker-compose.yml`. If you want telemetry export, set `OTEL_EXPORTER_OTLP_HEADERS` in your shell to the required header value, then create/update the Kubernetes Secret:

```sh
kubectl create namespace springboot-otel-demo --dry-run=client -o yaml | kubectl apply -f -
kubectl create secret generic otel-exporter \
  --namespace springboot-otel-demo \
  --from-literal=headers="$OTEL_EXPORTER_OTLP_HEADERS" \
  --dry-run=client -o yaml | kubectl apply -f -
```

If the Secret is absent, the applications still start, but authenticated Grafana Cloud export will not work. Avoid committing credentials to this repository or putting real credentials in the manifest.

## 6. Deploy and wait

```sh
kubectl apply -f k8s/minikube.yaml
kubectl rollout status statefulset/postgres -n springboot-otel-demo
kubectl rollout status statefulset/kafka -n springboot-otel-demo
kubectl rollout status deployment/service-a -n springboot-otel-demo
kubectl rollout status deployment/service-b -n springboot-otel-demo
```

## 7. Access the APIs

The services are exposed through Minikube NodePorts `30080` and `30081`:

```sh
minikube service service-a --namespace springboot-otel-demo --url
minikube service service-b --namespace springboot-otel-demo --url
```

Service `a` serves on port 8080 in the cluster; service `b` serves on port 8080 in the cluster. PostgreSQL and Kafka are internal ClusterIP services.

## Notes

- The PostgreSQL credentials (`app`/`app`) are copied from the local Compose setup and are for development only. Change them before using this outside a local Minikube environment.
- The Operator injects its Java agent into services `a` and `b`. The image entrypoints detect this Kubernetes mode to avoid loading the image-bundled agent a second time; outside Kubernetes, the bundled agent remains enabled.
- The Operator is installed separately and is not removed by deleting the `springboot-otel-demo` namespace.
- PersistentVolumeClaims use the default Minikube storage provisioner.
- To remove the deployment and its namespace resources: `kubectl delete namespace springboot-otel-demo`.
