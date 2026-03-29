# Kubernetes Deployment Plans for AI Applications

<p align="center">
  <img src="https://img.shields.io/badge/Kubernetes-v1.28+-326ce5.svg?style=for-the-badge" alt="Kubernetes">
  <img src="https://img.shields.io/badge/License-MIT-green.svg?style=for-the-badge" alt="License">
  <img src="https://img.shields.io/badge/Documentation-2300%2B%20lines-blue.svg?style=for-the-badge" alt="Documentation">
</p>

<p align="center">
  📋 Production-ready Kubernetes deployment plans for AI applications<br>
  🔐 Security-first approach with RBAC, Secrets Management & Network Policies<br>
  🛠️ Reusable K8s Planning Skill to plan any future project
</p>

---

## ✨ Why This Project?

Deploying AI applications on Kubernetes requires careful planning. This project provides:

- **2 Complete Deployment Plans** - Real-world AI applications with full Kubernetes configs
- **Reusable Planning Framework** - Generate K8s plans for any future project
- **Security-First Design** - Secrets rotation, RBAC, network policies, access control
- **Production-Ready Templates** - Copy-paste YAML configurations

---

## 📂 What's Inside

### 1. Scenario 1: AI Native Task Manager
A complete task management system with AI capabilities.

| Resource | Count | Details |
|----------|------:|---------|
| **Deployments** | 4 | UI, Backend APIs, Todo Agent, Notification API |
| **Services** | 4 | 1 NodePort + 3 ClusterIP |
| **ConfigMaps** | 1 | Application configuration |
| **Secrets** | 4 | Database, App, AI, Notification credentials |
| **RBAC** | 12 | 4 SAs + 4 Roles + 4 RoleBindings |
| **Network Policies** | 3 | Zero-trust security model |

**Architecture:**
```
┌─────────────────┐
│   UI Interface  │ ← External Access (NodePort)
└────────┬────────┘
         │
    ┌────┴────┬────────────┐
    ▼         ▼            ▼
┌─────────┐ ┌──────┐ ┌────────────────┐
│ Backend │ │ Todo │ │ Notification  │
│   API   │ │Agent │ │     API        │
└─────────┘ └──────┘ └────────────────┘
```

### 2. Scenario 2: AI Employee (OpenClaw)
Personal AI Employee with enterprise-grade security.

| Resource | Count | Details |
|----------|------:|---------|
| **Deployments** | 4+ | With security contexts |
| **Services** | 4+ | All ClusterIP (internal) |
| **ConfigMaps** | 3 | App, Behavior, Logging |
| **Secrets** | 6 | API, DB, Encryption, OAuth, TLS, Identity |
| **Secret Rotation** | ✅ | 7-365 days with alerts |
| **RBAC** | 13 | 4 SAs + 4 Roles + 4 Bindings + 1 ClusterRole |
| **Access Levels** | 4 | Read-Only → Admin |
| **Network Policies** | 2+ | Zero-trust + strict isolation |

### 3. K8s Planning Skill
A reusable framework to plan any Kubernetes deployment.

| Feature | Description |
|---------|-------------|
| **5-Phase Approach** | Analysis → Architecture → Resources → Security → Docs |
| **20+ Templates** | Deployment, Service, ConfigMap, Secret, Role |
| **Comprehensive Checklists** | Validation before deployment |
| **Best Practices Guide** | Industry-standard patterns |
| **Example Scenarios** | Web App, Microservices, AI/ML |

---

## 🎯 For Who?

| Who | Why |
|-----|-----|
| **DevOps Engineers** | Copy-paste production configs |
| **AI Developers** | Deploy AI apps on K8s with security |
| **Architects** | Reference architecture for AI on Kubernetes |
| **Students** | Learn K8s with real-world examples |

---

## 🚀 Quick Start

### Use the Plans
1. Copy the YAML files from `plans/`
2. Adjust for your environment
3. `kubectl apply -f namespace.yaml`
4. `kubectl apply -f .`

### Use the Planning Skill
1. Read [K8s Planning Skill](skills/k8s-planning-skill.md)
2. Follow the 5 phases
3. Generate your own deployment plan

---

## 📊 Project Stats

| Metric | Value |
|--------|------:|
| Total Documentation | 2,300+ lines |
| YAML Configurations | 50+ |
| Scenarios Covered | 2 |
| Test Cases in Eval | 4 |
| Best Practices | 25+ |
| Security Features | 20+ |

---

## 🔐 Security Features

```
✅ RBAC with Least Privilege     ✅ Network Policies (Zero-Trust)
✅ Secrets Management            ✅ Secret Rotation (Automated)
✅ TLS/SSL Certificates          ✅ Pod Security Standards
✅ 4-Level Access Control        ✅ 5-Phase Compromise Response
✅ Audit Logging                 ✅ Encrypted Secrets
```

---

## 📁 File Structure

```
k8s-project-planner/
├── README.md
├── LICENSE
├── plans/
│   ├── scenario1-ai-task-manager.md    # 800+ lines
│   └── scenario2-ai-employee.md         # 999+ lines
└── skills/
    ├── k8s-planning-skill.md           # Reusable framework
    └── eval-for-k8s-skill.md           # Optional eval
```

---

## ⭐ Show Your Support

If this helped you, give it a star!

[![Star this repo](https://img.shields.io/github/stars/your-username/k8s-project-planner?style=social)](https://github.com/your-username/k8s-project-planner)

---

## 📜 License

MIT License - Use freely for learning and production.

---

<p align="center">
  <strong>Built for the Kubernetes Community</strong><br>
  Star ⭐ | Fork 🍴 | Contribute 🤝
</p>
