# Kubernetes Pods – Learning & Practice

This repository contains practical exercises and examples developed while learning Kubernetes, focusing on Pod architecture, container orchestration, deployment management, resource allocation, and scheduling.

The goal is to understand how Kubernetes manages containerized applications and how to deploy, monitor, update, and scale workloads.

## Topics Covered

1. Understanding Kubernetes Pod Design
2. Designing a Single-container Pod
3. Designing a Multi-container Pod
4. Deploying and Managing Kubernetes Pods
5. Updating a Running Pod
6. Scaling Pods Using Deployments
7. Adding Scheduling Constraints to Kubernetes Pods

---

## 1. Understanding Kubernetes Pod Design

A Pod is the smallest deployable unit in Kubernetes. It represents one or more containers that share the same network namespace, IP address, and storage volumes.

Key concepts:
- Pod lifecycle and states.
- Container isolation and shared resources.
- Pod networking and communication.
- Labels and selectors.
- The relationship between Pods, ReplicaSets, and Deployments.

## 2. Designing a Single-container Pod

Creating a Pod to run a Python application using Docker and Kubernetes.

### Dockerfile

Build a Docker image for the Python application:

```dockerfile
FROM python:3.9-slim

WORKDIR /pods_kubernetes

COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY . .

EXPOSE 5000

CMD ["python", "app.py"]
```

### Build Docker Image

```bash
docker build -t arthur/simple-app:latest --quiet .
```

### pod.yml

Define a Kubernetes Pod with a single container:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: simple-app
  labels:
    app: simple-app

spec:
  containers:
    - name: simple-app
      image: arthur/simple-app:latest
      imagePullPolicy: IfNotPresent
      ports:
        - containerPort: 5000
```

## 3. Designing a Multi-container Pod

Explore the multi-container Pod pattern, where multiple containers run together and share the same lifecycle and network namespace.

Key concepts:
- Sidecar containers.
- Container-to-container communication through localhost.
- Shared volumes.
- Independent container processes within the same Pod.
- Logging and monitoring patterns.

Example use case: a Flask application running alongside a log-generator container.

## 4. Deploying and Managing Kubernetes Pods

Learn how to create, inspect, monitor, and troubleshoot Kubernetes resources.

### Validate Kubernetes Configuration

```bash
# Validate manifest structure locally
kubectl apply -f pod.yml --dry-run=client

# Validate against the Kubernetes API server
kubectl apply -f pod.yml --dry-run=server
```

### Deploy the Pod

```bash
kubectl apply -f pod.yml
```

### Inspect Resources

```bash
# List Pods
kubectl get pods

# Get detailed information about a Pod
kubectl describe pod simple-app

# Check cluster information
kubectl cluster-info

# Check Kubernetes client version
kubectl version --client
```

### Access the Application

Forward the Pod's port to your local machine:

```bash
kubectl port-forward pod/simple-app 5000:5000
```

Test the application from another terminal:

```bash
curl http://localhost:5000
```

### Inspect Container Logs

For a multi-container Pod:

```bash
kubectl logs multi-container-app -c flask-app

kubectl logs multi-container-app -c log-generator
```

## 5. Updating a Running Pod

Understand how Kubernetes handles changes to existing resources.

Key concepts:
- Immutable Pod specifications.
- Deleting and recreating Pods.
- Updating container images.
- The difference between `kubectl apply` and `kubectl create`.
- Rolling updates using Deployments.

### Delete a Pod

```bash
kubectl delete pod simple-app
```

**Note:** Deleting a standalone Pod does not automatically recreate it. A Pod managed by a Deployment, however, will be recreated to maintain the desired replica count.

## 6. Scaling Pods Using Deployments

Deployments provide declarative management of ReplicaSets and Pods, allowing applications to scale and recover from failures.

### deployment1.yml

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: deployment1

spec:
  replicas: 3

  selector:
    matchLabels:
      app: app2

  template:
    metadata:
      labels:
        app: app2

    spec:
      containers:
        - name: my-container
          image: nginx:1.31.9
          ports:
            - containerPort: 80
```

### Create the Deployment

```bash
kubectl apply -f deployment1.yml
```

### Inspect Deployment and Pods

```bash
kubectl get deployments

kubectl get pods
```

### Scale the Deployment

Increase the number of replicas from three to five:

```bash
kubectl scale deployment deployment1 --replicas=5
```

Verify the updated replica count:

```bash
kubectl get deployments

kubectl get pods
```

## 7. Adding Scheduling Constraints to Kubernetes Pods

Understand how Kubernetes decides where Pods should run and how resource requirements influence scheduling.

Topics covered:

### Resource Requests and Limits

Define CPU and memory requirements for containers.

- **Requests:** Minimum resources requested by a container, used by the scheduler to determine suitable nodes.
- **Limits:** Maximum resources a container can consume.

Example:

```yaml
resources:
  requests:
    memory: "128Mi"
    cpu: "250m"
  limits:
    memory: "256Mi"
    cpu: "500m"
```

### Node Selector

Constrain Pod placement to nodes with specific labels.

```yaml
spec:
  nodeSelector:
    kubernetes.io/hostname: worker-node-1
```

### Node Affinity

Define more expressive rules for scheduling Pods based on node labels.

### Taints and Tolerations

Control which Pods can be scheduled on specific nodes.

### Pod Affinity and Anti-affinity

Influence Pod placement based on the labels and locations of other Pods.

Key concepts:
- Kubernetes Scheduler.
- Node selection and placement.
- Resource allocation.
- CPU and memory management.
- Scheduling constraints and policies.

---

## Useful Kubernetes Commands

| Command | Description |
|---|---|
| `kubectl get pods` | List Pods |
| `kubectl get deployments` | List Deployments |
| `kubectl describe pod <name>` | Inspect Pod details |
| `kubectl logs <pod>` | View container logs |
| `kubectl apply -f <file>` | Create or update resources |
| `kubectl create -f <file>` | Create resources |
| `kubectl delete pod <name>` | Delete a Pod |
| `kubectl scale deployment <name> --replicas=N` | Scale a Deployment |
| `kubectl port-forward pod/<name> 5000:5000` | Forward a local port to a Pod |
| `kubectl get nodes` | List cluster nodes |
| `kubectl get events` | Inspect cluster events |

## Project Structure

```text
pods_kubernetes/
│
├── app.py
├── requirements.txt
├── Dockerfile
│
├── pod.yml
├── multi-container-pod.yml
├── deployment1.yml
│
└── README.md
```

## Learning Objectives

By completing these exercises, I aim to develop practical knowledge of:

- Kubernetes Pod architecture and lifecycle.
- Container orchestration and networking.
- Multi-container application design.
- Kubernetes resource management.
- Deployments, ReplicaSets, and horizontal scaling.
- Application troubleshooting and monitoring.
- Resource requests, limits, and scheduling strategies.