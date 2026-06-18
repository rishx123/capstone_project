# Frontend Helm Chart — Complete In-Depth Explanation (PROD / AKS)

---

## Big Picture: What Is Helm?

Helm is the **package manager for Kubernetes**. Instead of writing 5-6 separate YAML files and applying them one by one with `kubectl apply`, Helm bundles them into a **chart** — a templated, parameterized package.

When you run `helm upgrade --install`, Helm:
1. Takes your chart templates (the `helm/templates/` folder)
2. Fills in values from `values.yaml` and any `--set` overrides from the pipeline
3. Renders final Kubernetes YAML
4. Applies them to the cluster in the right order
5. Tracks the deployment as a **release** — so it can upgrade, roll back, or uninstall cleanly

Without Helm, every environment change (different image tag, different host, different replica count) would require editing YAML files manually. With Helm, the pipeline passes everything as `--set` flags.

---

## Cluster & Network Context

Before diving into resources, here's what already exists in prod:

| Resource | Value |
|---|---|
| AKS Cluster | `aks-capstoneProject-prod-centralindia-001` |
| Resource Group | `rg-capstoneProject-prod-centralindia-001` |
| VNet | `10.40.0.0/16` |
| AKS Node Subnet | `10.40.0.0/20` (nodes get IPs in this range) |
| DB/PE Subnet | `10.40.16.0/24` (private endpoints) |
| ACR | `acrcapstoneprojectshr0526.azurecr.io` |
| Key Vault | `kv-capstone-shr-0526` |
| Kubernetes version | 1.35 |
| Node pools | system: 2× D2s_v3 (tainted) · app: 2-5× D4s_v3 |
| Service CIDR | `10.2.0.0/16` (K8s internal services live here) |
| DNS Service IP | `10.2.0.10` (CoreDNS) |

The FE app is deployed into the **`capstone-fe` namespace** on this cluster. The BE app is in **`capstone-be`**.

---

## All Kubernetes Resources Created by the FE Helm Chart

When `helm upgrade --install capstone-fe ./helm --namespace capstone-fe` runs, Helm creates these 7 resources:

| # | Kind | Name | Namespace |
|---|---|---|---|
| 1 | `Namespace` | `capstone-fe` | — |
| 2 | `ServiceAccount` | `capstone-fe` | `capstone-fe` |
| 3 | `Deployment` | `capstone-fe` | `capstone-fe` |
| 4 | `Service` | `capstone-fe` | `capstone-fe` |
| 5 | `Ingress` | `capstone-fe` | `capstone-fe` |
| 6 | `HorizontalPodAutoscaler` | `capstone-fe` | `capstone-fe` |
| 7 | `NetworkPolicy` ×3 | `capstone-fe-deny-all`, `capstone-fe-allow-ingress`, `capstone-fe-allow-egress` | `capstone-fe` |

> The namespace itself is created by the pipeline (`kubectl create namespace capstone-fe --dry-run=client -o yaml | kubectl apply -f -`) before Helm runs. Helm manages resources 2-7.

---

## Resource 1: ServiceAccount

**File:** `helm/templates/serviceaccount.yaml`

```yaml
apiVersion: v1
kind: ServiceAccount
metadata:
  name: capstone-fe
  namespace: capstone-fe
  labels:
    helm.sh/chart: capstone-fe-0.1.0
    app.kubernetes.io/name: capstone-fe
    app.kubernetes.io/instance: capstone-fe
    app.kubernetes.io/version: "1.0.0"
    app.kubernetes.io/managed-by: Helm
automountServiceAccountToken: true
```

### What is a ServiceAccount and why does FE have one?

Every pod in Kubernetes runs under a ServiceAccount. If you don't create one, it runs under `default` — which means all apps in the namespace share the same identity.

The FE ServiceAccount has **no special annotations** (no `azure.workload.identity/client-id`) because the FE **doesn't need to talk to Azure APIs directly** — it doesn't hit Key Vault, it doesn't hit ACR at runtime, it doesn't talk to SQL. It just calls the BE over HTTP.

The BE's ServiceAccount DOES have workload identity annotations (that's what makes OIDC/CSI secrets work for BE). FE's is a clean default — just giving the pods their own isolated identity.

---

## Resource 2: Deployment

**File:** `helm/templates/deployment.yaml`

After pipeline `--set` flags, the rendered Deployment looks like this:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: capstone-fe
  namespace: capstone-fe
