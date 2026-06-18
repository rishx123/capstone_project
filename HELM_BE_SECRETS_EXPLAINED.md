# Backend Helm — Secrets, CSI Driver, WorkloadIdentity: Complete In-Depth Explanation

---

## The Core Problem: How Does a Pod in Kubernetes Read a Secret from Azure Key Vault?

In Dev/QA (App Service), secrets are simple: the App Service has a System-Assigned Managed Identity, and Terraform sets `@Microsoft.KeyVault(SecretUri=...)` references in `app_settings`. App Service resolves them automatically.

In Prod (AKS), there's no such built-in mechanism. A Kubernetes pod is just a container — it has no inherent Azure identity. You can't just say "this pod should read from Key Vault." You need to:

1. **Give the pod an Azure identity** → Workload Identity + OIDC Federation
2. **Tell Key Vault to trust that identity** → Role assignment
3. **Establish the K8s ↔ Azure trust link** → Federated Identity Credential
4. **Give Kubernetes a mechanism to actually fetch and deliver the secrets** → CSI Secrets Store Driver + SecretProviderClass
5. **Inject those secrets into the container as environment variables** → `secretKeyRef` in the Deployment

Each of these is a separate piece. They form a chain — if any link is broken, the pod fails to start.

---

## The Full Architecture

```
Azure AD (Entra ID)
  └── User-Assigned Managed Identity: id-capstoneProject-aks-prod-001-be
        ├── clientId:    <UUID>       ← used in SecretProviderClass + ServiceAccount annotation
        ├── principalId: <UUID>       ← used for RBAC role assignment
        └── Federated Identity Credential
              issuer:  https://oidc.prod.eastus.azmk8s.io/<cluster-uuid>/  (AKS OIDC URL)
              subject: system:serviceaccount:capstone-be:capstone-be
              audience: api://AzureADTokenExchange

Azure Key Vault: kv-capstone-shr-0526
  └── RBAC: "Key Vault Secrets User" granted to the Managed Identity above
        ├── Secret: sql-admin-username-prod  → value: "sqladminprod"
        └── Secret: sql-admin-password-prod  → value: "Str0ng!Pass#99"

AKS Cluster
  ├── OIDC Issuer: enabled (oidc_issuer_enabled = true)
  ├── Workload Identity: enabled (workload_identity_enabled = true)
  ├── CSI Secrets Store Driver: enabled (key_vault_secrets_provider)
  │
  ├── Namespace: capstone-be
  │     ├── ServiceAccount: capstone-be
  │     │     └── annotation: azure.workload.identity/client-id: <clientId>
  │     │
  │     ├── SecretProviderClass: capstone-be
  │     │     ├── provider: azure
  │     │     ├── clientID: <clientId>
  │     │     ├── keyvaultName: kv-capstone-shr-0526
  │     │     ├── objects: [sql-admin-username-prod, sql-admin-password-prod]
  │     │     └── secretObjects → K8s Secret: capstone-be-db-creds
  │     │                            ├── DB_USERNAME = <fetched from KV>
  │     │                            └── DB_PASSWORD = <fetched from KV>
  │     │
  │     ├── Secret: capstone-be-db-creds  (created/synced by CSI driver)
  │     │
  │     └── Deployment: capstone-be
  │           └── Pod spec:
  │                 ├── label: azure.workload.identity/use: "true"
  │                 ├── serviceAccountName: capstone-be
  │                 ├── volumeMount: /mnt/secrets-store (CSI volume)
  │                 └── env:
  │                       ├── DB_USERNAME: valueFrom secretKeyRef capstone-be-db-creds
  │                       └── DB_PASSWORD: valueFrom secretKeyRef capstone-be-db-creds
  │
  └── DaemonSet: secrets-store-csi-driver (kube-system)
        └── Runs on every node — fetches secrets from KV and mounts them
```

---

## Piece 1: The Azure Identity — User-Assigned Managed Identity

**Terraform (environments/prod/main.tf):**

```hcl
resource "azurerm_user_assigned_identity" "be_workload" {
  name                = "${module.naming.managed_identity_name}-be"
  # resolves to: id-capstoneProject-aks-prod-centralindia-001-be
  location            = module.resource_group.location
  resource_group_name = module.resource_group.resource_group_name
}
```

This creates an **Azure AD identity** that is not tied to any VM or service. It's a standalone identity object in Azure AD with:
- A `clientId` (UUID) — the ID you use to *request* tokens "as this identity"
- A `principalId` (UUID) — the ID you use when *assigning RBAC roles to* this identity
- An `id` (full resource ID) — used in Terraform references

