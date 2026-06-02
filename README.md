# gitops-argocd

**EN:** GitOps pipeline using ArgoCD to automatically sync Kubernetes deployments from Git. Uses the app-of-apps pattern to manage multiple applications. When a new Docker image is built in [ci-cd-pipeline](https://github.com/evilkobayashi/ci-cd-pipeline), a GitHub Actions workflow updates the image tag in this repo — ArgoCD detects the change and syncs the cluster automatically.

**PT:** Pipeline GitOps usando ArgoCD para sincronizar automaticamente deployments do Kubernetes a partir do Git. Usa o padrão app-of-apps para gerenciar múltiplas aplicações. Quando uma nova imagem Docker é construída no [ci-cd-pipeline](https://github.com/evilkobayashi/ci-cd-pipeline), um workflow do GitHub Actions atualiza a tag da imagem neste repo — o ArgoCD detecta a mudança e sincroniza o cluster automaticamente.

## GitOps Flow / Fluxo GitOps

```
git push → CI builds image → dispatch event
                                    │
                                    ▼
              update-image-tag.yml updates argocd/apps/flask-app.yaml
                                    │
                                    ▼
              ArgoCD polls Git (every 3min) → detects change
                                    │
                                    ▼
              ArgoCD syncs Helm release → rolling update → zero downtime
```

## App-of-Apps Pattern

```
app-of-apps (root)
    └── flask-app → k8s-homelab/helm/flask-app/
    └── (add more apps here)
```

## Prerequisites / Pré-requisitos

- minikube running (see [k8s-homelab](https://github.com/evilkobayashi/k8s-homelab))
- kubectl
- ArgoCD CLI: `brew install argocd` / `winget install ArgoProj.ArgoCD`

## How to run / Como executar

```bash
# 1. Install ArgoCD
bash argocd/install/argocd-install.sh

# 2. Access ArgoCD UI
kubectl port-forward svc/argocd-server -n argocd 8080:443
# Open: https://localhost:8080

# 3. Apply app-of-apps
kubectl apply -f argocd/app-of-apps.yaml -n argocd

# 4. Watch sync
argocd app list
argocd app get flask-app
```

## Rollback / Reversão

```bash
# GitOps way (preferred)
git revert HEAD && git push

# ArgoCD CLI
argocd app rollback flask-app 1
```

## What you'll learn / O que você aprende

- ArgoCD Application and AppProject CRDs
- App-of-apps pattern for multi-app management
- GitOps principles: Git as single source of truth
- Automated image tag updates via GitHub Actions
- Kubernetes manifest validation with kubeconform
- Zero-downtime rolling deployments via ArgoCD sync
