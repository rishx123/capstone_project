# Prod Deployment — Errors, Debugging & Fixes

## Overview
This document captures all errors encountered during the first prod deployment, the debugging steps taken, and the fixes applied.

---

## 1. Branch Trigger — `main` → `prod`

**Error:** Infra prod pipeline was triggering on `main` branch.

**Fix:** Updated `azure-pipeline-main.yml` trigger and PR target from `main` to `prod`. Pipeline now triggers on pushes to `prod` and on PRs from `qa` → `prod`.

**File:** `Capstone_Project_CICD_infra/pipelines/azure-pipeline-main.yml`

---

## 2. Unsupported Argument: `tenant_id` in AKS Module

**Error:**
```
Error: Unsupported argument
  on main.tf line 162, in module "aks":
  162: tenant_id = var.tenant_id
An argument named "tenant_id" is not expected here.
```

**Root Cause:** `tenant_id` was passed to the AKS module from `environments/prod/main.tf` but the module's `variables.tf` had no such variable declared.

**Fix:** Added `tenant_id` variable to `modules/aks/variables.tf`, used it inside the `azure_active_directory_role_based_access_control` block in `modules/aks/main.tf`, and added `data "azurerm_client_config" "current"` in `environments/prod/main.tf` to dynamically fetch the tenant ID.

**Files:**
- `modules/aks/variables.tf`
- `modules/aks/main.tf`
- `environments/prod/main.tf`

---

## 3. Unsupported Argument: `managed` in AKS AAD RBAC Block

**Error:**
```
Error: Unsupported argument
  on ../../modules/aks/main.tf line 21:
  21: managed = true
An argument named "managed" is not expected here.
```

**Root Cause:** AzureRM provider v4.x removed the `managed` argument from `azure_active_directory_role_based_access_control`. It was valid in v2.x but is now implicit.

**Fix:** Removed `managed = true` from the block.

**File:** `modules/aks/main.tf`

---

## 4. Missing Required Argument: `tenant_id` in AAD RBAC Block

**Error:**
```
Error: Missing required argument
"azure_active_directory_role_based_access_control.0.tenant_id": one of
admin_group_object_ids, tenant_id must be specified
```

**Root Cause:** After removing `managed = true`, AzureRM v4.x requires either `tenant_id` or `admin_group_object_ids` in the block.