### Why User-Assigned vs System-Assigned?

A System-Assigned Managed Identity is tied to the lifecycle of the resource (AKS cluster). The AKS cluster already has a System-Assigned identity — but it's used for cluster-level Azure operations (AcrPull, network contributor). We don't want the entire cluster's identity to have access to the DB secrets — that's over-privileged.

A User-Assigned identity is:
- **Independent** — it exists even if you recreate the cluster
- **Scoped** — only the BE pods use it, not the FE pods or system pods
- **Portable** — can be federated to a specific Kubernetes ServiceAccount

---

## Piece 2: The RBAC Role Assignment — Key Vault Secrets User

**Terraform:**

```hcl
resource "azurerm_role_assignment" "be_workload_kv_secrets_user" {
  scope                = module.keyvault.key_vault_id
  role_definition_name = "Key Vault Secrets User"
  principal_id         = azurerm_user_assigned_identity.be_workload.principal_id
}
```

This gives the Managed Identity permission to **read secret values** from the Key Vault. "Key Vault Secrets User" is an Azure RBAC role that allows:
- `GET` on secrets (read the value)
- `LIST` on secrets (see what secrets exist)

It does NOT allow creating, updating, or deleting secrets. Principle of least privilege.

Without this role assignment, even if the CSI driver successfully assumes the identity, Key Vault would return HTTP 403 Forbidden.

---

## Piece 3: The OIDC Federation — Federated Identity Credential

This is the **trust bridge** between Kubernetes and Azure AD. It's the answer to: "How does Kubernetes prove to Azure that it IS this managed identity?"

**Terraform:**

```hcl
resource "azurerm_federated_identity_credential" "be_workload" {
  name                = "fic-be-secrets"
  resource_group_name = module.resource_group.resource_group_name
  parent_id           = azurerm_user_assigned_identity.be_workload.id
  audience            = ["api://AzureADTokenExchange"]
  issuer              = module.aks.oidc_issuer_url
  subject             = "system:serviceaccount:capstone-be:capstone-be"
}
```

### What is OIDC?

OpenID Connect (OIDC) is a standard on top of OAuth2. An **OIDC Issuer** is an identity provider that can issue signed JWT tokens proving "this subject is who it claims to be."

When AKS has `oidc_issuer_enabled = true`, the cluster runs an internal OIDC issuer at a URL like:
```
https://oidc.prod.eastus.azmk8s.io/<cluster-id>/
```

This issuer can issue **ServiceAccount tokens** — signed JWTs that say:
```json
{
  "iss": "https://oidc.prod.eastus.azmk8s.io/<cluster-id>/",
  "sub": "system:serviceaccount:capstone-be:capstone-be",
  "aud": ["api://AzureADTokenExchange"],
  "exp": 1748920000
}
```

### The three fields in `azurerm_federated_identity_credential`:

| Field | Value | Meaning |
|---|---|---|
| `issuer` | AKS OIDC issuer URL | "Only trust tokens issued BY this specific AKS cluster" |
| `subject` | `system:serviceaccount:capstone-be:capstone-be` | "Only trust tokens that claim to be THIS specific ServiceAccount in THIS namespace" |
| `audience` | `api://AzureADTokenExchange` | Standard audience for workload identity exchange |

### What this means in practice

