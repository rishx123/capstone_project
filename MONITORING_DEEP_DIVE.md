# Monitoring Deep Dive — Capstone Project

This document covers the **complete end-to-end monitoring strategy** for the Capstone project across all three sub-repositories:
- `Capstone_Project_CICD_be` — Backend Flask API
- `Capstone_Project_CICD_fe` — Frontend Flask App
- `Capstone_Project_CICD_infra` — Terraform infrastructure (monitoring module + environment wiring)

---

## Table of Contents

1. [Architecture Overview](#1-architecture-overview)
2. [Infrastructure Layer — Terraform Monitoring Module](#2-infrastructure-layer--terraform-monitoring-module)
   - [Log Analytics Workspace](#21-log-analytics-workspace)
   - [Application Insights](#22-application-insights)
   - [Action Group (Alerting Recipients)](#23-action-group-alerting-recipients)
   - [Alert Rules — AKS (PROD)](#24-alert-rules--aks-prod)
   - [Alert Rules — App Service (DEV/QA)](#25-alert-rules--app-service-devqa)
   - [SQL Diagnostics](#26-sql-diagnostics)
   - [Azure Monitor Workbooks](#27-azure-monitor-workbooks)
3. [App Service Diagnostics](#3-app-service-diagnostics)
4. [AKS Cluster Monitoring](#4-aks-cluster-monitoring)
   - [OMS Agent (Container Insights)](#41-oms-agent-container-insights)
   - [HPA — Horizontal Pod Autoscaler](#42-hpa--horizontal-pod-autoscaler)
   - [Node Pool Autoscaling](#43-node-pool-autoscaling)
5. [Application-Level Monitoring (OpenTelemetry)](#5-application-level-monitoring-opentelemetry)
   - [Frontend — Azure Monitor OpenTelemetry](#51-frontend--azure-monitor-opentelemetry)
   - [Backend — No APM (by design)](#52-backend--no-apm-by-design)
6. [How App Insights Connection String Flows to Prod](#6-how-app-insights-connection-string-flows-to-prod)
7. [Network Policy — Allowing Azure Monitor Egress](#7-network-policy--allowing-azure-monitor-egress)
8. [Pipeline Health Checks & Smoke Tests](#8-pipeline-health-checks--smoke-tests)
9. [Environment Comparison](#9-environment-comparison)
10. [End-to-End Data Flow Diagram](#10-end-to-end-data-flow-diagram)

---

## 1. Architecture Overview

```
┌─────────────────────────────────────────────────────────────────┐
│                        PROD (AKS)                               │
│                                                                 │
│  ┌─────────────────┐    ┌─────────────────┐                    │
│  │  capstone-fe pod│    │  capstone-be pod │                    │
│  │  (Flask + OTEL) │    │  (Flask / pyodbc)│                    │
│  └────────┬────────┘    └─────────────────┘                    │
│           │ traces/metrics via TCP:443                         │
│           ▼                                                     │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │              Azure Application Insights                  │  │
│  │              (appi-capstoneProject-prod)                 │  │
│  └──────────────────────┬───────────────────────────────────┘  │
│                         │ workspace-based                      │
│  ┌──────────────────────▼───────────────────────────────────┐  │
│  │              Log Analytics Workspace                     │  │
│  │         (log-capstoneProject-prod) — 90 day retention    │  │
│  └──────────────────────┬───────────────────────────────────┘  │
│                         │                                      │
│           ┌─────────────┤ KQL queries                         │
│           │             │                                      │
│  ┌────────▼──────┐  ┌───▼──────────────┐                      │
│  │  Alert Rules  │  │  Workbook (AKS)  │                      │
│  │  (pod restart,│  │  (visual dashbd) │                      │
│  │  cpu, mem,    │  └──────────────────┘                      │
│  │  http5xx,     │                                             │
│  │  pending pod) │                                             │
│  └──────┬────────┘                                             │
│         │ fires                                                │
│  ┌──────▼──────────────────────────────────────────────────┐  │
│  │              Action Group (ag-...-critical)             │  │
│  │  Email: vedant@epam / aryan@epam / rishitha@epam        │  │
│  │  Optional: Teams webhook                                │  │
│  └─────────────────────────────────────────────────────────┘  │
│                                                                 │
│  OMS Agent on every AKS node → pushes ContainerLogV2,         │
│  KubePodInventory, Perf tables to Log Analytics                │
└─────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────┐
│                   DEV / QA (App Service)                        │
│                                                                 │
│  ┌──────────────────────┐   ┌──────────────────────┐           │
│  │  BE App Service      │   │  FE App Service       │           │
│  │  (diag settings ON) │   │  (diag settings ON)  │           │
│  └──────────┬───────────┘   └──────────┬────────────┘          │
│             │                          │                        │
│  ┌──────────▼──────────────────────────▼──────────────────┐   │
│  │              Log Analytics Workspace                   │   │
│  │         (log-capstoneProject-dev/qa) — 30 day          │   │
│  └──────────────────────┬───────────────────────────────--┘   │
│                         │                                      │
│  ┌──────────────────────▼───────────────────────────────────┐  │
│  │              Azure Application Insights                  │  │
│  │              (appi-capstoneProject-dev/qa)               │  │
│  └──────────────────────────────────────────────────────────┘  │
│                                                                 │
│  QA: Alert rules ENABLED (validate before prod)                │
│  DEV: Alert rules DISABLED (save cost)                         │
└─────────────────────────────────────────────────────────────────┘
```

---

## 2. Infrastructure Layer — Terraform Monitoring Module

**File:** `Capstone_Project_CICD_infra/modules/monitoring/main.tf`

The entire monitoring stack is encapsulated in a reusable Terraform module. The `workload_type` variable (`"app_service"` or `"aks"`) controls which alert rules and which workbook template are deployed.

### 2.1 Log Analytics Workspace

Every environment gets its own Log Analytics Workspace. This is the **central store for ALL logs and metrics** — OMS agent data, App Service diagnostic logs, Application Insights telemetry, and SQL diagnostics all land here.

```hcl
# Capstone_Project_CICD_infra/modules/monitoring/main.tf

resource "azurerm_log_analytics_workspace" "this" {
  name                = "log-${var.name}"
  location            = var.location
  resource_group_name = var.resource_group_name
  sku                 = "PerGB2018"
  retention_in_days   = var.retention_days
  #                     ^^^^^^^^^^^^^^
  #  Dev: 30 days (save money)
  #  QA:  30 days
  #  Prod: 90 days (compliance/debugging)

  tags = var.tags
}
```

**Retention per environment** (set at call site):

| Environment | Retention | File |
|-------------|-----------|------|
| DEV | 30 days | `environments/dev/main.tf` |
| QA | 30 days | `environments/qa/main.tf` |
| PROD | 90 days | `environments/prod/main.tf` |

```hcl
# Capstone_Project_CICD_infra/environments/prod/main.tf

module "monitoring" {
  source         = "../../modules/monitoring"
  name           = "capstoneProject-${var.environment}"
  retention_days = 90          # 3× longer for compliance + debugging
  ...
}
```

---

### 2.2 Application Insights

A workspace-based Application Insights instance is created for **every environment**. The connection string is stored in Key Vault so both pipelines and app pods can retrieve it without hardcoding secrets.

```hcl
# Capstone_Project_CICD_infra/modules/monitoring/main.tf

resource "azurerm_application_insights" "this" {
  name                = "appi-${var.name}"
  location            = var.location
  resource_group_name = var.resource_group_name
  workspace_id        = azurerm_log_analytics_workspace.this.id
  # ^^^^^^^^^^^^^^^^
  # Workspace-based: telemetry is stored in Log Analytics,
  # not in the legacy Application Insights store.
  application_type    = "web"
  tags                = var.tags
}
```

The connection string is exported and saved to Key Vault automatically:

```hcl
# Capstone_Project_CICD_infra/modules/monitoring/outputs.tf

output "app_insights_connection_string" {
  value     = azurerm_application_insights.this.connection_string
  sensitive = true
}
```

```hcl
# Capstone_Project_CICD_infra/environments/dev/main.tf  (same pattern in qa + prod)

module "app_secrets" {
  source       = "../../modules/secrets"
  key_vault_id = module.keyvault.key_vault_id
  secrets = {
    "appi-connection-string-${var.environment}" = module.monitoring.app_insights_connection_string
  }
}
```

---

### 2.3 Action Group (Alerting Recipients)

When any alert fires, the **Action Group** is responsible for notifying the team. It supports both email and Microsoft Teams webhook.

```hcl
# Capstone_Project_CICD_infra/modules/monitoring/main.tf

resource "azurerm_monitor_action_group" "critical" {
  name                = "ag-${var.name}-critical"
  resource_group_name = var.resource_group_name
  short_name          = "critical"

  dynamic "email_receiver" {
    for_each = var.alert_emails
    content {
      name          = "receiver-${email_receiver.key}"
      email_address = email_receiver.value
    }
  }

  # Optional: webhook to Microsoft Teams
  dynamic "webhook_receiver" {
    for_each = var.teams_webhook_url != "" ? [1] : []
    content {
      name        = "teams-channel"
      service_uri = var.teams_webhook_url
    }
  }

  tags = var.tags
}
```

**Alert recipients** defined in `environments/prod/terraform.tfvars`:

```hcl
# Capstone_Project_CICD_infra/environments/prod/terraform.tfvars

alert_emails = ["vedant_awasthi@epam.com", "aryan_pramodkumarvarma@epam.com", "rishitha_sj@epam.com"]
```

The Teams webhook URL (`teams_webhook_url`) is only set on PROD via a pipeline variable. It is an empty string in DEV/QA, so the `dynamic "webhook_receiver"` block produces zero resources there.

---

### 2.4 Alert Rules — AKS (PROD)

All AKS alert rules are gated with `count = var.enable_alerts && var.workload_type == "aks" ? 1 : 0`, so they only exist in PROD.

#### Pod CrashLoopBackOff / Restart

Fires when any pod restarts more than **3 times in 15 minutes**.

```hcl
# Capstone_Project_CICD_infra/modules/monitoring/main.tf

resource "azurerm_monitor_scheduled_query_rules_alert_v2" "pod_restart" {
  count = var.enable_alerts && var.workload_type == "aks" ? 1 : 0

  name                 = "alert-pod-restarts-${var.name}"
  evaluation_frequency = "PT5M"   # Check every 5 minutes
  window_duration      = "PT15M"  # Look at last 15 minutes
  severity             = 1        # Error

  criteria {
    query = <<-QUERY
      KubePodInventory
      | where PodRestartCount > 3
      | project TimeGenerated, PodName=Name, Namespace, PodRestartCount, Node=Computer
      | summarize MaxRestarts=max(PodRestartCount) by PodName, Namespace, Node
    QUERY

    time_aggregation_method = "Count"
    threshold               = 0
    operator                = "GreaterThan"
  }

  action {
    action_groups = [azurerm_monitor_action_group.critical.id]
  }
}
```

#### High Node CPU

Fires when any AKS node CPU exceeds **85% for 10 minutes**.

```hcl
# Capstone_Project_CICD_infra/modules/monitoring/main.tf

resource "azurerm_monitor_scheduled_query_rules_alert_v2" "high_cpu" {
  count = var.enable_alerts && var.workload_type == "aks" ? 1 : 0

  evaluation_frequency = "PT5M"
  window_duration      = "PT10M"
  severity             = 2   # Warning

  criteria {
    query = <<-QUERY
      Perf
      | where ObjectName == "K8SNode"
      | where CounterName == "cpuUsageNanoCores"
      | summarize AvgCPU=avg(CounterValue) by Computer, bin(TimeGenerated, 5m)
      | where AvgCPU > 85
    QUERY
    ...
  }
}
```

#### High Node Memory

Fires when any AKS node memory exceeds **85% for 10 minutes**.

```hcl
# Capstone_Project_CICD_infra/modules/monitoring/main.tf

resource "azurerm_monitor_scheduled_query_rules_alert_v2" "high_memory" {
  count = var.enable_alerts && var.workload_type == "aks" ? 1 : 0

  criteria {
    query = <<-QUERY
      Perf
      | where ObjectName == "K8SNode"
      | where CounterName == "memoryWorkingSetBytes"
      | summarize AvgMem=avg(CounterValue) by Computer, bin(TimeGenerated, 5m)
      | where AvgMem > 85
    QUERY
    ...
  }
}
```

#### HTTP 5xx Errors (AKS)

Fires when the container logs contain more than **5 error responses in 5 minutes**, parsed from `ContainerLogV2`.

```hcl
# Capstone_Project_CICD_infra/modules/monitoring/main.tf

resource "azurerm_monitor_scheduled_query_rules_alert_v2" "http_5xx" {
  count = var.enable_alerts && var.workload_type == "aks" ? 1 : 0

  evaluation_frequency = "PT5M"
  window_duration      = "PT5M"
  severity             = 1   # Error

  criteria {
    query = <<-QUERY
      ContainerLogV2
      | where LogMessage has "500" or LogMessage has "502" or LogMessage has "503"
      | summarize ErrorCount=count() by ContainerName, bin(TimeGenerated, 5m)
      | where ErrorCount > 5
    QUERY
    ...
  }
}
```

#### Pod Pending / Unschedulable

Fires when any pod is stuck in **Pending** state (typically means the node pool has hit its max replica count or resource pressure).

```hcl
# Capstone_Project_CICD_infra/modules/monitoring/main.tf

resource "azurerm_monitor_scheduled_query_rules_alert_v2" "pod_pending" {
  count = var.enable_alerts && var.workload_type == "aks" ? 1 : 0

  evaluation_frequency = "PT5M"
  window_duration      = "PT10M"
  severity             = 1

  criteria {
    query = <<-QUERY
      KubePodInventory
      | where PodStatus == "Pending"
      | summarize PendingCount=count() by PodName=Name, Namespace
      | where PendingCount > 0
    QUERY
    ...
  }
}
```

---

### 2.5 Alert Rules — App Service (DEV/QA)

These rules are gated with `count = var.enable_alerts && var.workload_type == "app_service" ? 1 : 0`.

> **DEV:** `enable_alerts = false` — no alerts created (cost saving).
> **QA:** `enable_alerts = true` — all four rules are active to validate alerting works before PROD rollout.

#### HTTP 5xx Errors (App Service)

Queries `AppServiceHTTPLogs` for HTTP status `>= 500`.

```hcl
# Capstone_Project_CICD_infra/modules/monitoring/main.tf

resource "azurerm_monitor_scheduled_query_rules_alert_v2" "app_service_http_5xx" {
  count = var.enable_alerts && var.workload_type == "app_service" ? 1 : 0

  criteria {
    query = <<-QUERY
      AppServiceHTTPLogs
      | where ScStatus >= 500
      | summarize ErrorCount=count() by bin(TimeGenerated, 5m)
      | where ErrorCount > 5
    QUERY
    ...
  }
}
```

#### High CPU (App Service)

Queries `AzureMetrics` for `CpuPercentage > 85` for 10 minutes.

```hcl
# Capstone_Project_CICD_infra/modules/monitoring/main.tf

resource "azurerm_monitor_scheduled_query_rules_alert_v2" "app_service_high_cpu" {
  count = var.enable_alerts && var.workload_type == "app_service" ? 1 : 0

  criteria {
    query = <<-QUERY
      AzureMetrics
      | where MetricName == "CpuPercentage"
      | summarize AvgCPU=avg(Average) by bin(TimeGenerated, 5m)
      | where AvgCPU > 85
    QUERY
    ...
  }
}
```

#### High Memory (App Service)

Queries `AzureMetrics` for `MemoryWorkingSet > 800 MB` (838,860,800 bytes).

```hcl
# Capstone_Project_CICD_infra/modules/monitoring/main.tf

resource "azurerm_monitor_scheduled_query_rules_alert_v2" "app_service_high_memory" {
  count = var.enable_alerts && var.workload_type == "app_service" ? 1 : 0

  criteria {
    query = <<-QUERY
      AzureMetrics
      | where MetricName == "MemoryWorkingSet"
      | summarize AvgMemBytes=avg(Average) by bin(TimeGenerated, 5m)
      | where AvgMemBytes > 838860800
    QUERY
    ...
  }
}
```

#### Slow Response Time (P95 > 3s)

Queries `AppServiceHTTPLogs` and fires when the **95th percentile** response time exceeds **3000 ms**.

```hcl
# Capstone_Project_CICD_infra/modules/monitoring/main.tf

resource "azurerm_monitor_scheduled_query_rules_alert_v2" "app_service_slow_response" {
  count = var.enable_alerts && var.workload_type == "app_service" ? 1 : 0

  criteria {
    query = <<-QUERY
      AppServiceHTTPLogs
      | summarize P95=percentile(TimeTaken, 95) by bin(TimeGenerated, 5m)
      | where P95 > 3000
    QUERY
    ...
  }
}
```

---

### 2.6 SQL Diagnostics

Only enabled in PROD (`enable_sql_diagnostics = true`). Pipes SQL Server metrics and security audit events to the Log Analytics Workspace.

```hcl
# Capstone_Project_CICD_infra/modules/monitoring/main.tf

resource "azurerm_monitor_diagnostic_setting" "sql" {
  count = var.enable_sql_diagnostics ? 1 : 0

  name                       = "diag-sql-${var.name}"
  target_resource_id         = var.sql_database_id
  log_analytics_workspace_id = azurerm_log_analytics_workspace.this.id

  enabled_metric { category = "Basic" }
  enabled_metric { category = "InstanceAndAppAdvanced" }

  enabled_log { category = "SQLSecurityAuditEvents" }
  enabled_log { category = "Errors" }
}
```

PROD wiring in `environments/prod/main.tf`:

```hcl
# Capstone_Project_CICD_infra/environments/prod/main.tf

module "monitoring" {
  ...
  sql_database_id        = module.sql.sql_database_id
  enable_sql_diagnostics = true
  ...
}
```

DEV and QA pass `sql_database_id = ""` and `enable_sql_diagnostics = false`.

---

### 2.7 Azure Monitor Workbooks

Each environment gets a visual dashboard Workbook automatically. The module chooses the right JSON template based on `workload_type`:

```hcl
# Capstone_Project_CICD_infra/modules/monitoring/main.tf

locals {
  workbook_data = var.workload_type == "aks" ? templatefile("${path.module}/workbooks/aks.json", {
    workspace_id = azurerm_log_analytics_workspace.this.id
  }) : templatefile("${path.module}/workbooks/app_service.json", {
    workspace_id = azurerm_log_analytics_workspace.this.id
  })
}

resource "azurerm_application_insights_workbook" "this" {
  name         = uuidv5("url", "https://capstone/${var.name}/workbook")
  display_name = "Capstone — ${var.name}"
  data_json    = local.workbook_data
  ...
}
```

Workbook templates live at:
- `Capstone_Project_CICD_infra/modules/monitoring/workbooks/aks.json` — Node CPU/memory, pod inventory, container logs
- `Capstone_Project_CICD_infra/modules/monitoring/workbooks/app_service.json` — HTTP request rates, response times, errors

| Environment | `workload_type` | Workbook Used |
|-------------|-----------------|---------------|
| DEV | `app_service` | `workbooks/app_service.json` |
| QA | `app_service` | `workbooks/app_service.json` |
| PROD | `aks` | `workbooks/aks.json` |

---

## 3. App Service Diagnostics

**File:** `Capstone_Project_CICD_infra/modules/app_service/main.tf`

Both the BE and FE App Services have diagnostic settings enabled that stream **four log categories plus all metrics** into the Log Analytics Workspace. This is what populates `AppServiceHTTPLogs`, `AppServiceConsoleLogs`, `AppServiceAppLogs`, and `AppServiceAuditLogs` tables used by the alert KQL queries above.

```hcl
# Capstone_Project_CICD_infra/modules/app_service/main.tf

resource "azurerm_monitor_diagnostic_setting" "app" {
  count = var.enable_diagnostics ? 1 : 0

  name                       = "diag-${var.app_name}"
  target_resource_id         = azurerm_linux_web_app.this.id
  log_analytics_workspace_id = var.log_analytics_workspace_id

  enabled_log { category = "AppServiceHTTPLogs" }       # All HTTP requests (status, duration, URL)
  enabled_log { category = "AppServiceConsoleLogs" }    # stdout/stderr from the container
  enabled_log { category = "AppServiceAppLogs" }        # Application-level logging
  enabled_log { category = "AppServiceAuditLogs" }      # Authentication and authorization events

  enabled_metric {
    category = "AllMetrics"   # CPU, memory, requests/sec, response time, etc.
  }
}
```

The `log_analytics_workspace_id` is piped in from the monitoring module output:

```hcl
# Capstone_Project_CICD_infra/environments/dev/main.tf  (same in qa)

module "app_service" {
  for_each = local.app_services
  ...
  log_analytics_workspace_id = module.monitoring.workspace_id
  enable_diagnostics         = true
  ...
}
```

The App Service itself is also configured to retain HTTP logs locally on the file system for 7 days (a fallback before Log Analytics):

```hcl
# Capstone_Project_CICD_infra/modules/app_service/main.tf

logs {
  detailed_error_messages = true
  failed_request_tracing  = true
  http_logs {
    file_system {
      retention_in_days = 7
      retention_in_mb   = 35
    }
  }
}
```

---

## 4. AKS Cluster Monitoring

### 4.1 OMS Agent (Container Insights)

**File:** `Capstone_Project_CICD_infra/modules/aks/main.tf`

The AKS cluster is provisioned with the `oms_agent` add-on enabled. This installs a DaemonSet on every node that automatically ships the following data to the Log Analytics Workspace:

- `KubePodInventory` — pod status, restart counts, namespace, node assignment
- `ContainerLogV2` — stdout/stderr from every container
- `Perf` — node-level CPU (nanocores) and memory (working set bytes)
- `KubeEvents` — Kubernetes events (OOMKilled, BackOff, etc.)

```hcl
# Capstone_Project_CICD_infra/modules/aks/main.tf

resource "azurerm_kubernetes_cluster" "this" {
  ...
  oms_agent {
    log_analytics_workspace_id = var.log_analytics_workspace_id
    # ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
    # This single line installs the OMS DaemonSet and configures it
    # to ship all container + node metrics to our workspace.
  }
  ...
}
```

The workspace ID is passed from the monitoring module output:

```hcl
# Capstone_Project_CICD_infra/environments/prod/main.tf

module "aks" {
  ...
  log_analytics_workspace_id = module.monitoring.workspace_id
  ...
}
```

### 4.2 HPA — Horizontal Pod Autoscaler

Both FE and BE Helm charts include an HPA that scales pods based on CPU utilization. This indirectly affects the monitoring picture — the HPA reacts to the same CPU metrics that flow through the metrics-server (which runs on the system node pool).

**Backend HPA** (`Capstone_Project_CICD_be/helm/templates/hpa.yaml`):

```yaml
# Capstone_Project_CICD_be/helm/templates/hpa.yaml

{{- if .Values.autoscaling.enabled }}
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: {{ include "capstone-be.fullname" . }}
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: {{ include "capstone-be.fullname" . }}
  minReplicas: {{ .Values.autoscaling.minReplicas }}
  maxReplicas: {{ .Values.autoscaling.maxReplicas }}
  metrics:
    - type: Resource
      resource:
        name: cpu
        target:
          type: Utilization
          averageUtilization: {{ .Values.autoscaling.targetCPUUtilizationPercentage }}
{{- end }}
```

**Frontend HPA** (`Capstone_Project_CICD_fe/helm/templates/hpa.yaml`):

```yaml
# Capstone_Project_CICD_fe/helm/templates/hpa.yaml

apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
spec:
  minReplicas: {{ .Values.autoscaling.minReplicas }}   # 2
  maxReplicas: {{ .Values.autoscaling.maxReplicas }}   # 6
  metrics:
    - type: Resource
      resource:
        name: cpu
        target:
          type: Utilization
          averageUtilization: {{ .Values.autoscaling.targetCPUUtilizationPercentage }}  # 75%
```

Frontend HPA thresholds from `Capstone_Project_CICD_fe/helm/values.yaml`:

```yaml
# Capstone_Project_CICD_fe/helm/values.yaml

autoscaling:
  enabled: true
  minReplicas: 2
  maxReplicas: 6
  targetCPUUtilizationPercentage: 75
```

### 4.3 Node Pool Autoscaling

**File:** `Capstone_Project_CICD_infra/modules/aks/main.tf`

The **app node pool** (where FE/BE pods run) has Cluster Autoscaler enabled. When pods are Pending because of insufficient CPU/memory, the Cluster Autoscaler adds nodes (up to `aks_app_max_nodes = 5`). When nodes are idle, it removes them (down to `aks_app_min_nodes = 2`).

```hcl
# Capstone_Project_CICD_infra/modules/aks/main.tf

resource "azurerm_kubernetes_cluster_node_pool" "app" {
  name                 = "apppool"
  vm_size              = var.app_node_size   # Standard_D4s_v3
  auto_scaling_enabled = true
  node_count           = var.app_node_count  # Initial: 2
  min_count            = var.app_min_nodes   # Min: 2
  max_count            = var.app_max_nodes   # Max: 5
  ...
}
```

PROD values from `environments/prod/terraform.tfvars`:

```hcl
# Capstone_Project_CICD_infra/environments/prod/terraform.tfvars

aks_app_node_count = 2
aks_app_min_nodes  = 2
aks_app_max_nodes  = 5
aks_app_node_size  = "Standard_D4s_v3"
```

> The `pod_pending` alert rule above feeds into this — if a pod is pending AND the node pool is already at max nodes, the alert fires because autoscaling can't help.

---

## 5. Application-Level Monitoring (OpenTelemetry)

### 5.1 Frontend — Azure Monitor OpenTelemetry

**File:** `Capstone_Project_CICD_fe/app.py`

The frontend Flask app uses the `azure-monitor-opentelemetry` SDK to send **distributed traces, requests, dependencies, exceptions, and custom logs** directly to Application Insights.

```python
# Capstone_Project_CICD_fe/app.py

from azure.monitor.opentelemetry import configure_azure_monitor
from flask import Flask, render_template, request
import os
from dotenv import load_dotenv

load_dotenv()

# Only configure when the connection string is present
# (won't break local dev / testing environments)
if os.getenv("APPLICATIONINSIGHTS_CONNECTION_STRING"):
    configure_azure_monitor()

app = Flask(__name__)
```

The SDK auto-instruments Flask, meaning:
- Every HTTP request to the frontend is recorded as a **server request span** in Application Insights
- The outbound `requests.post(...)` call to the backend is recorded as a **dependency span** (outgoing HTTP call)
- Exceptions are automatically captured and linked to the parent request span
- Live Metrics stream (heartbeat) is enabled

**Dependency installed** in `Capstone_Project_CICD_fe/requirements.txt`:

```
azure-monitor-opentelemetry==1.6.4
```

The `APPLICATIONINSIGHTS_CONNECTION_STRING` environment variable is injected at Helm deploy time (PROD):

```yaml
# Capstone_Project_CICD_fe/helm/values.yaml

env:
  BACKEND_API_URL: ""
  APPLICATIONINSIGHTS_CONNECTION_STRING: ""  # set by pipeline at deploy time
```

### 5.2 Backend — No APM (by design)

**File:** `Capstone_Project_CICD_be/app.py`

The backend does **not** use the OpenTelemetry SDK. It is a plain Flask app with no monitoring instrumentation at the application layer. Instead, all observability for the backend comes from:

1. **Container stdout logs** (captured by OMS Agent → `ContainerLogV2` in Log Analytics)
2. **HTTP-level metrics** from NGINX ingress (AKS) or App Service diagnostic settings

```python
# Capstone_Project_CICD_be/app.py  — no azure-monitor import

from flask import Flask, request, jsonify
from flask_cors import CORS
...

# Health Check Route
@app.route("/", methods=["GET"])
def home():
    return jsonify({
        "success": True,
        "message": "Backend API Running"
    })
```

The backend dependencies confirm no APM package:

```
# Capstone_Project_CICD_be/requirements.txt

Flask==3.0.3
flask-cors==4.0.1
python-dotenv==1.0.1
pyodbc==5.1.0
gunicorn==22.0.0
```

---

## 6. How App Insights Connection String Flows to Prod

This is a multi-step chain. Here is exactly how the `APPLICATIONINSIGHTS_CONNECTION_STRING` gets into the FE pod in PROD.

**Step 1 — Terraform creates App Insights and stores the connection string in Key Vault:**

```hcl
# Capstone_Project_CICD_infra/environments/prod/main.tf

module "secrets" {
  source       = "../../modules/secrets"
  key_vault_id = module.keyvault.key_vault_id
  secrets = {
    "appi-connection-string-prod" = module.monitoring.app_insights_connection_string
  }
}
```

**Step 2 — The FE deployment pipeline reads the secret from Key Vault at deploy time:**

```yaml
# Capstone_Project_CICD_fe/pipelines/templates/stage-deploy-helm.yml

- task: AzureCLI@2
  displayName: Fetch App Insights connection string
  inputs:
    azureSubscription: $(serviceConnection)
    scriptType: bash
    scriptLocation: inlineScript
    inlineScript: |
      set -euo pipefail
      APPI_CONN_STR="$(az keyvault secret show \
        --vault-name "$(kvName)" \
        --name "appi-connection-string-prod" \
        --query value -o tsv)"
      echo "##vso[task.setvariable variable=appiConnectionString;issecret=true]$APPI_CONN_STR"
```

**Step 3 — Helm passes it as an environment variable to the pod:**

```yaml
# Capstone_Project_CICD_fe/pipelines/templates/stage-deploy-helm.yml

helm upgrade --install "$(helmReleaseName)" ./helm \
  --namespace "${{ parameters.namespace }}" \
  --set env.APPLICATIONINSIGHTS_CONNECTION_STRING="$(appiConnectionString)" \
  ...
```

**Step 4 — The Helm deployment template injects it into the container:**

```yaml
# Capstone_Project_CICD_fe/helm/templates/deployment.yaml

containers:
  - name: frontend
    env:
      {{- range $k, $v := .Values.env }}
      - name: {{ $k }}
        value: {{ $v | quote }}
      {{- end }}
      # Results in:
      # - name: APPLICATIONINSIGHTS_CONNECTION_STRING
      #   value: "InstrumentationKey=...;IngestionEndpoint=..."
```

**Step 5 — The Flask app reads the env var at startup and calls `configure_azure_monitor()`:**

```python
# Capstone_Project_CICD_fe/app.py

if os.getenv("APPLICATIONINSIGHTS_CONNECTION_STRING"):
    configure_azure_monitor()
    # All traces, requests, dependencies, exceptions now flow to App Insights
```

---

## 7. Network Policy — Allowing Azure Monitor Egress

**File:** `Capstone_Project_CICD_fe/helm/templates/networkpolicy.yaml`

The FE pods sit behind a strict `deny-all` Network Policy. Azure Monitor requires outbound TCP 443 to ingest telemetry. A dedicated egress rule explicitly allows this:

```yaml
# Capstone_Project_CICD_fe/helm/templates/networkpolicy.yaml

# ── Deny-all baseline ──────────────────────────────────────────────────
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: {{ include "capstone-fe.fullname" . }}-deny-all
spec:
  podSelector: {}          # applies to every pod in this namespace
  policyTypes:
    - Ingress
    - Egress

---
# ── Allow egress: CoreDNS + backend + Azure Monitor ───────────────────
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: {{ include "capstone-fe.fullname" . }}-allow-egress
spec:
  podSelector: {}
  policyTypes:
    - Egress
  egress:
    # CoreDNS — required for hostname resolution
    - to:
        - namespaceSelector:
            matchLabels:
              kubernetes.io/metadata.name: kube-system
      ports:
        - port: 53
          protocol: UDP
        - port: 53
          protocol: TCP

    # Backend API (capstone-be namespace)
    - to:
        - namespaceSelector:
            matchLabels:
              kubernetes.io/metadata.name: capstone-be
      ports:
        - port: 80
          protocol: TCP
        - port: 5000
          protocol: TCP

    # Azure Monitor / App Insights ingestion endpoint
    - to:
        - ipBlock:
            cidr: 0.0.0.0/0
      ports:
        - port: 443
          protocol: TCP
```

Without the `0.0.0.0/0:443` egress rule, all OpenTelemetry traces would be silently dropped.

---

## 8. Pipeline Health Checks & Smoke Tests

In addition to Azure Monitor metrics, the CI/CD pipeline performs **post-deployment validation** to verify the app is alive before marking the deployment as successful.

### Health Check Script

Used for App Service deployments (DEV/QA). Polls the app root endpoint with retries.

```bash
# Capstone_Project_CICD_be/pipelines/scripts/health-check.sh

# Determine health endpoint based on environment
case "$ENVIRONMENT" in
    dev) HEALTH_URL="https://${APP_NAME}.azurewebsites.net/" ;;
    qa)  HEALTH_URL="https://${APP_NAME}.azurewebsites.net/" ;;
    prod) HEALTH_URL="https://api.capstoneproject.com/health" ;;
esac

# Health check loop — max 10 retries, 15s apart
while [ $RETRY_COUNT -lt $MAX_RETRIES ]; do
    HTTP_STATUS=$(curl -s -o /dev/null -w "%{http_code}" "$HEALTH_URL" --connect-timeout 10)
    
    if [ "$HTTP_STATUS" = "200" ]; then
        echo "Health check passed!"
        exit 0
    else
        echo "Health check returned HTTP $HTTP_STATUS, waiting ${RETRY_INTERVAL}s..."
        sleep "$RETRY_INTERVAL"
    fi
done
```

### Smoke Test Script

Validates multiple endpoints after deployment to catch obvious regressions.

```bash
# Capstone_Project_CICD_be/pipelines/scripts/smoke-test.sh

run_test() {
    local TEST_NAME="$1"
    local ENDPOINT="$2"
    local EXPECTED_STATUS="$3"
    
    HTTP_STATUS=$(curl -s -o /dev/null -w "%{http_code}" "${BASE_URL}${ENDPOINT}" --connect-timeout 10)
    
    if [ "$HTTP_STATUS" = "$EXPECTED_STATUS" ]; then
        echo "PASSED (HTTP $HTTP_STATUS)"
    else
        echo "FAILED (Expected $EXPECTED_STATUS, got $HTTP_STATUS)"
        TESTS_FAILED=$((TESTS_FAILED + 1))
    fi
}

# Tests run against all environments
run_test "Root Endpoint"    "/"              "200"
run_test "Health Check"     "/health"        "200"
run_test "API Customers GET" "/api/customers" "200"
```

### AKS Rollout Status Check

For AKS (PROD) deployments, the pipeline validates the Kubernetes rollout completes within 3 minutes before declaring success.

```yaml
# Capstone_Project_CICD_be/pipelines/templates/stage-deploy-helm.yml
# Capstone_Project_CICD_fe/pipelines/templates/stage-deploy-helm.yml

- task: AzureCLI@2
  displayName: Smoke test — rollout status
  inputs:
    scriptType: bash
    scriptLocation: inlineScript
    inlineScript: |
      kubectl rollout status deployment/$(helmReleaseName) \
        --namespace "${{ parameters.namespace }}" \
        --timeout=3m
      echo "Deployment $(helmReleaseName) is healthy."
```

This indirectly validates that liveness and readiness probes defined in the Helm chart are passing:

```yaml
# Capstone_Project_CICD_fe/helm/values.yaml

livenessProbe:
  httpGet:
    path: /
    port: http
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
```

---

## 9. Environment Comparison

| Feature | DEV | QA | PROD |
|---------|-----|----|------|
| **Platform** | App Service | App Service | AKS |
| **Log Analytics Retention** | 30 days | 30 days | 90 days |
| **App Insights** | ✅ (connection string in KV) | ✅ (connection string in KV) | ✅ (connection string in KV, injected into pod) |
| **App Service Diagnostic Settings** | ✅ enabled | ✅ enabled | N/A (AKS) |
| **OMS Agent (Container Insights)** | N/A | N/A | ✅ enabled |
| **Alert Rules** | ❌ disabled (save cost) | ✅ enabled (validate alerts) | ✅ enabled |
| **Alert type** | N/A | App Service (http5xx, cpu, mem, slow response) | AKS (pod restart, node cpu, node mem, http5xx, pod pending) |
| **SQL Diagnostics** | ❌ | ❌ | ✅ enabled |
| **Teams Webhook** | ❌ | ❌ | ✅ optional |
| **Workbook** | `app_service.json` | `app_service.json` | `aks.json` |
| **HPA (pod autoscaling)** | N/A | N/A | ✅ BE + FE |
| **Cluster Autoscaler (node autoscaling)** | N/A | N/A | ✅ app node pool (2–5 nodes) |
| **FE OpenTelemetry** | ✅ if APPI conn string present | ✅ | ✅ injected by Helm |
| **BE OpenTelemetry** | ❌ none | ❌ none | ❌ none |
| **Post-deploy smoke tests** | ✅ HTTP curl | ✅ HTTP curl | ✅ `kubectl rollout status` |

---

## 10. End-to-End Data Flow Diagram

```
                        ┌──────────────────────────────────────────────┐
                        │            PROD Kubernetes Cluster            │
                        │                                              │
  Browser ──HTTP──►  Nginx Ingress ──► FE Pod (Flask + OTEL SDK)      │
                        │                    │                          │
                        │                    │ OTEL traces TCP:443      │
                        │                    ▼                          │
                        │            Application Insights               │
                        │            (appi-capstoneProject-prod)       │
                        │                    │ workspace-based           │
                        │                    │                          │
                        │    FE Pod ──► BE Pod (Flask / pyodbc)         │
                        │                    │ stdout logs               │
                        │                    ▼                          │
                        │        OMS Agent DaemonSet (every node)       │
                        │             │            │                    │
                        │    Container logs    Node metrics             │
                        │    (ContainerLogV2)  (Perf table)            │
                        │    KubePodInventory  KubeEvents               │
                        └────────────┬────────────┘────────────────────┘
                                     │
                                     ▼
                        ┌────────────────────────────┐
                        │   Log Analytics Workspace  │
                        │   (90 day retention)       │
                        └──────────┬─────────────────┘
                                   │
                    ┌──────────────┼──────────────┐
                    │              │              │
               KQL alerts     Workbook       App Insights
               (5 rules)    (aks.json)      (workspace-based)
                    │
                    ▼
           Action Group (critical)
           ├── Email: vedant@epam
           ├── Email: aryan@epam
           ├── Email: rishitha@epam
           └── Teams Webhook (optional)
```

---

### Monitoring Module Outputs Used Downstream

```hcl
# Capstone_Project_CICD_infra/modules/monitoring/outputs.tf

output "workspace_id"                  # → passed to app_service.log_analytics_workspace_id
                                       # → passed to aks.log_analytics_workspace_id
output "workspace_name"                # → informational
output "action_group_id"               # → used inside the module by alert rules
output "workbook_id"                   # → informational
output "app_insights_connection_string" # → stored in Key Vault → injected into FE pod
```