spec:
  # replicas NOT set here — because autoscaling.enabled=true,
  # the HPA controls replica count. Setting it here would conflict.
  selector:
    matchLabels:
      app.kubernetes.io/name: capstone-fe
      app.kubernetes.io/instance: capstone-fe
  template:
    metadata:
      labels:
        app.kubernetes.io/name: capstone-fe
        app.kubernetes.io/instance: capstone-fe
    spec:
      serviceAccountName: capstone-fe
      securityContext: {}   # podSecurityContext (pod level) — empty
      containers:
        - name: frontend
          image: "acrcapstoneprojectshr0526.azurecr.io/fe:prod-approved"
          imagePullPolicy: IfNotPresent
          securityContext:
            runAsNonRoot: true
            runAsUser: 1001
            allowPrivilegeEscalation: false
            readOnlyRootFilesystem: false
            capabilities:
              drop:
                - ALL
          ports:
            - name: http
              containerPort: 3000
              protocol: TCP
          env:
            - name: BACKEND_API_URL
              value: "http://capstone-be.capstone-be.svc.cluster.local"
            - name: APPLICATIONINSIGHTS_CONNECTION_STRING
              value: "<fetched from Key Vault at pipeline time>"
          livenessProbe:
            httpGet:
              path: /
              port: http        # resolves to containerPort named "http" = 3000
            initialDelaySeconds: 15
            periodSeconds: 15
            timeoutSeconds: 3
            failureThreshold: 3
          readinessProbe:
            httpGet:
              path: /
              port: http
            initialDelaySeconds: 5
            periodSeconds: 10
            timeoutSeconds: 3
            failureThreshold: 3
          resources:
            requests:
              cpu: 100m
              memory: 128Mi
            limits:
              cpu: 300m
              memory: 256Mi
```

### Key things to understand:

#### `securityContext` at container level
- `runAsNonRoot: true` — Kubernetes will **reject** the pod if the container's user is root (UID 0). This enforces what we set in the Dockerfile (`USER appuser` / UID 1001).
- `runAsUser: 1001` — explicitly sets UID 1001 (matches the Dockerfile `useradd -u 1001`). If these mismatch, the pod will fail to start.
- `allowPrivilegeEscalation: false` — prevents the process from gaining more privileges than its parent (blocks `sudo`, `setuid` binaries)
- `capabilities.drop: [ALL]` — Linux kernel capabilities like `NET_BIND_SERVICE`, `SYS_ADMIN`, `CHOWN` etc. are all dropped. The app needs none of them.
- `readOnlyRootFilesystem: false` — gunicorn writes temporary files during startup. A fully read-only filesystem would break it. This is intentionally left `false`.

#### `imagePullPolicy: IfNotPresent`
If the node already has the image cached with this exact tag, it won't pull again. For `prod-approved` (a stable tag), this is fine and saves bandwidth. For `latest` or commit SHAs you'd want `Always`.

#### `livenessProbe` vs `readinessProbe`
- **readinessProbe** — starts checking after 5s. Until it passes, the pod is NOT added to the Service endpoints. No traffic is sent to a pod that hasn't passed readiness. If it fails later, the pod is removed from rotation but not killed.
- **livenessProbe** — starts after 15s. If it fails 3 consecutive times, **Kubernetes kills and restarts the pod**. It's the "is it stuck/crashed?" check.

The 15s `initialDelaySeconds` for liveness is generous — gunicorn takes ~3-5s to start but we give it 15s buffer before we start checking if it's alive.

#### Resources: `requests` vs `limits`
- `requests: cpu: 100m, memory: 128Mi` — what the pod is **guaranteed** to get. The scheduler won't place the pod on a node that can't satisfy requests.
- `limits: cpu: 300m, memory: 256Mi` — the **hard ceiling**. If the pod tries to use more CPU, it gets throttled. If it uses more memory, it gets OOM-killed.
- `100m CPU` = 0.1 of one CPU core. On a D4s_v3 (4 vCPU), this means up to 40 FE pods could fit on a single node from a CPU-request perspective.

---

## Resource 3: Service

**File:** `helm/templates/service.yaml`

```yaml
apiVersion: v1
kind: Service
metadata:
  name: capstone-fe
  namespace: capstone-fe
spec:
  type: ClusterIP
  selector:
    app.kubernetes.io/name: capstone-fe
    app.kubernetes.io/instance: capstone-fe
  ports:
    - name: http
      port: 80           # Service listens on port 80 inside the cluster
      targetPort: http   # forwards to containerPort named "http" = 3000
      protocol: TCP
