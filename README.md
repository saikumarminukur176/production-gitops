# Production CI/CD + GitOps Pipeline (GitOps Repository)

Declarative Kubernetes desired state repository watched continuously by **Argo CD**. Every deployment update is committed automatically by GitHub Actions from the companion application repository.

- **Application Repo:** https://github.com/saikumarminukur176/production-app
- **GitOps Repo (this repo):** https://github.com/saikumarminukur176/production-gitops

---

## Repository Structure

```text
production-gitops/
├── application.yaml              # Argo CD Application pointing at kubernetes/
├── kubernetes/
│   ├── deployment.yaml           # 2-replica Deployment with /health probes & resource limits
│   └── service.yaml              # NodePort Service exposing port 5000 on 80:30080
└── README.md                     # This guide
```

### File Breakdown
| File | Purpose |
| :--- | :--- |
| `kubernetes/deployment.yaml` | Runs 2 replicas of `saikumarminukuri/production-app:<commit-sha>` with `readinessProbe`, `livenessProbe` (`/health`), and CPU/memory requests & limits. Updated automatically by CI. |
| `kubernetes/service.yaml` | Exposes `production-app` via `NodePort` (`80:30080` → container port `5000`). |
| `application.yaml` | Registers this repo in **Argo CD** with `automated.prune: true` and `automated.selfHeal: true`. |

---

## Deploying Locally with Minikube & Argo CD

```bash
# 1. Start Minikube
minikube start --driver=docker
kubectl wait --for=condition=Ready node/minikube --timeout=60s

# 2. Install Argo CD
kubectl create namespace argocd
kubectl apply -n argocd --server-side -f \
  https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
kubectl wait --for=condition=Available deployment/argocd-server deployment/argocd-repo-server \
  -n argocd --timeout=180s

# 3. Connect Argo CD to this GitOps repository
kubectl apply -f application.yaml
kubectl get applications -n argocd
```

## Accessing Argo CD & the Application

```bash
# Retrieve Argo CD initial admin password
kubectl -n argocd get secret argocd-initial-admin-secret \
  -o jsonpath="{.data.password}" | base64 -d; echo

# Port-forward Argo CD UI (https://localhost:8080)
kubectl port-forward svc/argocd-server -n argocd 8080:443

# Port-forward Flask app in a separate terminal (http://localhost:5001)
kubectl port-forward svc/production-app-service 5001:80
```

> **Note:** On macOS/Safari, `https://localhost:8080` shows a self-signed certificate warning—click **Show Details → visit this website** for local lab access.

## Verification Checklist

```bash
kubectl get nodes                        # minikube Ready
kubectl get applications -n argocd       # production-app Synced Healthy
kubectl get deployments                  # 2/2 available
kubectl get pods                         # 2 pods 1/1 Running
kubectl get svc production-app-service   # NodePort 80:30080/TCP
```

## Stopping the Local Cluster
```bash
minikube stop
```
