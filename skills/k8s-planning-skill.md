# Kubernetes Planning Skill

[![Kubernetes](https://img.shields.io/badge/Kubernetes-v1.28+-326ce5.svg)](https://kubernetes.io/)
[![Skill Version](https://img.shields.io/badge/version-1.0.0-blue.svg)]()
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)]()

## 🎯 Skill Overview

**Skill Name:** `k8s-project-planner`
**Version:** 1.0.0
**Purpose:** A reusable skill for generating Kubernetes deployment plans for any application

### Use This Skill When:
- Planning a new Kubernetes deployment
- Migrating an application to Kubernetes
- Reviewing existing K8s architecture
- Learning Kubernetes deployment patterns

---

## 📋 What You Get

| Feature | Description |
|---------|-------------|
| **5-Phase Framework** | Systematic approach from analysis to deployment |
| **20+ Templates** | Ready-to-use YAML configurations |
| **Checklists** | Validation before going to production |
| **Best Practices** | Industry-standard patterns |
| **4 Example Scenarios** | Web App, Microservices, AI/ML, Security-First |

---

## 🔧 How to Use This Skill

When planning a Kubernetes project, follow this structured 5-phase approach:

### Phase 1: Application Analysis
### Phase 2: Architecture Design
### Phase 3: Resource Planning
### Phase 4: Security Planning
### Phase 5: Documentation

---

## 📝 Phase 1: Application Analysis

### 1.1 Identify Application Components

```markdown
## Component Inventory

| Component | Type | Purpose | Dependencies |
|-----------|------|---------|--------------|
| [Name] | [Frontend/Backend/API/Agent/DB] | [What it does] | [What it needs] |
```

### 1.2 Communication Flow

```markdown
## Component Communication Matrix

| From | To | Protocol | Port | Purpose |
|------|-----|----------|------|---------|
| [Component A] | [Component B] | [HTTP/gRPC/TCP] | [Port] | [Why] |
```

### 1.3 Data Flow Analysis

```markdown
## Data Flow

1. [User Request] → [Component A] → [Component B] → [Database]
2. [Response Flow Back]
```

---

## 🏗️ Phase 2: Architecture Design

### 2.1 Deployment Planning

```markdown
## Deployments Required

| # | Component | Replicas | Reason |
|---|-----------|----------|--------|
| 1 | [Name] | [Count] | [HA/Load/Single] |
```

### 2.2 Service Type Selection

```markdown
## Services Configuration

| Component | Service Type | Reason | Port |
|-----------|--------------|--------|------|
| [Frontend] | NodePort/LoadBalancer | External access | 80/443 |
| [Backend] | ClusterIP | Internal only | 8080 |
| [API] | ClusterIP | Internal only | 8081 |
```

**Service Type Decision Tree:**
```
External Access Needed?
├── Yes → LoadBalancer (Cloud) / NodePort (On-prem) / Ingress
└── No → ClusterIP

Internal Communication Only?
└── Yes → ClusterIP
```

### 2.3 Namespace Strategy

```markdown
## Namespaces

| Namespace | Purpose | Environment |
|-----------|---------|-------------|
| [app-name] | Application deployment | production |
| [app-name]-dev | Development/testing | development |
```

---

## 💾 Phase 3: Resource Planning

### 3.1 ConfigMaps Planning

```markdown
## ConfigMaps Required

| ConfigMap Name | Purpose | Data Items | Sensitive? |
|----------------|---------|------------|------------|
| [app]-config | Application config | [count] | No |
| [app]-env | Environment vars | [count] | No |
```

**What goes in ConfigMaps:**
- ✅ Application configuration
- ✅ Environment variables (non-sensitive)
- ✅ Feature flags
- ✅ API endpoints (URLs)
- ✅ Log levels
- ❌ NEVER passwords/keys/tokens

### 3.2 Secrets Planning

```markdown
## Secrets Required

| Secret Name | Purpose | Sensitivity | Rotation Period |
|-------------|---------|-------------|-----------------|
| [app]-db-secrets | Database credentials | Critical | 30 days |
| [app]-api-secrets | API keys | High | 30 days |
| [app]-tls | TLS certificates | High | 365 days |
```

**What goes in Secrets:**
- ✅ Passwords
- ✅ API keys
- ✅ Tokens
- ✅ Certificates
- ✅ Encryption keys

### 3.3 Resource Requirements

```markdown
## Resource Allocation

| Component | CPU Request | CPU Limit | Memory Request | Memory Limit |
|-----------|-------------|-----------|----------------|--------------|
| [Frontend] | 100m | 200m | 128Mi | 256Mi |
| [Backend] | 200m | 500m | 256Mi | 512Mi |
| [Agent] | 300m | 1000m | 512Mi | 1Gi |
```

**Resource Guidelines:**
- Start small, monitor, then scale
- Set limits to prevent resource hogging
- Use requests for scheduling
- Use limits for protection

---

## 🔐 Phase 4: Security Planning

### 4.1 RBAC Strategy

```markdown
## RBAC Implementation

### Service Accounts Required

| Service Account | Component | Purpose |
|-----------------|-----------|---------|
| [app]-frontend-sa | Frontend | UI access |
| [app]-backend-sa | Backend | API access |
| [app]-agent-sa | Agent | AI operations |

### Roles Required

| Role | Scope | Permissions |
|------|-------|-------------|
| [app]-frontend-role | Namespace | ConfigMaps (read), Pods (read) |
| [app]-backend-role | Namespace | ConfigMaps, Secrets (read), Pods |
| [app]-agent-role | Namespace | Full pod management |
```

**RBAC Best Practices:**
1. ✅ Use least privilege principle
2. ✅ Create separate ServiceAccounts per component
3. ✅ Use resourceNames to limit secret access
4. ✅ Avoid cluster-admin unless absolutely necessary
5. ✅ Regular RBAC audits

### 4.2 Network Policies

```markdown
## Network Policies

| Policy Name | Purpose | Rules |
|-------------|---------|-------|
| default-deny-all | Zero trust baseline | Deny all ingress/egress |
| [app]-frontend-policy | Frontend access | Allow ingress from ingress-nginx |
| [app]-backend-policy | Backend access | Allow from frontend only |
```

**Network Policy Strategy:**
```
1. Start with default-deny-all
2. Add specific allow rules per component
3. Document all allowed paths
4. Test connectivity after each policy
```

### 4.3 Pod Security

```markdown
## Pod Security Standards

| Setting | Value | Reason |
|---------|-------|--------|
| runAsNonRoot | true | Security best practice |
| readOnlyRootFilesystem | true | Prevent tampering |
| allowPrivilegeEscalation | false | Prevent privilege escalation |
| capabilities.drop | ALL | Remove all capabilities |
```

---

## 📊 Phase 5: Documentation

### 5.1 Create Deployment Plan Document

```markdown
# [Project Name] - Kubernetes Deployment Plan

## Overview
[Brief description]

## Architecture
[Diagram and explanation]

## Deployments
[List all deployments]

## Services
[List all services]

## ConfigMaps
[List all configmaps]

## Secrets
[List all secrets]

## RBAC
[ServiceAccounts, Roles, RoleBindings]

## Network Policies
[Network security configuration]

## Resource Summary
[Total count of all resources]

## Deployment Commands
[kubectl apply commands]
```

### 5.2 Create File Structure

```
[project-name]/
├── README.md
├── k8s-plan.md
├── namespace.yaml
├── configmaps/
│   └── [config].yaml
├── secrets/
│   └── [secret].yaml
├── rbac/
│   ├── service-accounts.yaml
│   ├── roles.yaml
│   └── role-bindings.yaml
├── deployments/
│   └── [deployment].yaml
├── services/
│   └── [service].yaml
├── network-policies/
│   └── [policy].yaml
└── monitoring/
    └── [alerts].yaml
```

---

## ✅ K8s Planning Checklist

### Pre-Planning
- [ ] Understand application architecture
- [ ] Identify all components
- [ ] Map communication flows
- [ ] Identify data sensitivity

### Deployment Planning
- [ ] List all deployments with replicas
- [ ] Choose service types
- [ ] Plan namespaces
- [ ] Define resource requirements

### Configuration Planning
- [ ] Identify ConfigMap data
- [ ] Identify Secrets data
- [ ] Plan secret rotation strategy
- [ ] Define environment variables

### Security Planning
- [ ] Create ServiceAccounts
- [ ] Define Roles (least privilege)
- [ ] Create RoleBindings
- [ ] Plan Network Policies
- [ ] Define Pod Security Standards

### Documentation
- [ ] Create architecture diagram
- [ ] Write deployment manifests
- [ ] Create deployment guide
- [ ] Document rollback procedures

### Validation
- [ ] Review RBAC permissions
- [ ] Test network policies
- [ ] Verify resource limits
- [ ] Security review complete

---

## 🎓 Best Practices

### General
1. **Start Simple:** Begin with minimal resources, scale as needed
2. **Use Labels:** Consistent labeling for easy management
3. **Health Checks:** Always include liveness/readiness probes
4. **Resource Limits:** Never deploy without limits
5. **Namespace Isolation:** Use namespaces for environment separation

### Security
1. **Least Privilege:** Grant minimum required permissions
2. **Secrets Management:** Use external secret managers in production
3. **Network Policies:** Implement zero-trust networking
4. **Pod Security:** Enforce security contexts
5. **Regular Audits:** Review RBAC and secrets periodically

### Operations
1. **Monitoring:** Enable metrics and logging
2. **Alerting:** Set up alerts for critical events
3. **Backup:** Plan for etcd and resource backups
4. **Disaster Recovery:** Document recovery procedures
5. **Documentation:** Keep plans updated

---

## 📚 Templates

### Deployment Template
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: {{ app-name }}
  namespace: {{ namespace }}
  labels:
    app: {{ app-name }}
    version: {{ version }}
spec:
  replicas: {{ replicas }}
  selector:
    matchLabels:
      app: {{ app-name }}
  template:
    metadata:
      labels:
        app: {{ app-name }}
    spec:
      serviceAccountName: {{ service-account }}
      securityContext:
        runAsNonRoot: true
        runAsUser: 1000
      containers:
      - name: {{ container-name }}
        image: {{ image }}:{{ tag }}
        ports:
        - containerPort: {{ port }}
        resources:
          requests:
            memory: {{ memory-request }}
            cpu: {{ cpu-request }}
          limits:
            memory: {{ memory-limit }}
            cpu: {{ cpu-limit }}
        livenessProbe:
          httpGet:
            path: /health
            port: {{ port }}
          initialDelaySeconds: 10
          periodSeconds: 10
```

### Service Template
```yaml
apiVersion: v1
kind: Service
metadata:
  name: {{ service-name }}
  namespace: {{ namespace }}
spec:
  type: {{ service-type }}
  selector:
    app: {{ app-name }}
  ports:
  - port: {{ service-port }}
    targetPort: {{ container-port }}
```

### ConfigMap Template
```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: {{ configmap-name }}
  namespace: {{ namespace }}
data:
  {{ key }}: "{{ value }}"
```

### Secret Template
```yaml
apiVersion: v1
kind: Secret
metadata:
  name: {{ secret-name }}
  namespace: {{ namespace }}
type: Opaque
stringData:
  {{ key }}: "{{ value }}"
```

### Role Template
```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: {{ role-name }}
  namespace: {{ namespace }}
rules:
- apiGroups: ["{{ api-group }}"]
  resources: ["{{ resource }}"]
  verbs: ["{{ verb }}"]
```

---

## 🔍 Common Scenarios

### Scenario 1: Simple Web Application
```
Components: Frontend + Backend + Database
Deployments: 3
Services: 2 (1 NodePort, 1 ClusterIP)
ConfigMaps: 1
Secrets: 1 (DB credentials)
RBAC: 2 ServiceAccounts, 2 Roles
```

### Scenario 2: Microservices Application
```
Components: API Gateway + Multiple Services + Database + Cache
Deployments: 6+
Services: 5+ (1 LoadBalancer, rest ClusterIP)
ConfigMaps: 3+
Secrets: 3+
RBAC: 4+ ServiceAccounts, 4+ Roles
```

### Scenario 3: AI/ML Application
```
Components: UI + API + AI Agent + Model Server + Database
Deployments: 5
Services: 4
ConfigMaps: 2
Secrets: 4 (API keys, DB, Model, TLS)
RBAC: 4 ServiceAccounts, 4 Roles
Network Policies: Strict isolation
```

---

## 📞 Quick Reference

### Service Type Selection
| Use Case | Service Type |
|----------|--------------|
| External HTTP/HTTPS | LoadBalancer / Ingress |
| External (On-prem) | NodePort |
| Internal only | ClusterIP |
| Headless | ClusterIP + clusterIP: None |

### Resource Recommendations
| Component Type | CPU Request | Memory Request |
|----------------|-------------|----------------|
| Frontend | 100m | 128Mi |
| Backend API | 200m | 256Mi |
| AI/ML Agent | 500m | 512Mi-1Gi |
| Database | 500m | 1Gi+ |

### Secret Rotation Periods
| Secret Type | Rotation Period |
|-------------|-----------------|
| API Keys | 30 days |
| Database Passwords | 30 days |
| OAuth Tokens | 7 days |
| TLS Certificates | 365 days |
| Encryption Keys | 90 days |

---

## 🤝 Contributing

Found this useful? Contributions welcome! See [CONTRIBUTING.md](../CONTRIBUTING.md).

---

## 📜 License

MIT License - See [LICENSE](../LICENSE) for details.

---

**⭐ If this helped you, star the main repo!**

[Back to Main README](../README.md) | [Eval for K8s Skill](./eval-for-k8s-skill.md)
