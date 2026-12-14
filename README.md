# GitOps Kubernetes Release Pipeline

A containerized release pipeline. GitHub Actions lints the Helm chart, builds the image and gates it on a Trivy CVE scan. On `main` it pushes a SHA-tagged image to GHCR and commits that tag back to Git. ArgoCD watches the repo and rolls the new version out to Kubernetes. CI never runs `kubectl` or `helm` against the cluster.

## How a release flows

```text
Pull request to main
  └─► GitHub Actions: helm lint + helm template ─► docker build ─► Trivy (fail on fixable CRITICAL)

Merge to main
  └─► GitHub Actions: same checks, then
        ├─► docker push ghcr.io/itsfrai/k8s-release-pipeline:<commit-sha>
        └─► commit image.tag=<commit-sha> to charts/release-app/values.yaml
                │
                ▼
      ArgoCD (polls Git) ─► sees the new values.yaml ─► helm-renders the chart
                │
                ▼
      Kubernetes rolling update: new pods must pass the readiness probe
      before they get traffic, then old pods are removed
```

**How a new image tag gets into Git:** the last CI step runs `yq` to set `image.tag` in `values.yaml` to the commit SHA, then commits and pushes as `github-actions[bot]`. Git stays the single source of truth for what runs in the cluster. That commit doesn't start another CI run, because pushes made with `GITHUB_TOKEN` don't trigger workflows (it also carries `[skip ci]`). If Trivy fails, nothing is pushed or committed, so a vulnerable image never reaches the cluster.

**Rollback:** `git revert` the `deploy:` commit. ArgoCD syncs the previous tag back.

## Tech stack

- **App:** Python (Flask + Gunicorn), non-root container, `/healthz` endpoint
- **Packaging:** Docker, Helm chart in `charts/release-app` (Deployment with readiness and liveness probes and resource requests, plus a ClusterIP Service)
- **GitOps:** ArgoCD `Application` with automated sync, `prune` and `selfHeal`
- **CI and security:** GitHub Actions, Trivy (pinned to a release commit SHA), GHCR
- **Local cluster:** `kind`

## Repository structure

```text
.github/workflows/ci.yml   # lint, build, Trivy gate, GHCR push, tag commit
argocd/application.yaml    # ArgoCD Application pointing at charts/release-app
charts/release-app/        # Helm chart: Deployment, Service, values.yaml
app.py                     # Flask app with /healthz
Dockerfile                 # Gunicorn image running as a non-root user
requirements.txt           # pinned Python dependencies
```

## Run it locally

Prerequisites: Docker, `kind` and `kubectl`.

1. **Create a cluster and install ArgoCD**

   ```bash
   kind create cluster
   kubectl create namespace argocd
   kubectl apply --server-side --force-conflicts -n argocd \
     -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
   ```

2. **Register the app with ArgoCD.** It pulls the image tag currently in `values.yaml` from GHCR.

   ```bash
   kubectl apply -f argocd/application.yaml
   kubectl get pods -w
   ```

3. **Open the ArgoCD UI** at https://127.0.0.1:8081 (user `admin`)

   ```bash
   # initial admin password (bash)
   kubectl -n argocd get secret argocd-initial-admin-secret \
     -o jsonpath="{.data.password}" | base64 -d; echo

   kubectl port-forward svc/argocd-server -n argocd 8081:443
   ```

4. **Hit the app**

   ```bash
   kubectl port-forward svc/release-app 8080:80
   curl localhost:8080   # "version" shows the deployed commit SHA
   ```

## See GitOps work

- **New release:** change `app.py` and merge to `main`. CI pushes a new image and commits its tag. ArgoCD rolls the pods, and `curl localhost:8080` shows the new SHA.
- **Config change:** change `replicaCount` in `values.yaml` and merge. ArgoCD scales the Deployment.
- **Drift:** run `kubectl scale deploy/release-app --replicas=1`. `selfHeal` puts it back to the Git value.

## Setup notes

- GHCR packages start out private. After the first CI run, set the `k8s-release-pipeline` package to public (Package settings → Change visibility) so `kind` can pull it without credentials.
- If `main` has branch protection, allow `github-actions[bot]` to push, or the tag commit step fails.

## Not in scope (by design)

- No staging or production split. A real setup would use one values file per environment, with promotion through a PR.
- ArgoCD polls Git every few minutes by default. A webhook would make syncs immediate.
- The tag update could also be done by ArgoCD Image Updater. Committing from CI keeps every deployed version as a reviewable Git commit.
