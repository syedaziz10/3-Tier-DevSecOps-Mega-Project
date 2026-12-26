# Three-Tier Application on Kubernetes

A three-tier web application — React client, Node.js API, MySQL — packaged with Docker and delivered to Amazon EKS through a Jenkins pipeline with security gates and GitOps deployment.

## Architecture

- **Client** (`client/`) — React front end
- **API** (`api/`) — Node.js service
- **Data** (`mysql-init/`) — MySQL schema initialization
- **Production manifests** (`k8s-prod/`) — Kubernetes Deployments, Services, and Ingress for EKS
- **Monitoring** (`Monitoring/`) — Prometheus and Grafana configuration

## Delivery pipeline

`Jenkinsfile_CICD` runs the delivery flow: checkout, SonarQube analysis with quality gate, Docker image build, Trivy image scan, push to registry, and manifest update for ArgoCD to sync. Pipeline notifications go to Slack (`Jenkinsfile-slack_notifications`).

The point of the setup is the gate placement: code quality and image vulnerabilities are checked before an artifact is promoted, and what runs in the cluster is reconciled from Git rather than pushed imperatively.

## Running locally

```bash
docker compose up --build
```

Or run the tiers directly (Node.js 18+):

```bash
cd api && npm install && npm start
cd client && npm install && npm start
```

## Deployment notes

EKS cluster provisioning and deployment steps are documented in `eks-steps.md`. Secrets are expected from the cluster/CI credential store — none are committed to this repository.


## Architecture diagram

```mermaid
flowchart TB
    U[User] --> I[Ingress on EKS]
    I --> C[React client]
    C --> A[Node.js API]
    A --> DB[(MySQL)]
    J[Jenkins CI] --> S[SonarQube gate]
    S --> T[Trivy image scan]
    T --> R[Registry]
    R --> G[ArgoCD sync]
    G --> I
    I --> P[Prometheus]
    P --> GF[Grafana]
```
