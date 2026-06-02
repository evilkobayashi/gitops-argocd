# GitOps Flow

## How it works

1. Developer pushes code to `evilkobayashi/ci-cd-pipeline`
2. CI pipeline builds Docker image → pushes to GHCR
3. CI pipeline dispatches `repository_dispatch` event to this repo
4. `update-image-tag.yml` updates `argocd/apps/flask-app.yaml` with new SHA
5. ArgoCD detects the Git change (polls every 3 minutes)
6. ArgoCD syncs the Helm release in the cluster
7. Rolling update completes — zero downtime

## Rollback procedure

```bash
# Via git (preferred — GitOps way)
git revert HEAD
git push

# Via ArgoCD CLI
argocd app rollback flask-app 1  # roll back to revision 1

# Via ArgoCD UI
# Applications → flask-app → History → select revision → Rollback
```

## App-of-Apps pattern

```
app-of-apps (this repo: argocd/)
    └── flask-app (k8s-homelab repo: helm/flask-app/)
```

Adding a new app: create a new YAML in `argocd/apps/` — ArgoCD picks it up automatically.
