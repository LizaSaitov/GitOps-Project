# GitOps Project – Argo CD & Kubernetes

## Overview

This repository manages Kubernetes application deployments using GitOps and Argo CD.

It stores the Helm chart and generated Kubernetes manifests. Jenkins updates the repository with new application versions, while Argo CD monitors Git and synchronizes changes with the Kubernetes cluster.

## Project Structure

```text
GitOps-Project/
├── applicationsets/
│   └── env-applicationset.yaml
├── helmchart/
│   ├── Chart.yaml
│   ├── values.yaml
│   └── templates/
│       ├── configmap.yaml
│       ├── deployment.yaml
│       ├── ingress.yaml
│       └── service.yaml
├── systems/
│   └── hr/
│       └── qa/
│           └── docker-app-demo.yaml
└── README.md
```

- **applicationsets/** – Argo CD ApplicationSet configuration.
- **helmchart/** – Helm chart used to generate Kubernetes manifests.
- **systems/** – Generated application manifests organized by department and environment.

## Workflow

1. Jenkins builds, tests, scans, and pushes the Docker image to Docker Hub.
2. Jenkins uses Helm to generate Kubernetes manifests with the new image tag.
3. Jenkins commits and pushes the generated manifest to `systems/<department>/qa/` in this repository.
4. Argo CD ApplicationSet monitors the GitOps repository and discovers application manifest files.
5. The ApplicationSet generates an Argo CD Application for each discovered manifest.
6. Argo CD automatically synchronizes the desired configuration with Kubernetes.
7. Kubernetes creates and maintains the application workloads.

## Prerequisites

- Kubernetes cluster (Minikube or another supported cluster)
- `kubectl`
- Argo CD installed in the cluster
- Access to this GitHub repository

## Setup
## Setup

### 1. Clone the repository

```bash
git clone https://github.com/LizaSaitov/GitOps-Project.git
cd GitOps-Project
```

### 2. Start Kubernetes

Use an existing Kubernetes cluster or start a local Minikube cluster:

```bash
minikube start
kubectl get nodes
```

### 3. Install Argo CD

Create the namespace and install Argo CD using Helm:

```bash
kubectl create namespace argocd

helm repo add argo-cd https://argoproj.github.io/argo-helm
helm repo update

helm upgrade --install argocd argo-cd/argo-cd \
  --namespace argocd
```

Wait for the Argo CD pods to become ready:

```bash
kubectl get pods -n argocd
```

### 4. Apply the ApplicationSet

```bash
kubectl apply -f applicationsets/env-applicationset.yaml
```

The ApplicationSet uses a Git directory generator to discover application manifests under:

```text
systems/*/qa/*.yaml
```

It generates Argo CD Applications for discovered manifests. Automated synchronization, pruning, and self-healing are configured.

### 5. Access the Argo CD web interface

Forward the Argo CD server port:

```bash
kubectl port-forward svc/argocd-server \
  -n argocd 8080:443
```

Open `https://localhost:8080` in your browser. In Google Cloud Shell, use Web Preview on port 8080.

Retrieve the initial administrator password:

```bash
kubectl get secret argocd-initial-admin-secret \
  -n argocd \
  -o jsonpath="{.data.password}" | base64 -d
```

Log in with username `admin` and the retrieved password.

## Deployment Workflow

Once Jenkins and Argo CD are configured, you normally do not need to apply the ApplicationSet again for every application update.

1. Trigger the Jenkins pipeline from the Application repository.
2. Jenkins builds and publishes the Docker image.
3. Jenkins generates and pushes an updated manifest to this repository.
4. Argo CD detects the Git change and synchronizes the application with Kubernetes.

## Verify Deployment
```
kubectl get applications -n argocd
kubectl get pods -A
kubectl get services -A
```

## Updating Applications

Application updates are normally triggered by the Jenkins pipeline in the Application repository.

When Jenkins pushes a new generated manifest to this repository, Argo CD detects the Git change and synchronizes the application with Kubernetes.

Changes can also be made directly to the GitOps repository when updating deployment configuration.
