# Capstone Project — Frontend Application & Pipeline Overview

## Repository: `Capstone_Project_CICD_fe`

---

## 1. Application

### What it is
A **Flask + Gunicorn** web app that renders an HTML form. When submitted, it calls the backend REST API to save customer data to an Azure SQL database.

### Tech stack
| Component | Detail |
|---|---|
| Language | Python 3.12 |
| Framework | Flask 3.0 |
| Web server | Gunicorn (3 workers, port 3000) |
| Container base | `python:3.12.7-slim` (multi-stage build) |
| Runs as | Non-root user `appuser` (UID 1001) |

### Key environment variable
| Variable | Value (injected at deploy) |
|---|---|
| `BACKEND_API_URL` | `http://capstone-be.<namespace>.svc.cluster.local` |

---

## 2. Docker Image

### Build (multi-stage)
```
Stage 1 — build
  python:3.12.7-slim
  └── pip install requirements into /opt/venv

Stage 2 — production
  python:3.12.7-slim
  ├── Copy /opt/venv from build stage
  ├── Copy app source
  ├── Run as appuser (UID 1001, GID 1001)
  ├── EXPOSE 3000
  └── CMD gunicorn --bind 0.0.0.0:3000 app:app
```

### Security
- Non-root user with explicit numeric UID 1001 (required for Kubernetes `runAsNonRoot`)
- `.env`, `.git`, `Dockerfile` stripped from final image
- Healthcheck via `urllib.request` to `http://localhost:3000/health/`

### Build command (manual / pipeline)
```bash
az acr build \
  --registry acrCapstoneProjectdev \
  --image fe:latest \
  --image fe:$(git rev-parse --short HEAD) \
  .
```
> `az acr build` runs the build in Azure cloud — no local Docker daemon needed.

---

## 3. Helm Chart (`helm/`)

```
helm/
├── Chart.yaml               # name: capstone-fe, version: 0.1.0
├── values.yaml              # single values file — all defaults + pipeline-injected placeholders
└── templates/
    ├── _helpers.tpl         # shared template helpers (fullname, labels, etc.)
    ├── deployment.yaml      # Deployment — reads image, env, securityContext from values
    ├── service.yaml         # ClusterIP service on port 80 → targetPort 3000
    ├── ingress.yaml         # nginx Ingress — host injected by pipeline via --set
    ├── hpa.yaml             # HorizontalPodAutoscaler — enabled: true, min 2 / max 6
    └── serviceaccount.yaml  # ServiceAccount
```

### `values.yaml` — what's static vs dynamic

| Field | Value in `values.yaml` | Set by |
|---|---|---|
| `image.repository` | `""` | Pipeline `--set image.repository=<acr-login-server>/fe` |
| `image.tag` | `"latest"` | Pipeline `--set image.tag=prod-approved` |
| `env.BACKEND_API_URL` | `""` | Pipeline `--set env.BACKEND_API_URL=http://capstone-be.<ns>.svc.cluster.local` |
| `ingress.hosts[0].host` | `""` | Pipeline `--set ingress.hosts[0].host=capstone-fe.<IP>.nip.io` |
| `securityContext.runAsUser` | `1001` | Static |
| `autoscaling.enabled` | `true` | Static |
| `service.targetPort` | `3000` | Static |

### Pod security context
```yaml
securityContext:
  runAsNonRoot: true
  runAsUser: 1001
  allowPrivilegeEscalation: false
  readOnlyRootFilesystem: false
  capabilities:
    drop: [ALL]
```

---

## 4. AKS Cluster Connection

### How pods pull images from ACR (no imagePullSecrets needed)
```
Terraform (infra pipeline)
  └── azurerm_role_assignment "aks_acr_pull"
        principal = AKS kubelet managed identity
        role      = AcrPull
        scope     = ACR resource ID
          ↓
AKS nodes authenticate to ACR automatically using managed identity
          ↓
Pod pulls: acrcapstoneprojectdev-b6dpawgdfagefbbq.azurecr.io/fe:prod-approved
```
> ACR login server always has a unique suffix. Always fetch it dynamically:
> `az acr show --name acrCapstoneProjectdev --query loginServer -o tsv`