```

### What is ClusterIP?

`ClusterIP` means this Service gets a **virtual IP address** from the service CIDR (`10.2.0.0/16`) that is only reachable from **inside the cluster**. No external access.

The actual IP will be something like `10.2.45.23` (assigned by Kubernetes automatically). You never need to know this IP — you use the DNS name `capstone-fe.capstone-fe.svc.cluster.local`.

### Port translation:
```
External request → Ingress → Service port 80 → Pod containerPort 3000
```
The Service translates port 80 → 3000. This means:
- Inside the cluster, anything calling `http://capstone-fe.capstone-fe.svc.cluster.local` uses port 80
- The pod (gunicorn) is actually listening on port 3000
- The Service does the mapping transparently

The FE Service is NOT accessed by other services internally (only the Ingress accesses it). The BE has its own ClusterIP Service that the FE calls at `http://capstone-be.capstone-be.svc.cluster.local`.

---

## Resource 4: Ingress

**File:** `helm/templates/ingress.yaml`

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: capstone-fe
  namespace: capstone-fe
  annotations:
    nginx.ingress.kubernetes.io/ssl-redirect: "false"
spec:
  ingressClassName: nginx
  rules:
    - host: "capstone-fe.4.213.XX.YY.nip.io"
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: capstone-fe
                port:
                  number: 80
```

### How the host is determined by the pipeline

The pipeline dynamically computes the hostname:

```bash
INGRESS_IP=$(kubectl get svc ingress-nginx-controller \
  -n ingress-nginx \
  -o jsonpath='{.status.loadBalancer.ingress[0].ip}')
FE_HOST="capstone-fe.${INGRESS_IP}.nip.io"
```

`nip.io` is a **free wildcard DNS service**. Any subdomain of `nip.io` that contains an IP address resolves to that IP.
- `capstone-fe.4.213.45.67.nip.io` → resolves to `4.213.45.67`

So no DNS configuration is needed. The ingress controller's public IP is embedded in the hostname itself.

### What is ingress-nginx?

`ingress-nginx` is the **nginx Ingress Controller** — a pod running in the `ingress-nginx` namespace that:
1. Has a `LoadBalancer` Service type, which causes Azure to provision a **public Load Balancer** with a **public IP**
2. Watches all `Ingress` objects across all namespaces
3. Dynamically configures nginx to route traffic based on hostname and path rules

When a request comes in for `capstone-fe.4.213.45.67.nip.io/`:
```
Internet → Azure LB (port 80) → ingress-nginx pod → capstone-fe Service (port 80) → FE pod (port 3000)
```

### `ssl-redirect: "false"`
By default, nginx ingress redirects all HTTP to HTTPS. Since we're using nip.io without TLS certificates, we disable this redirect to keep HTTP working.

---

## Resource 5: HorizontalPodAutoscaler (HPA)

**File:** `helm/templates/hpa.yaml`

```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: capstone-fe
  namespace: capstone-fe
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: capstone-fe
  minReplicas: 2
  maxReplicas: 6
  metrics:
    - type: Resource
      resource:
        name: cpu
        target:
          type: Utilization
          averageUtilization: 75
```

### How HPA works

The HPA watches CPU usage across all FE pods every 15 seconds (default scrape interval). When the **average CPU utilization across all pods exceeds 75%**, it adds more pods. When usage drops below 75%, it removes pods (down to min 2).

Example:
- 2 pods running, each at 80% CPU → HPA calculates `(80% × 2) / 75% = 2.13` → rounds up → scales to 3 pods
- After scale-out, load distributes → each pod at ~53% → HPA doesn't scale further
- Load drops → pods at 40% for sustained period → scales back to 2

### Why min 2 replicas?

Availability. With 1 replica, a node drain or pod restart means **zero availability** for some seconds. With 2 replicas on different nodes, one can be updated/restarted while the other serves traffic.

### Why HPA disables the `replicas` field in Deployment

If both the Deployment manifest and the HPA specify replica counts, they'll conflict. When `autoscaling.enabled=true`, the Deployment template uses:
```yaml
{{- if not .Values.autoscaling.enabled }}
replicas: {{ .Values.replicaCount }}
{{- end }}
```
So the `replicas` field is **omitted** from the Deployment spec entirely, and HPA is the sole authority on pod count.

---

## Resources 6-8: NetworkPolicies (3 policies)

**File:** `helm/templates/networkpolicy.yaml`

Kubernetes NetworkPolicies are like **firewall rules for pods**. By default, all pods can talk to all other pods. These policies lock that down.

### Policy 1: `capstone-fe-deny-all` — The Default Deny

```yaml
spec:
  podSelector: {}       # matches ALL pods in capstone-fe namespace
  policyTypes:
    - Ingress
    - Egress
  # No rules = block everything
