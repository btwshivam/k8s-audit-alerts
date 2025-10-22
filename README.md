# Kubernetes Audit Logging & Manual Change Detection

This Helm chart provides a comprehensive solution for detecting and alerting on manual edits to Kubernetes resources. It's specifically designed to catch changes that ArgoCD might not detect, such as manual patches to Services (e.g., Traefik `externalTrafficPolicy` modifications).

## Table of Contents

- [Overview](#overview)
- [Architecture](#architecture)
- [How It Works](#how-it-works)
- [Prerequisites](#prerequisites)
- [Installation](#installation)
- [Configuration](#configuration)
- [Alert Rules](#alert-rules)
- [Testing](#testing)
- [Integration with Existing Systems](#integration-with-existing-systems)

## Overview

### The Problem

ArgoCD doesn't always detect manual changes to Kubernetes resources, particularly:
- Service modifications (like `externalTrafficPolicy` changes)
- Direct `kubectl patch` or `kubectl edit` commands
- Changes made through the Kubernetes API that aren't tracked by Git

This creates a drift between your desired state (Git) and actual state (cluster), which can lead to:
- Unexpected behavior in production
- Difficulty in reproducing environments
- Compliance and audit issues

### The Solution

This chart implements a complete audit logging pipeline:
1. **Kubernetes Audit Logs** capture ALL API server operations
2. **Fluent Bit** ships logs to Loki (EnableIT) or OpenSearch (Kilroy)
3. **Prometheus Alerts** notify when manual changes are detected
4. **Enrichment** adds context to make alerts actionable

## Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                      Kubernetes API Server                       │
│                                                                   │
│  - Generates audit logs for all API operations                   │
│  - Logs written to /var/log/kubernetes/audit/audit.log           │
└─────────────┬───────────────────────────────────────────────────┘
              │
              ▼
┌─────────────────────────────────────────────────────────────────┐
│                        Fluent Bit (DaemonSet)                     │
│                                                                   │
│  - Runs on control plane nodes only                              │
│  - Tails audit log files                                         │
│  - Enriches logs with metadata                                   │
│  - Filters and parses JSON                                       │
└─────────────┬───────────────────────────────────────────────────┘
              │
              ├─────────────────┬─────────────────┐
              ▼                 ▼                 ▼
     ┌────────────────┐  ┌──────────────┐  ┌────────────┐
     │  Loki          │  │  OpenSearch  │  │ Prometheus │
     │  (EnableIT)    │  │  (Kilroy)    │  │  Metrics   │
     └────────┬───────┘  └──────┬───────┘  └─────┬──────┘
              │                 │                 │
              └─────────────────┴─────────────────┘
                                │
                                ▼
                  ┌──────────────────────────────┐
                  │   Prometheus Alert Rules     │
                  │                              │
                  │  - Manual change alerts      │
                  │  - Critical resource alerts  │
                  │  - Security alerts           │
                  └──────────────┬───────────────┘
                                 │
                                 ▼
                    ┌──────────────────────────┐
                    │     Alertmanager         │
                    │  (Slack, Mattermost, etc) │
                    └──────────────────────────┘
```

## How It Works

### 1. Audit Policy

The audit policy (`audit-policy.yaml`) defines what events to log:

- **RequestResponse level**: Captures full request/response for critical resources
- **Metadata level**: Captures metadata only for other resources
- **Filters**: Excludes noise (health checks, read operations, system accounts)

Critical resources monitored:
- Services, Deployments, StatefulSets, DaemonSets
- ConfigMaps, Secrets, Ingresses
- PVCs, RBAC resources
- Custom resources

### 2. Log Enrichment

Fluent Bit enriches logs with:
- `severity`: high/medium/low based on operation type
- `is_manual_change`: true if not from system/ArgoCD/controllers
- `is_critical_resource`: true for important resource types
- Extracted fields: `username`, `resource_kind`, `resource_name`, etc.

### 3. Alerting

**Loki Backend (EnableIT):**
Prometheus queries logs from Loki using LogQL directly. Alerts use log queries like:
```promql
{job="k8s-audit-logs"} | json | verb="delete" | is_critical_resource="true"
```

**OpenSearch Backend (Kilroy):**
Since Prometheus can't query OpenSearch directly with LogQL, we use the **prometheus-opensearch-exporter**:

1. **Exporter Queries OpenSearch**: The exporter runs pre-configured Lucene queries against OpenSearch
2. **Metrics Exposure**: Query results are exposed as Prometheus metrics (`opensearch_query_hits{query="manual_changes"}`)
3. **Prometheus Alerts**: Standard PromQL alerts trigger based on these metrics

This architecture provides identical alerting functionality for both backends.

**Alert Types:**
- Manual changes to critical resources
- High rate of manual changes
- Service modifications (Traefik issue)
- Deletion of critical resources
- RBAC changes
- Secret modifications

## Prerequisites

### Environment Requirements

Before installing this chart, ensure you have:

1. **Kubernetes Cluster** (v1.19+) with API server audit logging capability
2. **One of the following log backends**:
   - **Loki** (recommended for EnableIT clusters)
   - **OpenSearch** (recommended for Kilroy clusters)
3. **Prometheus Operator** (kube-prometheus stack) - for alerting
4. **ArgoCD** (optional but recommended) - for GitOps deployment
5. **Access to control plane nodes** (self-managed clusters only) for:
   - Enabling audit logging on kube-apiserver
   - Mounting audit log directory

### Minimum Resource Requirements

- **Control Plane Nodes**: 512Mi available memory, 100m CPU
- **Log Storage**: 1-5 GB per day (varies by cluster activity)
- **Loki/OpenSearch**: Sufficient storage for your retention period (default 30 days)

## Installation

### Step 1: Enable Kubernetes API Server Audit Logging

The API server must be configured to write audit logs. This varies by cluster type:

#### For Managed Kubernetes (AKS, EKS, GKE)

Most managed Kubernetes services have audit logging enabled by default. You may need to:

**AKS (Azure):**
```bash
# Enable diagnostic settings
az aks enable-addons -g <resource-group> -n <cluster-name> --addons monitoring
```

**EKS (AWS):**
```bash
# Enable control plane logging
aws eks update-cluster-config \
  --name <cluster-name> \
  --logging '{"clusterLogging":[{"types":["api","audit","authenticator"],"enabled":true}]}'
```

**GKE (Google):**
Audit logging is enabled by default. Configure Cloud Logging export if needed.

#### For Self-Managed Kubernetes (kubeadm, bare metal)

1. **Create the audit policy ConfigMap:**

```bash
# Deploy this chart first to create the ConfigMap
helm install k8s-audit-alerts ./argocd-helm-charts/k8s-audit-alerts \
  --namespace kube-system \
  --set auditPolicy.enabled=true \
  --set fluentBit.enabled=false  # Don't start Fluent Bit yet
```

2. **Configure kube-apiserver:**

Edit `/etc/kubernetes/manifests/kube-apiserver.yaml` on each control plane node:

```yaml
spec:
  containers:
  - command:
    - kube-apiserver
    # ... existing flags ...
    - --audit-policy-file=/etc/kubernetes/audit/audit-policy.yaml
    - --audit-log-path=/var/log/kubernetes/audit/audit.log
    - --audit-log-format=json
    - --audit-log-maxage=30
    - --audit-log-maxbackup=10
    - --audit-log-maxsize=100
    volumeMounts:
    # ... existing mounts ...
    - name: audit-policy
      mountPath: /etc/kubernetes/audit/
      readOnly: true
    - name: audit-logs
      mountPath: /var/log/kubernetes/audit/
  volumes:
  # ... existing volumes ...
  - name: audit-policy
    configMap:
      name: k8s-audit-policy
  - name: audit-logs
    hostPath:
      path: /var/log/kubernetes/audit
      type: DirectoryOrCreate
```

3. **Wait for API server to restart** (automatic with static pod):

```bash
# Verify audit logging is working
ls -lh /var/log/kubernetes/audit/
tail -f /var/log/kubernetes/audit/audit.log
```

### Step 2: Configure Log Backend

#### For Loki (EnableIT)

1. Ensure Loki is deployed:
```bash
kubectl get pods -n logging | grep loki
```

2. Create values file `values-enableit.yaml`:
```yaml
global:
  clusterName: "your-cluster-name"

logBackend:
  backend: "loki"
  loki:
    enabled: true
    url: "http://loki-stack.logging.svc.cluster.local:3100/loki/api/v1/push"

alerts:
  enabled: true
  namespace: "monitoring"

fluentBit:
  enabled: true
```

#### For OpenSearch (Kilroy)

1. Ensure OpenSearch is deployed:
```bash
kubectl get pods -n logging | grep opensearch
```

2. Create sealed secret for OpenSearch credentials:
```bash
kubectl create secret generic opensearch-audit-credentials \
  --dry-run=client \
  --from-literal=password='your-opensearch-password' \
  -n kube-system \
  -o yaml | \
kubeseal --controller-namespace system \
  --controller-name sealed-secrets \
  --format yaml > opensearch-audit-credentials-sealed.yaml

kubectl apply -f opensearch-audit-credentials-sealed.yaml
```

3. Create values file `values-kilroy.yaml`:
```yaml
global:
  clusterName: "your-cluster-name"

logBackend:
  backend: "opensearch"
  opensearch:
    enabled: true
    host: "opensearch-cluster-master.logging.svc.cluster.local"
    port: 9200
    index: "k8s-audit"
    username: "admin"
    passwordSecretName: "opensearch-audit-credentials"
    passwordSecretKey: "password"

alerts:
  enabled: true
  namespace: "monitoring"

fluentBit:
  enabled: true
```

### Step 3: Install the Chart

#### Option A: GitOps Deployment via ArgoCD (Recommended for KubeAid)

**This is the recommended approach for KubeAid users.**

1. **In your `kubeaid-config` repository**, create the ArgoCD Application:

```bash
# Location: k8s/<cluster-name>/argocd-apps/k8s-audit-alerts.yaml
```

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: k8s-audit-alerts
  namespace: argocd
  finalizers:
    - resources-finalizer.argocd.argoproj.io
spec:
  project: default
  source:
    repoURL: https://github.com/Obmondo/KubeAid.git
    targetRevision: main
    path: argocd-helm-charts/k8s-audit-alerts
    helm:
      releaseName: k8s-audit-alerts
      valueFiles:
        - values.yaml
      values: |
        global:
          clusterName: "your-cluster-name"
        
        logBackend:
          backend: "loki"  # or "opensearch"
          loki:
            enabled: true
            url: "http://loki-stack.logging.svc.cluster.local:3100/loki/api/v1/push"
        
        alerts:
          enabled: true
          namespace: "monitoring"
        
        fluentBit:
          enabled: true
  
  destination:
    server: https://kubernetes.default.svc
    namespace: kube-system
  
  syncPolicy:
    automated:
      prune: true
      selfHeal: true
    syncOptions:
      - CreateNamespace=false
```

2. **Commit and push** to your kubeaid-config repository:

```bash
git add k8s/<cluster-name>/argocd-apps/k8s-audit-alerts.yaml
git commit -m "feat: Add k8s-audit-alerts for manual change detection"
git push
```

3. **ArgoCD will automatically deploy** (if auto-sync enabled), or manually sync:

```bash
argocd app sync k8s-audit-alerts
```

4. **For OpenSearch backend**, first create the sealed secret in your `kubeaid-config`:

```bash
# Location: k8s/<cluster-name>/sealed-secrets/kube-system/opensearch-audit-credentials.json

kubectl create secret generic opensearch-audit-credentials \
  --dry-run=client \
  --from-literal=password='your-opensearch-password' \
  -n kube-system \
  -o yaml | \
kubeseal --controller-namespace system \
  --controller-name sealed-secrets \
  --format yaml > k8s/<cluster-name>/sealed-secrets/kube-system/opensearch-audit-credentials.yaml

# Commit and push
git add k8s/<cluster-name>/sealed-secrets/kube-system/opensearch-audit-credentials.yaml
git commit -m "feat: Add OpenSearch credentials for audit alerts"
git push
```

#### Option B: Manual Helm Deployment

**For non-KubeAid or testing environments:**

```bash
# For EnableIT (Loki)
helm install k8s-audit-alerts ./argocd-helm-charts/k8s-audit-alerts \
  --namespace kube-system \
  --values examples/values-enableit.yaml \
  --set global.clusterName=your-cluster-name

# For Kilroy (OpenSearch)
# First create the secret manually
kubectl create secret generic opensearch-audit-credentials \
  --from-literal=password='your-opensearch-password' \
  -n kube-system

# Then install
helm install k8s-audit-alerts ./argocd-helm-charts/k8s-audit-alerts \
  --namespace kube-system \
  --values examples/values-kilroy.yaml \
  --set global.clusterName=your-cluster-name
```

### Step 4: Verify Installation

```bash
# Check if Fluent Bit is running on control plane nodes
kubectl get pods -n kube-system -l app=k8s-audit-fluent-bit -o wide

# Check Fluent Bit logs
kubectl logs -n kube-system -l app=k8s-audit-fluent-bit -f

# Verify logs are reaching Loki/OpenSearch
# For Loki:
kubectl port-forward -n logging svc/loki-stack 3100:3100
# Visit http://localhost:3100/metrics

# For OpenSearch:
kubectl port-forward -n logging svc/opensearch-cluster-master 9200:9200
curl -u admin:password http://localhost:9200/k8s-audit-*/_count
```

## Configuration

### Key Configuration Options

| Parameter | Description | Default |
|-----------|-------------|---------|
| `global.clusterName` | Cluster identifier for logs | `""` |
| `auditPolicy.enabled` | Enable audit policy ConfigMap | `true` |
| `logBackend.backend` | Log backend: `loki` or `opensearch` | `"loki"` |
| `logBackend.loki.enabled` | Enable Loki output | `true` |
| `logBackend.loki.url` | Loki push URL | See values.yaml |
| `logBackend.opensearch.enabled` | Enable OpenSearch output | `false` |
| `logBackend.opensearch.host` | OpenSearch host | See values.yaml |
| `opensearchExporter.enabled` | Enable OpenSearch exporter for Prometheus alerting | `true` |
| `opensearchExporter.image.tag` | OpenSearch exporter image version | `"1.5.0"` |
| `opensearchExporter.queryTimeRange` | Time range for OpenSearch queries | `"5m"` |
| `opensearchExporter.scrapeInterval` | Prometheus scrape interval | `"30s"` |
| `alerts.enabled` | Enable Prometheus alerts | `true` |
| `alerts.namespace` | Namespace for PrometheusRule | `"monitoring"` |
| `alerts.thresholds.manualChangesRate` | Alert threshold for manual changes/sec | `5` |
| `alerts.criticalResources` | List of critical resource types | See values.yaml |
| `alerts.excludedNamespaces` | Namespaces to exclude from alerts | See values.yaml |
| `fluentBit.enabled` | Enable Fluent Bit DaemonSet | `true` |
| `fluentBit.auditLogPath` | Path to audit logs on host | `"/var/log/kubernetes/audit"` |

### Customizing Alert Rules

Edit `values.yaml` to customize what triggers alerts:

```yaml
alerts:
  # Alert thresholds
  thresholds:
    manualChangesRate: 10  # Increase if you have a busy cluster
  
  # Add/remove critical resources
  criticalResources:
    - Services
    - Deployments
    - YourCustomResource
  
  # Exclude test namespaces
  excludedNamespaces:
    - kube-system
    - dev
    - staging
  
  # Exclude automation accounts
  excludedUsers:
    - system:serviceaccount:kube-system:*
    - system:serviceaccount:ci-cd:jenkins
```

### OpenSearch Exporter (for Kilroy Clusters)

When using OpenSearch as the backend, Prometheus cannot directly query OpenSearch with LogQL. Instead, we use **prometheus-opensearch-exporter** to bridge this gap:

#### How It Works

1. **Exporter Deployment**: A dedicated pod runs the `justwatchcom/elasticsearch_exporter` (compatible with OpenSearch)
2. **Pre-configured Queries**: The exporter runs 5 Lucene queries against OpenSearch:
   - `manual_changes`: All manual changes to critical resources
   - `service_changes`: Service modifications
   - `critical_deletions`: Deletion of critical resources
   - `rbac_changes`: RBAC modifications
   - `secret_changes`: Secret modifications
3. **Metrics Exposure**: Query results are exposed as Prometheus metrics at `/metrics`
4. **Prometheus Scraping**: ServiceMonitor configures Prometheus to scrape these metrics
5. **PromQL Alerts**: Alert rules use standard PromQL expressions like:
   ```promql
   opensearch_query_hits{query="manual_changes"} > 0
   ```

#### Configuration Example

```yaml
opensearchExporter:
  enabled: true
  image:
    repository: justwatchcom/elasticsearch_exporter
    tag: "1.5.0"
  replicas: 1
  resources:
    limits:
      memory: 256Mi
      cpu: 200m
  scrapeInterval: 30s
  queryTimeRange: "5m"  # How far back to query OpenSearch
```

#### Verifying the Exporter

Check if the exporter is running and exposing metrics:

```bash
# Check exporter pod
kubectl get pods -n monitoring | grep opensearch-exporter

# Check if Prometheus is scraping the exporter
kubectl port-forward -n monitoring svc/prometheus-k8s 9090:9090
# Open http://localhost:9090/targets and look for "k8s-audit-opensearch-exporter"

# Check exposed metrics
kubectl port-forward -n monitoring svc/k8s-audit-opensearch-exporter 9206:9206
curl http://localhost:9206/metrics | grep opensearch_query
```

Expected metrics output:
```
opensearch_query_hits{query="manual_changes"} 0
opensearch_query_hits{query="service_changes"} 0
opensearch_query_hits{query="critical_deletions"} 0
opensearch_query_hits{query="rbac_changes"} 0
opensearch_query_hits{query="secret_changes"} 0
```

#### Troubleshooting the Exporter

If alerts aren't firing with OpenSearch backend:

1. **Check exporter logs**:
   ```bash
   kubectl logs -n monitoring -l app.kubernetes.io/name=k8s-audit-opensearch-exporter
   ```

2. **Verify OpenSearch connectivity**:
   ```bash
   kubectl exec -n monitoring deploy/k8s-audit-opensearch-exporter -- \
     curl -u admin:$PASSWORD https://opensearch-host:9200/_cat/indices | grep k8s-audit
   ```

3. **Test a manual query**:
   ```bash
   # Trigger a test change
   kubectl label deployment/test-app manual-test=true
   
   # Wait 30 seconds, then check metrics
   kubectl port-forward -n monitoring svc/k8s-audit-opensearch-exporter 9206:9206
   curl http://localhost:9206/metrics | grep manual_changes
   # Should show: opensearch_query_hits{query="manual_changes"} 1
   ```

4. **Check if Prometheus alert rules loaded**:
   ```bash
   kubectl get prometheusrule -n monitoring k8s-audit-alerts -o yaml
   ```
   Verify that alert expressions use `opensearch_query_hits` when backend is OpenSearch.

## Alert Rules

### ManualKubernetesResourceChange

**Severity:** Warning  
**Trigger:** Manual change to critical resource  
**Action:** 
1. Check who made the change
2. Verify if change should be in Git
3. If legitimate, update Git and sync ArgoCD
4. If malicious, investigate security incident

**Loki Expression:**
```promql
sum(rate({job="k8s-audit-logs"} | json | is_manual_change="true" [5m])) > 0
```

**OpenSearch Expression:**
```promql
opensearch_query_hits{query="manual_changes"} > 0
```

### HighRateOfManualChanges

**Severity:** Warning  
**Trigger:** More than threshold manual changes in 5 minutes  
**Action:**
1. Check if automation is misconfigured
2. Verify no one is making bulk manual changes
3. Review audit logs for patterns

### ServiceManuallyModified

**Severity:** Critical  
**Trigger:** Any Service resource manually modified  
**Action:**
1. **Immediate:** Check if it's the Traefik externalTrafficPolicy issue
2. Verify Service still works correctly
3. Update Git with the manual change
4. Educate team on proper change process

### CriticalResourceDeleted

**Severity:** Critical  
**Trigger:** Critical resource manually deleted  
**Action:**
1. **Immediate:** Verify if deletion was intentional
2. If accidental, restore from backup or Git
3. If intentional but not in Git, update Git
4. Investigate why deletion wasn't done through GitOps

### RBACManuallyModified

**Severity:** Critical (Security)  
**Trigger:** RBAC resource modified  
**Action:**
1. **Security Review Required**
2. Verify who made the change and why
3. Ensure change follows least-privilege principle
4. Update Git and review with security team

### SecretManuallyModified

**Severity:** High (Security)  
**Trigger:** Secret modified outside sealed-secrets  
**Action:**
1. **Security Review Required**
2. Verify the secret change
3. Convert to sealed-secret if persistent
4. Rotate secret if potentially compromised

### AuditLogShipperDown

**Severity:** Critical  
**Trigger:** Fluent Bit pod not running  
**Action:**
1. **Immediate:** Manual changes won't be detected!
2. Check Fluent Bit logs for errors
3. Verify audit log files exist and are readable
4. Check Loki/OpenSearch connectivity

## Testing

### Test 1: Manual Service Edit

This simulates the Traefik `externalTrafficPolicy` issue:

```bash
# Get a service to test with
kubectl get svc -n traefik

# Manually edit the service
kubectl edit svc traefik -n traefik

# In the editor, change something like:
#   externalTrafficPolicy: Cluster
# to:
#   externalTrafficPolicy: Local

# Save and exit

# Wait 1-2 minutes for alert to fire
kubectl get prometheusalerts -n monitoring | grep Manual

# Check alert details
kubectl get prometheusalerts -n monitoring k8s-audit-alerts-manual-kubernetes-resource-change -o yaml
```

Expected: `ServiceManuallyModified` alert fires within 1-2 minutes.

### Test 2: Manual Deployment Patch

```bash
# Patch a deployment
kubectl patch deployment some-app -n default \
  -p '{"spec":{"replicas":5}}'

# Wait for alert
# Expected: ManualKubernetesResourceChange alert
```

### Test 3: Check Logs in Backend

#### For Loki:
```bash
# Port-forward to Loki
kubectl port-forward -n logging svc/loki-stack 3100:3100

# Query logs (use LogQL)
curl -G -s "http://localhost:3100/loki/api/v1/query" \
  --data-urlencode 'query={job="k8s-audit-logs"} | json | is_manual_change="true"' | jq

# Or use Grafana Explore with query:
# {job="k8s-audit-logs"} | json | is_manual_change="true" | is_critical_resource="true"
```

#### For OpenSearch:
```bash
# Port-forward to OpenSearch
kubectl port-forward -n logging svc/opensearch-cluster-master 9200:9200

# Query audit logs
curl -u admin:password -X GET "http://localhost:9200/k8s-audit-*/_search?pretty" \
  -H 'Content-Type: application/json' -d'
{
  "query": {
    "bool": {
      "must": [
        {"term": {"is_manual_change": true}},
        {"term": {"is_critical_resource": true}}
      ]
    }
  },
  "size": 10,
  "sort": [{"timestamp": "desc"}]
}'
```

### Test 4: Verify Alert Delivery

```bash
# Trigger a test alert
kubectl patch deployment test-app -n default -p '{"spec":{"replicas":10}}'

# Check Alertmanager
kubectl port-forward -n monitoring svc/alertmanager-main 9093:9093

# Visit http://localhost:9093/#/alerts
# Look for "ManualKubernetesResourceChange" alert

## Integration with Existing Systems

### Integration with Alertmanager

Alerts automatically flow to your existing Alertmanager configuration. To route audit alerts specially:

```yaml
# In your Alertmanager config
route:
  routes:
  - match:
      component: kubernetes-audit
    receiver: 'audit-alerts'
    group_by: ['alertname', 'resource_kind', 'resource_namespace']
    group_wait: 30s
    group_interval: 5m

receivers:
- name: 'audit-alerts'
  slack_configs:
  - channel: '#k8s-audit-alerts'
    title: '🚨 K8s Manual Change Detected'
    text: '{{ range .Alerts }}{{ .Annotations.description }}{{ end }}'
```

### Integration with ArgoCD

You can link audit alerts back to ArgoCD:

1. Add ArgoCD app labels to audit policy
2. Enrich logs with ArgoCD application info
3. Create dashboard showing: "ArgoCD app sync status" + "Recent manual changes"


## References

- [Kubernetes Auditing Documentation](https://kubernetes.io/docs/tasks/debug/debug-cluster/audit/)
- [Fluent Bit Documentation](https://docs.fluentbit.io/)
- [Loki LogQL Documentation](https://grafana.com/docs/loki/latest/logql/)
- [OpenSearch Documentation](https://opensearch.org/docs/)
- [ArgoCD Documentation](https://argo-cd.readthedocs.io/)
