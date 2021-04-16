## Prerequisites
- `kubectl` with a Kubernetes cluster to install on


## Installing Diago
- To install diago, run the following command:
```
kubectl apply -k github.com/t-bfame/diago.git/manifests
```
This command will install diago in the `diago` namespace. 


## Accessing the application
- In the default configs, diago runs with a `ClusterIP` service. You can proxy this service on port `3000` by running the following command:
```
kubectl port-forward -n diago svc/diago 3000:80
```
You can also override the service configurations by changing the service type to `LoadBalancer` or `NodePort` using [kustomize](https://kubectl.docs.kubernetes.io/guides/config_management/).

> Congratulations, you now have Diago set up! Please visit the [Quick Start Guide](https://github.com/t-bfame/diago/wiki/Quick-Start) for details about how to run tests.

## Enabling the Grafana UI Integration (Optional)
The Grafana UI integration is disabled by default. In order to enable it, you need to:
- have Prometheus and Grafana installed on your Kubernetes cluster
- have Access to your Grafana dashboards from a browser
- have a [Grafana API Key](https://grafana.com/docs/grafana/latest/http_api/auth/)
- ensure that Grafana has `security.allow_embedding` set to `true` ([reference](https://grafana.com/docs/grafana/latest/sharing/share-panel/#embed-panel))

To enable the UI integration:
- Create a file called `kustomization.yaml` and replace `<PUBLIC-FACING-GRAFANA-URL>` and `<GRAFANA-API-KEY>` with the relevant values:
```yaml
bases:
- github.com/t-bfame/diago.git/manifests

configMapGenerator:
- name: diago-cm
  behavior: merge
  literals:
  - DIAGO_GRAFANA_BASE_PATH="<PUBLIC-FACING-GRAFANA-URL>"

secretGenerator:
- name: diago-secret
  behavior: merge
  literals:
  - DIAGO_GRAFANA_API_KEY="<GRAFANA-API-KEY>"

namespace: diago
```
- Run:
```
kubectl apply -k .
```
- Configmap changes don't trigger an update, therefore you can delete the diago pod to for the environment variables to take effect:
```
kubectl delete po -n diago diago-0
```