```

This is a **zero-trust baseline**. By applying a policy with no rules, every single packet into and out of every FE pod is denied. Then the next two policies **selectively re-open** only what's needed.

### Policy 2: `capstone-fe-allow-ingress` — Allow Traffic In

```yaml
ingress:
  # nginx ingress controller pods (live in ingress-nginx namespace)
  - from:
      - namespaceSelector:
          matchLabels:
            kubernetes.io/metadata.name: ingress-nginx
    ports:
      - port: 3000

  # kubelet health probes from AKS node IPs
  - from:
      - ipBlock:
          cidr: 10.40.0.0/20
    ports:
      - port: 3000
```

Only two things are allowed to send traffic **into** FE pods:
1. **nginx ingress controller** — pods in the `ingress-nginx` namespace can reach port 3000 (to forward user requests)
2. **Kubelet health probes** — the `livenessProbe` and `readinessProbe` come from the **node's IP** (not from a pod), so they use `ipBlock` with the AKS subnet CIDR `10.40.0.0/20`

Without rule #2, the liveness/readiness probes would be blocked by the deny-all policy, Kubernetes would think pods are unhealthy, and it would restart them forever.

### Policy 3: `capstone-fe-allow-egress` — Allow Traffic Out

```yaml
egress:
  # CoreDNS — for hostname resolution
  - to:
      - namespaceSelector:
          matchLabels:
            kubernetes.io/metadata.name: kube-system
    ports:
      - port: 53/UDP
      - port: 53/TCP

  # Backend API (capstone-be namespace)
  - to:
      - namespaceSelector:
          matchLabels:
            kubernetes.io/metadata.name: capstone-be
    ports:
      - port: 80
      - port: 5000

  # Azure Monitor / App Insights (outbound HTTPS)
  - to:
      - ipBlock:
          cidr: 0.0.0.0/0
    ports:
      - port: 443
