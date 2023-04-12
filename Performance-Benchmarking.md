**This Wiki is no longer maintained. 1.9 performance benchmarks are available at:**

   https://docs.google.com/document/d/1zO_dryL1JH6oJ0-pIenzWw7edCzxj4ZD4go0PzzyMC8/edit#heading=h.vgquy8pasjoa

# Performance Benchmarking

We aim to build and publish the performance benchmarking results for Kyverno.

In this doc, we will:

* Create a test cluster using [KinD](https://kind.sigs.k8s.io/)
* Set up Kyverno and PSS policies
* Set up [ClusterLoader2](https://github.com/kubernetes/perf-tests/tree/master/clusterloader2) for local benchmark tests
* Execute a simple CL2 test
* Collect metrics data using Prometheus

## Tutorial

### Prerequisite

[Go](https://go.dev/doc/install) must be installed on the test machine to execute this test.


### Create a KinD cluster

This tutorial creates a 3-node KinD cluster, follow the [kind installation](https://kind.sigs.k8s.io/docs/user/quick-start#installation) guide for more options.


Specify a configuration file using the `--config` flag to create the cluster:

```bash
kind create cluster --config kind-config.yaml
```

Here's an example of a 3-node configuration file `kind-config.yaml`:

```yaml
kind: Cluster
apiVersion: kind.x-k8s.io/v1alpha4
nodes:
- role: control-plane
- role: worker
- role: worker
```

### Set up Kyverno and the policies
1. Install the [Prometheus operator](https://github.com/prometheus-operator/prometheus-operator/blob/main/Documentation/user-guides/getting-started.md)

2. Install Kyverno using Helm with serviceMonitor and profiling enabled:

```bash
helm install kyverno kyverno/kyverno -n kyverno \
  --create-namespace \
  --set serviceMonitor.enabled=true \
  --set extraArgs={--profile=true} \
  --set=metricsService.type=NodePort \
  --set=metricsService.nodePort=30539 \
  --set replicaCount=3 \
  --set=resources.limits.memory=4Gi
```

3. Set up Kyverno PSS policies 

```bash
helm install kyverno kyverno/kyverno-policies --set=podSecurityStandard=restricted --set=background=true
```

### Set up ClusterLoader2
Clone the [perf-tests](https://github.com/kubernetes/perf-tests) repository:

```bash
git clone git@github.com:kubernetes/perf-tests.git
cd perf-tests
```

### Execute a simple CL2 test
_Note: there is a WIP PR adds a `Make` target to execute the test, see https://github.com/kyverno/kyverno/pull/5241._

The following command executes the CL2 test on the given 3 node KinD cluster:

```bash
./run-e2e.sh cluster-loader2 \
  --testconfig=./clusterloader2/testing/load/config.yaml \
  --provider=kind \
  --kubeconfig=${HOME}/.kube/config \
  --nodes=3 \
  --enable-prometheus-server=true \
  --tear-down-prometheus-server=true \
  --prometheus-apiserver-scrape-port=6443 \
  --prometheus-scrape-kubelets=true \
  --prometheus-scrape-kube-proxy=true \
  --prometheus-scrape-node-exporter=false \
  --prometheus-scrape-kube-state-metrics=true \
  --prometheus-scrape-metrics-server=true \
  --prometheus-storage-class-provisioner=rancher.io/local-path \
  --prometheus-storage-class-volume-type=standard \
  --v=2 \
  --report-dir=./ \
  &
```

To run with a different number of nodes or the cluster type, change the flag `--node` and `--provider`.

### Collect metrics data using Prometheus

Once the test starts, verify all pods in the namespace `monitoring` are running:

```bash
kubectl -n monitoring get pod
```

Then you can access the Prometheus dashboard via your local browser at http://127.0.0.0:9090:

```bash
kubectl port-forward --address 145.40.81.69 svc/prometheus-k8s 9090:9090 -n monitoring
```

#### Prometheus queries

Here are some useful queries to help visualize Kyverno performance:

1. View the Kyverno container memory usage by the given image:

```
container_memory_usage_bytes{image="ghcr.io/kyverno/kyverno:v1.8.1"}
```

\* **container_memory_usage_bytes** -- `Current memory usage in bytes, including all memory regardless of when it was accessed.`

2. View the Kyverno container CPU usage by the given image:

```
sum(rate(container_cpu_usage_seconds_total{image="ghcr.io/kyverno/kyverno:v1.8.1"}[1m])) by (image)
```

\* **container_cpu_usage_seconds_total** -- `The sum of the total amount of “user” time (i.e. time spent not in the kernel) and the total amount of “system” time (i.e. time spent in the kernel).`

3. View the admission-request rate:

```
sum(rate(kyverno_admission_requests_total{container="kyverno"}[1m])) by (container)
```

4. View the admission-request increase amount:
```
sum(increase(kyverno_admission_requests_total{container="kyverno"}[1m])) by (container)
```

5. View the Kyverno client-queries rate:
```
sum(rate(kyverno_client_queries_total{container="kyverno"}[1m])) by (container)
```

6. View the Kyverno client-queries increase amount
```
sum(increase(kyverno_client_queries_total{container="kyverno"}[1m])) by (container)
```

<img src="https://user-images.githubusercontent.com/25727662/201322419-cfcf14cd-356a-4616-9307-cbdf02b3b9d6.png" data-canonical-src="https://user-images.githubusercontent.com/25727662/201322419-cfcf14cd-356a-4616-9307-cbdf02b3b9d6.png" width="1100" height="400" />

