# DaoCloud Enterprise AI Conformance v1.37

The [Go JSON](results.json), [text log](e2e.log) and [JUnit report](junit.xml) come from one run of the eight v1.37 MUST tests on December 4, 2026. Seven passed. The accelerator node autoscaling test skipped because the cluster had no elastic node pool. The [checklist](PRODUCT.yaml) cites the AWS Kubean/Karpenter integration guide for that requirement.

## Environment

- DaoCloud Enterprise v5.0 with Kubernetes v1.37.0 on three VMware nodes running Ubuntu 22.04.4 and containerd 2.3.7.
- A device plugin exposed two allocatable `nvidia.com/gpu` slots backed by `/dev/null` on one node. Run:ai status-exporter v0.0.63 exposed per-device utilization and framebuffer memory from an idle two-device profile.

## Cluster setup

1. Install Kueue v0.18.2. Create the LocalQueue `ai-v137-lq` in `ai-conformance-gang-v137`, backed by an active ClusterQueue with 500m CPU and 512Mi memory.
2. Install Kubeflow Trainer v2.3.0 and JobSet v0.12.0. Configure the CPU ClusterTrainingRuntime `ai-v137-cpu-training`.
3. Install Gateway API v1.6.3 and agentgateway v1.7.0. Configure the `agentgateway-clusterip` GatewayClass to use a ClusterIP Service.
4. Configure Prometheus v3.16.0 to discover Services labeled `monitoring=ai-conformance`. For the HPA test, scrape Pods labeled `ai-conformance.kubernetes.io/hpa-metric-source=true` and expose `ai_conformance_hpa_queue_depth` per Pod through prometheus-adapter v0.12.0.

## Running the tests

Use a checkout of the [upstream suite at 9b080e0d](https://github.com/kubernetes-sigs/ai-conformance/tree/9b080e0d157f4353e122dcf288a60a1f205c646b/test) and point `KUBECONFIG` at the cluster. Save this Service template as `service-metrics-scrape.yaml` in the checkout root.

```yaml
apiVersion: v1
kind: Service
metadata:
  name: "{{.ServiceName}}-scrape"
  namespace: "{{.Namespace}}"
  labels:
    monitoring: ai-conformance
  annotations:
    prometheus.io/scrape_interval: "{{.ScrapeInterval}}"
spec:
  selector:
    "{{.AppLabelKey}}": "{{.AppLabelValue}}"
  ports:
  - name: "{{.PortName}}"
    port: {{.Port}}
    targetPort: {{.Port}}
```

```bash
out=$(mktemp -d)
cases='^(TestSecureAcceleratorAccess|TestAcceleratorPerformanceMetrics|TestHPAAutoscaling|TestAcceleratorClusterAutoscaling|TestAIServiceMetrics|TestGangScheduling|TestGatewayAPIInference|TestRobustCRDControllerOperation)$'
go test -count=1 -timeout=90m -run "$cases" -json ./test -args \
  -allocation-mode=device-plugin \
  -accelerator-metrics-namespace=ai-gpu-sim-metrics \
  -accelerator-metrics-service-name=simulated-gpu-exporter -accelerator-metrics-service-port=9400 \
  -hpa-custom-metric-name=ai_conformance_hpa_queue_depth \
  -service-metrics-prometheus-service=ai-conformance-monitoring/prometheus:web \
  -service-metrics-scrape-manifest="service-metrics-scrape.yaml" \
  -gang-scheduler-name=kueue -gang-scheduler-namespace=ai-conformance-gang-v137 \
  -gang-job-labels=kueue.x-k8s.io/queue-name=ai-v137-lq \
  -gateway-api-class=agentgateway-clusterip \
  -operator=kubeflow-trainer -operator-runtime-name=ai-v137-cpu-training \
  -operator-reconcile-timeout=6m > "$out/results.json"
jq -rj 'select(.Action=="output") | .Output' "$out/results.json" > "$out/e2e.log"
go run gotest.tools/gotestsum@latest --junitfile "$out/junit.xml" --raw-command -- cat "$out/results.json"
```