When the CSI driver (running as the BE pod's identity) needs to call Azure Key Vault:
1. It asks the Kubernetes API server for a **projected ServiceAccount token** for the `capstone-be` ServiceAccount
2. The AKS OIDC issuer signs this token as `sub: system:serviceaccount:capstone-be:capstone-be`
3. The CSI driver sends this token to Azure AD: "Exchange this for an Azure access token for managed identity `<clientId>`"
4. Azure AD checks: "Does a Federated Identity Credential exist for this identity where issuer = this cluster AND subject = this ServiceAccount?" → YES
5. Azure AD returns an Azure access token for the managed identity
6. The CSI driver uses that access token to call Key Vault and fetch the secrets

**If the `subject` doesn't match exactly** (e.g., wrong namespace `capstone-fe:capstone-be`), Azure AD rejects the token exchange. This is security — only the exact ServiceAccount we intended can assume this identity.

---

## Piece 4: The AKS ServiceAccount — The K8s Identity

**Helm template: `helm/templates/serviceaccount.yaml`**

```yaml
apiVersion: v1
kind: ServiceAccount
metadata:
  name: capstone-be
  namespace: capstone-be
  annotations:
    azure.workload.identity/client-id: "<workloadIdentity.clientId>"
automountServiceAccountToken: true
```

The ServiceAccount is a **Kubernetes concept** — it's the in-cluster identity for pods. The `annotation` is what connects the K8s world to the Azure world:

```yaml
annotations:
  azure.workload.identity/client-id: "3f7a9c12-abcd-4321-ef56-1234567890ab"
```

This tells the Workload Identity webhook: "When a pod using this ServiceAccount requests a token exchange, exchange it for managed identity with this `clientId`."

The `clientId` is passed by the pipeline at deploy time:

```bash
# Pipeline fetches it dynamically — doesn't hardcode it:
WORKLOAD_CLIENT_ID="$(az identity show \
  --name "id-capstoneProject-aks-prod-centralindia-001-be" \
  --resource-group "rg-capstoneProject-prod-centralindia-001" \
  --query clientId -o tsv)"

helm upgrade --install capstone-be ./helm \
  --set workloadIdentity.clientId="${WORKLOAD_CLIENT_ID}" \
  ...
```

Why fetch it dynamically instead of hardcoding in env-prod.yml? Because if the infra is rebuilt (managed identity recreated), the `clientId` changes. Fetching at deploy time means the Helm chart always uses the current value without manual updates.

---

## Piece 5: The Pod Label — Opt-In to Workload Identity

**In `deployment.yaml`:**

```yaml
template:
  metadata:
    labels:
      azure.workload.identity/use: "true"   # ← THIS
```

When `workload_identity_enabled = true` is set on the AKS cluster, Azure deploys a **mutating webhook** into the cluster. This webhook watches every new pod that gets created.

When it sees the label `azure.workload.identity/use: "true"` on a pod, the webhook **automatically injects**:
1. An **environment variable**: `AZURE_FEDERATED_TOKEN_FILE=/var/run/secrets/azure/tokens/azure-identity-token`
2. A **volume mount**: at `/var/run/secrets/azure/tokens/` containing the projected ServiceAccount token
3. Environment variables: `AZURE_CLIENT_ID`, `AZURE_TENANT_ID`, `AZURE_AUTHORITY_HOST`

Without this label, no injection happens — the pod doesn't get workload identity even if the ServiceAccount has the annotation. This is an **explicit opt-in** per pod.

---

## Piece 6: The CSI Volume — The Delivery Mechanism

**In `deployment.yaml`:**

```yaml
spec:
  containers:
    - name: backend
      volumeMounts:
        - name: secrets-store
          mountPath: /mnt/secrets-store
          readOnly: true

  volumes:
    - name: secrets-store
      csi:
        driver: secrets-store.csi.k8s.io
        readOnly: true
        volumeAttributes:
          secretProviderClass: capstone-be
```

### What is the CSI Secrets Store Driver?

CSI stands for **Container Storage Interface** — a standard API for Kubernetes to interact with storage systems. The **Secrets Store CSI Driver** is a special implementation that treats **secret stores** (Key Vault, AWS Secrets Manager, HashiCorp Vault) as "volumes."

When this CSI volume is mounted to a pod:
1. The CSI driver DaemonSet (runs on every AKS node) intercepts the mount request
2. It reads the `SecretProviderClass` named `capstone-be` (pointed to by `secretProviderClass: capstone-be`)
3. It uses the workload identity token (from `/var/run/secrets/azure/tokens/...`) to authenticate to Key Vault
4. It fetches the secrets listed in the SecretProviderClass
5. It mounts them as **files** at `/mnt/secrets-store/` inside the container
6. It **also** creates/syncs a Kubernetes `Secret` object (because `secretObjects` is defined in the SecretProviderClass)

The files at `/mnt/secrets-store/` would look like:
```
/mnt/secrets-store/sql-admin-username-prod   → "sqladminprod"
/mnt/secrets-store/sql-admin-password-prod   → "Str0ng!Pass#99"
```

But the app (`app.py`) doesn't read from files — it reads from environment variables. That's where `secretObjects` comes in.

---

## Piece 7: The SecretProviderClass — The Configuration Object

**Helm template: `helm/templates/secretproviderclass.yaml`**

This is a **custom resource** (CRD) installed by the CSI Secrets Store Driver. It tells the driver:
- Which Key Vault to use
- Which secrets to fetch
- How to map them to a Kubernetes `Secret` object

```yaml
apiVersion: secrets-store.csi.x-k8s.io/v1
kind: SecretProviderClass
metadata:
  name: capstone-be
  namespace: capstone-be
spec:
  provider: azure          # use Azure Key Vault (not AWS or Vault)

  secretObjects:           # ← CREATE a K8s Secret from the fetched values
    - secretName: capstone-be-db-creds
      type: Opaque
      data:
        - objectName: sql-admin-username-prod   # name from KV
          key: DB_USERNAME                       # key in the K8s Secret

        - objectName: sql-admin-password-prod   # name from KV
          key: DB_PASSWORD                       # key in the K8s Secret

  parameters:
    usePodIdentity:       "false"    # old AAD Pod Identity — deprecated
    useVMManagedIdentity: "false"    # VM-level identity — not what we want
    clientID:    "3f7a9c12-abcd..."  # workload identity clientId
    keyvaultName: "kv-capstone-shr-0526"
    tenantId:    "b41b72d0-4e9f-4c26-8a69-f949f367c91d"
    objects: |
      array:
        - |
          objectName: sql-admin-username-prod
          objectType: secret
        - |
          objectName: sql-admin-password-prod
          objectType: secret
```

### The two sections explained:

**`parameters.objects`** — tells the CSI driver what to fetch from Key Vault and mount as files. `objectType: secret` means it's a Key Vault Secret (not a Key or Certificate).

**`secretObjects`** — an optional but critical section. When the CSI driver successfully fetches the KV secrets and mounts the volume, it **also** creates/updates a Kubernetes `Secret` object called `capstone-be-db-creds` in the same namespace. The KV secret values are mapped to keys in this K8s Secret.

This is important because:
- The CSI driver can only mount secrets as files to a pod that has the volume attached
- But `valueFrom.secretKeyRef` in the Deployment needs a **Kubernetes Secret** to pull from as env vars
- The `secretObjects` section bridges this gap: CSI driver → creates K8s Secret → referenced by env vars

**Critical constraint:** The `capstone-be-db-creds` K8s Secret **only exists as long as at least one pod with the CSI volume is running** and synced. If all BE pods go down, the K8s Secret is deleted. When pods come back up, the CSI driver recreates it on volume mount.

---

## Piece 8: Env Vars from the K8s Secret

**In `deployment.yaml`:**

```yaml
env:
  # Static values from values.yaml / --set:
  - name: HOST
    value: "0.0.0.0"
  - name: PORT
    value: "5000"
  - name: DB_SERVER
    value: "sqlcapstoneprojectprod.database.windows.net"
  - name: DB_DATABASE
    value: "sqldb-capstoneproject-prod"
  - name: DB_DRIVER
    value: "ODBC Driver 18 for SQL Server"
  - name: TRUST_SERVER_CERTIFICATE
    value: "no"

  # Secrets from CSI-created K8s Secret:
  - name: DB_USERNAME
    valueFrom:
      secretKeyRef:
        name: capstone-be-db-creds     # the K8s Secret created by CSI driver
        key: DB_USERNAME

  - name: DB_PASSWORD
    valueFrom:
      secretKeyRef:
        name: capstone-be-db-creds
        key: DB_PASSWORD
```

The `valueFrom.secretKeyRef` tells Kubernetes: "Look up the Secret named `capstone-be-db-creds` in this namespace, get the value at key `DB_USERNAME`, and inject it as an environment variable named `DB_USERNAME` into the container."

The app reads it with `os.getenv("DB_USERNAME")` — it never knows whether the value came from a file, a K8s Secret, or a plain `--set`. It's just an environment variable.

The values like `DB_SERVER`, `DB_DATABASE` are **not secrets** — they're just config. Passed in plaintext via `--set` in the pipeline. Only the username and password go through Key Vault.

---

## Piece 9: The NetworkPolicy — CSI Driver Gets No BE Egress Needed

**Important design note from the networkpolicy.yaml comment:**

```yaml
# NOTE: Azure Key Vault is accessed by the CSI Secrets Store DaemonSet
# (kube-system), NOT by this pod directly. No port-443 egress needed here.
```

The BE pod's NetworkPolicy does NOT need a port-443 egress rule to Key Vault. Why?

The CSI Secrets Store DaemonSet runs in `kube-system`. It is the process that calls Key Vault — not the BE pod itself. The BE pod just has a volume mount and environment variables. The actual HTTPS call to `kv-capstone-shr-0526.vault.azure.net:443` is made by the CSI driver pod, which has its own networking and doesn't go through the BE pod's network namespace.

This is a key difference from the FE, which needs a port-443 egress to reach Azure Monitor directly from the app pod.

The BE NetworkPolicy only needs:
- Port 53 egress (DNS → CoreDNS)
- Port 1433 egress (SQL Server TDS protocol)

---

## Complete --set Flags Passed by the Pipeline

```bash
helm upgrade --install "capstone-be" ./helm \
  --namespace "capstone-be" \
  --values helm/values.yaml \
  --set image.repository="acrcapstoneprojectshr0526.azurecr.io/be" \
  --set image.tag="prod-approved" \
  --set env.DB_SERVER="sqlcapstoneprojectprod.database.windows.net" \
  --set env.DB_DATABASE="sqldb-capstoneproject-prod" \
  --set secrets.keyVault.name="kv-capstone-shr-0526" \
  --set secrets.keyVault.dbUsernameSecretName="sql-admin-username-prod" \
  --set secrets.keyVault.dbPasswordSecretName="sql-admin-password-prod" \
  --set workloadIdentity.clientId="${WORKLOAD_CLIENT_ID}" \
  --wait --timeout 5m
```

| `--set` flag | Source | Why pipeline and not values.yaml |
|---|---|---|
| `image.repository` | ACR login server from `az acr show` | URL changes per environment |
| `image.tag` | `prod-approved` from common.yml | Determined at deploy time |
| `env.DB_SERVER` | `env-prod.yml` variable `dbServer` | Per-environment SQL FQDN |
| `env.DB_DATABASE` | `env-prod.yml` variable `dbDatabase` | Per-environment DB name |
| `secrets.keyVault.name` | `env-prod.yml` variable `kvName` | Per-environment KV name |
| `secrets.keyVault.dbUsernameSecretName` | `env-prod.yml` | KV secret names (differ dev vs prod) |
| `secrets.keyVault.dbPasswordSecretName` | `env-prod.yml` | KV secret names (differ dev vs prod) |
| `workloadIdentity.clientId` | `az identity show` at runtime | clientId changes if identity is recreated |

Notice: **DB credentials themselves are never in the pipeline variables**. The pipeline only passes the *name of the secret* in KV (`sql-admin-username-prod`), not the actual username or password. The actual secret value is fetched from KV by the CSI driver at pod startup time — at a time when the pipeline has already finished.

---

## End-to-End Startup Sequence

What actually happens from `helm upgrade --install` to the BE pod being ready:

```
1. Pipeline runs: helm upgrade --install capstone-be ./helm --set ...
   └── Helm renders all templates with merged values
   └── Helm applies to K8s API server:
         - ServiceAccount: capstone-be  (with annotation: clientId=3f7a9c12...)
         - SecretProviderClass: capstone-be (provider=azure, KV name, secret names, clientId)
         - Deployment: capstone-be
         - Service: capstone-be
         - NetworkPolicies ×3

2. K8s API server schedules 2 pods (replicaCount=2) onto app node pool nodes

3. For each pod, before it starts, the Workload Identity webhook fires:
   └── Sees label: azure.workload.identity/use: "true"
   └── Injects environment variables: AZURE_CLIENT_ID, AZURE_TENANT_ID, AZURE_FEDERATED_TOKEN_FILE
   └── Injects volume: /var/run/secrets/azure/tokens/ containing a projected SA token

4. Kubelet on the node tries to mount the CSI volume (secrets-store):
   └── CSI driver DaemonSet (kube-system) receives the mount request
   └── Reads SecretProviderClass "capstone-be" to know what to fetch
   └── Gets the projected ServiceAccount token from /var/run/secrets/azure/tokens/
   └── Calls Azure AD: "Exchange this SA token (iss=AKS OIDC, sub=capstone-be:capstone-be) 
       for an access token for managed identity clientId=3f7a9c12..."
   └── Azure AD checks FederatedIdentityCredential:
         - issuer matches AKS cluster? ✅
         - subject matches system:serviceaccount:capstone-be:capstone-be? ✅
   └── Azure AD returns an Azure access token for the managed identity
   └── CSI driver calls KV: GET https://kv-capstone-shr-0526.vault.azure.net/secrets/sql-admin-username-prod
   └── KV checks RBAC: managed identity has "Key Vault Secrets User" role? ✅
   └── KV returns: "sqladminprod"
   └── Repeat for sql-admin-password-prod → "Str0ng!Pass#99"
   └── CSI driver mounts files at /mnt/secrets-store/ inside the container
   └── CSI driver CREATES K8s Secret "capstone-be-db-creds" in namespace capstone-be:
         DB_USERNAME = "sqladminprod"
         DB_PASSWORD = "Str0ng!Pass#99"

5. Now the pod can start. Container environment is injected:
   └── DB_USERNAME = from secretKeyRef → capstone-be-db-creds → DB_USERNAME = "sqladminprod"
   └── DB_PASSWORD = from secretKeyRef → capstone-be-db-creds → DB_PASSWORD = "Str0ng!Pass#99"
   └── DB_SERVER = "sqlcapstoneprojectprod.database.windows.net"
   └── (all other env vars)

6. gunicorn starts, Flask app loads, create_tables() runs:
   └── pyodbc.connect("DRIVER={ODBC Driver 18};SERVER=sqlcapstoneprojectprod.database.windows.net;...")
   └── Connection string uses env vars → actual credentials never in code
   └── SQL: IF NOT EXISTS CREATE TABLE Customers (...)
   └── app is running

7. Readiness probe fires at 10s:
   └── kubelet: HTTP GET http://<pod-ip>:5000/ → 200 OK
   └── Pod added to Service endpoints
   └── NetworkPolicy check: ipBlock 10.40.0.0/20 port 5000 ✅

8. helm --wait sees all 2 pods ready → exits 0 → pipeline stage succeeds
```

---

## What Happens if Any Link in the Chain Breaks

| What breaks | Symptom |
|---|---|
| Federated Identity Credential deleted / wrong subject | CSI mount fails: "AADSTS70011: The provided value for the input parameter 'scope' is not valid". Pod stays in `ContainerCreating`. |
| KV RBAC role assignment missing | CSI mount fails: HTTP 403 from Key Vault. Pod never starts. |
| Wrong `clientId` in ServiceAccount annotation or SecretProviderClass | Token exchange fails — Azure AD doesn't find a matching identity. |
| `azure.workload.identity/use: "true"` label missing from pod | Webhook doesn't inject the token file. CSI driver has no token → can't authenticate → mount fails. |
| Wrong KV secret name in SecretProviderClass | CSI driver gets 404 from KV. Mount fails. |
| `capstone-be-db-creds` K8s Secret doesn't exist yet (first run timing) | The CSI mount CREATES the Secret. There's no separate bootstrap needed — the Secret is created as a side effect of the first successful mount. |
| `workloadIdentity.clientId` not set (empty string) | SecretProviderClass has empty clientId → token exchange has no target identity → fails. |

---

## Why This Approach vs Alternatives

| Approach | Problem |
|---|---|
| Hardcode credentials in values.yaml | Credentials in git. Catastrophic security failure. |
| Put credentials in ADO variable group, `--set` at deploy time | Credentials visible in pipeline logs, stored in ADO. Leakage risk. Rotations require re-deploying. |
| Use a K8s Secret pre-created manually | Manual process, not auditable, breaks on cluster recreation. |
| Use Azure App Config with Kubernetes provider | Extra service to manage, no native RBAC integration. |
| **CSI Secrets Store + Workload Identity** ✅ | Credentials NEVER leave Key Vault until the moment the pod needs them. No pipeline ever sees the value. RBAC-audited. Auto-rotates if CSI sync interval is set. Survives cluster rebuilds (the identity and KV exist independently). |

---

## Summary: The Chain of Trust

```
[Kubernetes ServiceAccount: capstone-be]
        |  annotation: azure.workload.identity/client-id
        |
        ▼
[AKS OIDC Issuer]  →  signs JWT  →  sub: system:serviceaccount:capstone-be:capstone-be
        |
        ▼
[Azure AD Token Exchange]
        |  FederatedIdentityCredential matches? (issuer + subject) ✅
        |
        ▼
[Access token for User-Assigned Managed Identity]
        |
        ▼
[Key Vault RBAC check: "Key Vault Secrets User" role ✅]
        |
        ▼
[Key Vault returns: sql-admin-username-prod, sql-admin-password-prod]
        |
        ▼
[CSI Driver mounts files + creates K8s Secret: capstone-be-db-creds]
        |
        ▼
[Pod env var: DB_USERNAME, DB_PASSWORD from secretKeyRef]
        |
        ▼
[pyodbc connection string: credentials injected at runtime]
        |
        ▼
[Azure SQL Server — TLS-encrypted on port 1433 via Private Endpoint 10.40.16.4]
```

The DB credentials are **only ever in Key Vault and in the pod's memory**. They're never in git, never in a pipeline log, never in a K8s YAML file you manually applied.