### Node pools
| Pool | Purpose | Taint |
|---|---|---|
| `system` (2 nodes, Standard_D2s_v3) | CoreDNS, kube-proxy, system pods | `CriticalAddonsOnly=true:NoSchedule` |
| `apppool` (2–5 nodes, Standard_D4s_v3) | Frontend + backend pods | None |

Frontend pods schedule on `apppool` automatically — they don't tolerate the system taint.

---

## 5. Ingress

### nginx Ingress Controller
Installed by the **infra pipeline** (post-apply cluster setup stage) as a cluster-wide component:
```bash
helm upgrade --install ingress-nginx ingress-nginx/ingress-nginx \
  --namespace ingress-nginx --create-namespace \
  --set controller.replicaCount=2
```

### How the frontend is exposed
```
Browser → http://capstone-fe.<INGRESS-IP>.nip.io
              ↓
    nginx Ingress Controller (Azure LoadBalancer — public IP)
              ↓  matches host header
    capstone-fe Service (ClusterIP, port 80)
              ↓
    capstone-fe Pod (port 3000, Gunicorn)
```

### nip.io — no DNS setup needed
`nip.io` is a public wildcard DNS that resolves `<anything>.<IP>.nip.io` → `<IP>`.
The pipeline fetches the ingress IP at deploy time and constructs the hostname automatically:
```bash
INGRESS_IP=$(kubectl get svc ingress-nginx-controller -n ingress-nginx \
  -o jsonpath='{.status.loadBalancer.ingress[0].ip}')
# hostname: capstone-fe.${INGRESS_IP}.nip.io
```

---

## 6. Azure DevOps Pipeline (`pipelines/`)

```
pipelines/
├── azure-pipeline.yml          # main pipeline — orchestrates all stages
├── variables/
│   ├── common.yml              # shared vars: ACR name, service connection, image settings
│   ├── env-dev.yml             # dev: App Service config
│   ├── env-qa.yml              # qa:  App Service config
│   └── env-prod.yml            # prod: AKS cluster, namespace, helm release name
├── templates/
│   ├── stage-validate-pipeline.yml   # YAML lint + Hadolint Dockerfile check
│   ├── stage-build-image.yml         # docker build → pipeline artifact (tar)
│   ├── stage-trivy.yml               # Trivy image vulnerability scan
│   ├── stage-scout.yml               # Docker Scout scan
│   ├── stage-push-acr.yml            # push image to ACR + tag dev-approved
│   ├── stage-deploy-app-service.yml  # deploy to App Service (dev + qa)
│   └── stage-deploy-helm.yml         # deploy to AKS via Helm (prod only)
└── scripts/
    ├── docker-build.sh
    ├── acr-push.sh
    ├── deploy-app-service.sh
    ├── trivy-scan.sh
    ├── docker-scout-scan.sh
    ├── install-*.sh
    └── validate-yaml.py
```

### Stage flow

```
┌─────────────┐
│  Validate   │  YAML lint + Hadolint  (all branches, all PRs)
└──────┬──────┘
       │
┌──────▼──────┐
│  BuildImage │  docker build → artifact (all branches)
└──────┬──────┘
       │
┌──────▼──────┐
│    Trivy    │  vulnerability scan — fails on HIGH/CRITICAL  (dev/feature only)
└──────┬──────┘
       │
┌──────▼──────┐
│ DockerScout │  Docker Scout scan  (dev/feature only)
└──────┬──────┘
       │
┌──────▼──────┐
│  PushToAcr  │  push fe:<commit-sha> + fe:dev-approved  (dev branch push only)
└──────┬──────┘
       │
  ┌────┴─────────────┬───────────────────┐
  │                  │                   │
┌─▼──────┐    ┌──────▼──────┐   ┌───────▼──────┐
│DeployDev│   │  DeployQA   │   │  DeployProd  │
│App Svc │   │  App Svc    │   │  AKS + Helm  │
│dev push│   │  PR→qa      │   │  PR→prod/main│
└────────┘   └─────────────┘   └──────────────┘
```