**Fix:** Added `tenant_id = var.tenant_id` to the block (using the variable added in fix #2).

**File:** `modules/aks/main.tf`

---

## 5. Invalid Count Argument in Monitoring Module

**Error:**
```
Error: Invalid count argument
  on ../../modules/monitoring/main.tf line 422:
  422: count = var.sql_database_id != "" ? 1 : 0
The "count" value depends on resource attributes that cannot be determined until apply.
```

**Root Cause:** `var.sql_database_id` is set to `module.sql.sql_database_id` in prod — a resource attribute not known at plan time. Terraform cannot use unknown values in `count`.

**Fix:** Added a separate `enable_sql_diagnostics` boolean variable to the monitoring module. This is a plain static value known at plan time. Set `enable_sql_diagnostics = true` in prod and `false` in dev/qa.

**Files:**
- `modules/monitoring/variables.tf`
- `modules/monitoring/main.tf`
- `environments/prod/main.tf`
- `environments/dev/main.tf`
- `environments/qa/main.tf`

---

## 6. Kubernetes Version Not Supported

**Error:**
```
K8sVersionNotSupported: version 1.29.15 is not supported in this region.
```
Then:
```
version 1.31.13 is only available for Long-Term Support (LTS). Requires Premium tier.
```

**Root Cause:** `1.29` is EOL. `1.31` in `centralindia` is LTS-only (requires AKS Premium). Standard `KubernetesOfficial` support starts from `1.33` in this region.

**Debugging:** Ran `az aks get-versions --location centralindia --output table` to check available versions.

**Fix:** Updated `kubernetes_version` to `"1.35"` in both `variables.tf` (default) and `terraform.tfvars` (explicit override).

**Files:**
- `environments/prod/variables.tf`
- `environments/prod/terraform.tfvars`

---

## 7. Diagnostic Setting Already Exists (Orphaned Resource)

**Error:**
```
Error: a resource with the ID ".../databases/sqldb-capstoneproject-prod|diag-sql-capstoneProject-prod" already exists
```

**Root Cause:** Resources were manually deleted from Azure before the destroy pipeline ran. Azure Monitor Diagnostic Settings are not automatically deleted when the parent SQL database is deleted manually — they become orphaned and persist against the resource path. When the SQL server/database were recreated with the same names, Azure saw the diagnostic setting as already existing.

**Fix:** Created `environments/prod/imports.tf` with a Terraform 1.7+ `import` block to adopt the orphaned resource into state. After the first successful apply, this import block should be removed (keeping it in code would cause plan failures after a destroy).

**File:** `environments/prod/imports.tf`

---

## 8. Kubernetes Namespace Not Found (FE Pipeline)

**Error:**
```
Error: create: failed to create: namespaces "capstone-fe, capstone-be" not found
```

**Root Cause:** The variable group `fe-prod` in Azure DevOps contained `k8sNamespace = capstone-fe, capstone-be` (comma-separated). The FE pipeline also loaded this variable group, so `k8sNamespace` from the group (the full comma-separated string) overrode the local `env-prod.yml` value (`capstone-fe`). Helm tried to deploy to a namespace named `"capstone-fe, capstone-be"` literally.

**Fix (2-part):**
1. Removed `k8sNamespace` from the `fe-prod` Azure DevOps variable group entirely
2. Hardcoded `namespaces: 'capstone-fe capstone-be'` in the infra pipeline's `stage-cluster-setup` call (space-separated, no variable group dependency)
3. Changed the FE Helm deploy template to use a template parameter `namespace` (`${{ parameters.namespace }}`) instead of a runtime macro `$(k8sNamespace)`, with `namespace: 'capstone-fe'` passed explicitly from `azure-pipeline.yml`

**Files:**
- `Capstone_Project_CICD_infra/pipelines/azure-pipeline-main.yml`
- `Capstone_Project_CICD_fe/pipelines/templates/stage-deploy-helm.yml`
- `Capstone_Project_CICD_fe/pipelines/azure-pipeline.yml`

---

## 9. Azure LB Health Probe Failing — App Inaccessible Externally

**Error:** App returned `HTTP 000` (connection refused) from all external clients even though pods were `Running` and returning `200 OK` internally.

**Debugging Steps:**
1. Confirmed pods healthy: `kubectl get pods -n capstone-fe` → Running
2. Confirmed internal access: `kubectl run curl-test ... -- curl http://capstone-fe.capstone-fe.svc.cluster.local/` → `200`
3. Confirmed public IP reachable from within Azure: `curl http://4.187.157.227/` from inside cluster → `200`
4. Checked NSG rules → ports 80/443 open from Internet ✓
5. Checked ingress-nginx logs → found duplicate ingress in `default` namespace (stale from earlier run) causing config conflict → deleted
6. Ran `nc -zv 4.187.157.227 80` → connection timed out from outside Azure
7. Checked Azure LB probe config → probe using `Http` protocol on nodePort `31629` with path `/`
8. Tested probe path from inside cluster: `curl http://10.40.0.91:31629/` → `HTTP 404`
9. **Root Cause:** Azure Http LB health probe requires 2xx/3xx. Nginx returns `404` on `/` for requests without a matching Host header → probe fails → Azure marks all backends unhealthy → drops all external traffic
10. Tested `/healthz`: `curl http://10.40.0.91:31629/healthz` → `HTTP 200` ✓

**Fix:**
- Applied annotation immediately: `kubectl annotate svc ingress-nginx-controller -n ingress-nginx service.beta.kubernetes.io/azure-load-balancer-health-probe-request-path=/healthz`
- Updated infra pipeline `stage-cluster-setup.yml` to set `--set controller.service.annotations."service\.beta\.kubernetes\.io/azure-load-balancer-health-probe-request-path"=/healthz` in the `helm upgrade --install ingress-nginx` command

**Files:**
- `Capstone_Project_CICD_infra/pipelines/templates/stage-cluster-setup.yml`

---

## Summary of All File Changes

| File | Change |
|------|--------|
| `Capstone_Project_CICD_infra/pipelines/azure-pipeline-main.yml` | Trigger branch `main` → `prod`; PR target `none` → `prod`; hardcoded namespaces |
| `modules/aks/variables.tf` | Added `tenant_id` variable |
| `modules/aks/main.tf` | Removed `managed = true`; added `tenant_id = var.tenant_id` to AAD RBAC block |
| `environments/prod/main.tf` | Added `data "azurerm_client_config"`; added `tenant_id` and `enable_sql_diagnostics` to module calls |
| `environments/prod/variables.tf` | Updated default `kubernetes_version` to `1.35` |
| `environments/prod/terraform.tfvars` | Uncommented and set `kubernetes_version = "1.35"` |
| `environments/prod/imports.tf` | Created — one-time import for orphaned diagnostic setting |
| `environments/dev/main.tf` | Added `enable_sql_diagnostics = false` |
| `environments/qa/main.tf` | Added `enable_sql_diagnostics = false` |
| `modules/monitoring/variables.tf` | Added `enable_sql_diagnostics` boolean variable |
| `modules/monitoring/main.tf` | Changed `count` to use `var.enable_sql_diagnostics` |
| `Capstone_Project_CICD_infra/pipelines/templates/stage-cluster-setup.yml` | Added `/healthz` LB health probe path annotation |
| `Capstone_Project_CICD_fe/pipelines/templates/stage-deploy-helm.yml` | Added `namespace` template parameter; replaced `$(k8sNamespace)` macros with `${{ parameters.namespace }}` |
| `Capstone_Project_CICD_fe/pipelines/azure-pipeline.yml` | Added `namespace: 'capstone-fe'` to Helm deploy stage parameters |
| `Capstone_Project_CICD_fe/helm/values.yaml` | Added `nginx.ingress.kubernetes.io/ssl-redirect: "false"` annotation |
