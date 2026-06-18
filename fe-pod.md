## Cheat Sheet — AKS Frontend Deployment

---

### 1. Connect kubectl to the cluster
```bash
az aks get-credentials \
  --resource-group rg-capstoneProject-prod-centralindia-001 \
  --name aks-capstoneProject-prod-centralindia-001
```

---

### 2. Build & push image to ACR
```bash
cd /home/rishithasj/rishitha/capstone-proj/Capstone_Project_CICD_fe

az acr build \
  --registry acrCapstoneProjectdev \
  --image capstone-fe:latest \
  --image capstone-fe:$(git rev-parse --short HEAD) \
  .
```
> `az acr build` builds **in the cloud** — no local Docker needed.

---

### 3. Get the correct ACR login server
```bash
az acr show --name acrCapstoneProjectdev --query loginServer -o tsv
# → acrcapstoneprojectdev-b6dpawgdfagefbbq.azurecr.io
```
> ACR names always resolve to lowercase + unique suffix. Never hardcode — always query this.

---

### 4. Create namespace & deploy with Helm
```bash
kubectl create namespace capstone-prod

helm upgrade --install capstone-fe ./helm \
  --namespace capstone-prod \
  --set image.tag=$(git rev-parse --short HEAD)
```

---

### 5. Verify pods
```bash
kubectl get pods -n capstone-prod
kubectl describe pod -n capstone-prod <pod-name>
kubectl logs -n capstone-prod <pod-name>
```

---

### 6. Quick access (no ingress needed)
```bash
kubectl port-forward -n capstone-prod \
  deployment/capstone-fe 8080:3000
# Open → http://localhost:8080
```

---

### 7. Ingress (needs nginx controller)
```bash
# Install nginx ingress controller
helm upgrade --install ingress-nginx ingress-nginx \
  --repo https://kubernetes.github.io/ingress-nginx \
  --namespace ingress-nginx --create-namespace

# Check ingress external IP
kubectl get ingress -n capstone-prod
```

---

### Bugs fixed along the way

| Error | Root cause | Fix |
|---|---|---|
| `K8sVersionNotSupported` | `1.29` EOL in centralindia | Changed to `1.31` in terraform.tfvars |
| Node RG name too long (98 chars) | Auto-generated `MC_...` name | Added explicit `node_resource_group` in AKS module |
| `ErrImagePull` — no such host | ACR URL missing unique suffix | Used full login server from `az acr show` |
| `CreateContainerConfigError` | `appuser` has no numeric UID | Pinned UID `1001` in Dockerfile + `runAsUser: 1001` in Helm |

---

### Re-deploy after any code change
```bash
az acr build --registry acrCapstoneProjectdev \
  --image capstone-fe:$(git rev-parse --short HEAD) .

helm upgrade --install capstone-fe ./helm \
  --namespace capstone-prod \
  --set image.tag=$(git rev-parse --short HEAD)
```







network policy
Great question — here's exactly what's happening step by step:

**The FE pod calls:** `http://capstone-be.capstone-be.svc.cluster.local` (port 80, the Service)

But a Kubernetes **Service is not a real network endpoint** — it's just a virtual IP with iptables rules. Here's what actually happens at the network level:

```
FE pod                    iptables (DNAT)              BE pod
─────────────────────────────────────────────────────────────
sends packet to           rewrites destination         packet arrives at
ClusterIP : 80    ──────► to                  ──────►  PodIP : 5000
(the Service)             PodIP : 5000                 (the container)
```

**NetworkPolicy on the BE pod sees the packet AFTER this rewrite.** By the time the policy evaluates incoming traffic, the destination is already `PodIP:5000` — the original `ClusterIP:80` is gone. Azure NPM (your CNI) enforces ingress rules at the pod level, post-DNAT.

So:
- If you write `port: 80` in the BE ingress rule → policy never matches (no packet ever arrives at the BE pod on port 80)
- `port: 5000` → matches the actual arriving packet ✅

This is why the **FE egress rule** lists both ports (80 and 5000) — because there the packet is *leaving* the FE pod before DNAT, so it still has the service port 80 as destination. But the **BE ingress rule only needs 5000** since by the time the packet arrives, DNAT has already happened.