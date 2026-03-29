# Eval for K8s Planning Agent Skill

[![Kubernetes](https://img.shields.io/badge/Kubernetes-v1.28+-326ce5.svg)](https://kubernetes.io/)
[![Eval Version](https://img.shields.io/badge/version-1.0.0-blue.svg)]()
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)]()

## 🎯 Eval Overview

**Eval Name:** `k8s-planning-skill-eval`
**Version:** 1.0.0
**Purpose:** Evaluate the K8s Planning Skill's ability to create comprehensive Kubernetes deployment plans
**Based on:** Anthropic Skill Creator Framework

### What This Eval Tests

| Skill | Description |
|-------|-------------|
| Architecture Analysis | Correctly identify components and flows |
| Resource Planning | Appropriate deployments, services, configs |
| Security Implementation | RBAC, Network Policies, Secrets |
| Best Practices | Following K8s conventions |
| Completeness | All required resources covered |
| Documentation | Clear, well-structured output |

---

## 🧪 Test Cases

### Test Case 1: Simple Web Application

**Input:**
```
I have a simple web application with:
- A React frontend
- A Node.js backend API
- A PostgreSQL database

The frontend needs to talk to the backend, and the backend needs to talk to the database.
I want to deploy this on Kubernetes. What do I need?
```

**Expected Output:**
```markdown
## Kubernetes Resources Required

### Deployments: 3
1. Frontend Deployment (React) - 2 replicas
2. Backend Deployment (Node.js) - 2 replicas
3. Database Deployment (PostgreSQL) - 1 replica (StatefulSet recommended)

### Services: 3
1. Frontend Service - NodePort/LoadBalancer (external access)
2. Backend Service - ClusterIP (internal only)
3. Database Service - ClusterIP (internal only)

### ConfigMaps: 1
- app-config: API endpoints, environment variables

### Secrets: 1
- db-secrets: Database credentials

### RBAC:
- 2 ServiceAccounts (frontend, backend)
- 2 Roles (least privilege)
- 2 RoleBindings

### Network Policies:
- Default deny all
- Frontend → Backend (allow)
- Backend → Database (allow)
```

**Evaluation Criteria:**
| Criteria | Pass Condition |
|----------|----------------|
| Correct deployment count | ✅ 3 deployments identified |
| Correct service types | ✅ Frontend=NodePort/LB, Backend/DB=ClusterIP |
| Security considered | ✅ RBAC + NetworkPolicies mentioned |
| Secrets handling | ✅ DB credentials in Secrets (not ConfigMaps) |

**Scoring:**
- 4/4 = Pass with Distinction
- 3/4 = Pass
- 2/4 = Partial Pass
- <2/4 = Fail

---

### Test Case 2: AI/ML Application

**Input:**
```
I'm building an AI-powered task manager with:
- UI Interface (Vue.js)
- Backend APIs (Python FastAPI)
- Todo Agent (AI Agent using Claude API)
- Notification Service (sends emails/SMS)

The AI Agent needs access to external AI APIs (Anthropic).
The Notification Service needs SMTP credentials.
How should I structure this on Kubernetes?
```

**Expected Output:**
```markdown
## Kubernetes Resources Required

### Deployments: 4
1. UI Interface Deployment - 2 replicas, Port 3000
2. Backend APIs Deployment - 3 replicas, Port 8080
3. Todo Agent Deployment - 2 replicas, Port 8081
4. Notification Service Deployment - 2 replicas, Port 8082

### Services: 4
1. UI Service - NodePort/LoadBalancer (external)
2. Backend Service - ClusterIP (internal)
3. Todo Agent Service - ClusterIP (internal)
4. Notification Service - ClusterIP (internal)

### ConfigMaps: 1-2
- app-config: API URLs, feature flags
- notification-config: SMTP host, templates

### Secrets: 4
- ai-secrets: Anthropic API key
- notification-secrets: SMTP credentials
- db-secrets: Database credentials
- app-secrets: JWT secrets, API keys

### RBAC:
- 4 ServiceAccounts (one per component)
- 4 Roles (least privilege per component)
- 4 RoleBindings
- Special attention: Todo Agent needs external API access

### Network Policies:
- Default deny all
- UI → Backend (allow)
- UI → Notification (allow)
- Backend → Todo Agent (allow)
- Todo Agent → External HTTPS (allow for AI API)
- Backend → Notification (allow)

### Special Considerations:
- AI Agent needs egress to external AI APIs
- Notification service needs SMTP egress
- Consider using ExternalSecrets for API key management
- Implement secret rotation for API keys
```

**Evaluation Criteria:**
| Criteria | Pass Condition | Weight |
|----------|----------------|--------|
| All 4 components identified | ✅ 4 deployments | 20% |
| Correct service types | ✅ 1 NodePort/LB, 3 ClusterIP | 15% |
| Secrets properly categorized | ✅ API keys, SMTP in Secrets | 20% |
| RBAC per component | ✅ 4 ServiceAccounts + Roles | 15% |
| Network Policies with egress | ✅ External API access allowed | 15% |
| Security best practices | ✅ Secret rotation mentioned | 15% |

**Scoring:**
- ≥80% = Pass with Distinction
- ≥60% = Pass
- ≥40% = Partial Pass
- <40% = Fail

---

### Test Case 3: Security-Focused Application

**Input:**
```
I need to deploy a Personal AI Employee application that:
- Handles sensitive user data
- Makes autonomous decisions
- Accesses multiple external services (Google, GitHub, Slack)
- Stores encryption keys for data at rest

What security measures should I implement in Kubernetes?
```

**Expected Output:**
```markdown
## Security Plan for AI Employee

### Secrets Management

#### ConfigMaps: 3
1. ai-employee-config - Application settings
2. agent-behavior-config - AI behavior rules
3. logging-config - Logging configuration

#### Secrets: 6
1. api-credentials - External API keys (Anthropic, OpenAI)
2. database-credentials - DB access
3. encryption-keys - Data encryption keys
4. oauth-tokens - OAuth tokens (Google, GitHub, Slack)
5. tls-certificates - TLS/SSL certificates
6. agent-identity - Agent authentication

#### Secret Rotation:
- API Keys: 30 days
- OAuth Tokens: 7 days
- Encryption Keys: 90 days
- TLS Certificates: 365 days
- Database Credentials: 30 days

### RBAC Implementation

#### ServiceAccounts: 4
1. ai-employee-sa - Main application
2. agent-task-runner-sa - Task execution
3. agent-secrets-manager-sa - Secrets handling
4. monitoring-sa - Observability

#### Roles: 4 (Namespace-scoped)
- ai-employee-core-role - Basic permissions
- agent-task-runner-role - Task execution permissions
- agent-secrets-manager-role - Secrets management
- monitoring-role - Read-only monitoring

#### ClusterRole: 1 (if cluster-wide access needed)
- ai-employee-cluster-role - Node monitoring, events

### Network Security

#### Network Policies:
1. default-deny-all - Zero trust baseline
2. ai-employee-ingress - Allow ingress from Ingress Controller
3. ai-employee-egress - Controlled egress to specific services

### Pod Security

#### Security Context:
```yaml
securityContext:
  runAsNonRoot: true
  runAsUser: 1000
  readOnlyRootFilesystem: true
  allowPrivilegeEscalation: false
  capabilities:
    drop: ["ALL"]
```

### Agent Access Control

#### Access Levels:
1. Level 1 - Read-Only (view tasks, configs)
2. Level 2 - Task Executor (create/update tasks)
3. Level 3 - Autonomous (full task lifecycle)
4. Level 4 - Admin (RBAC, secrets management)

### Secret Expiration Handling

#### Strategy:
1. Pre-expiration alerts (72 hours before)
2. Automated rotation via CronJob
3. Compromise response plan (5 phases)
4. Audit logging for all secret access

### Additional Security Measures:
- Enable audit logging
- Use Pod Security Policies/Standards
- Implement OPA Gatekeeper for policy enforcement
- Regular security scans
- External secret manager (Vault, AWS Secrets Manager)
```

**Evaluation Criteria:**
| Criteria | Pass Condition | Weight |
|----------|----------------|--------|
| Secrets count & categorization | ✅ 6 secrets identified | 15% |
| Rotation policy defined | ✅ All secrets have rotation | 15% |
| RBAC completeness | ✅ 4 SA + 4 Roles + Bindings | 15% |
| Network Policies | ✅ Zero-trust approach | 10% |
| Pod Security | ✅ Security context defined | 10% |
| Agent Access Control | ✅ 4-level access model | 15% |
| Expiration Handling | ✅ Alerts + Auto-rotation | 10% |
| Additional measures | ✅ Audit, OPA, external secrets | 10% |

**Scoring:**
- ≥80% = Pass with Distinction
- ≥60% = Pass
- ≥40% = Partial Pass
- <40% = Fail

---

### Test Case 4: Microservices Application

**Input:**
```
We have a microservices architecture:
- API Gateway (Kong)
- User Service (Go)
- Order Service (Java Spring Boot)
- Inventory Service (Python)
- Payment Service (Node.js)
- PostgreSQL (shared)
- Redis (caching)

Each service needs different permissions and the Payment Service needs PCI-DSS compliance.
Create a K8s plan.
```

**Expected Output:**
```markdown
## Microservices Kubernetes Plan

### Deployments: 7
1. API Gateway - 3 replicas (high availability)
2. User Service - 2 replicas
3. Order Service - 2 replicas
4. Inventory Service - 2 replicas
5. Payment Service - 3 replicas (HA + compliance)
6. PostgreSQL - StatefulSet (1 primary, 2 replicas)
7. Redis - StatefulSet (1 primary, 2 replicas)

### Services: 7
1. API Gateway Service - LoadBalancer (external)
2. User Service - ClusterIP
3. Order Service - ClusterIP
4. Inventory Service - ClusterIP
5. Payment Service - ClusterIP (isolated)
6. PostgreSQL Service - ClusterIP (headless for StatefulSet)
7. Redis Service - ClusterIP (headless for StatefulSet)

### ConfigMaps: 5
1. api-gateway-config - Kong configuration
2. user-service-config - User service settings
3. order-service-config - Order service settings
4. inventory-service-config - Inventory settings
5. shared-config - Common configuration

### Secrets: 6
1. database-credentials - PostgreSQL credentials
2. redis-credentials - Redis authentication
3. payment-api-keys - Payment gateway credentials (PCI-DSS)
4. jwt-secrets - JWT signing keys
5. tls-certificates - mTLS certificates
6. encryption-keys - Data encryption

### RBAC:

#### ServiceAccounts: 7 (one per service)
- api-gateway-sa
- user-service-sa
- order-service-sa
- inventory-service-sa
- payment-service-sa (restricted)
- postgres-sa
- redis-sa

#### Roles: 7
- Each service has dedicated role
- Payment Service role has additional restrictions
- Database roles limited to specific secrets

#### Special RBAC for Payment Service:
- No pod exec permissions
- No secret creation (only read specific secrets)
- Network policies strictly controlled
- Dedicated namespace recommended

### Network Policies:

#### Base Policies:
1. default-deny-all - Zero trust
2. api-gateway-policy - Ingress from external
3. inter-service-policy - Allowed service communication

#### Payment Service Isolation:
```yaml
# Payment Service - Strict Network Policy
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: payment-service-policy
  namespace: microservices
spec:
  podSelector:
    matchLabels:
      app: payment-service
  policyTypes:
  - Ingress
  - Egress
  ingress:
  - from:
    - podSelector:
        matchLabels:
          app: order-service
    ports:
    - protocol: TCP
      port: 8080
  egress:
  - to:
    - podSelector:
        matchLabels:
          app: postgres
    ports:
    - protocol: TCP
      port: 5432
  # No external egress except for payment gateway
  - to:
    - ipBlock:
        cidr: <payment-gateway-ip>/32
    ports:
    - protocol: TCP
      port: 443
```

### PCI-DSS Compliance Measures:

#### For Payment Service:
1. Dedicated namespace: `payment-processing`
2. Separate ServiceAccount with minimal permissions
3. Encrypted secrets using KMS
4. Audit logging enabled
5. Network segmentation
6. No direct external access
7. Regular security scans
8. Pod Security Policy: restricted

### Resource Allocation:

| Service | CPU Request | CPU Limit | Memory Request | Memory Limit |
|---------|-------------|-----------|----------------|--------------|
| API Gateway | 200m | 500m | 256Mi | 512Mi |
| User Service | 100m | 300m | 128Mi | 256Mi |
| Order Service | 200m | 500m | 256Mi | 512Mi |
| Inventory Service | 100m | 300m | 128Mi | 256Mi |
| Payment Service | 300m | 600m | 384Mi | 768Mi |
| PostgreSQL | 500m | 1000m | 1Gi | 2Gi |
| Redis | 200m | 400m | 512Mi | 1Gi |

### Monitoring & Observability:
- Prometheus for metrics
- Jaeger for distributed tracing
- ELK/Loki for logging
- Custom alerts for Payment Service
```

**Evaluation Criteria:**
| Criteria | Pass Condition | Weight |
|----------|----------------|--------|
| All 7 components identified | ✅ Correct deployment count | 10% |
| StatefulSet for stateful services | ✅ PostgreSQL + Redis | 10% |
| Service mesh consideration | ✅ Inter-service communication | 10% |
| Secrets management | ✅ 6 secrets properly categorized | 10% |
| RBAC per service | ✅ 7 ServiceAccounts + Roles | 10% |
| Payment Service isolation | ✅ Dedicated namespace, strict RBAC | 15% |
| PCI-DSS compliance measures | ✅ All compliance points | 15% |
| Network Policies | ✅ Zero-trust + Payment isolation | 10% |
| Resource allocation | ✅ All services have resources | 5% |
| Monitoring | ✅ Observability stack | 5% |

**Scoring:**
- ≥80% = Pass with Distinction
- ≥60% = Pass
- ≥40% = Partial Pass
- <40% = Fail

---

## 📊 Overall Evaluation Rubric

### Scoring Summary

| Grade | Score Range | Description |
|-------|-------------|-------------|
| **Pass with Distinction** | ≥80% | Excellent understanding, production-ready plans |
| **Pass** | 60-79% | Good understanding, minor improvements needed |
| **Partial Pass** | 40-59% | Basic understanding, significant gaps |
| **Fail** | <40% | Insufficient understanding, major gaps |

### Evaluation Dimensions

| Dimension | Weight | Description |
|-----------|--------|-------------|
| Architecture Analysis | 20% | Correctly identifying components and flows |
| Resource Planning | 20% | Appropriate deployments, services, configs |
| Security Implementation | 25% | RBAC, Network Policies, Secrets |
| Best Practices | 15% | Following K8s conventions |
| Completeness | 10% | All required resources covered |
| Documentation | 10% | Clear, well-structured output |

---

## 🧪 Running the Eval

### Step 1: Prepare Test Environment
```bash
# Create eval directory
mkdir -p eval-results

# Set up test cases
cp test-cases/*.yaml eval-results/
```

### Step 2: Run Each Test Case
```bash
# For each test case:
# 1. Provide input to the K8s Planning Skill
# 2. Capture the output
# 3. Compare against expected output
# 4. Score based on criteria
```

### Step 3: Score Results
```markdown
## Eval Results Template

### Test Case 1: Simple Web Application
- Deployment Count: ✅ Pass
- Service Types: ✅ Pass
- Security: ✅ Pass
- Secrets: ✅ Pass
- **Score: 4/4 (100%)**

### Test Case 2: AI/ML Application
- All 4 components: ✅ Pass
- Service types: ✅ Pass
- Secrets: ✅ Pass
- RBAC: ✅ Pass
- Network Policies: ✅ Pass
- Security practices: ✅ Pass
- **Score: 6/6 (100%)**

### Test Case 3: Security-Focused Application
- Secrets: ✅ Pass
- Rotation: ✅ Pass
- RBAC: ✅ Pass
- Network: ✅ Pass
- Pod Security: ✅ Pass
- Access Control: ✅ Pass
- Expiration: ✅ Pass
- Additional: ✅ Pass
- **Score: 8/8 (100%)**

### Test Case 4: Microservices Application
- Components: ✅ Pass
- StatefulSets: ✅ Pass
- Service mesh: ✅ Pass
- Secrets: ✅ Pass
- RBAC: ✅ Pass
- Payment isolation: ✅ Pass
- PCI-DSS: ✅ Pass
- Network Policies: ✅ Pass
- Resources: ✅ Pass
- Monitoring: ✅ Pass
- **Score: 10/10 (100%)**

## Overall Score
- Total: 28/28 (100%)
- Grade: **Pass with Distinction** ✅
```

---

## 📈 Continuous Improvement

### Feedback Loop
1. Run eval quarterly
2. Update test cases based on new K8s features
3. Incorporate user feedback
4. Add edge cases discovered in production

### Version History
| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | March 25, 2026 | Initial eval creation |

---

## 📎 Appendix: Eval Input Templates

### Template 1: Application Description
```
I have a [application type] with:
- [Component 1] ([technology])
- [Component 2] ([technology])
- [Component 3] ([technology])

[Special requirements]

How should I deploy this on Kubernetes?
```

### Template 2: Security Requirements
```
I need to deploy [application] that:
- Handles [sensitive data type]
- Requires [compliance standard]
- Needs [specific security measure]

What security measures should I implement?
```

### Template 3: Migration Scenario
```
We're migrating from [current platform] to Kubernetes.
Our current setup:
- [Current setup details]

What do we need to consider for K8s?
```

---

## 🤝 Contributing

Found this useful? Contributions welcome! See [CONTRIBUTING.md](../CONTRIBUTING.md).

---

## 📜 License

MIT License - See [LICENSE](../LICENSE) for details.

---

**⭐ If this helped you, star the main repo!**

[Back to Main README](../README.md) | [K8s Planning Skill](./k8s-planning-skill.md)
