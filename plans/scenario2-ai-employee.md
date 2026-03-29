# Scenario 2: AI Employee (OpenClaw) - Kubernetes Security Plan

[![Kubernetes](https://img.shields.io/badge/Kubernetes-v1.28+-326ce5.svg)](https://kubernetes.io/)
[![Security](https://img.shields.io/badge/security-enterprise--grade-red.svg)]()
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](https://opensource.org/licenses/MIT)

## 🔐 Overview

This document provides a **comprehensive security plan** for deploying the **Personal AI Employee (OpenClaw)** on Kubernetes with enterprise-grade security.

### What Makes This Special?

| Feature | Description |
|---------|-------------|
| **6 Types of Secrets** | API keys, DB credentials, encryption keys, OAuth tokens, TLS certs, agent identity |
| **4-Level Access Control** | From Read-Only to Admin |
| **Automated Secret Rotation** | 7-365 days with alerts |
| **5-Phase Compromise Response** | Complete incident response plan |
| **Zero-Trust Networking** | Network policies for all components |

---

## 🏗️ Architecture Overview

```
─────────────────────────────────────────────────────────┐
│              Personal AI Employee                        │
│                                                          │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐  │
│  │   AI Agent   │  │   Security   │  │   Access     │  │
│  │   Core       │  │   Layer      │  │   Control    │  │
│  └──────────────┘  └──────────────  └──────────────┘  │
│                                                          │
│  ┌──────────────────────────────────────────────────┐   │
│  │           Kubernetes Security Stack              │   │
│  │  ┌─────────┐ ┌─────────┐ ┌─────────┐ ┌────────┐ │   │
│  │  │ Secrets │ │  RBAC   │ │ Network │ │  Pod   │ │   │
│  │  │ Mgmt    │ │  IAM    │ │ Policies│ │Security│ │   │
│  │  └─────────┘ └─────────┘ └─────────┘ └────────┘ │   │
│  └──────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────┘
```

---

## 1️⃣ How Many ConfigMaps & Secrets?

### ConfigMaps Required: **3**

| ConfigMap | Purpose | Data Items |
|-----------|---------|------------|
| `ai-employee-config` | Application configuration | 8 |
| `agent-behavior-config` | AI agent behavior settings | 5 |
| `logging-config` | Logging and monitoring config | 4 |

### Secrets Required: **6**

| Secret | Purpose | Sensitivity | Rotation Period |
|--------|---------|-------------|-----------------|
| `api-credentials` | External API keys | 🔴 Critical | 30 days |
| `database-credentials` | Database access | 🔴 Critical | 30 days |
| `encryption-keys` | Data encryption | 🔴 Critical | 90 days |
| `oauth-tokens` | OAuth tokens | 🟠 High | 7 days |
| `tls-certificates` | TLS/SSL certs | 🟠 High | 365 days |
| `agent-identity` | Agent authentication | 🔴 Critical | 30 days |

---

##  ConfigMaps Configuration

### AI Employee ConfigMap
```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: ai-employee-config
  namespace: ai-employee
  labels:
    app: ai-employee
    component: config
data:
  # Application Settings
  APP_ENV: "production"
  APP_NAME: "Personal AI Employee"
  APP_VERSION: "1.0.0"
  
  # AI Model Configuration
  AI_MODEL_PROVIDER: "anthropic"
  AI_MODEL_NAME: "claude-sonnet-4-5-20250929"
  AI_MAX_TOKENS: "4096"
  AI_TEMPERATURE: "0.7"
  
  # Agent Configuration
  AGENT_NAME: "OpenClaw"
  AGENT_MODE: "autonomous"
  AGENT_MAX_CONCURRENT_TASKS: "5"
  
  # API Endpoints (Internal)
  INTERNAL_API_URL: "http://internal-api-service:8080"
  AGENT_CALLBACK_URL: "http://ai-employee-service:8081"
  
  # Logging Configuration
  LOG_LEVEL: "info"
  LOG_FORMAT: "json"
  
  # Feature Flags
  ENABLE_AUDIT_LOGGING: "true"
  ENABLE_TASK_SCHEDULING: "true"
  ENABLE_AUTO_LEARNING: "false"
```

### Agent Behavior ConfigMap
```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: agent-behavior-config
  namespace: ai-employee
  labels:
    app: ai-employee
    component: behavior
data:
  # Task Execution Settings
  DEFAULT_TASK_TIMEOUT: "3600"
  MAX_RETRY_ATTEMPTS: "3"
  RETRY_BACKOFF_SECONDS: "30"
  
  # Permission Levels
  ALLOW_FILE_OPERATIONS: "true"
  ALLOW_NETWORK_CALLS: "true"
  ALLOW_CODE_EXECUTION: "false"
  ALLOW_EXTERNAL_API_CALLS: "true"
  
  # Safety Settings
  REQUIRE_HUMAN_APPROVAL: "true"
  APPROVAL_THRESHOLD: "high-risk"
  ENABLE_SANDBOX_MODE: "true"
```

### Logging ConfigMap
```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: logging-config
  namespace: ai-employee
  labels:
    app: ai-employee
    component: logging
data:
  LOG_OUTPUT_PATH: "/var/log/ai-employee"
  LOG_MAX_SIZE_MB: "100"
  LOG_MAX_BACKUPS: "5"
  LOG_MAX_AGE_DAYS: "30"
  METRICS_ENABLED: "true"
  METRICS_PORT: "9090"
  TRACING_ENABLED: "true"
  TRACING_SAMPLE_RATE: "0.1"
```

---

## 🔐 Secrets Configuration

### 1. API Credentials Secret
```yaml
apiVersion: v1
kind: Secret
metadata:
  name: api-credentials
  namespace: ai-employee
  labels:
    app: ai-employee
    component: secrets
    sensitivity: "critical"
  annotations:
    secret-manager/rotation-period: "720h"  # 30 days
    secret-manager/notify-before-expiry: "72h"
type: Opaque
stringData:
  ANTHROPIC_API_KEY: "sk-ant-prod-xxxxxxxxxxxxxxxxxxxxx"
  OPENAI_API_KEY: "sk-proj-xxxxxxxxxxxxxxxxxxxxx"
  EXTERNAL_SERVICE_API_KEY: "api-key-xxxxxxxxxxxxxxxxxxxxx"
  WEBHOOK_SECRET: "whsec_xxxxxxxxxxxxxxxxxxxxx"
```

### 2. Database Credentials Secret
```yaml
apiVersion: v1
kind: Secret
metadata:
  name: database-credentials
  namespace: ai-employee
  labels:
    app: ai-employee
    component: secrets
    sensitivity: "critical"
  annotations:
    secret-manager/rotation-period: "720h"
    secret-manager/notify-before-expiry: "72h"
type: Opaque
stringData:
  DB_HOST: "postgres.ai-employee.svc.cluster.local"
  DB_PORT: "5432"
  DB_NAME: "ai_employee_db"
  DB_USER: "ai_employee_user"
  DB_PASSWORD: "SuperSecurePassword123!"
  DB_SSL_MODE: "require"
  DB_CONNECTION_POOL_SIZE: "20"
```

### 3. Encryption Keys Secret
```yaml
apiVersion: v1
kind: Secret
metadata:
  name: encryption-keys
  namespace: ai-employee
  labels:
    app: ai-employee
    component: secrets
    sensitivity: "critical"
  annotations:
    secret-manager/rotation-period: "2160h"  # 90 days
    secret-manager/notify-before-expiry: "168h"
type: Opaque
stringData:
  ENCRYPTION_KEY_PRIMARY: "aes-256-key-primary-xxxxxxxxxxxxx"
  ENCRYPTION_KEY_SECONDARY: "aes-256-key-secondary-xxxxxxxxxxxxx"
  HMAC_SECRET: "hmac-sha256-secret-xxxxxxxxxxxxx"
  KEY_VERSION: "v1"
```

### 4. OAuth Tokens Secret
```yaml
apiVersion: v1
kind: Secret
metadata:
  name: oauth-tokens
  namespace: ai-employee
  labels:
    app: ai-employee
    component: secrets
    sensitivity: "high"
  annotations:
    secret-manager/rotation-period: "168h"  # 7 days
    secret-manager/notify-before-expiry: "24h"
type: Opaque
stringData:
  GOOGLE_OAUTH_CLIENT_ID: "123456789-xxxxxxxxx.apps.googleusercontent.com"
  GOOGLE_OAUTH_CLIENT_SECRET: "GOCSPX-xxxxxxxxxxxxxxxxxxxx"
  GOOGLE_REFRESH_TOKEN: "1//xxxxxxxxxxxxxxxxxxxx"
  GITHUB_TOKEN: "ghp_xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx"
  SLACK_BOT_TOKEN: "xoxb-xxxxxxxxxxxx-xxxxxxxxxxxx-xxxxxxxxxxxxxxxxxxxx"
```

### 5. TLS Certificates Secret
```yaml
apiVersion: v1
kind: Secret
metadata:
  name: tls-certificates
  namespace: ai-employee
  labels:
    app: ai-employee
    component: secrets
    sensitivity: "high"
  annotations:
    secret-manager/rotation-period: "8760h"  # 365 days
    secret-manager/notify-before-expiry: "720h"
type: kubernetes.io/tls
stringData:
  tls.crt: |
    -----BEGIN CERTIFICATE-----
    MIIDXTCCAkWgAwIBAgIJAJC1HiIAZAiUMA0Gcg...
    -----END CERTIFICATE-----
  tls.key: |
    -----BEGIN PRIVATE KEY-----
    MIIEvgIBADANBgkqhkiG9w0BAQEFAASCBKgwggSk...
    -----END PRIVATE KEY-----
  ca.crt: |
    -----BEGIN CERTIFICATE-----
    MIIDXTCCAkWgAwIBAgIJAJC1HiIAZAiUMA0Gcg...
    -----END CERTIFICATE-----
```

### 6. Agent Identity Secret
```yaml
apiVersion: v1
kind: Secret
metadata:
  name: agent-identity
  namespace: ai-employee
  labels:
    app: ai-employee
    component: secrets
    sensitivity: "critical"
  annotations:
    secret-manager/rotation-period: "720h"
    secret-manager/notify-before-expiry: "72h"
type: Opaque
stringData:
  AGENT_ID: "ai-employee-001"
  AGENT_SECRET_KEY: "agent-secret-xxxxxxxxxxxxxxxxxxxx"
  AGENT_JWT_SECRET: "agent-jwt-secret-xxxxxxxxxxxxxxxxxxxx"
  AGENT_CERTIFICATE: |
    -----BEGIN CERTIFICATE-----
    MIIDXTCCAkWgAwIBAgIJAJC1HiIAZAiUMA0Gcg...
    -----END CERTIFICATE-----
  AGENT_PRIVATE_KEY: |
    -----BEGIN PRIVATE KEY-----
    MIIEvgIBADANBgkqhkiG9w0BAQEFAASCBKgwggSk...
    -----END PRIVATE KEY-----
```

---

##  RBAC Implementation

### RBAC Strategy: **Yes, Using Kubernetes RBAC with ServiceAccounts**

### Namespace
```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: ai-employee
  labels:
    name: ai-employee
    security-level: "high"
```

### Service Accounts
```yaml
# Main AI Employee Service Account
apiVersion: v1
kind: ServiceAccount
metadata:
  name: ai-employee-sa
  namespace: ai-employee
  labels:
    app: ai-employee
    component: service-account
automountServiceAccountToken: false

# Agent Task Runner Service Account
apiVersion: v1
kind: ServiceAccount
metadata:
  name: agent-task-runner-sa
  namespace: ai-employee
  labels:
    app: ai-employee
    component: task-runner
automountServiceAccountToken: false

# Agent Secrets Manager Service Account
apiVersion: v1
kind: ServiceAccount
metadata:
  name: agent-secrets-manager-sa
  namespace: ai-employee
  labels:
    app: ai-employee
    component: secrets-manager
automountServiceAccountToken: false

# Monitoring Service Account
apiVersion: v1
kind: ServiceAccount
metadata:
  name: ai-employee-monitoring-sa
  namespace: ai-employee
  labels:
    app: ai-employee
    component: monitoring
automountServiceAccountToken: false
```

### ClusterRole for Agent (If cluster-wide access needed)
```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRole
metadata:
  name: ai-employee-cluster-role
  labels:
    app: ai-employee
rules:
# Read-only access to nodes for resource monitoring
- apiGroups: [""]
  resources: ["nodes"]
  verbs: ["get", "list", "watch"]
# Access to cluster events
- apiGroups: [""]
  resources: ["events"]
  verbs: ["get", "list", "watch"]
# Access to namespaces (read-only)
- apiGroups: [""]
  resources: ["namespaces"]
  verbs: ["get", "list"]
```

### Roles (Namespace-scoped)
```yaml
# AI Employee Core Role
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: ai-employee-core-role
  namespace: ai-employee
rules:
# ConfigMaps - Read access
- apiGroups: [""]
  resources: ["configmaps"]
  verbs: ["get", "list", "watch"]
# Secrets - Limited read (specific secrets only)
- apiGroups: [""]
  resources: ["secrets"]
  resourceNames: ["ai-employee-config", "agent-behavior-config"]
  verbs: ["get"]
# Pods - Read and manage own pods
- apiGroups: [""]
  resources: ["pods"]
  verbs: ["get", "list", "watch", "create", "update", "patch", "delete"]
# Pod logs
- apiGroups: [""]
  resources: ["pods/log"]
  verbs: ["get", "list"]
# Services - Read access
- apiGroups: [""]
  resources: ["services", "endpoints"]
  verbs: ["get", "list", "watch"]
# Events - Read access
- apiGroups: [""]
  resources: ["events"]
  verbs: ["get", "list", "watch"]

# Task Runner Role - More permissions for task execution
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: agent-task-runner-role
  namespace: ai-employee
rules:
# ConfigMaps - Full access
- apiGroups: [""]
  resources: ["configmaps"]
  verbs: ["get", "list", "watch", "create", "update", "patch"]
# Secrets - Read specific secrets
- apiGroups: [""]
  resources: ["secrets"]
  resourceNames: ["api-credentials", "oauth-tokens"]
  verbs: ["get"]
# Pods - Full lifecycle management
- apiGroups: [""]
  resources: ["pods", "pods/exec", "pods/attach"]
  verbs: ["get", "list", "watch", "create", "update", "patch", "delete"]
# Jobs - Create and manage jobs
- apiGroups: ["batch"]
  resources: ["jobs", "cronjobs"]
  verbs: ["get", "list", "watch", "create", "update", "patch", "delete"]
# Services - Create temporary services
- apiGroups: [""]
  resources: ["services"]
  verbs: ["get", "list", "watch", "create", "delete"]

# Secrets Manager Role - Specialized for secrets handling
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: agent-secrets-manager-role
  namespace: ai-employee
rules:
# Secrets - Full management (with resource names restriction)
- apiGroups: [""]
  resources: ["secrets"]
  resourceNames: ["api-credentials", "database-credentials", "encryption-keys", "oauth-tokens", "agent-identity"]
  verbs: ["get", "list", "watch", "create", "update", "patch"]
# ConfigMaps - Read access for configuration
- apiGroups: [""]
  resources: ["configmaps"]
  verbs: ["get", "list", "watch"]
# Events - Create events for audit
- apiGroups: [""]
  resources: ["events"]
  verbs: ["create", "update", "patch"]

# Monitoring Role - Read-only for observability
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: ai-employee-monitoring-role
  namespace: ai-employee
rules:
# All resources - Read only
- apiGroups: [""]
  resources: ["pods", "services", "configmaps", "endpoints"]
  verbs: ["get", "list", "watch"]
# Metrics
- apiGroups: ["metrics.k8s.io"]
  resources: ["pods", "nodes"]
  verbs: ["get", "list"]
# Logs
- apiGroups: [""]
  resources: ["pods/log"]
  verbs: ["get", "list"]
```

### Role Bindings
```yaml
# AI Employee Core Role Binding
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: ai-employee-core-binding
  namespace: ai-employee
subjects:
- kind: ServiceAccount
  name: ai-employee-sa
  namespace: ai-employee
roleRef:
  kind: Role
  name: ai-employee-core-role
  apiGroup: rbac.authorization.k8s.io

# Task Runner Role Binding
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: agent-task-runner-binding
  namespace: ai-employee
subjects:
- kind: ServiceAccount
  name: agent-task-runner-sa
  namespace: ai-employee
roleRef:
  kind: Role
  name: agent-task-runner-role
  apiGroup: rbac.authorization.k8s.io

# Secrets Manager Role Binding
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: agent-secrets-manager-binding
  namespace: ai-employee
subjects:
- kind: ServiceAccount
  name: agent-secrets-manager-sa
  namespace: ai-employee
roleRef:
  kind: Role
  name: agent-secrets-manager-role
  apiGroup: rbac.authorization.k8s.io

# Monitoring Role Binding
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: ai-employee-monitoring-binding
  namespace: ai-employee
subjects:
- kind: ServiceAccount
  name: ai-employee-monitoring-sa
  namespace: ai-employee
roleRef:
  kind: Role
  name: ai-employee-monitoring-role
  apiGroup: rbac.authorization.k8s.io

# Cluster Role Binding
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRoleBinding
metadata:
  name: ai-employee-cluster-binding
subjects:
- kind: ServiceAccount
  name: ai-employee-sa
  namespace: ai-employee
roleRef:
  kind: ClusterRole
  name: ai-employee-cluster-role
  apiGroup: rbac.authorization.k8s.io
```

---

## 🔐 What Happens When a Secret is Expired/Compromised?

### Secret Expiration Handling Strategy

```
┌─────────────────────────────────────────────────────────────┐
│              Secret Lifecycle Management                     │
│                                                              │
│  ┌──────────┐    ┌──────────┐    ┌──────────┐    ┌────────┐│
│  │  Create  │───▶│  Active  │───▶│ Expiring │───▶│Expired ││
│  │          │    │          │    │  Soon    │    │        ││
│  └──────────┘    ──────────┘    └──────────┘    └────────┘│
│                       │                 │              │     │
│                       │                 │              │     │
│                       ▼                 ▼              ▼     │
│                 ┌──────────┐    ┌──────────┐    ┌────────┐  │
│                 │  Normal  │    │  Alert   │    │Rotate  │  │
│                 │  Ops     │    │  Admin   │    │  Auto  │  │
│                 └──────────┘    └──────────┘    └────────┘  │
─────────────────────────────────────────────────────────────┘
```

### 1. Pre-Expiration Alerts

```yaml
# Secret Manager Configuration for Alerts
apiVersion: v1
kind: ConfigMap
metadata:
  name: secret-alert-config
  namespace: ai-employee
data:
  # Alert thresholds
  ALERT_BEFORE_EXPIRY_HOURS: "72"
  CRITICAL_ALERT_HOURS: "24"
  AUTO_ROTATE_ENABLED: "true"
  
  # Notification channels
  ALERT_EMAIL: "security@company.com"
  ALERT_SLACK_CHANNEL: "#security-alerts"
  ALERT_WEBHOOK_URL: "http://alertmanager:9093/api/v1/alerts"
```

### 2. Automated Secret Rotation

```yaml
apiVersion: v1
kind: CronJob
metadata:
  name: secret-rotation-job
  namespace: ai-employee
spec:
  schedule: "0 2 * * *"  # Daily at 2 AM
  jobTemplate:
    spec:
      template:
        spec:
          serviceAccountName: agent-secrets-manager-sa
          containers:
          - name: secret-rotator
            image: ai-employee/secret-rotator:latest
            env:
            - name: SECRETS_TO_ROTATE
              value: "api-credentials,database-credentials,oauth-tokens"
            - name: ROTATION_STRATEGY
              value: "rolling"
            - name: NOTIFY_ON_ROTATION
              value: "true"
          restartPolicy: OnFailure
```

### 3. Secret Compromise Response Plan

```markdown
## Secret Compromise Response Procedure

### Phase 1: Detection
1. Automated monitoring detects anomaly
2. Alert triggered to security team
3. Incident ticket created automatically

### Phase 2: Containment
1. Immediately revoke compromised secret
2. Rotate to new secret version
3. Update all dependent services
4. Block old secret at API gateway

### Phase 3: Investigation
1. Audit logs analysis
2. Identify scope of compromise
3. Document timeline of events
4. Identify attack vector

### Phase 4: Recovery
1. Deploy new credentials
2. Verify all services operational
3. Update monitoring rules
4. Document lessons learned

### Phase 5: Prevention
1. Implement additional controls
2. Update security policies
3. Conduct security training
4. Schedule security review
```

### 4. Secret Rotation Implementation

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: secret-manager
  namespace: ai-employee
spec:
  replicas: 1
  selector:
    matchLabels:
      app: secret-manager
  template:
    metadata:
      labels:
        app: secret-manager
    spec:
      serviceAccountName: agent-secrets-manager-sa
      containers:
      - name: secret-manager
        image: ai-employee/secret-manager:latest
        env:
        - name: WATCHED_SECRETS
          value: "api-credentials,database-credentials,encryption-keys,oauth-tokens,agent-identity"
        - name: ROTATION_ENABLED
          value: "true"
        - name: ALERT_CHANNEL
          value: "slack"
        volumeMounts:
        - name: secret-config
          mountPath: /etc/secret-manager
      volumes:
      - name: secret-config
        configMap:
          name: secret-alert-config
```

---

## ️ Agent Access Control

### Access Control Levels

| Level | Description | Permissions |
|-------|-------------|-------------|
| **Level 1** | Read-Only | View tasks, read configs |
| **Level 2** | Task Executor | Create/update tasks, access APIs |
| **Level 3** | Autonomous | Full task lifecycle, secrets access |
| **Level 4** | Admin | RBAC management, secret rotation |

### Agent Access Policy

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: agent-access-policy
  namespace: ai-employee
data:
  # Access Control Configuration
  policy.yaml: |
    version: "1.0"
    
    access_control:
      default_level: 1
      
      levels:
        level_1:
          name: "Read-Only"
          permissions:
            - "tasks:read"
            - "configmaps:read"
            - "logs:read"
          resources:
            - "pods"
            - "configmaps"
            - "services"
          
        level_2:
          name: "Task Executor"
          permissions:
            - "tasks:read"
            - "tasks:write"
            - "tasks:execute"
            - "apis:call"
          resources:
            - "pods"
            - "jobs"
            - "configmaps"
            
        level_3:
          name: "Autonomous"
          permissions:
            - "tasks:full"
            - "secrets:read"
            - "pods:manage"
            - "services:manage"
          resources:
            - "pods"
            - "jobs"
            - "services"
            - "secrets"
            
        level_4:
          name: "Admin"
          permissions:
            - "rbac:manage"
            - "secrets:full"
            - "configmaps:full"
            - "audit:read"
          resources:
            - "*"
    
    restrictions:
      max_concurrent_tasks: 5
      require_approval_for:
        - "secrets:write"
        - "rbac:modify"
        - "external_api:high-risk"
      blocked_operations:
        - "cluster-admin"
        - "node:modify"
        - "namespace:delete"
```

### Agent Authentication

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: agent-auth-config
  namespace: ai-employee
type: Opaque
stringData:
  # JWT Configuration
  JWT_ISSUER: "ai-employee.auth"
  JWT_AUDIENCE: "ai-employee-api"
  JWT_EXPIRY_SECONDS: "3600"
  JWT_REFRESH_EXPIRY: "86400"
  
  # API Key Configuration
  MASTER_API_KEY_HASH: "$2b$12$xxxxxxxxxxxxxxxxxxxxxxxxxxxxxx"
  API_KEY_PREFIX: "aie_"
  
  # Certificate Configuration
  CA_CERTIFICATE: |
    -----BEGIN CERTIFICATE-----
    MIIDXTCCAkWgAwIBAgIJAJC1HiIAZAiUMA0Gcg...
    -----END CERTIFICATE-----
```

---

## 🛡️ Security Hardening

### Pod Security Standards

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: ai-employee
  namespace: ai-employee
  annotations:
    seccomp.security.alpha.kubernetes.io/pod: "runtime/default"
spec:
  securityContext:
    runAsNonRoot: true
    runAsUser: 1000
    runAsGroup: 1000
    fsGroup: 1000
    seccompProfile:
      type: RuntimeDefault
  containers:
  - name: ai-employee
    securityContext:
      allowPrivilegeEscalation: false
      readOnlyRootFilesystem: true
      capabilities:
        drop:
          - ALL
      privileged: false
```

### Network Policies

```yaml
# Default Deny All
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: default-deny-all
  namespace: ai-employee
spec:
  podSelector: {}
  policyTypes:
  - Ingress
  - Egress

# Allow AI Employee Communication
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: ai-employee-network-policy
  namespace: ai-employee
spec:
  podSelector:
    matchLabels:
      app: ai-employee
  policyTypes:
  - Ingress
  - Egress
  ingress:
  - from:
    - namespaceSelector:
        matchLabels:
          name: ingress-nginx
    ports:
    - protocol: TCP
      port: 8081
  egress:
  - to:
    - namespaceSelector:
        matchLabels:
          name: database
    ports:
    - protocol: TCP
      port: 5432
  - to:
    - ipBlock:
        cidr: 0.0.0.0/0
        except:
        - 10.0.0.0/8
        - 172.16.0.0/12
        - 192.168.0.0/16
    ports:
    - protocol: TCP
      port: 443
```

---

## 📊 Security Summary

| Security Aspect | Implementation |
|-----------------|----------------|
| **ConfigMaps** | 3 (App Config, Behavior, Logging) |
| **Secrets** | 6 (API, DB, Encryption, OAuth, TLS, Agent Identity) |
| **RBAC** | ✅ Yes - 4 ServiceAccounts, 4 Roles, 4 RoleBindings, 1 ClusterRole |
| **Secret Rotation** | Automated with alerts (30-90 days) |
| **Compromise Handling** | 5-phase response plan |
| **Agent Access** | 4-level access control with authentication |
| **Network Security** | Zero-trust with NetworkPolicies |
| **Pod Security** | Non-root, read-only FS, no privileges |

---

## 🚀 Deployment Checklist

- [ ] Create namespace with security labels
- [ ] Create all ConfigMaps
- [ ] Create all Secrets (use external secret manager in production)
- [ ] Create ServiceAccounts with automountServiceAccountToken: false
- [ ] Create Roles with least privilege
- [ ] Create RoleBindings
- [ ] Create NetworkPolicies
- [ ] Deploy application with security contexts
- [ ] Enable audit logging
- [ ] Configure monitoring and alerting
- [ ] Test secret rotation
- [ ] Conduct security review

---

## 📁 File Structure

```
scenario2/
├── K8S-SECURITY-PLAN.md
├── namespace.yaml
├── configmaps/
│   ├── ai-employee-config.yaml
│   ├── agent-behavior-config.yaml
│   └── logging-config.yaml
├── secrets/
│   ├── api-credentials.yaml
│   ├── database-credentials.yaml
│   ├── encryption-keys.yaml
│   ├── oauth-tokens.yaml
│   ├── tls-certificates.yaml
│   └── agent-identity.yaml
├── rbac/
│   ├── service-accounts.yaml
│   ├── roles.yaml
│   ├── role-bindings.yaml
│   └── cluster-role.yaml
├── network-policies/
│   ├── default-deny.yaml
│   ── ai-employee-policy.yaml
├── security/
│   ├── pod-security.yaml
│   ├── secret-rotation.yaml
│   └── agent-access-policy.yaml
└── monitoring/
    ├── alerts.yaml
    └── audit-config.yaml
```

---

## 🚀 Quick Start

```bash
# 1. Create namespace with security labels
kubectl apply -f namespace.yaml

# 2. Apply ConfigMaps
kubectl apply -f configmaps/

# 3. Apply Secrets (use external secret manager in production!)
kubectl apply -f secrets/

# 4. Apply RBAC
kubectl apply -f rbac/

# 5. Apply Network Policies
kubectl apply -f network-policies/

# 6. Apply Deployments
kubectl apply -f deployments/

# 7. Verify
kubectl get all -n ai-employee
```

---

## 🤝 Contributing

Contributions welcome! Please read [CONTRIBUTING.md](../CONTRIBUTING.md) for details.

---

## 📜 License

MIT License - See [LICENSE](../LICENSE) for details.

---

**⭐ If this helped you, star the main repo!**

[Back to Main README](../README.md) | [Scenario 1: AI Task Manager](../scenario1-ai-task-manager.md)
