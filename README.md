# Example Voting App

A simple distributed application running across multiple Docker containers.

## Getting started

Download [Docker Desktop](https://www.docker.com/products/docker-desktop) for Mac or Windows. [Docker Compose](https://docs.docker.com/compose) will be automatically installed. On Linux, make sure you have the latest version of [Compose](https://docs.docker.com/compose/install/).

This solution uses Python, Node.js, .NET, with Redis for messaging and Postgres for storage.

Run in this directory to build and run the app:

```shell
docker compose up
```

The `vote` app will be running at [http://localhost:8080](http://localhost:8080), and the `results` will be at [http://localhost:8081](http://localhost:8081).

Alternately, if you want to run it on a [Docker Swarm](https://docs.docker.com/engine/swarm/), first make sure you have a swarm. If you don't, run:

```shell
docker swarm init
```

Once you have your swarm, in this directory run:

```shell
docker stack deploy --compose-file docker-stack.yml vote
```

## Run the app in Kubernetes

The folder k8s-specifications contains the YAML specifications of the Voting App's services.

Run the following command to create the deployments and services. Note it will create these resources in your current namespace (`default` if you haven't changed it.)

```shell
kubectl create -f k8s-specifications/
```

The `vote` web app is then available on port 31000 on each host of the cluster, the `result` web app is available on port 31001.

To remove them, run:

```shell
kubectl delete -f k8s-specifications/
```

## Run the app with Monitoring & Autoscaling

To enable automated scaling (HPA) and view live health dashboards, follow these steps to spin up the observability stack.

### 1. Deploy Resource Metrics & HPA

Deploy the Horizontal Pod Autoscaler and the cluster Metrics Server so Kubernetes can track pod workloads:

```shell
# Apply the HPA manifest
kubectl apply -f k8s-specifications/vote-hpa.yaml

# Install the native Kubernetes Metrics Server
kubectl apply -f https://github.com/kubernetes-sigs/metrics-server/releases/latest/download/components.yaml

# (Optional for Kind/Minikube local setups) Patch metrics server to allow local insecure TLS communication
kubectl patch deployment metrics-server -n kube-system --type='json' -p='[{"op": "add", "path": "/spec/template/spec/containers/0/args/-", "value": "--kubelet-insecure-tls"}]'
```

### 2. Deploy the Prometheus & Grafana Stack

Install the cloud-native monitoring engine inside an isolated monitoring namespace using Helm:

```shell
# Add and update the community chart index
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo update

# Install the full monitoring stack
helm install prometheus-stack prometheus-community/kube-prometheus-stack \
  --namespace monitoring \
  --create-namespace
```

### 3. Access the Grafana Dashboard

By default, the Grafana service runs inside the cluster. Route it to your local browser using a port-forward:

```shell
kubectl port-forward service/prometheus-stack-grafana -n monitoring 8080:80
```

* Open [http://localhost:8080](http://localhost:8080) in your browser.
* Log in with the default username `admin`. Fetch your dynamic password using:

  ```shell
  kubectl get secret prometheus-stack-grafana -n monitoring -o jsonpath="{.data.admin-password}" | base64 --decode ; echo
  ```

* Navigate to **Dashboards** on the left menu and select the pre-installed dashboard: **Kubernetes / Compute Resources / Namespace (Pods)**.
* Set the **Namespace** dropdown at the top to `default` to watch the real-time CPU, memory, and network graphs of your voting application workloads!

## Architecture

![Architecture diagram](architecture.excalidraw.png)

* A front-end web app in [Python](/vote) which lets you vote between two options
* A [Redis](https://hub.docker.com/_/redis/) which collects new votes
* A [.NET](/worker/) worker which consumes votes and stores them in…
* A [Postgres](https://hub.docker.com/_/postgres/) database backed by a Docker volume
* A [Node.js](/result) web app which shows the results of the voting in real time

## Notes

The voting application only accepts one vote per client browser. It does not register additional votes if a vote has already been submitted from a client.

This isn't an example of a properly architected perfectly designed distributed app... it's just a simple
example of the various types of pieces and languages you might see (queues, persistent data, etc), and how to
deal with them in Docker at a basic level.
