# AI Task Platform — Infrastructure Repository

Contains all Kubernetes manifests, managed via ArgoCD (GitOps).

## Structure
- `base/namespace.yaml` — dedicated namespace
- `base/mongodb/` — MongoDB StatefulSet + Service
- `base/redis/` — Redis Deployment + Service
- `base/backend/` — Backend Deployment, Service, ConfigMap, Secret
- `base/worker/` — Worker Deployment (scalable), ConfigMap
- `base/frontend/` — Frontend Deployment + Service
- `base/ingress/` — Ingress routing rules
- `argocd/application.yaml` — ArgoCD Application manifest (auto-sync enabled)

## Setup on your cloud VM (after k3s + ArgoCD installed)
```bash
kubectl apply -f argocd/application.yaml
```
ArgoCD will then auto-sync everything under `base/` into the `ai-task-platform` namespace.

Remember to replace `YOUR_DOCKERHUB_USERNAME` and `YOUR_GITHUB_USERNAME` placeholders
in the manifests before applying.
