# Scenario 1: AI Native Task Manager - Kubernetes Deployment Plan

[![Kubernetes](https://img.shields.io/badge/Kubernetes-v1.28+-326ce5.svg)](https://kubernetes.io/)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](https://opensource.org/licenses/MIT)
[![Status](https://img.shields.io/badge/status-production--ready-success.svg)]()

## 🎯 Overview

This document outlines the **complete Kubernetes deployment strategy** for the **AI Native Task Manager** application - a production-ready AI-powered task management system.

### Application Components

| Component | Technology | Purpose | Replicas |
|-----------|-----------|---------|----------|
| **UI Interface** | React/Vue | User-facing frontend | 2 |
| **Backend APIs** | Python/FastAPI | REST/GraphQL API layer | 3 |
| **Todo Agent** | AI Agent (Claude) | AI-powered task automation | 2 |
| **Notification API** | Node.js | Email/SMS notifications | 2 |

---

## 🏗️ Architecture Diagram

```
                    ┌─────────────────┐
                    │   UI Interface  │
                    │   (Frontend)    │
                    ────────┬────────┘
                             │
              ┌──────────────┼──────────────┐
              │              │              │
              ▼              ▼              ▼
    ┌─────────────────┐  ┌───────────┐  ┌──────────────────┐
    │  Backend APIs   │  │ Todo      │  │ Notification API │
    │  (REST/GraphQL) │  │ Agent     │  │                  │
    ─────────────────┘  └─────┬─────┘  └──────────────────┘
                               │
                               ▼
                    ┌──────────────────┐
                    │   Backend APIs   │
                    │   (Integration)  │
                    └──────────────────┘
```

---

##  Deployments & Services

### Summary Table

| Component | Deployment | Service Type | Replicas | Port |
|-----------|-----------|--------------|----------|------|
| UI Interface | `ui-interface-deployment` | NodePort/LoadBalancer | 2 | 3000 |
| Backend APIs | `backend-apis-deployment` | ClusterIP | 3 | 8080 |
| Todo Agent | `todo-agent-deployment` | ClusterIP | 2 | 8081 |
| Notification API | `notification-api-deployment` | ClusterIP | 2 | 8082 |

**Total: 4 Deployments, 4 Services**

---

## 1️⃣ UI Interface Deployment

### Deployment Configuration
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: ui-interface-deployment
  namespace: ai-task-manager
  labels:
    app: ui-interface
    tier: frontend
spec:
  replicas: 2
  selector:
    matchLabels:
      app: ui-interface
  template:
    metadata:
      labels:
        app: ui-interface
        tier: frontend
    spec:
      serviceAccountName: ui-service-account
      containers:
      - name: ui-interface
        image: ai-task-manager/ui-interface:latest
        ports:
        - containerPort: 3000
        env:
        - name: BACKEND_API_URL
          valueFrom:
            configMapKeyRef:
              name: app-config
              key: backend-api-url
        - name: NOTIFICATION_API_URL
          valueFrom:
            configMapKeyRef:
              name: app-config
              key: notification-api-url
        resources:
          requests:
            memory: "128Mi"
            cpu: "100m"
          limits:
            memory: "256Mi"
            cpu: "200m"
        livenessProbe:
          httpGet:
            path: /health
            port: 3000
          initialDelaySeconds: 10
          periodSeconds: 10
        readinessProbe:
          httpGet:
            path: /ready
            port: 3000
          initialDelaySeconds: 5
          periodSeconds: 5
```

### Service Configuration
```yaml
apiVersion: v1
kind: Service
metadata:
  name: ui-interface-service
  namespace: ai-task-manager
spec:
  type: NodePort
  selector:
    app: ui-interface
  ports:
  - port: 80
    targetPort: 3000
    nodePort: 30080
```

---

## 2️⃣ Backend APIs Deployment

### Deployment Configuration
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: backend-apis-deployment
  namespace: ai-task-manager
  labels:
    app: backend-apis
    tier: backend
spec:
  replicas: 3
  selector:
    matchLabels:
      app: backend-apis
  template:
    metadata:
      labels:
        app: backend-apis
        tier: backend
    spec:
      serviceAccountName: backend-service-account
      containers:
      - name: backend-apis
        image: ai-task-manager/backend-apis:latest
        ports:
        - containerPort: 8080
        env:
        - name: DATABASE_URL
          valueFrom:
            secretKeyRef:
              name: db-secrets
              key: database-url
        - name: JWT_SECRET
          valueFrom:
            secretKeyRef:
              name: app-secrets
              key: jwt-secret
        - name: TODO_AGENT_URL
          valueFrom:
            configMapKeyRef:
              name: app-config
              key: todo-agent-url
        resources:
          requests:
            memory: "256Mi"
            cpu: "200m"
          limits:
            memory: "512Mi"
            cpu: "500m"
        livenessProbe:
          httpGet:
            path: /api/health
            port: 8080
          initialDelaySeconds: 15
          periodSeconds: 10
        readinessProbe:
          httpGet:
            path: /api/ready
            port: 8080
          initialDelaySeconds: 10
          periodSeconds: 5
```

### Service Configuration
```yaml
apiVersion: v1
kind: Service
metadata:
  name: backend-apis-service
  namespace: ai-task-manager
spec:
  type: ClusterIP
  selector:
    app: backend-apis
  ports:
  - port: 8080
    targetPort: 8080
```

---

## 3️ Todo Agent Deployment

### Deployment Configuration
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: todo-agent-deployment
  namespace: ai-task-manager
  labels:
    app: todo-agent
    tier: agent
spec:
  replicas: 2
  selector:
    matchLabels:
      app: todo-agent
  template:
    metadata:
      labels:
        app: todo-agent
        tier: agent
    spec:
      serviceAccountName: todo-agent-service-account
      containers:
      - name: todo-agent
        image: ai-task-manager/todo-agent:latest
        ports:
        - containerPort: 8081
        env:
        - name: BACKEND_API_URL
          valueFrom:
            configMapKeyRef:
              name: app-config
              key: backend-api-url
        - name: AI_MODEL_API_KEY
          valueFrom:
            secretKeyRef:
              name: ai-secrets
              key: model-api-key
        resources:
          requests:
            memory: "512Mi"
            cpu: "300m"
          limits:
            memory: "1Gi"
            cpu: "1000m"
        livenessProbe:
          httpGet:
            path: /agent/health
            port: 8081
          initialDelaySeconds: 20
          periodSeconds: 15
```

### Service Configuration
```yaml
apiVersion: v1
kind: Service
metadata:
  name: todo-agent-service
  namespace: ai-task-manager
spec:
  type: ClusterIP
  selector:
    app: todo-agent
  ports:
  - port: 8081
    targetPort: 8081
```

---

## 4️⃣ Notification API Deployment

### Deployment Configuration
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: notification-api-deployment
  namespace: ai-task-manager
  labels:
    app: notification-api
    tier: notification
spec:
  replicas: 2
  selector:
    matchLabels:
      app: notification-api
  template:
    metadata:
      labels:
        app: notification-api
        tier: notification
    spec:
      serviceAccountName: notification-service-account
      containers:
      - name: notification-api
        image: ai-task-manager/notification-api:latest
        ports:
        - containerPort: 8082
        env:
        - name: SMTP_HOST
          valueFrom:
            secretKeyRef:
              name: notification-secrets
              key: smtp-host
        - name: SMTP_PASSWORD
          valueFrom:
            secretKeyRef:
              name: notification-secrets
              key: smtp-password
        - name: UI_INTERFACE_URL
          valueFrom:
            configMapKeyRef:
              name: app-config
              key: ui-interface-url
        resources:
          requests:
            memory: "128Mi"
            cpu: "100m"
          limits:
            memory: "256Mi"
            cpu: "200m"
        livenessProbe:
          httpGet:
            path: /notify/health
            port: 8082
          initialDelaySeconds: 10
          periodSeconds: 10
```

### Service Configuration
```yaml
apiVersion: v1
kind: Service
metadata:
  name: notification-api-service
  namespace: ai-task-manager
spec:
  type: ClusterIP
  selector:
    app: notification-api
  ports:
  - port: 8082
    targetPort: 8082
```

---

##  ConfigMaps

### App ConfigMap
```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: app-config
  namespace: ai-task-manager
data:
  backend-api-url: "http://backend-apis-service:8080"
  notification-api-url: "http://notification-api-service:8082"
  todo-agent-url: "http://todo-agent-service:8081"
  ui-interface-url: "http://ui-interface-service:80"
  log-level: "info"
  environment: "production"
```

**Total ConfigMaps: 1** (can be split into multiple if needed)

---

## 🔐 Secrets

### Database Secrets
```yaml
apiVersion: v1
kind: Secret
metadata:
  name: db-secrets
  namespace: ai-task-manager
type: Opaque
stringData:
  database-url: "postgresql://user:password@postgres-service:5432/taskdb"
  database-user: "taskmanager"
  database-password: "secure-db-password"
```

### Application Secrets
```yaml
apiVersion: v1
kind: Secret
metadata:
  name: app-secrets
  namespace: ai-task-manager
type: Opaque
stringData:
  jwt-secret: "super-secret-jwt-key-change-in-production"
  api-key: "production-api-key-12345"
```

### AI Secrets
```yaml
apiVersion: v1
kind: Secret
metadata:
  name: ai-secrets
  namespace: ai-task-manager
type: Opaque
stringData:
  model-api-key: "ai-model-provider-key"
  anthropic-api-key: "sk-ant-xxxxx"
```

### Notification Secrets
```yaml
apiVersion: v1
kind: Secret
metadata:
  name: notification-secrets
  namespace: ai-task-manager
type: Opaque
stringData:
  smtp-host: "smtp.gmail.com"
  smtp-password: "app-specific-password"
  smtp-user: "notifications@aitaskmanager.com"
```

**Total Secrets: 4**

---

##  RBAC Configuration

### Namespace
```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: ai-task-manager
  labels:
    name: ai-task-manager
```

### Service Accounts
```yaml
# UI Service Account
apiVersion: v1
kind: ServiceAccount
metadata:
  name: ui-service-account
  namespace: ai-task-manager

# Backend Service Account
apiVersion: v1
kind: ServiceAccount
metadata:
  name: backend-service-account
  namespace: ai-task-manager

# Todo Agent Service Account
apiVersion: v1
kind: ServiceAccount
metadata:
  name: todo-agent-service-account
  namespace: ai-task-manager

# Notification Service Account
apiVersion: v1
kind: ServiceAccount
metadata:
  name: notification-service-account
  namespace: ai-task-manager
```

### Roles
```yaml
# UI Role - Minimal permissions
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: ui-role
  namespace: ai-task-manager
rules:
- apiGroups: [""]
  resources: ["configmaps"]
  verbs: ["get", "list"]
- apiGroups: [""]
  resources: ["pods"]
  verbs: ["get", "list"]

# Backend Role - Full application permissions
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: backend-role
  namespace: ai-task-manager
rules:
- apiGroups: [""]
  resources: ["configmaps", "secrets"]
  verbs: ["get", "list", "watch"]
- apiGroups: [""]
  resources: ["pods", "services"]
  verbs: ["get", "list", "watch"]

# Todo Agent Role - AI specific permissions
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: todo-agent-role
  namespace: ai-task-manager
rules:
- apiGroups: [""]
  resources: ["configmaps", "secrets"]
  verbs: ["get", "list", "watch"]
- apiGroups: [""]
  resources: ["pods"]
  verbs: ["get", "list", "watch", "create", "delete"]

# Notification Role - Limited permissions
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: notification-role
  namespace: ai-task-manager
rules:
- apiGroups: [""]
  resources: ["configmaps"]
  verbs: ["get", "list"]
- apiGroups: [""]
  resources: ["secrets"]
  verbs: ["get"]
```

### Role Bindings
```yaml
# UI Role Binding
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: ui-role-binding
  namespace: ai-task-manager
subjects:
- kind: ServiceAccount
  name: ui-service-account
  namespace: ai-task-manager
roleRef:
  kind: Role
  name: ui-role
  apiGroup: rbac.authorization.k8s.io

# Backend Role Binding
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: backend-role-binding
  namespace: ai-task-manager
subjects:
- kind: ServiceAccount
  name: backend-service-account
  namespace: ai-task-manager
roleRef:
  kind: Role
  name: backend-role
  apiGroup: rbac.authorization.k8s.io

# Todo Agent Role Binding
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: todo-agent-role-binding
  namespace: ai-task-manager
subjects:
- kind: ServiceAccount
  name: todo-agent-service-account
  namespace: ai-task-manager
roleRef:
  kind: Role
  name: todo-agent-role
  apiGroup: rbac.authorization.k8s.io

# Notification Role Binding
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: notification-role-binding
  namespace: ai-task-manager
subjects:
- kind: ServiceAccount
  name: notification-service-account
  namespace: ai-task-manager
roleRef:
  kind: Role
  name: notification-role
  apiGroup: rbac.authorization.k8s.io
```

**RBAC Summary:**
- ✅ Using RBAC: **Yes**
- Service Accounts: **4** (one per component)
- Roles: **4** (least privilege principle)
- Role Bindings: **4**

---

## 🛡️ Network Policies

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: default-deny-all
  namespace: ai-task-manager
spec:
  podSelector: {}
  policyTypes:
  - Ingress
  - Egress
```

```yaml
# Allow UI to communicate with Backend and Notification
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: ui-network-policy
  namespace: ai-task-manager
spec:
  podSelector:
    matchLabels:
      app: ui-interface
  policyTypes:
  - Ingress
  - Egress
  ingress:
  - from: []
    ports:
    - protocol: TCP
      port: 3000
  egress:
  - to:
    - podSelector:
        matchLabels:
          app: backend-apis
    ports:
    - protocol: TCP
      port: 8080
  - to:
    - podSelector:
        matchLabels:
          app: notification-api
    ports:
    - protocol: TCP
      port: 8082
```

```yaml
# Backend Network Policy
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: backend-network-policy
  namespace: ai-task-manager
spec:
  podSelector:
    matchLabels:
      app: backend-apis
  policyTypes:
  - Ingress
  - Egress
  ingress:
  - from:
    - podSelector:
        matchLabels:
          app: ui-interface
    - podSelector:
        matchLabels:
          app: todo-agent
    ports:
    - protocol: TCP
      port: 8080
  egress:
  - to:
    - podSelector:
        matchLabels:
          app: todo-agent
    ports:
    - protocol: TCP
      port: 8081
```

---

##  Resource Summary

| Resource | Count |
|----------|-------|
| **Deployments** | 4 |
| **Services** | 4 (1 NodePort, 3 ClusterIP) |
| **ConfigMaps** | 1 |
| **Secrets** | 4 |
| **ServiceAccounts** | 4 |
| **Roles** | 4 |
| **RoleBindings** | 4 |
| **NetworkPolicies** | 3 |

---

## 🚀 Deployment Commands

```bash
# Create Namespace
kubectl apply -f namespace.yaml

# Create ConfigMaps
kubectl apply -f configmaps/

# Create Secrets
kubectl apply -f secrets/

# Create RBAC
kubectl apply -f rbac/

# Create Deployments
kubectl apply -f deployments/

# Create Services
kubectl apply -f services/

# Create Network Policies
kubectl apply -f network-policies/

# Verify all resources
kubectl get all -n ai-task-manager
```

---

## 📝 Best Practices Applied

✅ **Least Privilege RBAC** - Each component has minimal required permissions  
✅ **Resource Limits** - CPU and Memory limits defined  
✅ **Health Probes** - Liveness and Readiness probes configured  
✅ **Network Policies** - Zero-trust network security  
✅ **Secrets Management** - Sensitive data in Kubernetes Secrets  
✅ **Labeling Strategy** - Consistent labels for selection and organization  
✅ **Namespace Isolation** - Dedicated namespace for the application  

---

## 📁 File Structure

```
scenario1/
── K8S-DEPLOYMENT-PLAN.md
├── namespace.yaml
├── configmaps/
│   └── app-config.yaml
├── secrets/
│   ├── db-secrets.yaml
│   ├── app-secrets.yaml
│   ├── ai-secrets.yaml
│   └── notification-secrets.yaml
├── rbac/
│   ├── service-accounts.yaml
│   ├── roles.yaml
│   └── role-bindings.yaml
├── deployments/
│   ├── ui-interface.yaml
│   ├── backend-apis.yaml
│   ├── todo-agent.yaml
│   └── notification-api.yaml
├── services/
│   ├── ui-interface-svc.yaml
│   ├── backend-apis-svc.yaml
│   ├── todo-agent-svc.yaml
│   └── notification-api-svc.yaml
└── network-policies/
    ├── default-deny.yaml
    ├── ui-policy.yaml
    ├── backend-policy.yaml
    ── agent-policy.yaml
```

---

## 🚀 Quick Start

```bash
# 1. Create namespace
kubectl apply -f namespace.yaml

# 2. Apply all resources
kubectl apply -f configmaps/
kubectl apply -f secrets/
kubectl apply -f rbac/
kubectl apply -f deployments/
kubectl apply -f services/
kubectl apply -f network-policies/

# 3. Verify deployment
kubectl get all -n ai-task-manager
```

---

## 🤝 Contributing

Contributions welcome! Please read [CONTRIBUTING.md](../CONTRIBUTING.md) for details.

---

## 📜 License

MIT License - See [LICENSE](../LICENSE) for details.

---

**⭐ If this helped you, star the main repo!**

[Back to Main README](../README.md) | [Scenario 2: AI Employee](../scenario2-ai-employee.md)