```

FE pods are allowed to reach out to:
1. **CoreDNS (port 53)** — to resolve `capstone-be.capstone-be.svc.cluster.local` → BE's ClusterIP
2. **BE service (ports 80 and 5000)** — port 80 is the ClusterIP service port, port 5000 is the actual pod port. Azure's NPM (Network Policy Manager) evaluates rules differently depending on where in the packet's journey (before/after DNAT). Both ports are listed to be safe across Azure NPM and standard CNI behavior.
3. **Azure Monitor / App Insights (port 443)** — the FE uses `azure-monitor-opentelemetry` to send telemetry. This goes out to Microsoft's endpoints over HTTPS.

Without the CoreDNS egress rule, `capstone-be.capstone-be.svc.cluster.local` would never resolve (DNS is blocked), and the BE API calls would fail with DNS errors.

---

## The `_helpers.tpl` — Helm Template Functions

**File:** `helm/templates/_helpers.tpl`

This file defines reusable template functions used across all other templates.

### `capstone-fe.fullname`
```
Release name: capstone-fe
Chart name: capstone-fe
→ Since release name contains chart name: result = "capstone-fe"
```
If you deployed with a different release name (e.g., `helm install my-fe ./helm`), it would become `my-fe-capstone-fe`. This logic prevents double names like `capstone-fe-capstone-fe`.

### `capstone-fe.labels` — Standard Labels
Applied to every resource:
```yaml
helm.sh/chart: capstone-fe-0.1.0
app.kubernetes.io/name: capstone-fe
app.kubernetes.io/instance: capstone-fe
app.kubernetes.io/version: "1.0.0"
app.kubernetes.io/managed-by: Helm
```
These are the **recommended Kubernetes labels**. They enable `kubectl` filtering, Helm lifecycle management, and Azure Monitor dashboards to group resources.

### `capstone-fe.selectorLabels` — Pod Selection Labels
Used in Deployment's `selector.matchLabels` and Service's `selector`:
```yaml
app.kubernetes.io/name: capstone-fe
app.kubernetes.io/instance: capstone-fe
```
The Service uses these labels to **find which pods to route traffic to**. Every pod gets these labels in its metadata, and the Service/HPA uses them to select pods.

---

## The Pipeline — Step by Step

### Pipeline Trigger

The pipeline at `pipelines/azure-pipeline.yml` triggers on branches:
- `dev`, `qa`, `prod`, `main`, `feature/*`, `bugfix/*`

**The PROD Helm deploy only runs on:** `prod`, `main`, or `feature/*` branches.

```yaml
condition: >-
  and(
    in(dependencies.PushToAcr.result, 'Succeeded', 'Skipped'),
    ne(variables['Build.Reason'], 'PullRequest'),
    or(
      eq(variables['Build.SourceBranch'], 'refs/heads/prod'),
      eq(variables['Build.SourceBranch'], 'refs/heads/main'),
      startsWith(variables['Build.SourceBranch'], 'refs/heads/feature/')
    )
  )
```

### Variables Used for PROD Deploy

**From `VG-COMMON` variable group** (Azure DevOps library, not in repo):
| Variable | Used for |
|---|---|
| `serviceConnection` | Azure service connection name for `AzureCLI@2` tasks |
| `acrName` | `acrcapstoneprojectshr0526` |
| `servicePrincipalObjectId` | Pipeline SP object ID for Terraform |

**From `variables/common.yml`:**
| Variable | Value |
|---|---|
| `imageRepository` | `fe` |
| `prodApprovedImageTag` | `prod-approved` |
| `qaApprovedImageTag` | `qa-approved` |
| `trivySeverity` | `HIGH,CRITICAL` |
| `trivyExitCode` | `1` |

**From `variables/env-prod.yml`** (loaded via `variableGroup: fe-prod`):
| Variable | Value |
|---|---|
| `environmentName` | `prod` |
| `aksClusterName` | `aks-capstoneProject-prod-centralindia-001` |
| `aksResourceGroup` | `rg-capstoneProject-prod-centralindia-001` |
| `k8sNamespace` | `capstone-fe` |
| `helmReleaseName` | `capstone-fe` |
| `appPort` | `3000` |
| `kvName` | `kv-capstone-shr-0526` |

### Full Pipeline Stages for PROD Branch

```
[Validate] → [BuildImage*] → [Trivy*] → [DockerScout*] → [PushToAcr*] → [DeployProd]
                                                                              ↑
                              * = only runs on dev branch, SKIPPED for prod
```

For prod branch, stages 2-5 are skipped (conditions exclude prod branch from build/scan/push). The deploy stage has `in(dependencies.PushToAcr.result, 'Succeeded', 'Skipped')` — it explicitly allows `Skipped` so that prod deploys still run even without a fresh build.

This is the **promotion model**: prod never builds a new image. It takes the image that was already built on dev, scanned, and tagged `qa-approved`, and promotes it to `prod-approved`.

### Stage: Validate (`stage-validate-pipeline.yml`)

Runs on every branch including prod. Checks:
- Dockerfile linting with `hadolint`
- Python dependency audit with `pip-audit` (fails if known CVEs found)
- YAML validation of pipeline files

### Stage: DeployProd (`stage-deploy-helm.yml`)

This is the one that runs on prod. It's a `deployment` job (not a regular `job`), which means it targets an **Azure DevOps environment** called `prod`. Environments can have **approval gates** configured in ADO — a human must approve before the deployment proceeds.

#### Step 1: Promote image tag in ACR

```bash
ACR_LOGIN_SERVER="acrcapstoneprojectshr0526.azurecr.io"

az acr import \
  --name "acrcapstoneprojectshr0526" \
  --source "acrcapstoneprojectshr0526.azurecr.io/fe:qa-approved" \
  --image "fe:prod-approved" \
  --force
```

`az acr import` with source and destination in the same ACR essentially creates a **new tag pointing to the same manifest** — it's a metadata-only operation, no image data is re-uploaded. `qa-approved` → `prod-approved` with `--force` to overwrite the existing `prod-approved` tag.

Why promote instead of building fresh? You want to **guarantee** that what runs in prod is the **exact same bytes** that were scanned by Trivy and Docker Scout in the dev pipeline. If you rebuilt, even from the same commit, base image updates or pip installing with looser pins could theoretically change the image.

#### Step 2: Get AKS credentials

```bash
az aks install-cli \
  --install-location "$HOME/bin/kubectl" \
  --kubelogin-install-location "$HOME/bin/kubelogin"

az aks get-credentials \
  --resource-group "rg-capstoneProject-prod-centralindia-001" \
  --name "aks-capstoneProject-prod-centralindia-001" \
  --overwrite-existing
```

`az aks get-credentials` downloads the kubeconfig (the cluster's API server address, CA certificate, and credentials) into `~/.kube/config` on the pipeline agent. After this, `kubectl` and `helm` commands work against the AKS cluster.

`kubelogin` is required because AKS is configured with **AAD RBAC** (`azure_rbac_enabled=true`). The default kubeconfig uses `exec` credential plugin with kubelogin to get an AAD token for authentication. Without kubelogin, kubectl would fail with an auth error.

The pipeline's **Service Principal** (the service connection identity) has `Azure Kubernetes Service Cluster Admin Role` on the AKS cluster (assigned in `environments/prod/main.tf`). This is what allows it to run `helm upgrade`.

#### Step 3: Fetch App Insights connection string from Key Vault

```bash
APPI_CONN_STR="$(az keyvault secret show \
  --vault-name "kv-capstone-shr-0526" \
  --name "appi-connection-string-prod" \
  --query value -o tsv)"

echo "##vso[task.setvariable variable=appiConnectionString;issecret=true]$APPI_CONN_STR"
```

The App Insights connection string is stored as a secret in Key Vault. The pipeline fetches it at deploy time and sets it as a secret pipeline variable (`issecret=true` means it's masked in logs). It's then passed to the Helm deploy via `--set env.APPLICATIONINSIGHTS_CONNECTION_STRING="$(appiConnectionString)"`.

This is different from how the BE gets its secrets. The BE uses the CSI Secrets Store driver (secrets mounted into the pod at runtime). The FE gets the App Insights string **baked into the Helm release** as a plain env var — simpler because it's not a credential, just a telemetry endpoint string.

#### Step 4: Helm deploy

```bash
ACR_LOGIN_SERVER="acrcapstoneprojectshr0526.azurecr.io"

INGRESS_IP=$(kubectl get svc ingress-nginx-controller \
  -n ingress-nginx \
  -o jsonpath='{.status.loadBalancer.ingress[0].ip}')

FE_HOST="capstone-fe.${INGRESS_IP}.nip.io"

helm upgrade --install "capstone-fe" ./helm \
  --namespace "capstone-fe" \
  --values helm/values.yaml \
  --set image.repository="acrcapstoneprojectshr0526.azurecr.io/fe" \
  --set image.tag="prod-approved" \
  --set env.BACKEND_API_URL="http://capstone-be.capstone-be.svc.cluster.local" \
  --set ingress.hosts[0].host="capstone-fe.4.213.45.67.nip.io" \
  --set env.APPLICATIONINSIGHTS_CONNECTION_STRING="InstrumentationKey=...;IngestionEndpoint=..." \
  --wait --timeout 5m
```

Breaking down every `--set` flag:

| Flag | Why it's set here and not in values.yaml |
|---|---|
| `image.repository` | The ACR login server URL changes per environment. Can't hardcode in chart. |
| `image.tag` | The promoted tag (`prod-approved`) is determined at deploy time. |
| `env.BACKEND_API_URL` | This is the Kubernetes internal DNS name for the BE service. It's a fixed value for prod but passed explicitly so the same chart can be used in local/dev contexts with different values. |
| `ingress.hosts[0].host` | The nip.io hostname contains the Ingress Controller's LB IP, which is only known at deploy time (after the cluster exists). |
| `env.APPLICATIONINSIGHTS_CONNECTION_STRING` | Secret fetched from KV at pipeline time. Never stored in the chart. |

`--wait` tells Helm to watch the deployment rollout and only exit successfully once all pods are running and passing health checks. If pods crash or never become ready within the 5-minute `--timeout`, Helm exits with an error and the pipeline stage fails.

`--install` means: if the release `capstone-fe` doesn't exist yet, create it. If it does, upgrade it. This makes the command idempotent — safe to re-run.

#### Step 5: Smoke test

```bash
kubectl rollout status deployment/capstone-fe \
  --namespace "capstone-fe" \
  --timeout=3m
```

`kubectl rollout status` watches the Deployment's rollout and waits until all pods are updated and available. Even though `--wait` on Helm already does this, this step is an extra verification step with its own timeout and provides a human-readable log line "Deployment capstone-fe is healthy."

---

## How the Cluster Pulls the Image — AcrPull

When the FE pod starts, Kubernetes (the kubelet on the node) needs to pull `acrcapstoneprojectshr0526.azurecr.io/fe:prod-approved` from ACR.

The cluster authenticates to ACR using the **kubelet's identity** (the AKS cluster's `kubelet_identity` — a User-Assigned Managed Identity). In the infra Terraform:

```hcl
resource "azurerm_role_assignment" "aks_acr_pull" {
  principal_id         = module.aks.kubelet_identity_object_id
  role_definition_name = "AcrPull"
  scope                = data.azurerm_container_registry.acr.id
}
```

So no `imagePullSecrets` are needed in the pod spec — the node's identity already has permission. The `imagePullSecrets: []` in values.yaml is empty and that's correct.

---

## How `values.yaml` Works with `--set` Overrides

`values.yaml` provides **defaults** — the chart is functional as a standalone document. The pipeline `--set` flags **override** specific values at deploy time.

Helm merges them with `--set` taking precedence over `values.yaml`. Effectively:

```yaml
# values.yaml default:
image:
  repository: ""    # empty placeholder
  tag: "latest"

# pipeline --set:
# image.repository=acrcapstoneprojectshr0526.azurecr.io/fe
# image.tag=prod-approved

# Final rendered value:
image:
  repository: "acrcapstoneprojectshr0526.azurecr.io/fe"
  tag: "prod-approved"
```

The empty defaults in values.yaml are intentional documentation — they tell you "this value MUST be provided by the pipeline" with comments explaining exactly what to pass.

---

## End-to-End Traffic Flow — Sample Demo

### Setup

| Component | Address |
|---|---|
| User's browser | Public internet |
| Azure Load Balancer (nginx ingress) | Public IP: `4.213.45.67` |
| FE hostname | `capstone-fe.4.213.45.67.nip.io` |
| nginx ingress pod | Node IP e.g. `10.40.0.5`, ClusterIP e.g. `10.2.10.5` |
| FE Service (ClusterIP) | `10.2.45.23:80` |
| FE Pod 1 | `10.40.0.12:3000` (node: `10.40.0.5`) |
| FE Pod 2 | `10.40.0.18:3000` (node: `10.40.0.6`) |
| BE Service (ClusterIP) | `10.2.67.44:80` |
| BE Pod 1 | `10.40.0.14:5000` |
| BE Pod 2 | `10.40.0.20:5000` |
| Azure SQL Private Endpoint | `10.40.16.4` |

> Pod IPs are from the AKS node subnet `10.40.0.0/20`. Service ClusterIPs are from the service CIDR `10.2.0.0/16`.

---

### Demo Flow: User submits the customer form

**Step 1: DNS Resolution**
```
User browser: "capstone-fe.4.213.45.67.nip.io"
DNS query → nip.io nameserver → returns 4.213.45.67
```

**Step 2: Request hits Azure Load Balancer**
```
TCP SYN → 4.213.45.67:80
Azure LB → forwards to ingress-nginx pod (one of its NodePort endpoints)
           e.g., 10.40.0.5:80 (node port on the AKS node)
```

**Step 3: ingress-nginx processes the request**
```
nginx reads Ingress rule:
  host: "capstone-fe.4.213.45.67.nip.io"
  path: "/"
  backend: service "capstone-fe" port 80

nginx forwards to FE Service ClusterIP:
  → 10.2.45.23:80
```

**Step 4: kube-proxy routes to a pod**
```
kube-proxy (iptables/IPVS rules) intercepts traffic to 10.2.45.23:80
Performs DNAT → randomly selects one of:
  - 10.40.0.12:3000  (FE Pod 1)
  - 10.40.0.18:3000  (FE Pod 2)

Assuming Pod 1 is selected: packet goes to 10.40.0.12:3000
```

**Step 5: FE Flask app processes the GET request**
```
gunicorn worker receives HTTP GET /
Flask renders index.html template
Returns HTML form to browser
```

**Step 6: User fills form and clicks Submit (POST)**
```
Browser sends POST / with form data (firstName, lastName, etc.)
Same routing: LB → nginx → FE Service → FE Pod (port 3000)
```

**Step 7: FE Flask calls the Backend API (server-side)**
```python
# app.py
BACKEND_API_URL = os.getenv("BACKEND_API_URL")
# = "http://capstone-be.capstone-be.svc.cluster.local"

response = requests.post(
    f"{BACKEND_API_URL}/api/customers",
    json=payload
)
```

DNS resolution inside the FE pod:
```
capstone-be.capstone-be.svc.cluster.local
→ FE pod queries CoreDNS at 10.2.0.10:53
→ CoreDNS returns: 10.2.67.44  (BE Service ClusterIP)
```

NetworkPolicy check:
```
FE pod (capstone-fe ns) → capstone-be namespace port 80  ✅ ALLOWED by egress rule
```

```
HTTP POST → 10.2.67.44:80 (BE Service)
kube-proxy DNAT → 10.40.0.14:5000 (BE Pod 1)
```

**Step 8: BE Flask processes the POST**
```python
# BE app.py receives POST /api/customers
conn = get_connection()  # pyodbc → ODBC Driver 18 → SQL Server
# connection string: SERVER=sql-server.database.windows.net
#                    resolved via Private DNS Zone
#                    → Private Endpoint 10.40.16.4
cursor.execute("INSERT INTO Customers ...")
conn.commit()
return jsonify({"message": "Customer added successfully"})
```

Network path for SQL connection:
```
BE Pod → DNS: sql-server.privatelink.database.windows.net
       → Private DNS Zone resolves to: 10.40.16.4 (Private Endpoint)
       → SQL Private Endpoint → Azure SQL Server
```

**Step 9: Response chain**
```
SQL Server → BE Pod → (HTTP 201 JSON) → BE Service → FE Pod
FE Pod renders: render_template("index.html", message="Customer added successfully")
FE Service → nginx ingress → Azure LB → User browser
```

User sees: ✅ **"Customer added successfully"** on the form page.

---

### Health Check Flow (runs every 30s from Docker, every 15s from Kubernetes)

```
Kubernetes kubelet (running on node 10.40.0.5)
→ HTTP GET http://10.40.0.12:3000/ (direct to pod IP, bypasses Service)
→ NetworkPolicy check: ipBlock 10.40.0.0/20 → port 3000 ✅ ALLOWED
→ FE Flask returns HTTP 200
→ kubelet marks pod as healthy
```

If the response is not 200 or times out after 3s:
- `readinessProbe` failure → pod removed from Service endpoints (no new traffic, existing connections finish)
- `livenessProbe` failure (3 consecutive) → pod killed and restarted by kubelet

---

### Autoscaling Flow

```
Metric server scrapes CPU usage every 15s
FE Pod 1: 85% CPU
FE Pod 2: 82% CPU
Average: 83.5% > 75% threshold

HPA calculates: ceil(2 × 83.5/75) = ceil(2.23) = 3

HPA patches Deployment: spec.replicas = 3
Kubernetes scheduler places Pod 3 on an available app node
New pod starts, passes readiness probe, joins Service endpoints

Traffic now distributed across 3 pods → avg drops to ~56% → HPA stabilizes
```

Scale-down has a cooldown period (default 5 min) to prevent flapping.

---

## Summary: Why Each Design Choice Was Made

| Decision | Why |
|---|---|
| Helm instead of raw `kubectl apply` | Templating, versioned releases, rollback capability, parameterization per environment |
| `ClusterIP` service (not `NodePort` / `LoadBalancer`) | FE is only accessed via the Ingress Controller. No reason to expose a separate LB per service — costly and unnecessary. |
| Single nginx Ingress Controller with nip.io | Shared LB for all services (FE, BE if needed). Cheap, no custom DNS required. |
| HPA min 2 replicas | Zero-downtime during node updates, rolling restarts |
| HPA max 6 replicas | On app pool (2-5 D4s_v3 nodes, 4 vCPU each = 8-20 vCPU total). 6 pods × 300m limit = 1.8 vCPU max, well within capacity. |
| NetworkPolicy deny-all + selective allow | Zero-trust: if a pod is compromised, it can't reach anything except the BE and Azure Monitor |
| BACKEND_API_URL as env var | Makes the FE chart environment-agnostic. Same chart, same image, different URL for local/dev/prod. |
| App Insights connection string from KV at pipeline time | Not a user-facing credential, but still sensitive. Fetched once at deploy, injected as env var. Simpler than CSI driver for non-secret config. |
| `prod-approved` tag promotion via `az acr import` | Ensures prod runs byte-for-byte identical image to what was scanned on dev. No rebuilds. |
| `--wait` + rollout status smoke test | Two independent checks that the deployment succeeded before marking the pipeline green. |