### Image tagging & promotion strategy

```
Code push to feature/dev
    ↓ BuildImage
  fe:<full-commit-sha>         stored as pipeline artifact

    ↓ PushToAcr (dev branch only)
  fe:<commit-sha>   →  ACR   (immutable, exact version)
  fe:dev-approved   →  ACR   (floating, "approved for dev")

    ↓ PR dev → qa (no rebuild — az acr import re-tags inside ACR)
  fe:dev-approved   →   fe:qa-approved

    ↓ PR qa → prod/main (no rebuild)
  fe:qa-approved    →   fe:prod-approved
```
Same image bytes flow through all environments. What runs in prod is exactly what was tested in dev and QA.

### Variables per environment (`env-prod.yml`)
```yaml
environmentName:  prod
resourceGroupName: rg-capstoneProject-prod-centralindia-001
aksClusterName:    aks-capstoneProject-prod-centralindia-001
aksResourceGroup:  rg-capstoneProject-prod-centralindia-001
k8sNamespace:      capstone-prod
helmReleaseName:   capstone-fe
appPort:           3000
```

### What `stage-deploy-helm.yml` does (prod)
```
1. Promote image tag: az acr import qa-approved → prod-approved
2. kubectl credentials: az aks get-credentials
3. Fetch ACR login server: az acr show --query loginServer
4. Fetch ingress IP: kubectl get svc ingress-nginx-controller
5. helm upgrade --install capstone-fe ./helm
     --values helm/values.yaml
     --set image.repository=<acr-login-server>/fe
     --set image.tag=prod-approved
     --set env.BACKEND_API_URL=http://capstone-be.capstone-prod.svc.cluster.local
     --set ingress.hosts[0].host=capstone-fe.<INGRESS-IP>.nip.io
     --wait --timeout 5m
6. Smoke test: kubectl rollout status deployment/capstone-fe
```

---

## 7. Infra Responsibilities (owned by `Capstone_Project_CICD_infra`)

The following are **not** part of the fe pipeline — they are pre-conditions set up by the infra pipeline:

| Resource | How |
|---|---|
| AKS cluster | Terraform `azurerm_kubernetes_cluster` |
| ACR | Terraform `azurerm_container_registry` data source |
| AcrPull role assignment | Terraform `azurerm_role_assignment` |
| CSI Secrets Store | AKS addon `key_vault_secrets_provider` (auto-installed) |
| `capstone-prod` namespace | Infra pipeline post-apply stage (`kubectl create namespace`) |
| nginx Ingress Controller | Infra pipeline post-apply stage (`helm upgrade --install ingress-nginx`) |

---

## 8. Manual Test Commands

```bash
# Connect to cluster
az aks get-credentials \
  --resource-group rg-capstoneProject-prod-centralindia-001 \
  --name aks-capstoneProject-prod-centralindia-001

# Check pods
kubectl get pods -n capstone-prod

# Port-forward for local testing (bypasses ingress)
kubectl port-forward -n capstone-prod deployment/capstone-fe 8080:3000
# → http://localhost:8080

# Check ingress external URL
INGRESS_IP=$(kubectl get svc ingress-nginx-controller -n ingress-nginx \
  -o jsonpath='{.status.loadBalancer.ingress[0].ip}')
echo "http://capstone-fe.${INGRESS_IP}.nip.io"

# Manual Helm deploy
ACR_LOGIN=$(az acr show --name acrCapstoneProjectdev --query loginServer -o tsv)
helm upgrade --install capstone-fe ./helm \
  --namespace capstone-prod \
  --values helm/values.yaml \
  --set image.repository=${ACR_LOGIN}/fe \
  --set image.tag=prod-approved \
  --set env.BACKEND_API_URL=http://capstone-be.capstone-prod.svc.cluster.local \
  --set ingress.hosts[0].host=capstone-fe.${INGRESS_IP}.nip.io
```
